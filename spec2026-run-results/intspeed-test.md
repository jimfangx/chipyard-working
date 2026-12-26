# SPEC2026 intspeed test results

Updated: 2026-12-26. All run-directory timestamps are UTC.

Timing results and collected artifacts are available for **all 13 benchmarks** from the 2026-11-02 11:03 suite run. All 13 simulator sessions completed, their execution and collection status files are zero, and all 38 recorded benchmark subcommands exited successfully. **All 46 SPEC output comparisons passed**, together with 18 prerequisite preprocessing commands. These are test-input execution measurements and correctness checks, not SPEC reference performance scores.

**Suite runtime: 1 hour 37 minutes 15.825 seconds** for the logged `runworkload` invocation. Per-benchmark guest runtimes range from **0.31 seconds (GCC)** to **167.83 seconds (Cppcheck)**; the table below includes guest elapsed/user/kernel time and real host emulation time.

The source run is:

- Completed suite: [2026-11-02--11-03-38-spec-intspeed-test](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test).
- Suite manager log: [2026-11-02--11-03-38-runworkload-QUS5IPUNT1JH9LOV.log](../sims/firesim/deploy/logs/2026-11-02--11-03-38-runworkload-QUS5IPUNT1JH9LOV.log). It reports all 13 jobs complete and `FireSim Simulation Exited Successfully`.

The benchmarks used the following setup:

| Setting | Value |
|---|---|
| Suite and inputs | SPEC CPU2026 integer speed (`intspeed`), `test` input size |
| Benchmark execution | `./intspeed.sh <benchmark> --threads 1`: one benchmark run per simulated machine |
| Benchmark threads | One requested benchmark thread; the wrapper sets `OMP_NUM_THREADS=1`, and SPEC command generation uses `THREADS=1` for embedded thread arguments |
| Simulated CPU cores / hardware threads | One RISC-V core / hart per simulated machine; OpenSBI reports `Platform HART Count: 1` |
| Target ISA | RV64IMAFDC (`rv64imafdc` reported by OpenSBI) |
| Guest RAM | **16 GiB** per simulated machine; Linux reports 16,777,216 KiB total physical memory |
| Rootfs disk | **8 GiB** (8,589,934,592 bytes) per benchmark image, explicitly configured for both the parent workload and its runnable job |
| Guest OS | Buildroot base (`br-base.json`), Linux `6.16.0-gef4d69f8a3aa` |
| FireSim hardware configuration | `firesim_megaboom_singlecore_no_nic_l2_llc4mb_ddr3` |
| FPGA image | `agfi-0bada298b0eea9267` |
| Reported FPGA host clock | 40.000 MHz in every collected UART summary |
| Suite batch deployment | 13 AWS `f2.6xlarge` hosts, one FPGA / simulated machine / benchmark job per host |
| Topology | `no_net_config`; 13 simulated nodes |
| Instruction tracing / IPC counters | TracerV recording disabled; AutoCounter read rate 0; no retired-instruction or AutoCounter result files collected |

**Reference runs require at least 64 GiB of guest RAM per simulated machine.** The 16 GiB configuration used here was sufficient for the `test` inputs. See the [reference runtimes, memory failures and 64 GiB build settings](intspeed-ref.md).

The thread setting controls benchmark execution on the simulated RISC-V core. Host compilation parallelism is a separate build setting. Guest RAM and rootfs disk capacity are also separate: these runs have 16 GiB of RAM and an 8 GiB disk per simulated machine.

Setup evidence: the [per-benchmark FireMarshal configurations](../software/spec2026/marshal-configs), [single-thread build helper](../software/spec2026/build-int-single-thread.sh), [intspeed wrapper](../software/spec2026/speckle/spec26-run-scripts/intspeed.sh), [saved hardware summary](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-801.xz-801.xz_s/HW_CFG_SUMMARY), and [suite UART log](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-801.xz-801.xz_s/uartlog).

**Timing definitions:** Guest elapsed time is `/usr/bin/time`'s `RealTime` inside RISC-V Linux: the simulated wall-clock duration of the benchmark command. Guest user and kernel times are its CPU-time breakdown. Host emulation wall time is FireSim's `Wallclock Time Elapsed`: real-life time spent emulating the whole run, including Linux boot, benchmark execution, guest artifact collection, and shutdown. It excludes run-farm provisioning and infrastructure setup. The two elapsed-time columns cover different intervals. Artifact collection and the later host-side correctness checks are excluded from the guest benchmark timings; the host-side correctness checks are also outside the FireSim emulation interval.

The benchmark names below link to their raw timing CSVs. All timing values are seconds.

