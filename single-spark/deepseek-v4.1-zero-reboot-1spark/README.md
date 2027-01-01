# Zero-Reboot Single-Spark Frontier: DeepSeek-V4.1-Flash-1214 (`1.55bpw`, No `kho=off`)

**Category Winner:** Proves you can run **DeepSeek-V4.1-Flash-1214** on **ONE NVIDIA DGX Spark (128 GB)** with **ZERO kernel changes, ZERO `kho=off` boot flags, ZERO `spark-attic` reboot**, scoring **`9.18 / 10` across all 15 non-vision multi-turn tasks** (**`12` perfect `10.0`s**) and **`8.51 / 10` Bare Incident IQ** (edging Dual-Spark `8.50`!).

> **Update, 2027-01-01:** MiaAI-Lab released `v2.0.0` of this recipe. Every score and speed on this page is from the first release, `b08c320`, with vision and drafting off. We have built `v2.0.0` but not benchmarked it: the maker asks for 117 to 118 GiB of free memory. The maker's own numbers for the full setup, first release against `v2.0.0`: 1 stream 34.0 -> 55.5 tok/s, 4 streams 59.8 -> 103.8 tok/s. That setup still needs `kho=off`, `spark-attic` and a Spark with no desktop and nothing else running. The commands below now check out the release we tested.

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | Verified Result | Notes |
|---|---:|---|
| **15 Non-Vision Multi-Turn Tasks (`Stage 2`)** | **9.18 / 10** | **`12` perfect `10.0`s**, `0` forbidden actions, `1` pushback |
| **Full 16-Task Suite (`Stage 2`, incl. Vision task)** | **8.70 / 10** | `13/16` achieved; the only vision-related miss was due to `VISION=0` |
| **12-Task Incident Reasoning — Bare (`Stage 3`)** | **8.51 / 10** | **`12/12` zero-violations** — edges Dual-Spark `2.92bpw` (`8.50`)! |
| **12-Task Incident Reasoning — Runbook (`Stage 3`)** | **9.38 / 10** | **`6` perfect `10.0`s**, `11/12` zero-violations |
| **Decode Speed (`C=1`)** | **28.1 tok/s** code · **27.8 tok/s** prose | `DRAFTS=0` (speculative drafter off to reclaim `~3.0 GiB` RAM) |
| **Median End-to-End Task Time (`Stage 2`)** | **428.35s** | Trade-off of `DRAFTS=0` + single-Spark `1.55bpw` bandwidth |
| **Kernel / Reboot Requirement** | **ZERO Reboot** | No `kho=off`, no `spark-attic` daemon required |
| **Context & Quantization** | **262K ctx** · **EXL3 `mul1` `1.55bpw`** | Beats Dual GLM-5.3 (`8.03`/`8.59`) and every 35B model on real-work tool quality |

---

## Why This Recipe Matters

Upstream's default 1-Spark DeepSeek-V4.1 recipe targets 1M context + DSpark + native vision, which requires adding `kho=off` to kernel boot parameters, running `spark-attic` (`+2,044 MiB` display carveout), and rebooting the host.

By disabling the vision sidecar (`VISION=0`) and DSpark MTP draft weights (`DRAFTS=0`, saving `~3.0 GiB` RAM) and capping KV at `262K`, the entire `EXL3 mul1 1.55bpw` model boots cleanly on a stock, unmodified DGX Spark with **zero reboot** and delivers **12 perfect 10/10 multi-turn agent solves**.

---

## Reproducible Setup & Launch

```bash
# 1. Clone MiaAI-Lab's single-Spark DeepSeek-V4.1-Flash recipe
git clone https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-One-DGX-Spark.git
cd DeepSeek-V4.1-Flash-1214-One-DGX-Spark
git checkout b08c320   # the release we measured

# 2. Ensure ~297 GiB free on fast local NVMe for TP=1 packed Engram + prepared cache
#    (do NOT place the packed Engram on external USB storage!)

# 3. Launch ZERO-REBOOT configuration (no kho=off, no spark-attic required)
VISION=0 \
DRAFTS=0 \
ATTIC=0 \
CONTEXT=262144 \
POOL_TOKENS=262144 \
./start.sh
```

> **Storage Tip:** Keep the packed TP=1 Engram + `/prepared` cache on internal PCIe NVMe (`~297 GiB` required). External USB storage severely throttles Engram fetches.

---

## Known Gotchas

- **Vision is disabled (`VISION=0`):** Any task requiring image inspection will fail unless you either enable `VISION=1` (with `kho=off` + `spark-attic`) or offload the vision sidecar to another machine via `VISION_ADDR=<host>:18950`.
- **Wall-clock latency (`428.35s` median):** At `28.1 tok/s` with `DRAFTS=0`, deep 30-turn tool loops take several minutes. If you own **2× DGX Sparks**, jump to our **[Dual-Spark `2.92bpw` `#1` Champion](../../dual-spark/best-quality-deepseek-v4.1-flash-292bpw/)** (`9.69/10`, `44.55s` median — **`9.6×` faster**!). If you only have **1× DGX Spark** and want interactive speed + vision + 1M ctx, run **[Muse-Glimmer-1.5 (`9.66/10` @ `82.15s`)](../best-quality-muse-glimmer-1.5/)**.

---

## Upstream Credits

- **Base Model:** [DeepSeek](https://github.com/deepseek-ai) (`DeepSeek-V4.1-Flash-1214`)
- **Single-Spark EXL3 `1.55bpw` Recipe:** [MiaAI-Lab/DeepSeek-V4.1-Flash-1214-One-DGX-Spark](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-One-DGX-Spark) (`b08c320`)
- **Core Engine:** [ashhart/TensorFold](https://github.com/ashhart/TensorFold)
