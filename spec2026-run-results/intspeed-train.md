# SPEC2026 intspeed train results

Updated: 2026-12-26. All run-directory timestamps are UTC.

Timing results and collected artifacts are available for **all 13 benchmarks** from the 2026-11-03 08:21 suite run. All 13 simulator sessions completed, their execution and collection status files are zero, and all **37 recorded benchmark subcommands** exited successfully. **All 43 SPEC output comparisons passed**, together with 26 prerequisite preprocessing commands. These are train-input execution measurements and correctness checks, not SPEC reference performance scores.

**Suite runtime: 10 hours 56 minutes 33.475 seconds** for the logged `runworkload` invocation. Per-benchmark guest runtimes range from **119.91 seconds (XZ)** to **1,269.61 seconds (GCC)**; the table below includes guest elapsed/user/kernel time and real host emulation time.

The source run is:

- Completed suite: [2026-11-03--08-21-39-spec-intspeed-train](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train).
- Suite manager log: [2026-11-03--08-21-39-runworkload-KCIXZPV1HASHP0NH.log](../sims/firesim/deploy/logs/2026-11-03--08-21-39-runworkload-KCIXZPV1HASHP0NH.log). It reports all 13 jobs complete and `FireSim Simulation Exited Successfully`.
- Correctness summary: [13/13 benchmarks, 43/43 comparisons passed](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/validation/check-run-p47okwjj/summary.json), checked at 19:19 UTC on November 3.

The benchmarks used the following setup:

| Setting | Value |
|---|---|
| Suite and inputs | SPEC CPU2026 integer speed (`intspeed`), `train` input size |
| Benchmark execution | `./intspeed.sh <benchmark> --threads 1`: one benchmark run per simulated machine |
| Benchmark threads | One requested benchmark thread; the wrapper sets `OMP_NUM_THREADS=1`, and SPEC command generation uses `THREADS=1` for embedded thread arguments |
| Simulated CPU cores / hardware threads | One RISC-V core / hart per simulated machine; OpenSBI reports `Platform HART Count: 1` |
| Target ISA | RV64IMAFDC (`rv64imafdc` reported by OpenSBI) |
| Guest RAM | **16 GiB** per simulated machine; Linux reports 16,777,216 KiB total physical memory |
| Rootfs disk | **16 GiB** (17,179,869,184 bytes) per benchmark image, explicitly configured for both the parent workload and its runnable job |
| Guest OS | Buildroot base (`br-base.json`), Linux `6.16.0-gef4d69f8a3aa` |
| FireSim hardware configuration | `firesim_megaboom_singlecore_no_nic_l2_llc4mb_ddr3` |
| FPGA image | `agfi-0bada298b0eea9267` |
| Reported FPGA host clock | 40.000 MHz in every collected UART summary |
| Suite batch deployment | 13 AWS `f2.6xlarge` hosts, one FPGA / simulated machine / benchmark job per host |
| Topology | `no_net_config`; 13 simulated nodes |
| Instruction tracing / IPC counters | TracerV recording disabled; AutoCounter read rate 0; no retired-instruction or AutoCounter result files collected |

**Reference runs require at least 64 GiB of guest RAM per simulated machine.** The 16 GiB configuration used here was sufficient for the `train` inputs. See the [reference runtimes, memory failures and 64 GiB build settings](intspeed-ref.md).

The thread setting controls benchmark execution on the simulated RISC-V core. Host compilation parallelism is a separate build setting. Guest RAM and rootfs disk capacity are also separate: these runs have 16 GiB of RAM and a 16 GiB disk per simulated machine.

Setup evidence: the [per-benchmark FireMarshal configurations](../software/spec2026/marshal-configs), [single-thread build helper](../software/spec2026/build-int-single-thread.sh), [intspeed wrapper](../software/spec2026/speckle/spec26-run-scripts/intspeed.sh), [saved hardware summary](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-801.xz-801.xz_s/HW_CFG_SUMMARY), and [suite UART log](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-801.xz-801.xz_s/uartlog).

**Timing definitions:** Guest elapsed time is `/usr/bin/time`'s `RealTime` inside RISC-V Linux: the simulated wall-clock duration of the benchmark script. Guest user and kernel times are its CPU-time breakdown. Host emulation wall time is FireSim's `Wallclock Time Elapsed`: real-life time spent emulating the whole run, including Linux boot, benchmark execution, guest artifact collection, and shutdown. It excludes run-farm provisioning and infrastructure setup. Artifact collection and the later host-side correctness checks are excluded from the guest benchmark timings; the host-side correctness checks are also outside the FireSim emulation interval.

