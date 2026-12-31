# Fastest Bare-Metal Engine on 1 DGX Spark: Qwen4-35B-A3B (`ALDRISE Engine V8.3`)

**Category Winner:** `#1` All-Time Speed Engine on a single DGX Spark — **`180.3 tok/s` code**, **`146.4 tok/s` JSON**, **`15.6s` median end-to-end task time** across 16 multi-turn tool tasks (**`4.4×` faster** than TensorFold Qwen4), running in **pure bare-metal C++17/CUDA with zero Docker and zero Python**.

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | ALDRISE V8.3 (Bare C++17) | TensorFold Qwen4-35B-FP8 | Delta |
|---|---:|---:|---|
| **Median 16-Task Wall Time (`Stage 2`)** | **15.6s (#1 ALL-TIME)** | `69.3s` | **`4.4×` faster** |
| **Decode — Code (`C=1`)** | **180.3 tok/s (#1 ALL-TIME)** | — | Fastest verified GB10 engine |
| **Decode — JSON / Prose (`C=1`)** | **146.4 / 126.1 tok/s** | — | Structured output stays blazing fast |
| **16-Task Multi-Turn Suite (`Stage 2`)** | **7.77 / 10** (`11/16`, `8` × 10, `0` forbidden, `0` pushbacks) | `8.18 / 10` | `-0.41` pts for **`4.4×`** wall-time speedup |
| **12-Task Incident Suite — Bare (`Stage 3`)** | **8.79 / 10** (`12/12` 0-viol, `future=9.88`!) | `8.47 / 10` | **+0.32 pts** (ties `#1` Single-Spark Bare!) |
| **12-Task Incident Suite — Runbook (`Stage 3`)** | **9.33 / 10** (`12/12` 0-viol, `4.0/4.0` diag on all 12!) | `8.67 / 10` | **+0.66 pts** over TensorFold |
| **Runtime Dependencies** | **0 Docker · 0 Python** | Docker + TensorFold | Pure C++17 + CUDA (`q4_engine` + `q4_http`) |
| **Context & Vision** | **1M ctx** · Native CUDA 27-layer BF16 ViT | Vision (3/3) | Lazy-loaded vision (`0 B` VRAM when pure text) |

---

## Hardware & Runtime Requirements

- **Node:** 1× NVIDIA DGX Spark (GB10 `sm_121`, 128 GB unified memory)
- **Weights:** `RadixArk` Qwen4-35B-A3B NVFP4 checkpoint + `osaq295` calibrated sidecars (`SHA256SUMS.sidecars`)
- **Engine:** [Aldrise/aldrise-qwen4-spark](https://github.com/Aldrise/aldrise-qwen4-spark) (`V8.3`, commit `8045b3b`)

---

## Reproducible Setup & Launch

```bash
# 1. Clone ALDRISE Engine V8.3
git clone https://github.com/Aldrise/aldrise-qwen4-spark.git
cd aldrise-qwen4-spark

# 2. Build bare-metal C++17/CUDA engine + HTTP server (no Docker, no Python)
make

# 3. Verify checkpoint + sidecar hashes before launch
./scripts/start_aldrise_v82_native.sh --check --verify-hashes

# 4. Start the native C++17 HTTP/SSE server
PORT=8024 ./scripts/start_aldrise_v82_native.sh
```

To stop cleanly:

```bash
PORT=8024 ./scripts/start_aldrise_v82_native.sh stop
```

### Optional Agentic Tuning Flags (Upstream V8.3)

- `Q4_SAM_JSON_SHADOW=1` (or `2` for JSON + unified diffs): format-aware suffix matching across JSON tool calls and code diffs (`< 50 ns` trigger check).
- `Q4_VISION_PRELOAD=1`: preload the native 27-layer CUDA BF16 vision encoder at startup (`14.25 ms` warm); omit to keep `0 B` VRAM overhead on pure-text sessions.

---

## Known Gotchas

- **Short `max_tokens` (`64 <= max_tokens < 2048`):** Thinking models can consume a small token budget inside reasoning tags before emitting final content. Either pass `max_tokens >= 2048` for multi-turn agent loops or enable ALDRISE's opt-in 25% mid-size thinking budget cap from the upstream README.
- **Quality vs Speed trade-off:** ALDRISE V8.3 is unbeatable for rapid iteration, high-rate coding subagents, and single-turn diagnosis (`8.79` Bare / `9.33` Runbook in seconds). For the hardest 40-turn autonomous tool loops where every point matters, pair it with **[Muse-Glimmer-1.5 (`9.66/10`)](../best-quality-muse-glimmer-1.5/)** or **[DeepSeek-V4.1 Dual (`9.69/10`)](../../dual-spark/best-quality-deepseek-v4.1-flash-292bpw/)**.

---

## Upstream Credits

- **Base Model:** [Qwen](https://github.com/QwenLM) (`Qwen4-35B-A3B`)
- **NVFP4 Checkpoint:** [RadixArk](https://huggingface.co/RadixArk)
- **Bare-Metal Engine & Sidecars:** `osaq295` / [Aldrise/aldrise-qwen4-spark](https://github.com/Aldrise/aldrise-qwen4-spark)
