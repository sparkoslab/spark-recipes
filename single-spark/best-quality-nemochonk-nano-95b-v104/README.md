# Best Single-Spark 95B + Native Anthropic `/v1/messages`: NemoChonk-Nano-95B-A7B (`v1.04`)

**Category Winner:** `#1` Single-Spark 95B MoE with **native Anthropic `/v1/messages`** support, **zero Python runtime dependencies**, and **`23.4%` faster multi-turn completion** in `v1.04` over `v1.03`.

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | `v1.04` (`394dcc0`) | `v1.03` Baseline | Notes |
|---|---:|---:|---|
| **16-Task Multi-Turn Tool-Use & Ops Suite (`Stage 2`)** | **9.05 / 10** (`v5`) | `9.00 / 10` | `15/16` achieved, **`12` perfect `10.0`s**, `0` forbidden, `0` pushbacks (`v1.00` scored `9.56/10` w/ 13 perfect 10s) |
| **Median End-to-End Task Time (`Stage 2`)** | **76.6s** | `100.0s` | **`23.4%` faster** than `v1.03` via `NC_LONG_COPY=7`, `[INST]` prefix checkpoints & fused MoE router |
| **12-Task Incident Reasoning — Bare (`Stage 3`)** | — | **8.72 / 10** | `12/12` zero-violations (Single-Spark Bare standout) |
| **12-Task Incident Reasoning — Runbook (`Stage 3`)** | — | **9.38 / 10** | Strong policy adherence |
| **Decode Speed (`C=1` / `C=4`)** | **63.0 / 143.3 tok/s** | — | Track B MXFP8 + PCA-256 MTP=3 speculative draft head |
| **`spark-agent-bench` Quick Gate** | **5 / 5 PASS (`6.18s`)** | — | **`67.3 tok/s`** effective multi-turn loop throughput |
| **Engine Self-Test Suite** | **33 / 33 PASS** | — | GPU + host tests passing on GB10 `sm_121a` |
| **Vision Verification** | **3 / 3 PASS** | **3 / 3 PASS** | Native multimodal support |

---

## Hardware & Runtime Requirements

- **Node:** 1× NVIDIA DGX Spark (GB10 `sm_121a`, 128 GB unified memory)
- **Weights:** `mistralai/NemoChonk-Nano-95B-A7B-Preview` (MXFP8/MXFP4)
- **Engine:** [MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark](https://github.com/MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark) (`v1.04`, commit `394dcc0`) — pure C++17 / C11 / CUDA 13 binary, **zero Python/PyTorch/vLLM runtime dependencies**
- **APIs:** OpenAI (`/v1/chat/completions`) **and** native Anthropic Messages (`/v1/messages`)

---

## Reproducible Setup & Launch

```bash
# 1. Clone and build nemochonk-engine v1.04
git clone https://github.com/MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark.git
cd NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark
git checkout 394dcc0   # v1.04 with native /v1/messages + fused MoE router

# 2. Download weights (or point MODEL_DIR to your local HuggingFace snapshot)
hf download mistralai/NemoChonk-Nano-95B-A7B-Preview \
  --local-dir ~/models/hf/NemoChonk-Nano-95B-A7B-Preview

# 3. Launch with verified production flags
HOST=127.0.0.1 \
PORT=8922 \
MODEL_DIR=~/models/hf/NemoChonk-Nano-95B-A7B-Preview \
MAX_SEQ_LEN=524288 \
MAX_SLOTS=4 \
NC_KV_POOL_PAGES=8192 \
NC_LONG_COPY=7 \
ENGINE_TIMEOUT=1800 \
NO_ANIM=1 \
NO_COLOR=1 \
./start.sh
```

### Verify Both OpenAI and Native Anthropic Endpoints

```bash
# OpenAI endpoint
python3 spark_agent_bench.py --url http://127.0.0.1:8922 --model NemoChonk-Nano

# Native Anthropic /v1/messages health check
curl -s http://127.0.0.1:8922/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: local" \
  -H "anthropic-version: 2023-06-01" \
  -d '{"model":"NemoChonk-Nano","max_tokens":64,"messages":[{"role":"user","content":"Reply with OK."}]}'
```

---

## Known Gotchas & Key Improvements in `v1.04`

- **`NC_LONG_COPY=7` + `[INST]` prefix checkpoints:** Major driver of the `23.4%` Stage 2 latency drop (`100.0s → 76.6s`) on multi-turn tool loops.
- **Keep `NC_KV_POOL_PAGES=8192` & `MAX_SLOTS=4`:** Balances 512K per-stream context (`MAX_SEQ_LEN=524288`) with comfortable unified memory headroom on 128 GB GB10.
- **Want the uncensored variant?** Use the exact same `v1.04` binary with `Blackfrost-Research`'s Derisked weights — see **[NemoChonk-Nano-95B-A7B-Derisked (`v1.04`)](../best-uncensored-nemochonk-nano-derisked-v104/)**.

---

## Upstream Credits

- **Base Model:** [Mistral AI](https://mistral.ai) (`mistralai/NemoChonk-Nano-95B-A7B-Preview`)
- **Engine & GB10 Kernels:** [MiaAI-Lab / nemochonk-engine](https://github.com/MiaAI-Lab/NemoChonk-Nano-Mistral-5-Nano-DGX-RTX-Spark) (`v1.04` + community contributors)
