# SPEC2026 intrate train results

Updated: 2026-11-03. All run-directory timestamps are UTC.

Timing results and collected artifacts are available for **all 14 benchmarks** from the 2026-11-02 18:06 suite run, which finished on November 3. All 14 simulator sessions completed, their execution and collection status files are zero, and all **26 recorded benchmark subcommands** exited successfully. **All 40 SPEC output comparisons passed**, together with 10 prerequisite preprocessing commands. These are train-input execution measurements and correctness checks, not SPEC reference performance scores.

**Suite runtime: 7 hours 42 minutes 38.040 seconds** for the logged `runworkload` invocation. Per-benchmark guest runtimes range from **164.51 seconds (SQLite)** to **875.78 seconds (Stockfish)**; the table below includes guest elapsed/user/kernel time and real host emulation time.

The source run is:

- Completed suite: [2026-11-02--18-06-46-spec-intrate-train](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train).
- Suite manager log: [2026-11-02--18-06-46-runworkload-A2YTAS02XKCWE32Z.log](../sims/firesim/deploy/logs/2026-11-02--18-06-46-runworkload-A2YTAS02XKCWE32Z.log). It reports all 14 jobs complete and `FireSim Simulation Exited Successfully`.
- Correctness summary: [14/14 benchmarks, 40/40 comparisons passed](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/validation/check-run-qnmk1jcj/summary.json), checked at 15:21 UTC on November 3.

The benchmarks used the following setup:

| Setting | Value |
|---|---|
| Suite and inputs | SPEC CPU2026 integer rate (`intrate`), `train` input size |
| Benchmark execution | `./intrate.sh <benchmark> --copies 1`: one independent benchmark instance per simulated machine |
| Benchmark threads | Single-thread configuration (`THREADS=1` when generating SPEC commands); each rate benchmark has one copy |
| Simulated CPU cores / hardware threads | One RISC-V core / hart per simulated machine; OpenSBI reports `Platform HART Count: 1` |
| Target ISA | RV64IMAFDC (`rv64imafdc` reported by OpenSBI) |
| Guest RAM | **16 GiB** per simulated machine; Linux reports 16,777,216 KiB total physical memory |
| Rootfs disk | **16 GiB** (17,179,869,184 bytes) per benchmark image, explicitly configured for both the parent workload and its runnable job |
| Guest OS | Buildroot base (`br-base.json`), Linux `6.16.0-gef4d69f8a3aa` |
| FireSim hardware configuration | `firesim_megaboom_singlecore_no_nic_l2_llc4mb_ddr3` |
| FPGA image | `agfi-0bada298b0eea9267` |
| Reported FPGA host clock | 40.000 MHz in every collected UART summary |
| Suite batch deployment | 14 AWS `f2.6xlarge` hosts, one FPGA / simulated machine / benchmark job per host |
| Topology | `no_net_config`; 14 simulated nodes |
| Instruction tracing / IPC counters | TracerV recording disabled; AutoCounter read rate 0; no retired-instruction or AutoCounter result files collected |

The thread and copy settings control benchmark execution on the simulated RISC-V core. Host compilation parallelism is a separate build setting. Guest RAM and rootfs disk capacity are separately configured; both are 16 GiB per simulated machine in this train run.

Setup evidence: the [per-benchmark FireMarshal configurations](../software/spec2026/marshal-configs), [single-thread build helper](../software/spec2026/build-int-single-thread.sh), [intrate wrapper](../software/spec2026/speckle/spec26-run-scripts/intrate.sh), [saved hardware summary](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-706.stockfish-706.stockfish_r/HW_CFG_SUMMARY), and [suite UART log](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-706.stockfish-706.stockfish_r/uartlog).

**Timing definitions:** Guest elapsed time is `/usr/bin/time`'s `RealTime` inside RISC-V Linux: the simulated wall-clock duration of the benchmark script. Guest user and kernel times are its CPU-time breakdown. Host emulation wall time is FireSim's `Wallclock Time Elapsed`: real-life time spent emulating the whole run, including Linux boot, copy setup, benchmark execution, wrapper waits, guest artifact collection, and shutdown. It excludes run-farm provisioning and infrastructure setup. Artifact collection and the later host-side correctness checks are excluded from the guest benchmark timings; the host-side correctness checks are also outside the FireSim emulation interval.

The benchmark names below link to their raw timing CSVs. All timing values are seconds. Every result, including CPython, comes from this suite run.

