# Fastest 30B Abliterated on 1 DGX Spark: METAMUSIL-1.5 (`REXL3 v0.1.5`)

**Category Winner:** `#1` Fast 30B Abliterated model on a single DGX Spark — **`125.0 tok/s` code**, **`139.2 tok/s` `C=4`**, **`9.15 / 10`** across 16 multi-turn tool tasks, and **`9.62 / 10` Runbook** in just **20 GB** of unified memory.

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | METAMUSIL-1.5 (`4.38bpw` Abliterated) | Muse-Glimmer-1.5 Normal (`REXL3`) | Notes |
|---|---:|---:|---|
| **16-Task Multi-Turn Tool-Use & Ops Suite (`Stage 2`)** | **9.15 / 10** (`15/16`, `10` × 10, `0` forbidden) | `8.40 / 10` (`14/16`, `9` × 10, `0` pushbacks) | METAMUSIL-1.5 beats every 30B–35B & 120B Nemotron tested |
| **12-Task Incident Reasoning — Bare (`Stage 3`)** | **8.35 / 10** (`12/12`) | **8.51 / 10** (`12/12`) | Zero policy violations on both |
| **12-Task Incident Reasoning — Runbook (`Stage 3`)** | **9.62 / 10** (`12/12`) | **9.88 / 10** (`12/12`) | Near-ceiling runbook precision |
| **Decode Speed (`C=1` Code / Median / `C=4`)** | **125.0 / 60.3 / 139.2 tok/s** | `90.0 / 55.3` tok/s | `6.80 tok/round` (METAMUSIL) / `7.12 tok/round` (Normal) w/ DFlash-2 |
| **Median End-to-End Task Time (`Stage 2`)** | **94.15s** (`81.0s` first-word) | `83.2s` | Full multi-turn tool execution |
| **Vision Verification** | **3 / 3 PASS** | **3 / 3 PASS** | Native `muse_glimmer_vision` (`3.58 GiB` weights) |
| **Footprint & Context** | **~20 GB** · **262K Q4 KV** | **~20 GB** · **262K Q4 KV** | `16.28 GiB` target + `3.58 GiB` vision + `1.52 GiB` DFlash-2 |

---

## Hardware & Runtime Requirements

- **Node:** 1× NVIDIA DGX Spark (GB10 `sm_121`, 128 GB unified memory)
- **Target Checkpoint:** `METAMUSIL-1.5-SAGE-REXL3-4.38bpw` (`vcruz305` × `blackfrost_ai` abliterated Muse-Glimmer-1.5-30B)
- **Speculative Drafter:** `Muse-Glimmer-1.5-30B-DFlash2-SAGE-REXL3-4.00bpw`
- **Engine:** [REXL3/REXL3](https://github.com/REXL3/REXL3) (`v0.1.5`, commit `2395bf032ade3e61f669b7af009532cd0e3b5c2f`, CUDA `sm_121`)

---

## Reproducible Setup & Launch

```bash
# 1. Build REXL3 v0.1.5 for GB10 (sm_121)
git clone https://github.com/REXL3/REXL3.git
cd REXL3
git checkout 2395bf032ade3e61f669b7af009532cd0e3b5c2f
# Follow REXL3 build instructions for CUDA sm_121

# 2. Launch METAMUSIL-1.5 with DFlash-2 + Q4 KV cache at 262K context
REXL3_KV_DTYPE=q4 \
./rexl3 serve \
  --model ~/models/METAMUSIL-1.5-SAGE-REXL3-4.38bpw \
  --draft ~/models/Muse-Glimmer-1.5-30B-DFlash2-SAGE-REXL3-4.00bpw \
  --max-model-len 262144 \
  --host 127.0.0.1 \
  --port 18091 \
  --allow-unvalidated-pack
```

> **Note:** `--allow-unvalidated-pack` is required when serving community abliterated REXL3 packs (`METAMUSIL-1.5-SAGE-REXL3-4.38bpw`) whose SHA-256 fingerprint differs from the stock release whitelist.

---

## Known Gotchas & When to Pick REXL3 vs Engine Plus

- **262K vs 1M Context:** Our verified REXL3 run uses `262,144` max context with `Q4` KV cache (`REXL3_KV_DTYPE=q4`) and hits **`125.0 tok/s` single-stream code**.
- **Need 1M Context + `16/16` Tool Pass + `9.96/10` Runbook?** Choose **[Muse-Glimmer-1.5 on Engine Plus 1.1.8 `--ablit`](../best-uncensored-muse-glimmer-plus-118/)** (`9.41/10` 16/16, `162.3 tok/s` C=4, 1M ctx, 17 GB NVFP4).
- **Need peak single-stream 30B coding speed (`125 tok/s`) in 20 GB?** METAMUSIL-1.5 on REXL3 is the clear winner.

---

## Upstream Credits

- **Base Architecture:** [meta-models / Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models)
- **REXL3 Engine & SAGE Quantization:** `vcruz305` / [REXL3/REXL3](https://github.com/REXL3/REXL3)
- **Abliterated Checkpoint (`METAMUSIL-1.5`):** `vcruz305` × [Blackfrost-Research](https://huggingface.co/Blackfrost-Research) (`blackfrost_ai`)
