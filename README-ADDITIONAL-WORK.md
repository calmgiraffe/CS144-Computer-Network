# Additional work after CS144

Use the [lab guide and checklist](TODO.md) for the eight original labs. The experiments below are optional. Start with the TCP benchmark after completing the connection in Lab 4. The DPDK project also needs the network interface from Lab 5.

## 1. Measure TCP throughput

The [Sponge benchmark](https://github.com/calmgiraffe/CS144-Computer-Network/blob/starter-2020/apps/tcp_benchmark.cc) transfers 100 MiB between two TCP connections in memory, then repeats with each forward batch delivered in reverse order. It verifies the received bytes. This isolates CPU and memory costs from physical network speed.

From the project root, build an optimized executable with debug symbols for profiling.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target tcp_benchmark --parallel
./build/apps/tcp_benchmark
```

Run a warm-up, then record five runs on the same machine. Report the median Gbit/s for each mode separately. Save the commit, CPU, compiler and build flags so you can reproduce the baseline.

## 2. Find the slow component

Port the two 2024 benchmarks to the 2020 Sponge interface. Keep the same input data sizes and output checks. Account for differences in the APIs when comparing results.

| Benchmark | Workload | Question |
| --- | --- | --- |
| [ByteStream](https://github.com/kechenkristin/cs144/blob/205d4db/tests/byte_stream_speed_test.cc) | 10 MB, 32 KiB capacity, 1,500-byte writes, reads up to 128 bytes | How much time goes into copying small reads or removing consumed bytes? |
| [Reassembler](https://github.com/kechenkristin/cs144/blob/205d4db/tests/reassembler_speed_test.cc) | 15 MB of unique data, 30,000 overlapping inserts, 1,500-byte capacity | How much extra work do duplicates and overlapping ranges cause? |

Check the reconstructed output byte for byte. Count only unique delivered bytes when calculating throughput.

## 3. Profile and optimize

```bash
perf stat -r 5 -e cycles,instructions,cache-misses,branch-misses ./build/apps/tcp_benchmark
perf record -g --call-graph dwarf -- ./build/apps/tcp_benchmark
perf report
```

These commands profile both delivery modes together. To isolate a difference, add a mode selector to a local benchmark copy. If hardware counters are unavailable, start with elapsed time and a CPU profile.

Choose one change based on the profile. For example, try a circular buffer if front erasure dominates, or compare a bitmap with interval tracking if overlap handling dominates. Rerun correctness tests before comparing each candidate against the baseline.

| Commit / change | In order (Gbit/s) | Reordered (Gbit/s) | Tests passed? | Main cost |
| --- | ---: | ---: | --- | --- |
| Baseline | | | | |
| Experiment 1 | | | | |

## 4. Test loss and reordering

Use a seeded local simulation. Start with no loss and in-order delivery. Then vary one factor at a time, such as 0%, 0.1% and 1% data loss at a fixed delay. Record delivered payload bytes per second, retransmissions and completion time. Set a time limit and report incomplete transfers separately.

## 5. Explore congestion control

Add a separate congestion window and keep the receiver's advertised window as an independent limit. Compare slow start and congestion avoidance against the original sender under a controlled bottleneck. Plot the congestion window, advertised window and bytes in flight over time. Check how each responds to loss and to a slow reader.

## 6. Explore DPDK

After the Ethernet path works, add a packet I/O adapter in an isolated test setup. Start with a frame round trip and verify packet contents. Compare the existing path with DPDK using the same traffic, MTU and CPU budget. Record packets per second, goodput, CPU usage and p99 latency. Include polling cores in the CPU cost.
