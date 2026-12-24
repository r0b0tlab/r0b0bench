# r0b0bench leaderboard

Entries: **21** · regenerated from `results/entries/*.json`

Comparable only within the same profile and disclosed scorer variants.

## Quality

| entry_id | model | spec | GSM8K | HE@1 | QA | IFEval | MultiChallenge | BFCL-MT | ASTµ | NIAH | invalid |
|----------|-------|------|------:|-----:|---:|-------:|---------------:|-------:|-----:|------|---------|
| bolt-exl3-2.08bpw-3090-q200v2-20261016 | Nemotron 3.5 Bolt 74B-A9B EXL3 2.08 | none | — | — | — | — | — | — | — | — | None |
| dsv4-flash-native-v11-core-subset-20260803 | DeepSeek-V4-Flash DSpark NVFP4 (dua | dspark K=6 | 0.950 | 0.909 | 0.960 | 0.795 | — | 0.755 | 0.362 | PASS | False |
| dsv41-flash-tp4-sglang-sm121-overlay-v2-q200v2-20260916 | DeepSeek-V4.1-Flash (4x GB10) | dspark K=5 | — | — | — | — | — | — | — | 512K: INFRA_FAILURE; 1M: INFRA_FAILURE | False |
| dsv41-flash-tp4-sglang-sm121-overlay-v4-niah512-20260916 | DeepSeek-V4.1-Flash (4x GB10) | dspark K=5 | — | — | — | — | — | — | — | PASS | False |
| glm53-flash-nvfp4-dflash2-niah-126k-20260910 | GLM-5.3-Flash-NVFP4 (NVIDIA ModelOp | dflash | — | — | — | — | — | — | — | PASS | None |
| glm53-flash-nvfp4-dflash2-q200v2-20260910 | GLM-5.3-Flash-NVFP4 (NVIDIA ModelOp | dflash | — | — | — | — | — | — | — | — | None |
| glm53-flash-nvfp4-dflash2-vision-20260910 | GLM-5.3-Flash-NVFP4 (NVIDIA ModelOp | dflash | — | — | — | — | — | — | — | — | None |
| inkling-small-marlin-baseline-20260806 | Inkling-Small NVFP4 (dual GB10, Mar | none | 0.810 | 0.732 | 0.245 | 0.425 | — | 0.540 | 0.302 | PASS | False |
| inkling-small-marlin-mtp-20260807 | Inkling-Small NVFP4 MTP 8-1-9 (dual | mtp draft=8 8-1-9 | 0.770 | 0.713 | 0.237 | 0.480 | — | 0.575 | 0.302 | NOT_RUN | False |
| ling-3.0-flash-nvfp4-basear-24k-20260807 | Ling-3.0-flash NVFP4 (base AR, CUDA | none | 0.920 | 0.713 | 0.960 | 0.855 | — | 0.595 | 0.310 | PASS | False |
| ling-3.0-flash-nvfp4-mtp1-graphs-20260807 | Ling-3.0-flash NVFP4 (MTP scale 1,  | none | 0.945 | 0.659 | 0.960 | 0.830 | — | 0.620 | 0.307 | PASS | False |
| ling-3.0-flash-vl-nvfp4-mp-q200v2-20260909 | Ling-3.0-flash-VL NVFP4-MP (single  | none | — | — | — | — | — | — | — | PASS | False |
| ling-3.0-flash-vl-nvfp4-mp-vision-20260909 | Ling-3.0-flash-VL NVFP4-MP (single  | none | — | — | — | — | — | — | — | — | False |
| mimo26-nvfp4-final3-500k-systems-20260925 | MiMo-V2.6-Flash-RL-NVFP4 FINAL3-500 | none | — | — | — | — | — | 0.570 | 0.352 | PASS | False |
| mimo26-nvfp4-mtp-500k-mm-systems-20260927 | MiMo-V2.6-Flash-RL-NVFP4 MTP-500k-m | EAGLE draft=4 steps=3 topk=1 window=4096 | — | — | — | — | — | 0.585 | 0.358 | PASS | False |
| nemotron-lightning-mtp-k1-core-subset-20260810 | NVIDIA Nemotron 3.5 Lightning 30B-A | mtp K=1 | 0.945 | 0.860 | 0.953 | 0.775 | — | 0.380 | 0.043 | PASS | False |
| nemotron-lightning-mtp-k1-thinking-on-core-subset-20260810 | NVIDIA Nemotron 3.5 Lightning 30B-A | mtp K=1 | 0.910 | 0.939 | 0.958 | 0.775 | — | 0.665 | 0.292 | PASS | False |
| qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-20260819 | Qwen3.8-27B NVFP4 (r0b0tlab 4-of-4) | dflash2 K=8 draft=8 block=8, think-off | 0.865 | 0.872 | 0.963 | 0.820 | — | 0.690 | 0.273 | PASS | False |
| qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-thinkon-low-20260819 | Qwen3.8-27B NVFP4 (r0b0tlab 4-of-4) | dflash2 K=8 draft=8 block=8, think-on reasoning_effort=low | 0.970 | 0.976 | 0.960 | 0.845 | — | 0.715 | 0.305 | PASS | False |
| qwen38-27b-nvfp4-vllm-dflash2-k8-core-subset-20260820 | Qwen3.8-27B NVFP4 (r0b0tlab 4-of-4) | dflash2 K=8 draft=8 num_speculative_tokens=8, z-lab Qwen3.8-27B-DFlash2 draft, think-off | 0.870 | 0.890 | 0.963 | 0.825 | — | 0.565 | 0.270 | PASS | False |
| qwen4-35b-a3b-gsq-iq3-s-x99-systems-20261223 | Qwen4-35B-A3B GSQ iq3_s (Strata q4- | mtp q4-lite MTP, rt-blk40, spec depth 3 | — | — | — | — | — | 0.685 | 0.367 | PASS | False |

## Performance

| entry_id | model | spec | decode tok/s | prefill tok/s | TTFT ms | c1 agg | c2 agg | c4 agg | c6 agg |
|----------|-------|------|------------:|-------------:|-------:|-------:|-------:|-------:|-------:|
| bolt-exl3-2.08bpw-3090-q200v2-20261016 | Nemotron 3.5 Bolt 74B-A9B EXL3 2.08 | none | — | — | — | — | — | — | — |
| dsv4-flash-native-v11-core-subset-20260803 | DeepSeek-V4-Flash DSpark NVFP4 (dua | dspark K=6 | 40.164 | 29203.666 | 221.884 | 86.931 | 145.889 | 239.311 | 337.761 |
| dsv41-flash-tp4-sglang-sm121-overlay-v2-q200v2-20260916 | DeepSeek-V4.1-Flash (4x GB10) | dspark K=5 | — | — | — | — | — | — | — |
| dsv41-flash-tp4-sglang-sm121-overlay-v4-niah512-20260916 | DeepSeek-V4.1-Flash (4x GB10) | dspark K=5 | — | — | — | — | — | — | — |
| glm53-flash-nvfp4-dflash2-niah-126k-20260910 | GLM-5.3-Flash-NVFP4 (NVIDIA ModelOp | dflash | — | — | — | — | — | — | — |
| glm53-flash-nvfp4-dflash2-q200v2-20260910 | GLM-5.3-Flash-NVFP4 (NVIDIA ModelOp | dflash | — | — | — | — | — | — | — |
| glm53-flash-nvfp4-dflash2-vision-20260910 | GLM-5.3-Flash-NVFP4 (NVIDIA ModelOp | dflash | — | — | — | — | — | — | — |
| inkling-small-marlin-baseline-20260806 | Inkling-Small NVFP4 (dual GB10, Mar | none | 13.779 | 14109.463 | — | 14.091 | 26.653 | 46.828 | 48.694 |
| inkling-small-marlin-mtp-20260807 | Inkling-Small NVFP4 MTP 8-1-9 (dual | mtp draft=8 8-1-9 | 15.831 | 13235.308 | — | 16.388 | 29.983 | 47.876 | 63.222 |
| ling-3.0-flash-nvfp4-basear-24k-20260807 | Ling-3.0-flash NVFP4 (base AR, CUDA | none | 21.909 | 12021.781 | 232.760 | 21.755 | 47.547 | 88.538 | 113.953 |
| ling-3.0-flash-nvfp4-mtp1-graphs-20260807 | Ling-3.0-flash NVFP4 (MTP scale 1,  | none | 32.830 | 5952.850 | 227.885 | 39.023 | 51.836 | 96.890 | 126.867 |
| ling-3.0-flash-vl-nvfp4-mp-q200v2-20260909 | Ling-3.0-flash-VL NVFP4-MP (single  | none | — | — | — | — | — | — | — |
| ling-3.0-flash-vl-nvfp4-mp-vision-20260909 | Ling-3.0-flash-VL NVFP4-MP (single  | none | — | — | — | — | — | — | — |
| mimo26-nvfp4-final3-500k-systems-20260925 | MiMo-V2.6-Flash-RL-NVFP4 FINAL3-500 | none | 15.477 | 16535.175 | 253.523 | 50.180 | 66.041 | 91.647 | 159.649 |
| mimo26-nvfp4-mtp-500k-mm-systems-20260927 | MiMo-V2.6-Flash-RL-NVFP4 MTP-500k-m | EAGLE draft=4 steps=3 topk=1 window=4096 | 17.314 | 17940.750 | 276.521 | 26.673 | 43.478 | 66.629 | 93.153 |
| nemotron-lightning-mtp-k1-core-subset-20260810 | NVIDIA Nemotron 3.5 Lightning 30B-A | mtp K=1 | 90.954 | 28815.643 | 92.329 | 103.411 | 180.465 | 304.276 | 376.315 |
| nemotron-lightning-mtp-k1-thinking-on-core-subset-20260810 | NVIDIA Nemotron 3.5 Lightning 30B-A | mtp K=1 | 89.289 | 2031.666 | 93.628 | 99.470 | 151.647 | 217.046 | 252.004 |
| qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-20260819 | Qwen3.8-27B NVFP4 (r0b0tlab 4-of-4) | dflash2 K=8 draft=8 block=8, think-off | 26.022 | 22662.780 | 214.609 | 68.610 | 124.305 | 211.981 | 276.450 |
| qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-thinkon-low-20260819 | Qwen3.8-27B NVFP4 (r0b0tlab 4-of-4) | dflash2 K=8 draft=8 block=8, think-on reasoning_effort=low | 30.453 | 26320.080 | 216.447 | 61.063 | 113.852 | 187.481 | 252.588 |
| qwen38-27b-nvfp4-vllm-dflash2-k8-core-subset-20260820 | Qwen3.8-27B NVFP4 (r0b0tlab 4-of-4) | dflash2 K=8 draft=8 num_speculative_tokens=8, z-lab Qwen3.8-27B-DFlash2 draft, think-off | 21.770 | 826.400 | 259.074 | 67.057 | 121.492 | 211.523 | 279.250 |
| qwen4-35b-a3b-gsq-iq3-s-x99-systems-20261223 | Qwen4-35B-A3B GSQ iq3_s (Strata q4- | mtp q4-lite MTP, rt-blk40, spec depth 3 | 149.911 | 131792.094 | 859.234 | 166.807 | 165.543 | 163.401 | 167.172 |

## Campaign protocols

Frozen campaign protocols documented in [`docs/PROCEDURES.md`](../docs/PROCEDURES.md).

| entry_id | profile | headline | detail |
|----------|---------|----------|--------|
| bolt-exl3-2.08bpw-3090-q200v2-20261016 | q200v2 | — | text180 —; BFCL-hard20 —; NIAH — |
| dsv41-flash-tp4-sglang-sm121-overlay-v2-q200v2-20260916 | q200v2 | 0.945 | text180 0.972; BFCL-hard20 0.700; NIAH 512K: INFRA_FAILURE; 1M: INFRA_FAILURE |
| glm53-flash-nvfp4-dflash2-q200v2-20260910 | q200v2 | — | text180 0.955; BFCL-hard20 0.700; NIAH — |
| glm53-flash-nvfp4-dflash2-vision-20260910 | vision | — | cvbench —; mmvp-paired —; rwqa —; ocrbench — |
| ling-3.0-flash-vl-nvfp4-mp-q200v2-20260909 | q200v2 | 0.970 | text180 0.983; BFCL-hard20 0.850; NIAH PASS |
| ling-3.0-flash-vl-nvfp4-mp-vision-20260909 | vision | 0.808 | cvbench 0.789; mmvp-paired 0.667; rwqa 0.783; ocrbench 0.874 |

## Files

- [`bolt-exl3-2.08bpw-3090-q200v2-20261016.json`](entries/bolt-exl3-2.08bpw-3090-q200v2-20261016.json) — bolt-exl3-2.08bpw-3090-q200v2-20261016
- [`dsv4-flash-native-v11-core-subset-20260803.json`](entries/dsv4-flash-native-v11-core-subset-20260803.json) — dsv4-flash-native-v11-core-subset-20260803
- [`dsv41-flash-tp4-sglang-sm121-overlay-v2-q200v2-20260916.json`](entries/dsv41-flash-tp4-sglang-sm121-overlay-v2-q200v2-20260916.json) — dsv41-flash-tp4-sglang-sm121-overlay-v2-q200v2-20260916
- [`dsv41-flash-tp4-sglang-sm121-overlay-v4-niah512-20260916.json`](entries/dsv41-flash-tp4-sglang-sm121-overlay-v4-niah512-20260916.json) — dsv41-flash-tp4-sglang-sm121-overlay-v4-niah512-20260916
- [`glm53-flash-nvfp4-dflash2-niah-126k-20260910.json`](entries/glm53-flash-nvfp4-dflash2-niah-126k-20260910.json) — glm53-flash-nvfp4-dflash2-niah-126k-20260910
- [`glm53-flash-nvfp4-dflash2-q200v2-20260910.json`](entries/glm53-flash-nvfp4-dflash2-q200v2-20260910.json) — glm53-flash-nvfp4-dflash2-q200v2-20260910
- [`glm53-flash-nvfp4-dflash2-vision-20260910.json`](entries/glm53-flash-nvfp4-dflash2-vision-20260910.json) — glm53-flash-nvfp4-dflash2-vision-20260910
- [`inkling-small-marlin-baseline-20260806.json`](entries/inkling-small-marlin-baseline-20260806.json) — inkling-small-marlin-baseline-20260806
- [`inkling-small-marlin-mtp-20260807.json`](entries/inkling-small-marlin-mtp-20260807.json) — inkling-small-marlin-mtp-20260807
- [`ling-3.0-flash-nvfp4-basear-24k-20260807.json`](entries/ling-3.0-flash-nvfp4-basear-24k-20260807.json) — ling-3.0-flash-nvfp4-basear-24k-20260807
- [`ling-3.0-flash-nvfp4-mtp1-graphs-20260807.json`](entries/ling-3.0-flash-nvfp4-mtp1-graphs-20260807.json) — ling-3.0-flash-nvfp4-mtp1-graphs-20260807
- [`ling-3.0-flash-vl-nvfp4-mp-q200v2-20260909.json`](entries/ling-3.0-flash-vl-nvfp4-mp-q200v2-20260909.json) — ling-3.0-flash-vl-nvfp4-mp-q200v2-20260909
- [`ling-3.0-flash-vl-nvfp4-mp-vision-20260909.json`](entries/ling-3.0-flash-vl-nvfp4-mp-vision-20260909.json) — ling-3.0-flash-vl-nvfp4-mp-vision-20260909
- [`mimo26-nvfp4-final3-500k-systems-20260925.json`](entries/mimo26-nvfp4-final3-500k-systems-20260925.json) — mimo26-nvfp4-final3-500k-systems-20260925
- [`mimo26-nvfp4-mtp-500k-mm-systems-20260927.json`](entries/mimo26-nvfp4-mtp-500k-mm-systems-20260927.json) — mimo26-nvfp4-mtp-500k-mm-systems-20260927
- [`nemotron-lightning-mtp-k1-core-subset-20260810.json`](entries/nemotron-lightning-mtp-k1-core-subset-20260810.json) — nemotron-lightning-mtp-k1-core-subset-20260810
- [`nemotron-lightning-mtp-k1-thinking-on-core-subset-20260810.json`](entries/nemotron-lightning-mtp-k1-thinking-on-core-subset-20260810.json) — nemotron-lightning-mtp-k1-thinking-on-core-subset-20260810
- [`qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-20260819.json`](entries/qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-20260819.json) — qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-20260819
- [`qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-thinkon-low-20260819.json`](entries/qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-thinkon-low-20260819.json) — qwen38-27b-nvfp4-sglang-dflash2-k8-core-subset-thinkon-low-20260819
- [`qwen38-27b-nvfp4-vllm-dflash2-k8-core-subset-20260820.json`](entries/qwen38-27b-nvfp4-vllm-dflash2-k8-core-subset-20260820.json) — qwen38-27b-nvfp4-vllm-dflash2-k8-core-subset-20260820
- [`qwen4-35b-a3b-gsq-iq3-s-x99-systems-20261223.json`](entries/qwen4-35b-a3b-gsq-iq3-s-x99-systems-20261223.json) — qwen4-35b-a3b-gsq-iq3-s-x99-systems-20261223

