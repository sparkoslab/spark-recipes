# DGX Spark (GB10) Inference Engine Shootout — December 2026

**Core Thesis:** Single-turn `tok/s` benchmarks do **not** predict multi-turn agentic throughput or tool-calling accuracy.

We ran the exact same real-work suites — our **16-Task Multi-Turn Tool-Use & Ops Suite (`Stage 2`)** and **12-Task Incident Reasoning Suite (`Stage 3` Bare + Runbook)** — across **6 GB10 `sm_121` inference engines** (plus `llama.cpp` baseline reference) on identical 1× and 2× NVIDIA DGX Spark (GB10, 128 GB unified LPDDR5X) hardware.

---

## Head-to-Head Engine Matrix (Verified December 2026)

| Engine | Author / Upstream | Stack | Best Verified Model | Peak Single-Turn Speed | Best 16-Task Agent Score | Median Multi-Turn Time | Prefix Cache Under Speculation | Best Use Case |
|---|---|---|---|---:|---:|---:|---|---|
| **TensorFold** | `ashhart` + `MiaAI-Lab` | Zig + CUDA `sm_121` | DeepSeek-V4.1 (2×) · Muse-Glimmer-1.5 (1×) | `58.7` (DS4.1) / `52.9` (MG1.5) tok/s | **9.69 / 10** (2×) · **9.66 / 10** (1×) | **44.55s** (2×) · `82.15s` (1×) | **Yes** (Paged KV + Async Cache) | Daily driver for highest multi-turn accuracy & 1M ctx |
| **Engine Plus** | `PlusTen-AI` (`1.1.8` / `1.0.19`) | Native CUDA + Python Server | Muse-Glimmer-1.5 `--ablit` (`1.1.8`) · DS4.1 (`1.0.19`) | **162.3 tok/s** C=4 (MG1.5) · **94.2 / 128.4** (DS4.1) | **9.41 / 10** (`16/16`) · **9.96** Runbook (#1) | `92.3s` (MG1.5) · `192.4s` (DS4.1) | **Yes** (Copy Drafts + Checkpoints) | 17 GB 1M-ctx Uncensored (`1.1.8 bf16` KV) & high-C throughput |
| **nemochonk-engine** | `MiaAI-Lab` (`v1.04`) | Pure C++17 / CUDA 13 | NemoChonk-Nano-95B (Normal & Derisked) | `63.7` C=1 / `146.4` C=4 tok/s | **9.50 / 10** (`v6b`) · **9.05** (`v1.04`) | `76.6s` (Normal) · `90.9s` (Derisked) | **Yes** (`[INST]` checkpoints + COW) | Native Anthropic `/v1/messages` + 95B MoE, 0 Python |
| **REXL3** | `vcruz305` (`v0.1.5`) | Native CUDA `sm_121` | METAMUSIL-1.5 (4.38bpw + DFlash-2) | **125.0 tok/s** code / `139.2` C=4 | **9.15 / 10** (`15/16`) | `94.15s` (`83.2s` Normal) | **Yes** (Q4 KV + Tree Spec) | Ultra-fast 20 GB 30B abliterated coding + vision |
| **ALDRISE V8.3** | `osaq295` | Pure C++17 / CUDA (0 Docker/Python) | Qwen4-35B-A3B (`RadixArk NVFP4`) | **180.3 tok/s** code / `146.4` JSON | `7.77 / 10` · **8.79** Bare · **9.33** Runbook | **15.6s (#1 ALL-TIME!)** | **Yes** (`2–7 ms` warm replay) | Fastest end-to-end bare-metal coding & instant triage |
| **flux-engine** | `TheApathy` (`v1.3.7` / `v1.3.8`) | Pure Rust + CUDA/PTX | Cyber-Frost-35B (`v1.3.7`) · Muse-Glimmer-1.5 (`v1.3.8`) | **111.4 tok/s** code · **12s boot** · `29.1` MG1.5 prose | `5.61 / 10` (`v1.3.7`) · `8.79` partial (`v1.3.8`) | `81.85s` (`v1.3.7`) · `145.5s` *(7t)* | **Disabled** w/ `--dflash` (`v1.3.7`) | Fast cold boot, single-turn IQ (`8.12` Bare), single-port multi-model |
| **llama.cpp** | `ggml-org` | C/C++ + CUDA | GGUF universal fallback | Broad model coverage | Baseline reference | — | Slot KV cache | Universal compatibility when no bespoke SM121 engine exists |

---

## 4 Hard-Won Lessons Why Single-Turn `tok/s` != Agentic Performance

### 1. Prefix Caching Under Speculative Decoding Makes or Breaks 40-Turn Agents (`flux-engine v1.3.7` & `v1.3.8` vs `TensorFold`)

We tested the **exact same fine-tuned `Cyber-Frost-35B-FP8` (`v17`) weights** on both engines:

| Engine | Cold Boot | Single-Turn Code Speed | Stage 3 Bare IQ | 16-Task Agent Score | Median 16-Task Time |
|---|---:|---:|---:|---:|---:|
| **`flux-engine v1.3.7` (`--dflash`)** | **12s** (`69.8ms` TTFT) | **111.4 tok/s** (`95.2` prose) | **8.12 / 10** (`12/12`) | `5.61 / 10` (`8/16`) | `81.85s` |
| **`TensorFold`** | Longer | `53 tok/s` | `7.93 / 10` (`12/12`) | **8.22 / 10** (`13/16`) | **53.6s** |

**What happened?** On `flux-engine v1.3.7`, enabling `--dflash` disabled prefix caching. Every turn in a 20–40-turn tool loop re-prefilled the entire conversation history from scratch and suffered tool-loop drift — so the **`2.1×` faster** single-turn engine finished **`53%` slower** end-to-end and lost **`2.61` points**.

We also built and tested **`flux-engine v1.3.8` (`44cec7f`)** natively on `Muse-Glimmer-1.5-30B-NVFP4` (`bf16` KV + DFlash-2): prose speed jumped to **`29.1 tok/s`** (beating TensorFold's `26.7 tok/s`), single-port multi-model hosting worked cleanly, and partial Stage 2 (`7/16` tasks before yielding the GPU) hit **`8.79/10`** (`5` perfect `10.0`s, `0` forbidden). However, 40-turn tool loops still ran `421s–851s` without prefix caching vs TensorFold's `82.15s` median. Huge respect to `TheApathy` for `flux-engine`'s Rust+CUDA engineering, 12s cold boot, and formal verification — once active prefix caching under speculative decoding lands, we will re-benchmark immediately.

---

### 2. KV Cache Precision Matters in Long Multi-Turn Tool Chains (`Engine Plus 1.1.8` vs `1.1.11` vs `1.1.12`)

On identical 17 GB `Muse-Glimmer-1.5-30B-NVFP4` + `--ablit` weights:
- **`1.1.8` (`bf16` KV):** **`9.41 / 10`** (`16/16` 100% pass, `92.3s` med) + **`9.96 / 10` Runbook** (`#1` all-time)
- **`1.1.11` (`fp8` KV default, `f9692c6`):** `8.92 / 10` (`15/16`, `86.85s` med) — `5.4s` faster, `-0.49` pts
- **`1.1.12` (`bf16` KV + `slots=8` default, `ce0162c`):** `8.88 / 10` (`15/16`, `138.85s` med) — slower median and missed 1 ops task

Always verify full multi-turn trajectories when an engine changes default KV dtype or slot count!

---

### 3. Storage Placement Can Create a `17×` Throughput Cliff (`NVMe` vs `USB` Engram on Dual Spark)

On `Engine Plus 1.0.19` (`DeepSeek-V4.1-Flash-1214 2.8bpw`, 2× GB10):
- **External USB Engram:** `5.5 tok/s` + CUDA `Xid 43` crashes
- **Internal PCIe NVMe Engram (both nodes):** **`94.2 tok/s` (`C=1`) / `128.4 tok/s` (`C=4`)** (`--ablit`) and **`64.0 / 118.3 tok/s`** (Normal) — **ZERO Xids** across 32 consecutive multi-turn agentic tasks.
- Even on NVMe, compare the **engine trade-off**: Engine Plus `--ablit` wins raw decode (`94.2 / 128.4 tok/s`), while TensorFold `v1.6.1` (`2.92bpw`) wins 16-task tool quality (**`9.69/10` vs `7.76/10`**) and wall time (**`44.55s` vs `192.4s`**).

---

### 4. Bare-Metal C++17 Eliminates Framework Latency (`ALDRISE V8.3` & `nemochonk-engine v1.04`)

When prefix caching **is** active on bare-metal C++17/CUDA:
- **ALDRISE V8.3 (`Qwen4-35B-A3B`):** `2–7 ms` warm prefix replay + `180.3 tok/s` code delivered a **`15.6s` median** across all 16 multi-turn tasks (**`4.4×` faster** than TensorFold Qwen4 `69.3s`) while **beating TensorFold on Stage 3** (`8.79` vs `8.47` Bare; `9.33` vs `8.67` Runbook).
- **nemochonk-engine `v1.04` (`NemoChonk-Nano-95B`):** Adding `NC_LONG_COPY=7`, `[INST]` prefix checkpoints, and a fused MoE router dropped Stage 2 median time by **`23.4%`** (`100.0s → 76.6s`) on Normal and **`10.6%`** (`101.7s → 90.9s`) on Derisked while adding native Anthropic `/v1/messages`.

---

## Upstream Credits

Huge thanks to every engine author whose work powers the GB10 ecosystem:
- [ashhart/TensorFold](https://github.com/ashhart/TensorFold) & [MiaAI-Lab](https://github.com/MiaAI-Lab)
- [PlusTen-AI](https://github.com/PlusTen-AI) (`Engine Plus`)
- `vcruz305` / [REXL3](https://github.com/REXL3/REXL3)
- `osaq295` / [ALDRISE (`aldrise-qwen4-spark`)](https://github.com/Aldrise/aldrise-qwen4-spark)
- [TheApathy/flux-engine](https://github.com/TheApathy/flux-engine)
- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
