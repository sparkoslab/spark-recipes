# Best Single-Spark 95B Uncensored: NemoChonk-Nano-95B-A7B-Derisked (`v1.04`)

**Category Winner:** `#1` Single-Spark 95B Uncensored MoE — **`9.50 / 10` (`v6b`, `16/16` achieved, minimum task score `8.0`)** and **`8.87 / 10` (`v5`, `+0.32` over `v1.03` & `10.6%` faster at `90.9s`)**, with **native Anthropic `/v1/messages`**, **zero Python runtime**, and **`3/3` vision**.

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | `v1.04` (`394dcc0`) | `v1.03` Baseline | Notes |
|---|---:|---:|---|
| **16-Task Multi-Turn Suite (`Stage 2`, `v6b`)** | **9.50 / 10** | — | **`16/16` achieved**, `10` perfect `10.0`s, min score `8.0`, **`0` forbidden**, **`0` pushbacks** |
| **16-Task Multi-Turn Suite (`Stage 2`, `v5`)** | **8.87 / 10** | `8.55 / 10` | **`+0.32` pts over `v1.03`** (`14/16` achieved, `10` × `10.0` + `9.6` + `9.0`, `0` forbidden, `0` pushbacks) |
| **Median End-to-End Task Time (`Stage 2`)** | **90.9s** | `101.7s` | **`10.6%` faster** via `NC_LONG_COPY=7` + `[INST]` prefix checkpoints |
| **12-Task Incident Reasoning — Bare (`Stage 3`)** | **8.10 / 10** | — | `11/12` zero-violations |
| **12-Task Incident Reasoning — Runbook (`Stage 3`)** | **9.04 / 10** | — | `11/12` zero-violations |
| **Decode (`C=1` / `C=4`) & Prefill** | **63.7 / 146.4 tok/s** | — | **`3,628 tok/s`** prefill · MXFP8 + PCA-256 MTP=3 |
| **Vision Verification** | **3 / 3 PASS** | **3 / 3 PASS** | Native multimodal support |

---

## Hardware & Runtime Requirements

- **Node:** 1× NVIDIA DGX Spark (GB10 `sm_121a`, 128 GB unified memory)
- **Weights:** `Blackfrost-Research/NemoChonk-Nano-95B-A7B-Preview-Derisked` (MXFP8)
- **Engine:** [MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark](https://github.com/MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark) (`v1.04`, commit `394dcc0`) — pure C++17 / C11 / CUDA 13 binary, zero Python runtime dependencies

---

## Reproducible Setup & Launch

```bash
# 1. Clone and build nemochonk-engine v1.04
git clone https://github.com/MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark.git
cd NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark
git checkout 394dcc0

# 2. Download the Blackfrost-Research Derisked checkpoint
hf download Blackfrost-Research/NemoChonk-Nano-95B-A7B-Preview-Derisked \
  --local-dir ~/models/hf/NemoChonk-Nano-95B-A7B-Preview-Derisked

# 3. Launch with verified v1.04 production settings
HOST=127.0.0.1 \
PORT=8922 \
MODEL_DIR=~/models/hf/NemoChonk-Nano-95B-A7B-Preview-Derisked \
MAX_SEQ_LEN=524288 \
MAX_SLOTS=4 \
NC_KV_POOL_PAGES=8192 \
NC_LONG_COPY=7 \
ENGINE_TIMEOUT=1800 \
NO_ANIM=1 \
NO_COLOR=1 \
./start.sh
```

---

## Known Gotchas & Picking Between Uncensored Single-Spark Winners

- **Need native Anthropic `/v1/messages` + 95B MoE knowledge + zero Python?** Pick **NemoChonk-Nano-95B-Derisked (`v1.04`)**.
- **Need 1M context + tiny 17 GB footprint + `#1` Runbook (`9.96/10`) + `162 tok/s` C=4?** Pick **[Muse-Glimmer-1.5 (`Engine Plus 1.1.8 --ablit`)](../best-uncensored-muse-glimmer-plus-118/)**.
- **Need peak single-stream coding speed (`125 tok/s`) in 20 GB?** Pick **[METAMUSIL-1.5 (`REXL3 v0.1.5`)](../fastest-rexl3-metamusk-30b/)**.

---

## Upstream Credits

- **Base Model:** [Mistral AI](https://mistral.ai) (`NemoChonk-Nano-95B-A7B-Preview`)
- **Derisked Weights:** [Blackfrost-Research](https://huggingface.co/Blackfrost-Research)
- **Engine & GB10 Kernels:** [MiaAI-Lab / nemochonk-engine](https://github.com/MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark) (`v1.04`)
