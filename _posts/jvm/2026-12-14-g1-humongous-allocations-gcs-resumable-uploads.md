---
layout: post
title: G1 Humongous Allocations in GCS Resumable Uploads
date: 2026-12-14
tags: [jvm, opensearch]
---

OpenSearch snapshots to Google Cloud Storage were causing GC pressure on data nodes. The cause turned out to be one
buffer. The GCS Java SDK uploads every blob over 5 MiB through its `WriteChannel`, and each channel allocates a 16 MiB
chunk buffer. G1 treats that buffer as a humongous object, and a snapshot runs many uploads at once.

I changed the `repository-gcs` plugin to stream resumable uploads instead:
[opensearch-project/OpenSearch#23995](https://github.com/opensearch-project/OpenSearch/pull/23995).
It's the same problem as [#21368](https://github.com/opensearch-project/OpenSearch/issues/21368), seen from the upload
side. This post shows what the 16 MiB buffer does to the heap, replayed from G1 logs and allocation profiles of the
benchmark that comes with the change.

**Interactive version:** [G1 humongous allocations: SDK upload path vs streaming](/files/g1-humongous/g1-humongous-allocations.html).
It has a heap region map you can scrub through time, the charts below, every GC pause, and links to the flame graphs.

![Overview of the interactive page](/img/g1-humongous-overview.png)

## How G1 places a humongous array

1. G1 splits the heap into equal regions, 2 MiB each in this run. An object of half a region or more, here 1 MiB, is
   humongous.
2. A humongous array skips the thread-local allocation buffer and eden. G1 takes enough free regions in a row, marks
   the first as "starts humongous" and the rest as "continues humongous", and zeroes them. They count as old
   generation from the start.
3. The SDK buffer is 16,777,216 bytes of data plus a 16-byte array header, so it needs 9 regions. The ninth holds
   16 bytes. Every buffer holds 18 MiB of heap, and 11% of it stays empty until the array dies.
4. Before each humongous allocation, G1 checks old-generation occupancy against its threshold for starting a marking
   cycle, `InitiatingHeapOccupancyPercent`, 45% by default. Above it, G1 runs a young pause with the cause
   "G1 Humongous Allocation".
5. That pause frees every humongous array nothing points to. This is eager reclaim, and it shows up as
   `EAGER-RECLAIM` in `-Xlog:gc+region=trace`. Occupancy drops below the threshold again, so G1 abandons the marking it
   just started. The log calls that a "Concurrent Undo Cycle".

The buffer stays humongous at every G1 region size up to 32 MiB. Bigger regions only change how many buffers fit
before the next pause.

## What the benchmark shows

`ResumableUploadBenchmark` uploads 100 MiB blobs with 16 MiB chunks. These numbers come from one JVM fork per path,
about 76 seconds each, against a local server that discards the data.

| | SDK upload path | Streaming upload path |
|---|---|---|
| Humongous allocations | 608, one per upload | 0 |
| Pauses caused by humongous allocation | 26 | 0 |
| GC pauses in total | 32 | 2 |
| Allocated per upload | 16.76 MiB | 0.48 MiB |

The SDK path settles into a cycle with a pause every 2 seconds. The benchmark uploads about 10 blobs a second, so
10 dead buffers land in old generation each second. After about 20 of them, roughly 360 MiB, old-generation occupancy
reaches 45% of the 1 GiB heap, and the next buffer triggers a pause that frees them all. Eden never gets the chance to
grow, because these pauses keep collecting it.

![Heap region map and regions over time](/img/g1-humongous-charts.png)

## What it looks like in an allocation profile

async-profiler samples allocations about every 512 KiB, weighted by size. An allocation bigger than the interval is
always sampled at its full size, so every 16 MiB buffer shows up. The 50-second SDK recording has exactly 619 samples
of 16,777,232 bytes, and the streaming recording has none.

The recordings call these samples `jdk.ObjectAllocationInNewTLAB`, even though G1 allocated them outside any
thread-local buffer. On JDK 21, async-profiler samples allocations through a JVM hook that doesn't report the
difference, so a humongous array only stands out by its size. In the flame graph each one is a `byte[]` leaf on this
stack:

```
byte[] 16,777,232 bytes
  java.nio.HeapByteBuffer.<init>
  java.nio.ByteBuffer.allocate
  com.google.cloud.storage.Buffers.allocate
  com.google.cloud.storage.BufferHandle$LazyBufferHandle.get
  com.google.cloud.storage.DefaultBufferedWritableByteChannel.write
  com.google.cloud.storage.StorageByteChannels$SynchronizedBufferedWritableByteChannel.write
  com.google.cloud.storage.BaseStorageWriteChannel.write
  org.opensearch.repositories.gcs.GoogleCloudStorageBlobStore$1.write
```

![Allocation profile comparison](/img/g1-humongous-allocation-profile.png)

The flame graphs are weighted by allocated bytes. Open them side by side:

| Page | What to look for |
|---|---|
| [SDK path, allocations](/files/g1-humongous/flamegraphs/sdk-alloc.html) | One tower about 96% wide under `Buffers.allocate` |
| [Streaming path, allocations](/files/g1-humongous/flamegraphs/streaming16-alloc.html) | No tower. The widest frames are the 128 KiB copy buffer and HTTP read buffers |
| [Difference, SDK vs streaming](/files/g1-humongous/flamegraphs/alloc-diff-sdk-vs-streaming16.html) | The `Buffers.allocate` tower disappears. Totals are per recording, and streaming did 2.8 times more uploads in it |
| [SDK path, chunk buffer only](/files/g1-humongous/flamegraphs/sdk-alloc-chunk-buffer-only.html) | The full call path to the 16 MiB allocation |
| [SDK path, allocations over time](/files/g1-humongous/flamegraphs/sdk-alloc-heatmap.html) | Select a time range to get its flame graph. A 16 MiB sample arrives about every 81 ms |
| [Streaming path, allocations over time](/files/g1-humongous/flamegraphs/streaming16-alloc-heatmap.html) | The same view for streaming |

CPU and wall-clock flame graphs from the same runs:
[SDK CPU](/files/g1-humongous/flamegraphs/sdk-cpu.html),
[streaming CPU](/files/g1-humongous/flamegraphs/streaming16-cpu.html),
[SDK wall clock](/files/g1-humongous/flamegraphs/sdk-wall.html),
[streaming wall clock](/files/g1-humongous/flamegraphs/streaming16-wall.html).

## The fix

The streaming path uploads through google-api-client's `MediaHttpUploader` instead of the SDK's `WriteChannel`. When
the content length is known, the uploader sends each chunk straight from the input stream, and it rewinds the stream
with `mark` and `reset` to retry a chunk. No chunk ever sits in a heap buffer, so the chunk size only decides how many
requests an upload takes.

A few library details shaped the change: the uploader only turns 5xx retries into an upload status query, a token
refresh replaces the request's retry handler, and HTTP 308 counts as a redirect. The pull request has the details.
The new path is off by default, behind the system property
`opensearch.repository_gcs.streaming_resumable_upload=true`.

## Setup and caveats

- The numbers come from the local benchmark server, so they say nothing about network throughput. Against a real bucket
  the allocation numbers carry over; the timings don't.
- The JVM ran with its default heap, 1 GiB initial and 3 GiB maximum, with 2 MiB regions.
- The SDK runs used google-cloud-storage 2.60.0. Version 2.79.0 still allocates the same 16 MiB buffer.

To reproduce, build the benchmarks from the pull request and run them with a region trace:

```bash
./gradlew -p benchmarks installDist
cd benchmarks/build/install
java -Dbench.gcs.bucket=BUCKET -Dbench.gcs.credentials=key.json \
    -Dlog4j2.loggerContextFactory=org.apache.logging.log4j.simple.SimpleLoggerContextFactory \
    -cp 'benchmarks/lib/*' org.openjdk.jmh.Main ResumableUploadBenchmark -prof gc \
    -jvmArgsAppend "-Xms4g -Xmx4g -XX:+UseG1GC -Xlog:gc*,gc+humongous=debug,gc+region=trace:file=gc-%p.log"

# humongous allocations, and the pauses they caused
rg -c 'ALLOC\(HUMS\)' gc-*.log
rg -c 'Pause Young.*\(G1 Humongous Allocation\).*M->' gc-*.log
```