The benchmark names below link to their raw timing CSVs. All timing values are seconds.

| Benchmark | Guest elapsed (s) | Guest user CPU (s) | Guest kernel CPU (s) | Host emulation wall (s) | SPEC correctness checks |
|---|---:|---:|---:|---:|---|
| [801.xz_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-801.xz-801.xz_s/output/801.xz_s.csv) | 119.91 | 115.28 | 4.53 | 3845.6 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-801.xz-801.xz_s/output/validation/801.xz_s-rajy9zws/results.json) |
| [807.ntest_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-807.ntest-807.ntest_s/output/807.ntest_s.csv) | 300.16 | 299.93 | 0.17 | 8174.2 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-807.ntest-807.ntest_s/output/validation/807.ntest_s-mqi4qdbh/results.json) |
| [817.flac_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-817.flac-817.flac_s/output/817.flac_s.csv) | 281.16 | 276.86 | 2.88 | 7405.7 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-817.flac-817.flac_s/output/validation/817.flac_s-j8cumww4/results.json) |
| [821.gcc_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-821.gcc-821.gcc_s/output/821.gcc_s.csv) | 1269.61 | 1265.73 | 3.48 | 39381.6 | [Passed 12/12](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-821.gcc-821.gcc_s/output/validation/821.gcc_s-jlh_n1nf/results.json) |
| [823.llvm_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-823.llvm-823.llvm_s/output/823.llvm_s.csv) | 204.14 | 202.28 | 1.67 | 6742.7 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-823.llvm-823.llvm_s/output/validation/823.llvm_s-fse808og/results.json) |
| [827.cppcheck_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-827.cppcheck-827.cppcheck_s/output/827.cppcheck_s.csv) | 454.05 | 451.15 | 2.78 | 13806.1 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-827.cppcheck-827.cppcheck_s/output/validation/827.cppcheck_s-llxrfhz_/results.json) |
| [829.abc_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-829.abc-829.abc_s/output/829.abc_s.csv) | 225.02 | 221.17 | 3.57 | 6737.6 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-829.abc-829.abc_s/output/validation/829.abc_s-bsgw_h38/results.json) |
| [834.vpr_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-834.vpr-834.vpr_s/output/834.vpr_s.csv) | 274.61 | 267.86 | 6.55 | 9265.6 | [Passed 9/9](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-834.vpr-834.vpr_s/output/validation/834.vpr_s-pqqv7bep/results.json) |
| [835.gem5_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-835.gem5-835.gem5_s/output/835.gem5_s.csv) | 302.29 | 301.74 | 0.45 | 10068.7 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-835.gem5-835.gem5_s/output/validation/835.gem5_s-am5dhewk/results.json) |
| [838.diamond_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-838.diamond-838.diamond_s/output/838.diamond_s.csv) | 409.11 | 298.66 | 110.38 | 10498.0 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-838.diamond-838.diamond_s/output/validation/838.diamond_s-dxf7inq2/results.json) |
| [846.minizinc_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-846.minizinc-846.minizinc_s/output/846.minizinc_s.csv) | 308.03 | 304.92 | 3.02 | 10106.3 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-846.minizinc-846.minizinc_s/output/validation/846.minizinc_s-vf44u9mw/results.json) |
| [853.ns3_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-853.ns3-853.ns3_s/output/853.ns3_s.csv) | 289.11 | 288.96 | 0.08 | 9461.3 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-853.ns3-853.ns3_s/output/validation/853.ns3_s-b1h79lm5/results.json) |
| [854.graph500_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-854.graph500-854.graph500_s/output/854.graph500_s.csv) | 344.78 | 341.42 | 2.54 | 12423.8 | [Passed 4/4](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-854.graph500-854.graph500_s/output/validation/854.graph500_s-qyljzeyk/results.json) |

The UART logs also provide the whole-simulation statistics below. Each benchmark name links to its UART log.