| Benchmark | Guest elapsed (s) | Guest user CPU (s) | Guest kernel CPU (s) | Host emulation wall (s) | SPEC correctness checks |
|---|---:|---:|---:|---:|---|
| [706.stockfish_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-706.stockfish-706.stockfish_r/output/706.stockfish_r_0.csv) | 875.78 | 866.45 | 8.81 | 24068.6 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-706.stockfish-706.stockfish_r/output/validation/706.stockfish_r-sfe1kckv/results.json) |
| [707.ntest_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-707.ntest-707.ntest_r/output/707.ntest_r_0.csv) | 298.19 | 297.88 | 0.15 | 8189.3 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-707.ntest-707.ntest_r/output/validation/707.ntest_r-z8bhsqlt/results.json) |
| [708.sqlite_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-708.sqlite-708.sqlite_r/output/708.sqlite_r_0.csv) | 164.51 | 163.21 | 1.20 | 4810.7 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-708.sqlite-708.sqlite_r/output/validation/708.sqlite_r-0osqnzig/results.json) |
| [710.omnetpp_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-710.omnetpp-710.omnetpp_r/output/710.omnetpp_r_0.csv) | 204.91 | 204.38 | 0.33 | 5787.0 | [Passed 5/5](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-710.omnetpp-710.omnetpp_r/output/validation/710.omnetpp_r-4fmnqj04/results.json) |
| [714.cpython_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-714.cpython-714.cpython_r/output/714.cpython_r_0.csv) | 332.46 | 331.41 | 0.84 | 8912.7 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-714.cpython-714.cpython_r/output/validation/714.cpython_r-z5w3sxc_/results.json) |
| [721.gcc_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-721.gcc-721.gcc_r/output/721.gcc_r_0.csv) | 245.78 | 244.53 | 1.01 | 7793.2 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-721.gcc-721.gcc_r/output/validation/721.gcc_r-35h2c35r/results.json) |
| [723.llvm_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-723.llvm-723.llvm_r/output/723.llvm_r_0.csv) | 194.56 | 193.41 | 0.87 | 6457.5 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-723.llvm-723.llvm_r/output/validation/723.llvm_r-e68mqodw/results.json) |
| [727.cppcheck_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-727.cppcheck-727.cppcheck_r/output/727.cppcheck_r_0.csv) | 310.90 | 310.63 | 0.12 | 8944.2 | [Passed 6/6](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-727.cppcheck-727.cppcheck_r/output/validation/727.cppcheck_r-4nxnt6ci/results.json) |
| [729.abc_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-729.abc-729.abc_r/output/729.abc_r_0.csv) | 225.20 | 221.27 | 3.57 | 6866.1 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-729.abc-729.abc_r/output/validation/729.abc_r-renljk2d/results.json) |
| [734.vpr_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-734.vpr-734.vpr_r/output/734.vpr_r_0.csv) | 274.13 | 267.17 | 6.67 | 9412.2 | [Passed 9/9](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-734.vpr-734.vpr_r/output/validation/734.vpr_r-g22t1lnl/results.json) |
| [735.gem5_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-735.gem5-735.gem5_r/output/735.gem5_r_0.csv) | 302.96 | 302.28 | 0.47 | 10361.6 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-735.gem5-735.gem5_r/output/validation/735.gem5_r-e4krh4ql/results.json) |
| [750.sealcrypto_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-750.sealcrypto-750.sealcrypto_r/output/750.sealcrypto_r_0.csv) | 330.54 | 329.94 | 0.42 | 10381.7 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-750.sealcrypto-750.sealcrypto_r/output/validation/750.sealcrypto_r-fmzb9ldy/results.json) |
| [753.ns3_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-753.ns3-753.ns3_r/output/753.ns3_r_0.csv) | 288.46 | 288.20 | 0.09 | 9419.3 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-753.ns3-753.ns3_r/output/validation/753.ns3_r-htrq_kqo/results.json) |
| [777.zstd_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-777.zstd-777.zstd_r/output/777.zstd_r_0.csv) | 811.98 | 810.85 | 0.74 | 27743.1 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-777.zstd-777.zstd_r/output/validation/777.zstd_r-i0k5fup1/results.json) |

The UART logs also provide the whole-simulation statistics below. Each benchmark name links to its UART log.

| Benchmark | Total target cycles | Effective emulation rate (MHz) | FMR |
|---|---:|---:|---:|
| [706.stockfish_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-706.stockfish-706.stockfish_r/uartlog) | 883,022,801,432 | 36.688 | 1.09 |
| [707.ntest_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-707.ntest-707.ntest_r/uartlog) | 302,757,605,537 | 36.970 | 1.08 |
| [708.sqlite_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-708.sqlite-708.sqlite_r/uartlog) | 172,626,304,622 | 35.884 | 1.11 |
| [710.omnetpp_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-710.omnetpp-710.omnetpp_r/uartlog) | 212,960,171,657 | 36.800 | 1.09 |
| [714.cpython_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-714.cpython-714.cpython_r/uartlog) | 347,369,641,082 | 38.975 | 1.03 |
| [721.gcc_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-721.gcc-721.gcc_r/uartlog) | 252,698,623,487 | 32.425 | 1.23 |
| [723.llvm_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-723.llvm-723.llvm_r/uartlog) | 202,661,693,852 | 31.384 | 1.27 |
| [727.cppcheck_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-727.cppcheck-727.cppcheck_r/uartlog) | 323,111,984,582 | 36.125 | 1.11 |
| [729.abc_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-729.abc-729.abc_r/uartlog) | 232,763,240,327 | 33.900 | 1.18 |
| [734.vpr_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-734.vpr-734.vpr_r/uartlog) | 282,756,065,132 | 30.041 | 1.33 |
| [735.gem5_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-735.gem5-735.gem5_r/uartlog) | 319,230,759,542 | 30.809 | 1.30 |
| [750.sealcrypto_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-750.sealcrypto-750.sealcrypto_r/uartlog) | 342,716,581,517 | 33.012 | 1.21 |
| [753.ns3_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-753.ns3-753.ns3_r/uartlog) | 292,679,651,882 | 31.072 | 1.29 |
| [777.zstd_r](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/spec-intrate-train-777.zstd-777.zstd_r/uartlog) | 822,996,127,802 | 29.665 | 1.35 |

