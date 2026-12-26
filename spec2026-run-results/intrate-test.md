# SPEC2026 intrate test results

Updated: 2026-11-02. All run-directory timestamps are UTC.

Timing results and collected artifacts are available for **all 14 benchmarks** from the 2026-11-02 15:50 suite run. All 14 simulator sessions completed, their execution and collection status files are zero, and all **21 recorded benchmark subcommands** exited successfully. **All 31 SPEC output comparisons passed**, together with 10 prerequisite preprocessing commands. These are test-input execution measurements and correctness checks, not SPEC reference performance scores.

**Suite runtime: 1 hour 24 minutes 25.803 seconds** for the logged `runworkload` invocation. Per-benchmark guest runtimes range from **0.15 seconds (GCC)** to **134.45 seconds (Cppcheck)**; the table below includes guest elapsed/user/kernel time and real host emulation time.

The source run is:

- Completed suite: [2026-11-02--15-50-01-spec-intrate-test](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test).
- Suite manager log: [2026-11-02--15-50-01-runworkload-Z63ZOT88WJU657RL.log](../sims/firesim/deploy/logs/2026-11-02--15-50-01-runworkload-Z63ZOT88WJU657RL.log). It reports all 14 jobs complete and `FireSim Simulation Exited Successfully`.
- Correctness summary: [14/14 benchmarks, 31/31 comparisons passed](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/validation/check-run-deeidstb/summary.json), checked at 17:19 UTC on November 2.

The benchmarks used the following setup:

| Setting | Value |
|---|---|
| Suite and inputs | SPEC CPU2026 integer rate (`intrate`), `test` input size |
| Benchmark execution | `./intrate.sh <benchmark> --copies 1`: one independent benchmark instance per simulated machine |
| Benchmark threads | Single-thread configuration (`THREADS=1` when generating SPEC commands); rate workloads use `--copies 1` rather than the intspeed `--threads` option |
| Simulated CPU cores / hardware threads | One RISC-V core / hart per simulated machine; OpenSBI reports `Platform HART Count: 1` |
| Target ISA | RV64IMAFDC (`rv64imafdc` reported by OpenSBI) |
| Guest RAM | **16 GiB** per simulated machine; Linux reports 16,777,216 KiB total physical memory |
| Rootfs disk | **8 GiB** (8,589,934,592 bytes) per benchmark image, explicitly configured for both the parent workload and its runnable job |
| Guest OS | Buildroot base (`br-base.json`), Linux `6.16.0-gef4d69f8a3aa` |
| FireSim hardware configuration | `firesim_megaboom_singlecore_no_nic_l2_llc4mb_ddr3` |
| FPGA image | `agfi-0bada298b0eea9267` |
| Reported FPGA host clock | 40.000 MHz in every collected UART summary |
| Suite batch deployment | 14 AWS `f2.6xlarge` hosts, one FPGA / simulated machine / benchmark job per host |
| Topology | `no_net_config`; 14 simulated nodes |
| Instruction tracing / IPC counters | TracerV recording disabled; no retired-instruction or AutoCounter result files collected |

The thread and copy settings control benchmark execution on the simulated RISC-V core. Host compilation parallelism is a separate build setting. Guest RAM and rootfs disk capacity are also separate: these runs have 16 GiB of RAM and an 8 GiB disk per simulated machine.

Setup evidence: the [per-benchmark FireMarshal configurations](../software/spec2026/marshal-configs), [single-thread build helper](../software/spec2026/build-int-single-thread.sh), [intrate wrapper](../software/spec2026/speckle/spec26-run-scripts/intrate.sh), [saved hardware summary](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-706.stockfish-706.stockfish_r/HW_CFG_SUMMARY), and [suite UART log](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-706.stockfish-706.stockfish_r/uartlog).

**Timing definitions:** Guest elapsed time is `/usr/bin/time`'s `RealTime` inside RISC-V Linux: the simulated wall-clock duration of the benchmark script. Guest user and kernel times are its CPU-time breakdown. Host emulation wall time is FireSim's `Wallclock Time Elapsed`: real-life time spent emulating the whole run, including Linux boot, copy setup, benchmark execution, wrapper waits, guest artifact collection, and shutdown. It excludes run-farm provisioning and infrastructure setup. Artifact collection and the later host-side correctness checks are excluded from the guest benchmark timings; the host-side correctness checks are also outside the FireSim emulation interval.

The benchmark names below link to their raw timing CSVs. All timing values are seconds. Every result, including CPython, comes from this suite run.

