# RDNA4 local tuning: RX 9070 XT + RX 9060 XT on Windows (branch `rdna4-dual`)

This branch is a set of local engine changes on top of the 0.2.23 release (`4560d03`), made while running
Qwen3.8-Flash-Next IQ3_S daily on one Windows desktop. Most switches are environment-gated; the commits are
in the order the work was done, and each commit message says what it changes and how it was checked.

## Machine

| Part | Detail |
| :--- | :--- |
| Primary GPU | RX 9070 XT (gfx1201, 16 GB), x16 slot on CPU lanes |
| Peer GPU | RX 9060 XT (gfx1200, 16 GB), PCIe 4.0 x4 through the chipset; also drives the displays |
| CPU / RAM | Ryzen 7 9800X3D, 96 GB DDR5 (experts fully resident in RAM, 44 GiB pinned arena) |
| OS / runtime | Windows 11, HIP 7 (ROCm nightly build) |

Dual-GPU decode needs `HIP_HOST_REGISTER_DEVICES` in the HIP runtime, which the stock Windows `amdhip64_7.dll` does
not have; it was run with a locally patched CLR (see ROCm/rocm-systems issues #17666 and #17667). Single-GPU runs
use the stock runtime.

## Commits

| # | Commit | Main switches |
| ---: | :--- | :--- |
| 1 | Port of the earlier local prefill / CPU expert changes to the 0.2.23 layout | `STRATA_PREFILL_STAGE_GRP`, `STRATA_PREFILL_STAGE_AHEAD`, `STRATA_PREFILL_STAGED_SPARSE_EV`, `STRATA_CPU_WIDE`, `STRATA_PREFILL_CPU_MAXT[_BIG]` |
| 2 | Chained peer-GPU decode | `STRATA_PEER_CHAIN`, `STRATA_PEER_CHAIN_GRID`, `STRATA_PEER_DECODE_KEEP`, `STRATA_COMPLEMENT_REGISTER` |
| 3 | Peer-chain fixes, expert-decode fusions, 2 MiB large-page recovery | `STRATA_EXPDEC_GU_SWIGLU`, `STRATA_PEER_SCATTER_BLOCKS`, `STRATA_PEER_PROFILE`, `STRATA_LARGEPAGES_PURGE`, `STRATA_LARGEPAGES_HYBRID` |
| 4 | Peer Q8 sharing, peer-side reduce, RDNA direct-register GR kernels | `STRATA_PEER_Q8_SHARE`, `STRATA_PEER_REDUCE`, `STRATA_GR_Q8_RDNA`, `STRATA_VERIFY_DEV_HITS_ASYNC` |
| 5 | Fast peer plan read; B6 multi-column GEMV only for wide outputs | `STRATA_PEER_FAST_PLAN`, `STRATA_B6_MIN_OUT` |
| 6 | Per-format B6 GEMV modes | `STRATA_B6_MODE_Q4K/_Q5K/_Q6K/_IQ4XS` |
| 7 | Integer-grouped K-quant multi-column GEMV (mode 30) | `STRATA_B6_MODE_*=30` |

## Results (dual decode, verify window ms, T-normalized)

Decode is compared in milliseconds per verify window, fitted as `a + b*T + arm` over all requests and evaluated at
T = 4.3 columns per window, so arms with different draft acceptance compare fairly. 19-turn conversation bench,
no abnormal turns in any run.

| Step | Change | Result |
| :--- | :--- | ---: |
| Single 9070 XT -> dual (same build) | peer GPU takes part of the routed experts | 27.60 -> 22.95 ms/window (-16.8%) |
| 5 | fast plan + B6 for wide outputs | 25.42 -> 25.07 (-1.4%) |
| 6 | per-format B6 modes | -0.83% (pooled) |
| 7 | integer-grouped Q6_K | -2.71% |
| 7 | + integer-grouped Q4_K / Q5_K | -1.19% more |

Kernel bench (`b6_mmvq_bench`), head Q6_K 248320 x 2560 at 4 columns: 1041 -> 874 us.

## Exactness

- Commits 1-6 keep the outputs bit-identical to the default kernels (`b6_mmvq_bench` and token/logprob parity runs
  with the speed-only options off).
- Commit 7 is not bitwise: elements that share a scale are summed in integer before one float conversion. The
  relative error against the default kernel is 1-2e-7 (`b6_mmvq_bench`, tolerance `B6_TOL`, default 1e-5).
  `STRATA_B6_MODE_<fmt>=0` returns a format to the default kernel.
- IQ4_XS stays on the default kernel: it already sums 32 elements in integer, so regrouping gains nothing.

## Do not use on Windows gfx12

- `STRATA_VERIFY_ASYNC_LAUNCH=1`: HIP error 719 followed by a driver bugcheck (0xD1) on gfx1201.
- `STRATA_POOL_DEP=1` with two GPUs (+0.3 ms/window); it is for single-GPU runs only.

## Daily configuration (dual)

```
HIP_VISIBLE_DEVICES=0,1  STRATA_PRIMARY_DEVICE=1  STRATA_PEER_NO_P2P=1  HIP_HOST_REGISTER_DEVICES=1
STRATA_ARENA_PIN_GIB=44  STRATA_PEER_DECODE_KEEP=1  STRATA_PEER_CHAIN=1  STRATA_PEER_CHAIN_GRID=12
STRATA_PEER_FAST_PLAN=1  STRATA_PEER_REDUCE=2  STRATA_PEER_SCATTER_BLOCKS=4  STRATA_PEER_PREFILL_MIN=100000000
STRATA_B6_MMVQ_ROWS=4  STRATA_B6_MIN_OUT=6144
STRATA_B6_MODE_Q4K=30  STRATA_B6_MODE_Q5K=30  STRATA_B6_MODE_Q6K=30  STRATA_B6_MODE_IQ4XS=0
STRATA_PREFILL_STAGE_GRP=256  STRATA_PREFILL_STAGE_AHEAD=239  STRATA_PREFILL_STAGED_SPARSE_EV=1
STRATA_CPU_WIDE=1  STRATA_PREFILL_CPU_MAXT_BIG=16  STRATA_PREFILL_CPU_SHARE=auto
STRATA_EXPDEC_DOWN=1  STRATA_EXPDEC_D20=1  STRATA_EXPDEC_GU_SWIGLU=1  STRATA_GR_Q8_RDNA=1  STRATA_POOL_DEP=0
STRATA_WIN_HIP_RISKY=1  STRATA_ROUTE_TAIL_SKIP=7
--peer-device 0 --peer-reserve-mib 3000 --pcie-mode direct --pcie-frac 0.35 --vram-reserve-mib 1024
--draft dflash2 --spec 8 --draft-conf 0.50 --kv int8 --pool-workers 7 --adapt-async 1
```

`STRATA_ROUTE_TAIL_SKIP=7` (approximate routing) and `--adapt-async 1` change outputs slightly by design; they are
upstream speed options, not part of this branch's kernels.