Effective emulation rate is the number of simulated target cycles per real-life host second, expressed in millions. It is not the target processor's configured clock frequency. FMR is the reported FPGA-host-cycle to target-cycle ratio; a value near 1 means little FPGA-cycle overhead. These cycle and rate figures refer to the fastest target clock and cover the entire simulation, including boot, wrapper waits, guest artifact collection, and shutdown; they are not benchmark-region cycle counts.

The [intrate wrapper](../software/spec2026/speckle/spec26-run-scripts/intrate.sh) sleeps for 10 guest seconds before its first completion check and polls at 10-second intervals afterward. This adds waiting time to whole-simulation cycle totals and host emulation wall time. Per-benchmark host times must not be summed and described as batch elapsed time because all 14 jobs ran concurrently.

The [suite manager log](../sims/firesim/deploy/logs/2026-11-02--18-06-46-runworkload-A2YTAS02XKCWE32Z.log) spans **2026-11-02 18:06:46.645–2026-11-03 01:49:24.685 UTC**, exactly **27,758.040 seconds (7 hours 42 minutes 38.040 seconds)**. This is the logged duration of the `runworkload` invocation, including launch, monitoring, and result collection. Run-farm provisioning and infrastructure setup are outside that interval. Zstd was the longest-running simulation at **27,743.1 host seconds (7 hours 42 minutes 23.1 seconds)**, followed by Stockfish at **24,068.6 host seconds (6 hours 41 minutes 8.6 seconds)**.

**IPC is unavailable.** No retired-instruction counters or AutoCounter result files were collected. IPC requires retired instructions and core cycles over the same measurement interval (`IPC = delta(instret) / delta(core cycles)`). Neither benchmark elapsed time nor the whole-simulation cycle total supplies the missing retired-instruction count.

Correctness was checked with the [run-wide checker](../software/spec2026/check-run.py), which invokes [the individual SPEC checker](../software/spec2026/check-results.py) for each benchmark. The saved reports use each benchmark's collected `.files` directory and SPEC's supplied `pre-compare.cmd` and `compare.cmd` commands, preserving SPEC's comparison options and tolerances and using host-native preprocessing tools where required. All **10 preprocessing commands** and **40 output comparisons** passed. The [batch summary](../sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train/validation/check-run-qnmk1jcj/summary.json) covers all 14 jobs from the workload manifest; individual `results.json` reports are linked from the timing table. Validation runs after simulation collection, so its execution time is excluded from the timing CSVs and UART emulation times.

Reproduce the whole-run correctness check with:

```bash
cd /scratch/jfx/spec26-cy/software/spec2026
make check-run RUN=/scratch/jfx/spec26-cy/sims/firesim/deploy/results-workload/2026-11-02--18-06-46-spec-intrate-train
```

The `output/<benchmark>_0.out` and `.err` files contain run-script diagnostics and command announcements. Individual benchmark stdout/stderr and generated result files are preserved in `output/<benchmark>_0.files/`, together with `command-status.csv`, `commands.cmd`, and `run.sh`. The adjacent `.exitcode` and `.collection-status` files are zero for every benchmark in this run. The saved correctness reports establish output comparisons separately from the simulator's `*** PASSED ***` marker.

The earlier [2026-10-23--07-20-17-spec-intrate-train](../sims/firesim/deploy/results-workload/2026-10-23--07-20-17-spec-intrate-train) suite and [corrected October 25 CPython train rerun](../sims/firesim/deploy/results-workload/2026-10-25--11-50-24-spec-intrate-train-714.cpython) remain historical sources. The October 23 suite's CPython model-processing phase failed because `PoseNetMobileNet100S16FP16.mlmodel` was missing, then the old run script continued to the DNA phase and recorded incomplete timings. The corrected October 25 rerun resolved the missing input. All primary timing values now come from the completed November 2–3 suite, whose CPython commands exited successfully and whose **2/2 SPEC output comparisons passed**. The earlier suite and separate rerun timings are superseded.
