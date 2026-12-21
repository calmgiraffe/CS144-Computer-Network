# CS144 study plan

Start with [Lab 0](https://github.com/calmgiraffe/CS144-Computer-Network/blob/master/lab_handouts/lab0.pdf). The [handouts](https://github.com/calmgiraffe/CS144-Computer-Network/tree/master/lab_handouts), [lecture notes](https://github.com/calmgiraffe/CS144-Computer-Network/tree/master/notes) and [practice exams](https://github.com/calmgiraffe/CS144-Computer-Network/tree/master/exams) live on `master`, which also contains the upstream solutions.

`starter-2020` preserves the original starter code. Use `my-work` as a starting point for a local or private working copy. This fork is public. Keep lab solutions private.

## Essential

- [ ] 1. Complete the 2020 labs (0–7). Run the available [checkpoint tests](etc/tests.cmake) as you go.
- [ ] 2. Run the existing [TCP benchmark](apps/tcp_benchmark.cc) in a Release build. Record baseline throughput in Gbit/s for both in-order and reordered delivery.

## High priority

- [ ] 3. Adapt the 2024 [ByteStream](https://github.com/kechenkristin/cs144/blob/205d4db/tests/byte_stream_speed_test.cc) and [reassembler](https://github.com/kechenkristin/cs144/blob/205d4db/tests/reassembler_speed_test.cc) benchmarks to Sponge. Preserve the workloads and data integrity checks.
- [ ] 4. Profile the benchmarks with Linux `perf stat` and `perf record`. Identify where CPU time goes before changing the code.
- [ ] 5. Optimize data structures and memory allocations. Change one thing at a time, rerun correctness tests and compare median throughput across repeated runs on the same machine.

## Medium priority

- [ ] 6. Experiment with packet loss and reordering. Vary one condition at a time and measure goodput and retransmissions against a no-loss, in-order baseline.

## Optional extensions

- [ ] 7. Implement TCP congestion control. Test how the congestion window responds to acknowledgments and loss independently of the receiver's advertised window.
- [ ] 8. Integrate with DPDK. Validate packet I/O and compare throughput and CPU usage against the existing path under the same workload.