| Benchmark | Guest elapsed (s) | Guest user CPU (s) | Guest kernel CPU (s) | Host emulation wall (s) | SPEC correctness checks |
|---|---:|---:|---:|---:|---|
| [706.stockfish_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-706.stockfish-706.stockfish_r/output/706.stockfish_r_0.csv) | 17.88 | 16.77 | 0.95 | 641.5 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-706.stockfish-706.stockfish_r/output/validation/706.stockfish_r-cg5uhkoh/results.json) |
| [707.ntest_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-707.ntest-707.ntest_r/output/707.ntest_r_0.csv) | 1.50 | 1.38 | 0.10 | 342.3 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-707.ntest-707.ntest_r/output/validation/707.ntest_r-ntfirm6m/results.json) |
| [708.sqlite_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-708.sqlite-708.sqlite_r/output/708.sqlite_r_0.csv) | 1.18 | 1.14 | 0.02 | 337.3 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-708.sqlite-708.sqlite_r/output/validation/708.sqlite_r-juzmzqx0/results.json) |
| [710.omnetpp_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-710.omnetpp-710.omnetpp_r/output/710.omnetpp_r_0.csv) | 0.49 | 0.42 | 0.05 | 350.5 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-710.omnetpp-710.omnetpp_r/output/validation/710.omnetpp_r-ydfw878c/results.json) |
| [714.cpython_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-714.cpython-714.cpython_r/output/714.cpython_r_0.csv) | 2.91 | 2.64 | 0.20 | 519.4 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-714.cpython-714.cpython_r/output/validation/714.cpython_r-jldjmjdc/results.json) |
| [721.gcc_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-721.gcc-721.gcc_r/output/721.gcc_r_0.csv) | 0.15 | 0.03 | 0.06 | 343.1 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-721.gcc-721.gcc_r/output/validation/721.gcc_r-lu4y497m/results.json) |
| [723.llvm_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-723.llvm-723.llvm_r/output/723.llvm_r_0.csv) | 2.14 | 1.97 | 0.09 | 362.6 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-723.llvm-723.llvm_r/output/validation/723.llvm_r-ae_91qwd/results.json) |
| [727.cppcheck_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-727.cppcheck-727.cppcheck_r/output/727.cppcheck_r_0.csv) | 134.45 | 133.65 | 0.65 | 5046.9 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-727.cppcheck-727.cppcheck_r/output/validation/727.cppcheck_r-40nlqn9_/results.json) |
| [729.abc_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-729.abc-729.abc_r/output/729.abc_r_0.csv) | 6.33 | 6.00 | 0.29 | 399.8 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-729.abc-729.abc_r/output/validation/729.abc_r-5k8_0y5u/results.json) |
| [734.vpr_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-734.vpr-734.vpr_r/output/734.vpr_r_0.csv) | 116.75 | 111.10 | 5.54 | 4377.8 | [Passed 9/9](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-734.vpr-734.vpr_r/output/validation/734.vpr_r-01x5iy0x/results.json) |
| [735.gem5_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-735.gem5-735.gem5_r/output/735.gem5_r_0.csv) | 13.05 | 12.84 | 0.15 | 842.8 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-735.gem5-735.gem5_r/output/validation/735.gem5_r-jw48732p/results.json) |
| [750.sealcrypto_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-750.sealcrypto-750.sealcrypto_r/output/750.sealcrypto_r_0.csv) | 58.65 | 58.36 | 0.25 | 1888.4 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-750.sealcrypto-750.sealcrypto_r/output/validation/750.sealcrypto_r-ymfb8ke_/results.json) |
| [753.ns3_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-753.ns3-753.ns3_r/output/753.ns3_r_0.csv) | 25.22 | 25.06 | 0.11 | 1010.9 | [Passed 4/4](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-753.ns3-753.ns3_r/output/validation/753.ns3_r-xtz8ccjp/results.json) |
| [777.zstd_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-777.zstd-777.zstd_r/output/777.zstd_r_0.csv) | 1.65 | 1.56 | 0.07 | 346.7 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-777.zstd-777.zstd_r/output/validation/777.zstd_r-p7642inx/results.json) |

The UART logs also provide the whole-simulation statistics below. Each benchmark name links to its UART log.

| Benchmark | Total target cycles | Effective emulation rate (MHz) | FMR |
|---|---:|---:|---:|
| [706.stockfish_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-706.stockfish-706.stockfish_r/uartlog) | 22,559,620,547 | 35.169 | 1.14 |
| [707.ntest_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-707.ntest-707.ntest_r/uartlog) | 12,591,928,967 | 36.784 | 1.09 |
| [708.sqlite_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-708.sqlite-708.sqlite_r/uartlog) | 12,525,771,722 | 37.136 | 1.08 |
| [710.omnetpp_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-710.omnetpp-710.omnetpp_r/uartlog) | 12,834,505,532 | 36.613 | 1.09 |
| [714.cpython_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-714.cpython-714.cpython_r/uartlog) | 17,178,831,287 | 33.075 | 1.21 |
| [721.gcc_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-721.gcc-721.gcc_r/uartlog) | 12,525,771,722 | 36.513 | 1.10 |
| [723.llvm_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-723.llvm-723.llvm_r/uartlog) | 12,525,771,722 | 34.541 | 1.16 |
| [727.cppcheck_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-727.cppcheck-727.cppcheck_r/uartlog) | 142,657,072,637 | 28.266 | 1.42 |
| [729.abc_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-729.abc-729.abc_r/uartlog) | 12,547,824,137 | 31.386 | 1.27 |
| [734.vpr_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-734.vpr-734.vpr_r/uartlog) | 122,677,584,647 | 28.022 | 1.43 |
| [735.gem5_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-735.gem5-735.gem5_r/uartlog) | 29,087,135,387 | 34.513 | 1.16 |
| [750.sealcrypto_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-750.sealcrypto-750.sealcrypto_r/uartlog) | 62,540,648,942 | 33.119 | 1.21 |
| [753.ns3_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-753.ns3-753.ns3_r/uartlog) | 32,549,364,542 | 32.200 | 1.24 |
| [777.zstd_r](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/spec-intrate-test-777.zstd-777.zstd_r/uartlog) | 12,525,771,722 | 36.131 | 1.11 |