| Benchmark | Total target cycles | Effective emulation rate (MHz) | FMR |
|---|---:|---:|---:|
| [801.xz_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-801.xz-801.xz_s/uartlog) | 122,457,060,497 | 31.844 | 1.26 |
| [807.ntest_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-807.ntest-807.ntest_s/uartlog) | 302,757,605,537 | 37.038 | 1.08 |
| [817.flac_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-817.flac-817.flac_s/uartlog) | 283,704,318,977 | 38.309 | 1.04 |
| [821.gcc_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-821.gcc-821.gcc_s/uartlog) | 1,272,203,821,352 | 32.305 | 1.24 |
| [823.llvm_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-823.llvm-823.llvm_s/uartlog) | 206,675,233,382 | 30.651 | 1.30 |
| [827.cppcheck_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-827.cppcheck-827.cppcheck_s/uartlog) | 457,543,506,422 | 33.141 | 1.21 |
| [829.abc_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-829.abc-829.abc_s/uartlog) | 227,647,080,047 | 33.788 | 1.18 |
| [834.vpr_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-834.vpr-834.vpr_s/uartlog) | 277,176,804,137 | 29.915 | 1.34 |
| [835.gem5_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-835.gem5-835.gem5_s/uartlog) | 311,071,365,992 | 30.895 | 1.29 |
| [838.diamond_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-838.diamond-838.diamond_s/uartlog) | 411,652,430,807 | 39.212 | 1.02 |
| [846.minizinc_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-846.minizinc-846.minizinc_s/uartlog) | 315,217,220,012 | 31.190 | 1.28 |
| [853.ns3_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-853.ns3-853.ns3_s/uartlog) | 291,643,188,377 | 30.825 | 1.30 |
| [854.graph500_s](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/spec-intspeed-train-854.graph500-854.graph500_s/uartlog) | 347,524,007,987 | 27.973 | 1.43 |

Effective emulation rate is the number of simulated target cycles per real-life host second, expressed in millions. It is not the target processor's configured clock frequency. FMR is the reported FPGA-host-cycle to target-cycle ratio; a value near 1 means little FPGA-cycle overhead. These cycle and rate figures refer to the fastest target clock and cover the entire simulation, including boot, guest artifact collection, and shutdown; they are not benchmark-region cycle counts.

The intspeed wrapper runs its benchmark script in the foreground and has no fixed 10-second completion-polling sleep. It preserves individual command stdout/stderr redirections and collects files after the timed script finishes. Host emulation time includes boot and guest collection overhead; for example, GCC reports **1,269.61 guest benchmark seconds** and **39,381.6 host emulation seconds**. The per-benchmark host times must not be summed and described as batch elapsed time because all 13 jobs ran concurrently.

The [suite manager log](../sims/firesim/deploy/logs/2026-11-03--08-21-39-runworkload-KCIXZPV1HASHP0NH.log) spans 2026-11-03 **08:21:39.370–19:18:12.845 UTC**, exactly **39,393.475 seconds (10 hours 56 minutes 33.475 seconds)**. This is the logged duration of the `runworkload` invocation, including launch, monitoring, and result collection. Run-farm provisioning and infrastructure setup are outside that interval. GCC was the longest-running simulation at **39,381.6 host seconds (10 hours 56 minutes 21.6 seconds)**, followed by Cppcheck at **13,806.1 host seconds (3 hours 50 minutes 6.1 seconds)**.

**IPC is unavailable.** No retired-instruction counters or AutoCounter result files were collected. IPC requires retired instructions and core cycles over the same measurement interval (`IPC = delta(instret) / delta(core cycles)`). Neither benchmark elapsed time nor the whole-simulation cycle total supplies the missing retired-instruction count.

Correctness was checked with the [run-wide checker](../software/spec2026/check-run.py), which invokes [the individual SPEC checker](../software/spec2026/check-results.py) for each benchmark. The saved reports use each benchmark's collected `.files` directory and SPEC's supplied `pre-compare.cmd` and `compare.cmd` commands, preserving SPEC's comparison options and tolerances and using host-native preprocessing tools where required. All **26 preprocessing commands** and **43 output comparisons** passed. The [batch summary](../sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train/validation/check-run-p47okwjj/summary.json) covers all 13 jobs from the workload manifest; individual `results.json` reports are linked from the timing table. Validation runs after simulation collection, so its execution time is excluded from the timing CSVs and UART emulation times.

Reproduce the whole-run correctness check with:

```bash
cd /scratch/jfx/spec26-cy/software/spec2026
make check-run RUN=/scratch/jfx/spec26-cy/sims/firesim/deploy/results-workload/2026-11-03--08-21-39-spec-intspeed-train
```

The `output/<benchmark>.out` and `.err` files contain run-script diagnostics and command announcements. Individual benchmark stdout/stderr and generated result files are preserved in `output/<benchmark>.files/`, together with `command-status.csv`, `commands.cmd`, and `run.sh`. The adjacent `.exitcode` and `.collection-status` files are zero for every benchmark in this run. The saved correctness reports establish output comparisons separately from the simulator's `*** PASSED ***` marker.

The earlier [2026-10-24--21-55-52-spec-intspeed-train](../sims/firesim/deploy/results-workload/2026-10-24--21-55-52-spec-intspeed-train) run remains a historical source. Its timings have been superseded in this report by the completed November 3 run and its SPEC correctness checks.