| Benchmark | Guest elapsed (s) | Guest user CPU (s) | Guest kernel CPU (s) | Host emulation wall (s) | SPEC correctness checks |
|---|---:|---:|---:|---:|---|
| [801.xz_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-801.xz-801.xz_s/output/801.xz_s.csv) | 45.58 | 29.85 | 15.70 | 1526.1 | [Passed 12/12](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-801.xz-801.xz_s/output/validation/801.xz_s-y4fnon9t/results.json) |
| [807.ntest_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-807.ntest-807.ntest_s/output/807.ntest_s.csv) | 1.48 | 1.37 | 0.08 | 129.5 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-807.ntest-807.ntest_s/output/validation/807.ntest_s-67ct_clp/results.json) |
| [817.flac_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-817.flac-817.flac_s/output/817.flac_s.csv) | 20.42 | 19.35 | 0.80 | 658.4 | [Passed 3/3](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-817.flac-817.flac_s/output/validation/817.flac_s-5wuadnp1/results.json) |
| [821.gcc_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-821.gcc-821.gcc_s/output/821.gcc_s.csv) | 0.31 | 0.15 | 0.11 | 101.5 | [Passed 4/4](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-821.gcc-821.gcc_s/output/validation/821.gcc_s-ez36916u/results.json) |
| [823.llvm_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-823.llvm-823.llvm_s/output/823.llvm_s.csv) | 8.68 | 8.34 | 0.25 | 380.7 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-823.llvm-823.llvm_s/output/validation/823.llvm_s-6_u8428a/results.json) |
| [827.cppcheck_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-827.cppcheck-827.cppcheck_s/output/827.cppcheck_s.csv) | 167.83 | 166.56 | 1.02 | 5818.3 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-827.cppcheck-827.cppcheck_s/output/validation/827.cppcheck_s-m9v08cui/results.json) |
| [829.abc_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-829.abc-829.abc_s/output/829.abc_s.csv) | 6.33 | 5.99 | 0.29 | 307.6 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-829.abc-829.abc_s/output/validation/829.abc_s-0uxg2coy/results.json) |
| [834.vpr_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-834.vpr-834.vpr_s/output/834.vpr_s.csv) | 116.86 | 111.32 | 5.46 | 4294.6 | [Passed 9/9](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-834.vpr-834.vpr_s/output/validation/834.vpr_s-awbc6ykv/results.json) |
| [835.gem5_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-835.gem5-835.gem5_s/output/835.gem5_s.csv) | 12.93 | 12.72 | 0.16 | 661.8 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-835.gem5-835.gem5_s/output/validation/835.gem5_s-9v1tx0fw/results.json) |
| [838.diamond_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-838.diamond-838.diamond_s/output/838.diamond_s.csv) | 67.70 | 52.93 | 14.73 | 1807.5 | [Passed 1/1](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-838.diamond-838.diamond_s/output/validation/838.diamond_s-8ogi6_69/results.json) |
| [846.minizinc_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-846.minizinc-846.minizinc_s/output/846.minizinc_s.csv) | 2.87 | 2.57 | 0.26 | 355.5 | [Passed 2/2](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-846.minizinc-846.minizinc_s/output/validation/846.minizinc_s-_ew0hpgj/results.json) |
| [853.ns3_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-853.ns3-853.ns3_s/output/853.ns3_s.csv) | 25.31 | 25.15 | 0.10 | 895.1 | [Passed 4/4](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-853.ns3-853.ns3_s/output/validation/853.ns3_s-aw8vvk_f/results.json) |
| [854.graph500_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-854.graph500-854.graph500_s/output/854.graph500_s.csv) | 32.94 | 32.17 | 0.57 | 1743.9 | [Passed 4/4](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-854.graph500-854.graph500_s/output/validation/854.graph500_s-2vahvb53/results.json) |

The UART logs also provide the whole-simulation statistics below. Each benchmark name links to its UART log.