Effective emulation rate is the number of simulated target cycles per real-life host second, expressed in millions. It is not the target processor's configured clock frequency. FMR is the reported FPGA-host-cycle to target-cycle ratio; a value near 1 means little FPGA-cycle overhead. These cycle and rate figures refer to the fastest target clock and cover the entire simulation, including boot, wrapper waits, guest artifact collection, and shutdown; they are not benchmark-region cycle counts.

The [intrate wrapper](../software/spec2026/speckle/spec26-run-scripts/intrate.sh) sleeps for 10 guest seconds before its first completion check and polls at 10-second intervals afterward. For short tests, that wait dominates real-life emulation time. For example, GCC reports **0.15 guest benchmark seconds** and **343.1 host emulation seconds**. Per-benchmark host times must not be summed and described as batch elapsed time because all 14 jobs ran concurrently.

The [suite manager log](../sims/firesim/deploy/logs/2026-11-02--15-50-01-runworkload-Z63ZOT88WJU657RL.log) spans 2026-11-02 **15:50:01.784–17:14:27.587 UTC**, exactly **5,065.803 seconds (1 hour 24 minutes 25.803 seconds)**. This is the logged duration of the `runworkload` invocation, including launch, monitoring, and result collection. Run-farm provisioning and infrastructure setup are outside that interval. Cppcheck was the longest-running simulation at **5,046.9 host seconds (84 minutes 6.9 seconds)**, followed by VPR at **4,377.8 host seconds (72 minutes 57.8 seconds)**.

**IPC is unavailable.** No retired-instruction counters or AutoCounter result files were collected. IPC requires retired instructions and core cycles over the same measurement interval (`IPC = delta(instret) / delta(core cycles)`). Neither benchmark elapsed time nor the whole-simulation cycle total supplies the missing retired-instruction count.

Correctness was checked with the [run-wide checker](../software/spec2026/check-run.py), which invokes [the individual SPEC checker](../software/spec2026/check-results.py) for each benchmark. The saved reports use each benchmark's collected `.files` directory and SPEC's supplied `pre-compare.cmd` and `compare.cmd` commands, preserving SPEC's comparison options and tolerances and using host-native preprocessing tools where required. All **10 preprocessing commands** and **31 output comparisons** passed. The [batch summary](../sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test/validation/check-run-deeidstb/summary.json) covers all 14 jobs from the workload manifest; individual `results.json` reports are linked from the timing table. Validation runs after simulation collection, so its execution time is excluded from the timing CSVs and UART emulation times.

Reproduce the whole-run correctness check with:

```bash
cd /scratch/jfx/spec26-cy/software/spec2026
make check-run RUN=/scratch/jfx/spec26-cy/sims/firesim/deploy/results-workload/2026-11-02--15-50-01-spec-intrate-test
```

The `output/<benchmark>_0.out` and `.err` files contain run-script diagnostics and command announcements. Individual benchmark stdout/stderr and generated result files are preserved in `output/<benchmark>_0.files/`, together with `command-status.csv`, `commands.cmd`, and `run.sh`. The adjacent `.exitcode` and `.collection-status` files are zero for every benchmark in this run. The saved correctness reports establish output comparisons separately from the simulator's `*** PASSED ***` marker.

The earlier [2026-10-23--02-04-22-spec-intrate-test](../sims/firesim/deploy/results-workload/2026-10-23--02-04-22-spec-intrate-test) suite and [corrected CPython rerun](../sims/firesim/deploy/results-workload/2026-10-23--03-55-22-spec-intrate-test-714.cpython) remain historical sources. The October 23 suite's CPython failure was caused by a missing `PoseNetMobileNet100S16FP16.mlmodel` input; the corrected rerun resolved it. All primary timing values now come from the completed November 2 suite, whose CPython output comparison also passed. The original [interrupted October 22 run](../sims/firesim/deploy/results-workload/2026-10-22--23-38-14-spec-intrate-test) and its [partial-statistics.csv](../sims/firesim/deploy/results-workload/2026-10-22--23-38-14-spec-intrate-test/partial-statistics.csv) are likewise superseded.
