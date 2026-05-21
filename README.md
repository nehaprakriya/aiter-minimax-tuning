# MiniMax-M2.5 a8w8 GEMM Tuning CSV

Model-specific a8w8 block-scaled GEMM kernel tuning table for MiniMax-M2.5 on MI300X.

## Target upstream

`ROCm/aiter` → `aiter/configs/model_configs/a8w8_blockscale_tuned_gemm_minimax_m25.csv`

## What's included

- Full 61-row CSV (header + 48 original shapes + 12 new large-M shapes)
- Original patch file for reference

## New shapes added (12 rows)

Large-M entries (M=24576–65536) for N=1440/3072/9216 dimensions:
- N=1440, K=3072: M={24576, 32768, 49152, 65536}
- N=3072, K=1440: M={24576, 32768, 49152, 65536}
- N=3072, K=9216: M={24576, 32768, 49152, 65536}

All using CK `intrawave_v3` kernel (kid=0), swept across all 19 kernel IDs on MI300X.

## Benchmark results

+6.8% E2E throughput on MiniMax-M2.5 (MoE 256e, top8, fp8, TP=2, MI300X):
- Before: 1,725 tok/s
- After: 1,843 tok/s

## How to apply to aiter

```bash
cp aiter/configs/model_configs/a8w8_blockscale_tuned_gemm_minimax_m25.csv \
   /path/to/aiter/aiter/configs/model_configs/
```