| Benchmark | Total target cycles | Effective emulation rate (MHz) | FMR |
|---|---:|---:|---:|
| [801.xz_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-801.xz-801.xz_s/uartlog) | 48,206,579,192 | 31.588 | 1.27 |
| [807.ntest_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-807.ntest-807.ntest_s/uartlog) | 4,079,696,777 | 31.500 | 1.27 |
| [817.flac_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-817.flac-817.flac_s/uartlog) | 23,022,721,262 | 34.967 | 1.14 |
| [821.gcc_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-821.gcc-821.gcc_s/uartlog) | 2,844,761,537 | 28.024 | 1.43 |
| [823.llvm_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-823.llvm-823.llvm_s/uartlog) | 11,224,679,237 | 29.488 | 1.36 |
| [827.cppcheck_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-827.cppcheck-827.cppcheck_s/uartlog) | 170,399,010,707 | 29.287 | 1.37 |
| [829.abc_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-829.abc-829.abc_s/uartlog) | 8,865,070,832 | 28.825 | 1.39 |
| [834.vpr_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-834.vpr-834.vpr_s/uartlog) | 119,435,879,642 | 27.811 | 1.44 |
| [835.gem5_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-835.gem5-835.gem5_s/uartlog) | 21,875,995,682 | 33.056 | 1.21 |
| [838.diamond_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-838.diamond-838.diamond_s/uartlog) | 70,236,941,777 | 38.860 | 1.03 |
| [846.minizinc_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-846.minizinc-846.minizinc_s/uartlog) | 10,033,848,827 | 28.226 | 1.42 |
| [853.ns3_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-853.ns3-853.ns3_s/uartlog) | 27,830,147,732 | 31.091 | 1.29 |
| [854.graph500_s](../sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-854.graph500-854.graph500_s/uartlog) | 35,504,388,152 | 20.359 | 1.96 |

Effective emulation rate is the number of simulated target cycles per real-life host second, expressed in millions. It is not the target processor's configured clock frequency. FMR is the reported FPGA-host-cycle to target-cycle ratio; a value near 1 means little FPGA-cycle overhead. These cycle and rate figures refer to the fastest target clock and cover the entire simulation, including boot, guest artifact collection, and shutdown; they are not benchmark-region cycle counts.

The intspeed wrapper runs its benchmark script in the foreground and has no fixed 10-second completion-polling sleep. It preserves individual command stdout/stderr redirections and collects files after the timed script finishes. Host emulation time includes boot and guest collection overhead; for example, GCC reports **0.31 guest benchmark seconds** and **101.5 host emulation seconds**. The per-benchmark host times must not be summed and described as batch elapsed time because all 13 jobs ran concurrently.

The [suite manager log](../sims/firesim/deploy/logs/2026-11-02--11-03-38-runworkload-QUS5IPUNT1JH9LOV.log) spans 2026-11-02 **11:03:38.722–12:40:54.547 UTC**, exactly **5,835.825 seconds (1 hour 37 minutes 15.825 seconds)**. This is the logged duration of the `runworkload` invocation, including launch, monitoring, and result collection. Run-farm provisioning and infrastructure setup are outside that interval. Cppcheck was the longest-running simulation at **5,818.3 host seconds (96 minutes 58.3 seconds)**, followed by VPR at **4,294.6 host seconds (71 minutes 34.6 seconds)**.

**IPC is unavailable.** No retired-instruction counters or AutoCounter result files were collected, and the UART logs explicitly say instruction tracing was disabled. IPC requires retired instructions and core cycles over the same measurement interval (`IPC = delta(instret) / delta(core cycles)`). Neither benchmark elapsed time nor the whole-simulation cycle total supplies the missing retired-instruction count.

Correctness was checked with [`make check`](../software/spec2026/check-results.py) using each benchmark's collected `.files` directory and SPEC's supplied `pre-compare.cmd` and `compare.cmd` commands. The checker preserves SPEC's comparison options and tolerances, uses host-native preprocessing tools where required, and records each result in a `results.json` file linked from the timing table. All **18 preprocessing commands** and **46 output comparisons** passed. Validation runs after simulation collection; its execution time is not included in the timing CSVs or UART emulation times.

For example, reproduce XZ's correctness check with:

```bash
cd /scratch/jfx/spec26-cy/software/spec2026
make check TEST=801.xz_s \
  OUTPUT=/scratch/jfx/spec26-cy/sims/firesim/deploy/results-workload/2026-11-02--11-03-38-spec-intspeed-test/spec-intspeed-test-801.xz-801.xz_s/output
```

The `output/<benchmark>.out` and `.err` files contain run-script diagnostics and command announcements. Individual benchmark stdout/stderr and generated result files are preserved in `output/<benchmark>.files/`, together with `command-status.csv`, `commands.cmd`, and `run.sh`. The adjacent `.exitcode` and `.collection-status` files are zero for every benchmark in this run. The saved correctness reports establish output comparisons separately from the simulator's `*** PASSED ***` marker.

The earlier [2026-10-23--04-55-25-spec-intspeed-test](../sims/firesim/deploy/results-workload/2026-10-23--04-55-25-spec-intspeed-test) run remains a historical source. Its timings have been superseded in this report by the completed November 2 run and its SPEC correctness checks.
