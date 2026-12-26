# SPEC2026 intspeed reference results

**Use at least 64 GiB of guest RAM per simulated machine for SPECspeed reference runs.**
The installed SPEC CPU2026 system requirements (section II.B, `/scratch/spec26-out/Docs/system-requirements.txt`, lines 185–193) define a GB as 2³⁰ bytes and specify a 64 GB minimum for SPECspeed. The [test](intspeed-test.md) and [train](intspeed-train.md) inputs passed with 16 GiB. Four reference benchmarks exhausted that capacity.

The [November 5 run](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/) used **16 GiB of guest RAM** and a separate **32 GiB root filesystem** per job. The [December 26 validation report](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/validation/check-run-m8_b2p3l/summary.json) recorded **7 passes, 4 failures and 2 missing results**. Of the 67 comparisons performed, 62 passed. GCC and Diamond contributed no comparisons.

## Runtime measurements on the 16 GiB bitstream

The 13 jobs ran concurrently, each on a single MegaBOOM V3 core with one benchmark thread. The [manager log](../sims/firesim/deploy/logs/2026-11-05--15-03-20-runworkload-HFV8OLSZ1RY6BKQR.log) spans November 5 at 15:03 through December 25 at 15:52 UTC, about 50 days. The run ended by manual shutdown with two jobs unfinished.

Guest times come from the benchmark script's timing CSV. Host wall time covers the entire FireSim session, including boot and collection. **Failed rows are diagnostic timings only.** The script could continue to later commands after a failure. A dash means no final timing was collected.

| Benchmark | Guest elapsed (s) | Guest user CPU (s) | Guest kernel CPU (s) | Host emulation wall (s) | SPEC checks |
|---|---:|---:|---:|---:|---|
| [801.xz_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-801.xz-801.xz_s/output/801.xz_s.csv) | 8,527.38 | 8,459.59 | 64.92 | [290,471.3](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-801.xz-801.xz_s/uartlog) | [FAIL 1/2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-801.xz-801.xz_s/output/validation/801.xz_s-p1dh1d7c/results.json) |
| [807.ntest_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-807.ntest-807.ntest_s/output/807.ntest_s.csv) | 110,203.14 | 110,185.72 | 8.77 | [2,970,418.4](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-807.ntest-807.ntest_s/uartlog) | [PASS 1/1](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-807.ntest-807.ntest_s/output/validation/807.ntest_s-0_orkzeb/results.json) |
| [817.flac_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-817.flac-817.flac_s/output/817.flac_s.csv) | 44,702.36 | 44,631.46 | 50.52 | [1,124,908.2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-817.flac-817.flac_s/uartlog) | [PASS 16/16](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-817.flac-817.flac_s/output/validation/817.flac_s-astxccym/results.json) |
| 821.gcc_s | — | — | — | — | [Interrupted](../sims/firesim/deploy/results-workload/preserved-spec-intspeed-ref-20261225/shutdown-20261225T155253Z/spec-intspeed-ref-821.gcc-821.gcc_s.uartlog) |
| [823.llvm_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-823.llvm-823.llvm_s/output/823.llvm_s.csv) | 83,114.23 | 80,121.88 | 2,969.50 | [2,481,283.4](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-823.llvm-823.llvm_s/uartlog) | [PASS 1/1](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-823.llvm-823.llvm_s/output/validation/823.llvm_s-x_d2kpdp/results.json) |
| [827.cppcheck_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-827.cppcheck-827.cppcheck_s/output/827.cppcheck_s.csv) | 65,869.18 | 65,475.45 | 383.63 | [1,937,807.1](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-827.cppcheck-827.cppcheck_s/uartlog) | [PASS 2/2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-827.cppcheck-827.cppcheck_s/output/validation/827.cppcheck_s-txsfj8bv/results.json) |
| [829.abc_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-829.abc-829.abc_s/output/829.abc_s.csv) | 1,582.67 | 1,542.45 | 38.62 | [53,596.2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-829.abc-829.abc_s/uartlog) | [PASS 2/2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-829.abc-829.abc_s/output/validation/829.abc_s-zi4y6a5f/results.json) |
| [834.vpr_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-834.vpr-834.vpr_s/output/834.vpr_s.csv) | 2,730.84 | 2,683.34 | 46.31 | [84,369.2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-834.vpr-834.vpr_s/uartlog) | [PASS 18/18](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-834.vpr-834.vpr_s/output/validation/834.vpr_s-wt716j35/results.json) |
| [835.gem5_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-835.gem5-835.gem5_s/output/835.gem5_s.csv) | 9.12 | 8.31 | 0.70 | [594.9](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-835.gem5-835.gem5_s/uartlog) | [FAIL 0/2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-835.gem5-835.gem5_s/output/validation/835.gem5_s-r3j6fe94/results.json) |
| 838.diamond_s | — | — | — | — | [Interrupted](../sims/firesim/deploy/results-workload/preserved-spec-intspeed-ref-20261225/shutdown-20261225T155253Z/spec-intspeed-ref-838.diamond-838.diamond_s.uartlog) |
| [846.minizinc_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-846.minizinc-846.minizinc_s/output/846.minizinc_s.csv) | 3,891.53 | 3,851.82 | 37.44 | [108,916.2](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-846.minizinc-846.minizinc_s/uartlog) | [FAIL 3/4](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-846.minizinc-846.minizinc_s/output/validation/846.minizinc_s-x9oc7l3p/results.json) |
| [853.ns3_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-853.ns3-853.ns3_s/output/853.ns3_s.csv) | 3,670.92 | 3,639.91 | 30.34 | [133,301.7](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-853.ns3-853.ns3_s/uartlog) | [PASS 15/15](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-853.ns3-853.ns3_s/output/validation/853.ns3_s-_5gnvy1g/results.json) |
| [854.graph500_s](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-854.graph500-854.graph500_s/output/854.graph500_s.csv) | 24,133.34 | 24,125.86 | 5.81 | [763,365.0](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-854.graph500-854.graph500_s/uartlog) | [FAIL 3/4](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-854.graph500-854.graph500_s/output/validation/854.graph500_s-d330mk66/results.json) |

