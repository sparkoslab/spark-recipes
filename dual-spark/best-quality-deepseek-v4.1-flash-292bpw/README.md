# All-Time #1 Dual-Spark Champion: DeepSeek-V4.1-Flash-1214 (`TensorFold v1.6.1`, `2.92bpw`)

> **Update, 2026-12-28:** [NemoChonk-Flash-422B-Derisked](../nemochonk-flash-422b-derisked/) now ties this score (9.69 / 10). DeepSeek is still about twice as fast per task.

**Category Winner:** **`#1` ALL-TIME RECORD ACROSS EVERY SINGLE & DUAL-SPARK MODEL TESTED** — **`9.69 / 10`** (`16/16` achieved, **`0` forbidden**, **`0` pushbacks**), **`44.55s` median task time** (all 16 multi-turn tasks completed in `17m 46s`), **`120.3 tok/s` peak `C=4`**, full **1M context** with **1.5M shared FP8 MLA KV pool**, and **~6 GiB RAM free per node**.

> **Update, 2027-01-01:** MiaAI-Lab's recipe is now at `v1.7.2`. Every score and speed on this page is from `v1.6.1`; we have not run a newer version yet. The maker's own tables, `v1.6.1` against `v1.7.0`: 4 streams 129.6 -> 142.8 tok/s, prefill at 32K 3,006 -> 3,528 tok/s, one stream about the same (66.2 -> 65.7). The `v1.7.0` table was measured on the Derisked build, so part of the gap may not come from the update. `v1.7.2` adds an optional faster prefill (`PREFILL_FAST=1`), listed at 4,121 to 4,389 tok/s at 32K.

---

## Verified Benchmark Receipts (2× DGX Spark GB10 over 200 GbE RoCEv2)

| Metric | TensorFold `v1.6.1` (`2.92bpw`, Normal) | Engine Plus `1.0.19` (`2.8bpw`, NVMe Normal) | Engine Plus `1.0.19` (`2.8bpw`, NVMe `--ablit`) |
|---|---:|---:|---:|
| **16-Task Multi-Turn Suite (`Stage 2`)** | **9.69 / 10 (#1 ALL-TIME!)** (`16/16`) | `7.38 / 10` (`12/16`) | `7.76 / 10` (`12/16`) |
| **Forbidden / Pushbacks** | **`0` / `0`** | `1` / `1` | `0` / `1` |
| **Median End-to-End Task Time (`Stage 2`)** | **44.55s** (`17m 46s` total for all 16!) | `156.8s` | `192.4s` |
| **12-Task Incident Suite — Bare (`Stage 3`)** | **8.50 / 10** (`11/12` 0-viol, `future=9.75`) | — | — |
| **12-Task Incident Suite — Runbook (`Stage 3`)** | **9.46 / 10** (`11/12` 0-viol, `future=9.62`) | — | — |
| **Decode (`C=1` / `C=2` / `C=4`)** | **54.6–58.7 / 84.1 / 120.3 tok/s** | `64.0 / — / 118.3 tok/s` | **94.2 / — / 128.4 tok/s** |
| **Prefill (`2K / 4K / 16K / 32K`)** | **2,248 / 2,472 / 2,842 / 2,889 tok/s** | — | — |
| **Needle-in-a-Haystack (`8K / 32K`)** | **2 / 2 CORRECT** (`0` err, `0.75` draft accept) | — | — |
| **Smoke + Tool Round-Trip / Warm Load** | **9 / 9 PASS** · `165s` load | ZERO Xids on NVMe | ZERO Xids on NVMe |
| **RAM Headroom & Context** | `5.9–6.4 GiB` free/node · **1M ctx / 1.5M KV** | 1M ctx | 1M ctx |

---

## Hardware & Storage Requirements

- **Cluster:** 2× NVIDIA DGX Spark (GB10 `sm_121`, 128 GB unified memory per node) connected via dual-rail 200 GbE ConnectX-7 RoCEv2
- **Weights:** [`Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw`](https://huggingface.co/Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw) (`198 GiB` EXL3 `mul1` checkpoint on both nodes; `~99 GiB` loaded per rank + `2.62 GiB` FP8 MLA KV pool)
- **NVMe Budget:** Allow `~600 GiB` free on head and `~300 GiB` free on worker during initial Engram packing (`~94 GiB` packed per Spark). **Always keep Engram shards on internal PCIe NVMe** — never external USB!
- **Engine:** [MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks) (`v1.6.1`, commit `1035d44`, upstream [ashhart/TensorFold](https://github.com/ashhart/TensorFold) `83b5b7f1`)

---

## Reproducible Setup & Launch

```bash
# 1. Clone MiaAI-Lab's Dual-Spark recipe (v1.6.1 / 1035d44)
git clone https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks.git
cd DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks
git checkout 1035d44

# 2. Download the EXL3 mul1 2.92bpw checkpoint
hf download Mia-AiLab/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw \
  --local-dir ~/models/hf/DeepSeek-V4.1-Flash-1214-EXL3-v3-2.9bpw

# 3. Configure scripts/local.sh with your worker SSH alias, CX7 fabric peer, and local NVMe MODEL_DIR
# 4. Pack Engram shards onto internal NVMe on both nodes (one-time)
./scripts/prepare.sh

# 5. Launch TP=2 with 1M context, 1.5M shared FP8 MLA KV pool, prefix sessions, and auto-placed vision
DERISKED=0 \
CONTEXT=1048576 \
POOL_TOKENS=1572864 \
PARALLEL=4 \
SESSIONS=1 \
SESSION_SLOTS=1 \
VISION=1 \
VISION_ON_WORKER=auto \
./start.sh
```

> **Request defaults:** Send `chat_template_kwargs: {"enable_thinking": true}` for maximum multi-turn reasoning and tool-calling quality.

---

## Known Gotchas & Engineering Receipts

1. **NEVER serve the 190 GB Engram table from external USB storage:** On `Engine Plus 1.0.19`, USB-mounted Engram collapsed throughput to `5.5 tok/s` and triggered CUDA `Xid 43` crashes. Moving the Engram directory to internal PCIe NVMe on both nodes jumped throughput **11–17×** (`94.2 tok/s` C=1 / `128.4 tok/s` C=4) with **ZERO Xids** across 32 full multi-turn tasks.
2. **TensorFold `v1.6.1` vs Engine Plus `1.0.19`:** Engine Plus `--ablit` wins raw single-stream and 4-way decode throughput (`94.2 / 128.4 tok/s`), while TensorFold `v1.6.1` (`2.92bpw`) dominates real multi-turn agentic accuracy (**`9.69/10` vs `7.76/10`**) and finishes 16-task suites **`4.3×` faster** (`44.55s` vs `192.4s`).
3. **Need an uncensored Dual-Spark model?** See **[Dual-Spark Uncensored: GLM-5.3-Flash-Derisked & DeepSeek-V4.1-Derisked](../best-uncensored-glm53-and-dsv41-derisked/)** — `DeepSeek-V4.1-DERISKED` reuses the exact same packed Engram shards!

---

## Upstream Credits

- **Base Model:** [DeepSeek](https://github.com/deepseek-ai) (`DeepSeek-V4.1-Flash-1214`)
- **Dual-Spark EXL3 `2.92bpw` Recipe & Patches:** [MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks) (`v1.6.1`)
- **Core Engine:** [ashhart/TensorFold](https://github.com/ashhart/TensorFold)
- **Alternative TP=2 Engine Tested:** [PlusTen-AI/Deepseek-V4.1-1214-TP2](https://github.com/PlusTen-AI/Deepseek-V4.1-1214-TP2) (`Engine Plus 1.0.19`)
