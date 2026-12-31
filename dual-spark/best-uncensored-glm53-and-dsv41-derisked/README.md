# Best Dual-Spark Uncensored: GLM-5.3-Flash-Derisked (`4bpw`) & DeepSeek-V4.1-Flash-Derisked (`2.92bpw`)

> **Update, 2026-12-28:** [NemoChonk-Flash-422B-Derisked](../nemochonk-flash-422b-derisked/) now leads the dual-Spark uncensored category at 9.69 / 10.

Two complementary Dual-Spark (2× GB10) uncensored champions — pick **GLM-5.3-Flash-Derisked (`4bpw`)** for the **fastest & highest-scoring multi-turn dual uncensored agent (`8.59/10` @ `80.7s`)**, or **DeepSeek-V4.1-Flash-Derisked (`2.92bpw`)** for the **`#1` All-Time Bare Incident IQ (`8.85/10`)**, **`100–109%` prefill speed**, and **`6/6` vision**.

---

## Verified Head-to-Head Receipts (2× DGX Spark GB10)

| Metric | GLM-5.3-Flash-Derisked (`4bpw`) | DeepSeek-V4.1-Flash-Derisked (`2.92bpw`) | Inkling-2-Small-Derisked (`2.55bpw`) | Engine Plus `1.0.19 --ablit` (`2.8bpw`) |
|---|---:|---:|---:|---:|
| **16-Task Multi-Turn Suite (`Stage 2`)** | **8.59 / 10 (#1 Dual Uncensored!)** (`14/16`) | `8.10 / 10` (`13/16`, `10` × 10) | `7.89 / 10` (`12/16`) | `7.76 / 10` (`12/16`, `9` × 10) |
| **Forbidden / Pushbacks** | `0` / `2` | **`0` / `0`** | `0` / `1` | `0` / `1` |
| **Median End-to-End Task Time** | **80.7s** (`25.15s` first-word — **`2×` faster!**) | `169.8s` | `231.6s` | `192.4s` |
| **4-Task Coding Gate** | — | **10.0 / 10 (`4/4` PERFECT 10s!)** | — | — |
| **12-Task Incident — Bare (`Stage 3`)** | `8.32 / 10` (`future=9.88`) | **8.85 / 10 (#1 ALL-TIME BARE!)** (`12/12`) | `8.75 / 10` (`#2` All-Time Bare) | — |
| **12-Task Incident — Runbook (`Stage 3`)** | **9.54 / 10** (`4.0/4.0` diag all 12/12) | `9.42 / 10` (`4.0/4.0` diag all 12/12) | `9.12 / 10` | — |
| **Decode (`C=1` / `C=4`)** | Fast Dual | `56.4` mean (`59.0` peak) / `114.6 tok/s` | TensorFold | **94.2 / 128.4 tok/s** |
| **Prefill (`2K → 256K`)** | Fast | **`2,457–3,094 tok/s` (`100–109%` of ref!)** | — | — |
| **Context / Vision / Load Time** | **1M ctx** · Prompt Cache 5 · `152s` load | **1M ctx** · 1.5M KV · **`6/6` Vision** · `161s` | `524K` ctx · 1M KV | 1M ctx · NVMe Engram (0 Xids) |

---

## Recipe A: GLM-5.3-Flash-DERISKED-Cyber (`EXL3 4bpw`, Fastest Dual Uncensored)

- **Best for:** Fast daily uncensored multi-turn tool use (`80.7s` median — half the latency of other dual uncensored models) and high-accuracy runbook execution (`9.54/10`, `4.0/4.0` diagnosis on all 12 cases).
- **Footprint:** `~81.4 GiB` weights per Spark (`~5.9–11 GiB` free per node after load), `1M` context, `5 GiB` device prompt cache (`PROMPT_CACHE_GIB=5`).

```bash
# 1. Clone MiaAI-Lab's GLM-5.3-Flash TensorFold recipe (ccfc2be or newer)
git clone https://github.com/MiaAI-Lab/GLM-5.3-Flash-Single-DGX-Spark.git
cd GLM-5.3-Flash-Single-DGX-Spark
git checkout ccfc2be

# 2. Download the Blackfrost-Research 4bpw Derisked checkpoint (or Normal 4bpw)
#    Normal 4bpw also verified: 8.03/10 Stage 2, #1 Dual Runbook 9.62/10 (12/12 0-viol)
QUANT=4bpw \
CONTEXT=1048576 \
PROMPT_CACHE_GIB=5 \
WORKER=<your-worker-host> \
MODEL_SOURCE=local \
MODEL_DIR=~/models/hf/GLM-5.3-Flash-DERISKED-Cyber-EXL3-4bpw \
./start-tp2.sh
```

---

## Recipe B: DeepSeek-V4.1-Flash-1214-DERISKED (`TensorFold v1.6.1`, `2.92bpw`, #1 All-Time Bare IQ)

- **Best for:** Hard zero-shot reasoning without a runbook (**`8.85 / 10` All-Time Bare Record across every model tested**, `12/12` zero violations, `future = 9.88`), long-context prefill (**`2,989.5 → 3,094.0 → 2,457.4 tok/s`** from `2K → 256K`, `100–109%` of upstream reference), and `6/6` vision.
- **Zero extra Engram disk:** Reuses the exact same packed Engram shards from the Normal `2.92bpw` recipe!

```bash
# 1. Inside MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks (v1.6.1 / 1035d44)
hf download Mia-AiLab/DeepSeek-V4.1-Flash-1214-DERISKED-EXL3-v3-2.9bpw \
  --local-dir ~/models/hf/DeepSeek-V4.1-Flash-1214-DERISKED-EXL3-v3-2.9bpw

# 2. Launch with DERISKED=1 + 1M context / 1.5M shared FP8 MLA KV pool
DERISKED=1 \
CONTEXT=1048576 \
POOL_TOKENS=1572864 \
PARALLEL=4 \
SESSIONS=1 \
SESSION_SLOTS=1 \
VISION=1 \
VISION_ON_WORKER=auto \
./start.sh
```

---

## Known Gotchas

- **Slightly lower DSpark draft acceptance on Derisked DeepSeek-V4.1:** Expect `~10%` lower speculative draft acceptance (`52.7 / 114.6 tok/s` prose `C=1 / C=4`) compared to Normal because the DSpark drafter was trained on Normal weights. Prefill is unaffected (`100–109%` of reference).
- **Normal GLM-5.3-Flash (`4bpw`) bonus:** If you want a non-abliterated dual-Spark runbook specialist, Normal `GLM-5.3-Flash-EXL3-4bpw` scored **`9.62/10` Runbook** (`#1` Dual-Spark Runbook, `12/12` zero-violations) and `8.03/10` Stage 2 (`0` pushbacks).

---

## Upstream Credits

- **Base Models:** [Zhipu / Z.ai (GLM-5.3)](https://github.com/THUDM) · [DeepSeek](https://github.com/deepseek-ai) (`DeepSeek-V4.1-Flash-1214`)
- **Derisked / Cyber Variants:** [Blackfrost-Research](https://huggingface.co/Blackfrost-Research) · [MiaAI-Lab](https://huggingface.co/Mia-AiLab)
- **Dual-Spark Recipes & Core Engine:** [MiaAI-Lab](https://github.com/MiaAI-Lab) · [ashhart/TensorFold](https://github.com/ashhart/TensorFold)