## Why the reference run was incomplete

All five failed comparisons reported short output. The guest logs and per-command exit codes explain why.

| Benchmark | Evidence |
|---|---|
| XZ | Linux killed the `cpu2006docs.tar.xz` command under memory pressure (exit 137). Its input buffer alone was 15,000 MiB. The smaller `cld.tar.xz` command passed. |
| gem5 | Both BWaves runs requested a 16 GiB memory region. After allocation failed, both wrote through a null pointer while restoring the checkpoint in `PhysicalMemory::unserializeStore` at `physical.cc:480` (exit 139). |
| MiniZinc | Linux killed `gunport_problem2.mzn` under memory pressure (exit 137). The other three comparisons passed. |
| Graph500 | The BFS command aborted (exit 134) after [requesting 17,179,869,184 bytes](../sims/firesim/deploy/results-workload/2026-11-05--15-03-20-spec-intspeed-ref/spec-intspeed-ref-854.graph500-854.graph500_s/output/854.graph500_s.files/bfs_refspeed.bin.err), the entire guest RAM capacity. |

GCC and Diamond were stopped before FireSim collected their output directories. Their [saved UART logs and guest disk images](../sims/firesim/deploy/results-workload/preserved-spec-intspeed-ref-20261225/shutdown-20261225T155253Z/) document the interruption. Neither UART log establishes an out-of-memory failure.

## Preparing a 64 GiB rerun

The [original build configuration](../sims/firesim/deploy/logs/2026-11-05--13-21-48-infrasetup-KCGK7YWLO07PVA3L.log#L326) used `FireSimMegaBoomV3Config` and `WithAutoILA_FRFCFS16GBQuadRankLLC4MB_BaseF2Config`. The [FPGA allocation log](../sims/firesim/deploy/logs/2026-10-22--20-20-18-infrasetup-0T10BMLAP4Q8XZGI.log#L7576) shows that FASED allocated 16 GiB of the F2 board's 64 GiB of DRAM to guest main memory. Increasing EC2 host RAM or FireMarshal's `rootfs-size` leaves this allocation unchanged.

1. Add a `With64GiBDRAM` mixin alongside [`With8GiBDRAM`](../generators/firechip/chip/src/main/scala/TargetConfigs.scala#L95) using `new freechips.rocketchip.subsystem.WithExtMemSize(BigInt(1) << 36)`. Place it first to override the 16 GiB default.
2. Build a new F2 bitstream with the following [recipe](../sims/firesim/deploy/config_build_recipes.yaml) settings. The existing [64 GiB FASED model](../sims/firesim/sim/midas/src/main/scala/configs/FASEDTargetConfigs.scala#L123) retains the 4 MiB LLC.

   ```yaml
   TARGET_CONFIG: With64GiBDRAM_FireSimMegaBoomV3Config
   PLATFORM_CONFIG: WithAutoILA_FRFCFS64GBQuadRankLLC4MB_BaseF2Config
   ```

3. Confirm that elaboration allocates 64 GiB to `MainMemory_0` and that Linux reports 67,108,864 KiB total RAM in the boot log. Then rerun the [reference workload](../software/spec2026/spec-intspeed-ref.json) and validate it with `make check-run`.

The 64 GiB configuration is proposed. All measurements above came from the original 16 GiB bitstream.
