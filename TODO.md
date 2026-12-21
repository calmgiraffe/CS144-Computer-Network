# CS144 · Fall 2020

Start with [Lab 0](lab_handouts/lab0.pdf) and the [Sponge build instructions](README.md). The code starts at `0b238af7`. For Lab 0, work in `apps/webget.cc` and `libsponge/byte_stream.{hh,cc}`.

[All handouts](lab_handouts/) · [Lecture notes](notes/) · [Practice exams and answers](exams/) · [Writeup templates](writeups/) · [Lecture videos](https://www.youtube.com/playlist?list=PLEAYkSg4uSQ2dr0XO_Nwa5OcdEcaaELSG)

**Spoilers:** [Upstream notes](UPSTREAM-NOTES.md) discuss solutions. The public `master` branch contains completed code. Keep your own solutions local or in a private repository.

## Add one lab at a time

From a full clone of the fork, run these commands once. The second command creates a local branch without an upstream.

```bash
git fetch origin
git switch --no-track -c cs144-local origin/my-work
```

Finish and commit your current lab before running **only the next row's command**. Each commit below is the starter version merged by the original author, including the fixes available at that point. Lab 0 already includes the documentation fixes. Avoid merging `master` (solutions) or `starter-2020` (all labs at once).

| Next lab | Starter code to merge |
| --- | --- |
| [Lab 1 · Stream reassembly](lab_handouts/lab1.pdf) | `git merge --no-edit c1471b981bf5` |
| [Lab 2 · TCP receiver and sequence numbers](lab_handouts/lab2.pdf) | `git merge --no-edit 81b077fc64ba` |
| [Lab 3 · TCP sender](lab_handouts/lab3.pdf) | `git merge --no-edit 710f804e9866` |
| [Lab 4 · TCP connection](lab_handouts/lab4.pdf) | `git merge --no-edit 0b8c0eac1efd` |
| [Lab 5 · Network interface and ARP](lab_handouts/lab5.pdf) | `git merge --no-edit 2001efa43933` |
| [Lab 6 · IP router](lab_handouts/lab6.pdf) | `git merge --no-edit 1e23b99c0e3b` |
| [Lab 7 · End-to-end networking](lab_handouts/lab7.pdf) | `git merge --no-edit 828df4077bd2` |

After each merge, reconfigure and rebuild from the repository root. For Labs 0–6, replace `0` in the test target with the current lab number. Follow the Lab 7 handout for the final exercise.

```bash
cmake -S . -B build
cmake --build build --parallel
cmake --build build --target check_lab0
```

If a merge conflicts with local changes, review `git status` before resolving. To return to the previous clean commit while a merge is in progress, use `git merge --abort`.

## Study plan

See [Additional work](README-ADDITIONAL-WORK.md) for experiment designs, commands and what to measure.

### Essential

- [ ] 1. Complete the 2020 labs (0–7). Run the available [checkpoint tests](etc/tests.cmake) as you go.
- [ ] 2. Run the existing [TCP benchmark](https://github.com/calmgiraffe/CS144-Computer-Network/blob/starter-2020/apps/tcp_benchmark.cc) in a Release build. Record baseline throughput in Gbit/s for both in-order and reordered delivery.

### High priority

- [ ] 3. Adapt the 2024 [ByteStream](https://github.com/kechenkristin/cs144/blob/205d4db/tests/byte_stream_speed_test.cc) and [reassembler](https://github.com/kechenkristin/cs144/blob/205d4db/tests/reassembler_speed_test.cc) benchmarks to Sponge. Preserve the workloads and data integrity checks.
- [ ] 4. Profile the benchmarks with Linux `perf stat` and `perf record`. Identify where CPU time goes before changing the code.
- [ ] 5. Optimize data structures and memory allocations. Change one thing at a time, rerun correctness tests and compare median throughput across repeated runs on the same machine.

### Medium priority

- [ ] 6. Experiment with packet loss and reordering. Vary one condition at a time and measure goodput and retransmissions against a no-loss, in-order baseline.

### Optional extensions

- [ ] 7. Implement TCP congestion control. Test how the congestion window responds to acknowledgments and loss independently of the receiver's advertised window.
- [ ] 8. Integrate with DPDK. Validate packet I/O and compare throughput and CPU usage against the existing path under the same workload.
