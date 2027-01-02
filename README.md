# Spark OS Lab — Local-First Personal AI Harness: Recipes & Benchmarks

[![License: free for personal use](https://img.shields.io/badge/license-PolyForm_Noncommercial_1.0.0-blue)](LICENSE) [![Commercial use: paid license](https://img.shields.io/badge/commercial_use-paid_license-orange)](COMMERCIAL_LICENSE.md)

**Clean, approachable, user-friendly local AI for everyone** — from the **16 GB or 32 GB Mac** already on your desk to **1× and 2× NVIDIA DGX Sparks (GB10)** bringing a frontier Claude/Neon-class experience home or to your business.

We are builders learning right alongside the community and sharing what actually works, what breaks, and every reproducible recipe, free for personal use — with full credit to every upstream model creator, quantizer, and inference engine author.

- **Interactive Leaderboard & Lab Hub:** [sparkoslab.github.io](https://sparkoslab.github.io)
- **NEW — Build Your Own Spark OS (Step-by-Step Guide):** [build-your-own-spark-os/README.md](build-your-own-spark-os/) *(From 5-minute phone control with `tmux` + Termius + Tailscale to one unified app for Claude, Gemini, Grok, ChatGPT & local `$0/mo` models)*
- **Everyday Macs (16 GB & 24–32 GB Apple Silicon):** [mac-everyday/README.md](mac-everyday/) *(Firsthand Mac benchmark pass in progress — we only publish numbers we measure ourselves)*
- **Spark OS Harness & Real-World UX Guide:** [harness-ux/README.md](harness-ux/) *(The model is the engine; the harness is the car — auto memory management, tool loop guards & plain-English UX picks)*
- **Run Our Benchmark on Your Mac, GPU, or Spark:** [sparkoslab/spark-agent-bench](https://github.com/sparkoslab/spark-agent-bench)
- **Daily Lab Drops:** [X (@sparkoslab)](https://x.com/sparkoslab) · [YouTube (@SparkOSLab)](https://www.youtube.com/@SparkOSLab) · [Instagram](https://www.instagram.com/sparkoslab/) · [TikTok](https://www.tiktok.com/@sparkoslab) · [Facebook](https://www.facebook.com/SparkOSLab)

---

## Quickstart: test your own local model in three commands

No packages to install (Python 3.9+ and git):

```bash
git clone https://github.com/sparkoslab/spark-agent-bench
cd spark-agent-bench
python3 spark_agent_bench.py --self-test
```

Then run `python3 spark_agent_bench.py --url localhost:8000` against your own local server. Want the full 16-app local AI & homelab suite? Try [Spark OS](https://github.com/sparkoslab/spark-os) (`python3 -m spark_os serve --demo`).

---

## Why This Repo Exists

Single-prompt `tok/s` screenshots hide the failure modes that break local LLMs during real 20-to-40-turn coding and operations work: JSON tool-call drift, disabled prefix caching, context forgetting, and infinite retry loops.

Every model and engine in this repository is benchmarked on the **exact same test suites** on our 2× DGX Spark (GB10) cluster:
1. **16-Task Multi-Turn Tool-Use & Ops Suite (`Stage 2`):** Real sandboxed file, shell, and tool execution across 16 multi-turn tasks (`0–10` rubric, zero fake-tool prompts, strict zero-forbidden-action enforcement).
2. **12-Task Incident Reasoning Suite (`Stage 3`):** Measured both **Bare** (no runbook) and **Runbook-Guided** (`0–10` rubric, diagnosis accuracy + policy compliance).
3. **Hardware & Serving Telemetry:** Cold/warm single-stream (`C=1`) and concurrent (`C=4`) decode `tok/s`, prefill throughput, RAM headroom, boot time, vision verification, and honest crash/OOM caveats.

---

## Category Winners (Verified December 2026)

| Category | Winner | Verified Score | Speed / Footprint | Recipe |
|---|---|---:|---|---|
| **#1 Overall (Dual Spark)** | **DeepSeek-V4.1-Flash-1214** (`TensorFold v1.6.1`, EXL3 `2.92bpw`) | **9.69 / 10** (`16/16` pass) | `44.55s` med · `56 / 120.3 tok/s` · 1M ctx | [Open Recipe →](dual-spark/best-quality-deepseek-v4.1-flash-292bpw/) |
| **#1 Single Spark (Best Quality)** | **Muse-Glimmer-1.5-30B-NVFP4** (`TensorFold`, Normal) | **9.66 / 10** (`13` perfect 10s) | `82.15s` med · **17 GB** · 1M ctx + Vision | [Open Recipe →](single-spark/best-quality-muse-glimmer-1.5/) |
| **#1 Single Spark Uncensored + Runbook Record** | **Muse-Glimmer-1.5-30B** (`Engine Plus 1.1.8 --ablit`) | **9.41 / 10** (`16/16`) · **9.96 / 10** Runbook (#1) | `92.3s` med · **162.3 tok/s C=4** · 17 GB | [Open Recipe →](single-spark/best-uncensored-muse-glimmer-plus-118/) |
| **#1 Single Spark 95B + Native `/v1/messages`** | **NemoChonk-Nano-95B-A7B** (`nemochonk-engine v1.04`, MXFP8) | **9.05 / 10** (`v1.04`) · `9.56` (`v1.00`) | `76.6s` med · `63 / 143 tok/s` · Anthropic API | [Open Recipe →](single-spark/best-quality-nemochonk-nano-95b-v104/) |
| **#1 Single Spark 95B Uncensored** | **NemoChonk-Nano-95B-A7B-Derisked** (`v1.04`, MXFP8) | **9.50 / 10** (`v6b`) · `8.87` (`v5`) | `90.9s` med · `63.7 / 146.4 tok/s` · Vision | [Open Recipe →](single-spark/best-uncensored-nemochonk-nano-derisked-v104/) |
| **#1 Fastest Bare-Metal Engine** | **Qwen4-35B-A3B** (`ALDRISE Engine V8.3`, C++17) | **7.77 / 10** · `8.79` Bare · `9.33` Runbook | **15.6s med (#1)** · **180.3 tok/s (#1)** · 0 Docker/Python | [Open Recipe →](single-spark/fastest-aldrise-v8-qwen4-35b/) |
| **#1 Fastest 30B Abliterated** | **METAMUSIL-1.5** (`REXL3 v0.1.5`, 4.38bpw + DFlash-2) | **9.15 / 10** (`15/16`) · `9.62` Runbook | `94.15s` med · **125.0 tok/s code** · 20 GB | [Open Recipe →](single-spark/fastest-rexl3-metamusk-30b/) |
| **#1 Single-Spark Frontier (Zero Reboot)** | **DeepSeek-V4.1-Flash-1214** (`EXL3 1.55bpw`, `VISION=0 DRAFTS=0`) | **9.18 / 10** (15 non-vision tasks) · `12` perfect 10s | `28.1 tok/s` · 262K ctx · No `kho=off` reboot | [Open Recipe →](single-spark/deepseek-v4.1-zero-reboot-1spark/) |
| **#1 Dual-Spark Uncensored (ties #1 overall score)** | **NemoChonk-Flash-422B-A24B-Derisked** (`NemoChonk-Engine 8300e53`, FITQ2 `3.5bpw`) | **9.69 / 10** (`16/16` pass, `13` perfect 10s) | `90.0s` med · `46.4 / 72.1 / 103.3 tok/s` (C=1/2/4) · 1M ctx + Vision | [Open Recipe →](dual-spark/nemochonk-flash-422b-derisked/) |
| **Dual-Spark Uncensored Runners-Up** | **GLM-5.3-Flash-Derisked (`4bpw`)** & **DS-V4.1-Derisked (`2.92bpw`)** | **8.59 / 10** (`80.7s`) & **8.10 / 10** (`8.85` Bare #1) | 2× Spark · 1M ctx · `100–109%` prefill | [Open Recipe →](dual-spark/best-uncensored-glm53-and-dsv41-derisked/) |
| **Largest Model We Have Run (not a winner)** | **GLM-5.4** (754B, `ExpertAtlas` + DFlash-2, EXL3 `2.25bpw`) | **6.71 / 10** (`10/16` pass, `5` perfect 10s) | `1043.3s` med · `27.5–31.1 / 37.9 / 41.7 / 45.9 tok/s` (C=1/2/4/8) · 36K ctx | [Read the Receipt →](dual-spark/glm-5.4-exl3-225bpw/) |
| **Local LoRA Notes (wins and regressions)** | **Qwen3.8-27B-Uncensored** (`vLLM v0.36.0`, FP8 + MTP-3) | **8.40 / 10** best round · stock `7.68` · worst round `6.55` | `181.8s` med · `14.8 tok/s` · 65K ctx + Vision | [Read Notes →](single-spark/qwen38-27b-uncensored-lora-notes/) |
| **Engine Shootout (Dec 2026)** | **TensorFold vs Engine Plus vs REXL3 vs ALDRISE vs flux-engine** | Full head-to-head analysis | Why 1-turn `tok/s` != multi-turn throughput | [Read Shootout →](engines/shootout-2026-12/) |

---

## Full Verified Leaderboard (December 2026 — 1× & 2× DGX Spark GB10)

### Single-Spark (1× GB10, 128 GB Unified Memory)

| Model & Engine | Variant | 16-Task Agent (`Stage 2`) | Incident Bare / Runbook (`Stage 3`) | Median Time | Decode (`C=1` / `C=4`) | Footprint & Context | Recipe |
|---|---|---:|---:|---:|---:|---|---|
| **Muse-Glimmer-1.5-30B-NVFP4** (`TensorFold`) | Normal | **9.66 / 10** (`15/16`, `13` × 10) | `8.33` / **9.92** | `82.15s` | `46.0` code / `26.7` prose | **17 GB** · 1M ctx · Vision (3/3) | [Recipe](single-spark/best-quality-muse-glimmer-1.5/) |
| **Muse-Glimmer-1.5-30B** (`Engine Plus 1.1.8 --ablit`) | Uncensored (`bf16` KV) | **9.41 / 10** (**`16/16`**, `11` × 10) | `8.31` / **9.96 (#1)** | `92.3s` | `47.1` / **162.3 tok/s** | **17 GB** · 1M ctx · 8 slots · Vision | [Recipe](single-spark/best-uncensored-muse-glimmer-plus-118/) |
| **NemoChonk-Nano-95B-A7B-Derisked** (`v1.04`) | Uncensored (MXFP8) | **9.50 / 10** (`v6b`) · `8.87` (`v5`) | `8.10` / `9.04` | `90.9s` | `63.7` / `146.4 tok/s` | 1× Spark · 512K ctx · `/v1/messages` | [Recipe](single-spark/best-uncensored-nemochonk-nano-derisked-v104/) |
| **METAMUSIL-1.5** (`REXL3 v0.1.5` + DFlash-2) | Abliterated (4.38bpw) | **9.15 / 10** (`15/16`, `10` × 10) | `8.35` / `9.62` | `94.15s` | **125.0** code / `139.2` C=4 | 20 GB · 262K Q4 KV · Vision (3/3) | [Recipe](single-spark/fastest-rexl3-metamusk-30b/) |
| **NemoChonk-Nano-95B-A7B** (`v1.04`) | Normal (MXFP8) | **9.05 / 10** (`v1.04`) · `9.56` (`v1.00`) | **8.72** / `9.38` | `76.6s` | `63.0` / `143.3 tok/s` | 1× Spark · 512K ctx · `/v1/messages` | [Recipe](single-spark/best-quality-nemochonk-nano-95b-v104/) |
| **Muse-Glimmer-1.5-30B-DERISKED** (`TensorFold`) | Uncensored (NVFP4) | `9.01 / 10` (`15/16`, `11` × 10) | `8.18` / `9.50` | `310.3s` | DFlash-2 | 24 GB · 1M ctx · Vision (3/3) | [Compare](single-spark/best-uncensored-muse-glimmer-plus-118/) |
| **Muse-Glimmer-1.5-30B** (`Engine Plus 1.1.11 --ablit`) | Uncensored (`fp8` KV) | `8.92 / 10` (`15/16`, `11` × 10) | — | `86.85s` | Fast | 17 GB · 1M ctx · `fp8` KV default | [Compare](single-spark/best-uncensored-muse-glimmer-plus-118/) |
| **Muse-Glimmer-1.5-30B** (`Engine Plus 1.1.12 --ablit`) | Uncensored (`bf16`, 8 slots) | `8.88 / 10` (`15/16`, `12` × 10) | — | `138.85s` | Fast | 17 GB · 1M ctx · `ce0162c` | [Compare](single-spark/best-uncensored-muse-glimmer-plus-118/) |
| **DeepSeek-V4.1-Flash-1214** (`TensorFold 1.55bpw`) | Normal (Zero Reboot) | `8.70 / 10` (**`9.18`** on 15 text tasks) | `8.51` / `9.38` | `428.35s` | `28.1` code / `27.8` prose | 1× Spark · 262K ctx · No `kho=off` | [Recipe](single-spark/deepseek-v4.1-zero-reboot-1spark/) |
| **Qwen3.8-27B-Uncensored** (`vLLM v0.36.0`, merged local LoRA `v21`) | Locally Tuned Uncensored | `8.40 / 10` (`15/16`, `9` × 10, stock `7.68`) | — | `181.8s` | `14.8` suite average | 1× Spark · 65K ctx · Vision on | [Notes](single-spark/qwen38-27b-uncensored-lora-notes/) |
| **Muse-Glimmer-1.5-30B** (`REXL3 v0.1.5` Normal) | Normal + DFlash-2 | `8.40 / 10` (`14/16`, `9` × 10) | `8.51` / **9.88** | `83.2s` | `90.0` code / `55.3` med | 20 GB · 262K Q4 KV · Vision (3/3) | [Recipe](single-spark/fastest-rexl3-metamusk-30b/) |
| **Cyber-Frost-35B-FP8** (`TensorFold`, BF16-LoRA `v17`) | Locally Tuned Uncensored | `8.22 / 10` (`13/16`, `+0.24` vs stock) | `7.93` / `9.25` | `53.6s` | `53 tok/s` | 1× Spark · 512K ctx · Vision (3/3) | [Shootout](engines/shootout-2026-12/) |
| **Qwen4-35B-A3B-FP8** (`TensorFold`) | Normal | `8.18 / 10` (`9` × 10) | `8.47` / `8.67` | `69.3s` | Stock FP8 | 1× Spark · Vision (3/3) | [Compare](single-spark/fastest-aldrise-v8-qwen4-35b/) |
| **Cyber-Frost-35B-FP8** (`TensorFold`, Stock) | Uncensored | `7.98 / 10` (`v5`) | `8.46` / `9.21` | `57.6s` | Stock FP8 | 1× Spark · Vision (3/3) | [Shootout](engines/shootout-2026-12/) |
| **GLM-5.3-Flash-2.5bpw** (`TensorFold EXL3`) | Normal | `7.95 / 10` (`12/16`, `11` × 10) | `8.30` / `9.25` | `314.5s` | DFlash-2 | 100.4 GiB · 786K ctx | — |
| **Qwen4-35B-A3B** (`ALDRISE Engine V8.3`) | Normal (Bare C++17) | `7.77 / 10` (`11/16`, `8` × 10) | **8.79** / `9.33` | **15.6s (#1)** | **180.3** code / `146.4` JSON | 0 Docker · 0 Python · 1M ctx · CUDA Vision | [Recipe](single-spark/fastest-aldrise-v8-qwen4-35b/) |
| **Inkling-2-Mini-Derisked** (`TensorFold`, `dpo_v13`) | Locally Tuned Uncensored | `7.36 / 10` (`12/16`) | `7.88` / `9.67` | `91.9s` | TensorFold | 1× Spark · Vision (3/3) | — |
| **Nemotron-3.5-Super-VL** (`REXL3 3.85bpw`) | Normal | `7.21 / 10` (`11/16`) | — | `129.4s` | `44.0` / `66.3 tok/s` | 1× Spark · 1M ctx · 16 slots | — |
| **GLM-5.3-Flash-2.33bpw** (`TensorFold Derisked`) | Uncensored | `6.80 / 10` (`10/16`) | `7.89` / `9.21` | `124.2s` | `53.8 tok/s` | 97.1 GiB · 786K ctx + Vision | — |
| **Nemotron-3.5-Bolt-74B-24GB** (`IQ2_XXS+NVFP4`) | Normal | `6.34 / 10` | — | `116.2s` | `85.0 tok/s` | 24 GB · FP8 KV · Vision (3/3) | — |
| **Cyber-Frost-35B-FP8** (`flux-engine v1.3.7 --dflash`) | Same `v17` Weights | `5.61 / 10` (`8/16`, no prefix cache) | `8.12` / `9.00` | `81.85s` | `111.4` code / `95.2` prose | **12s cold boot** · `69.8ms` TTFT | [Shootout](engines/shootout-2026-12/) |
| **Muse-Glimmer-1.5-30B** (`flux-engine v1.3.8`) | Native Rust+CUDA | `8.79 / 10` *(partial 7/16)* | — | `145.5s` *(7t)* | `40.2` code / **`29.1` prose** | 17 GB NVFP4 · Single-port multi-model | [Shootout](engines/shootout-2026-12/) |

### Dual-Spark (2× GB10, 256 GB Unified Memory over 200 GbE RoCEv2)

| Model & Engine | Variant | 16-Task Agent (`Stage 2`) | Incident Bare / Runbook (`Stage 3`) | Median Time | Decode (`C=1` / `C=4`) | Footprint & Context | Recipe |
|---|---|---:|---:|---:|---:|---|---|
| **DeepSeek-V4.1-Flash-1214** (`TensorFold v1.6.1`, `2.92bpw`) | Normal | **9.69 / 10 (tied #1, fastest)** (`16/16`) | `8.50` / `9.46` | **44.55s** | `55–58.7` / **120.3 tok/s** | 2× Spark · 1M ctx · 1.5M KV · ~6 GB free/node | [Recipe](dual-spark/best-quality-deepseek-v4.1-flash-292bpw/) |
| **NemoChonk-Flash-422B-A24B-Derisked** (`NemoChonk-Engine 8300e53`, FITQ2 `3.5bpw`) | Uncensored | **9.69 / 10 (tied #1)** (`16/16`, `13` × 10) | — | `90.0s` | `46.4` / `103.3 tok/s` | 2× Spark · 1M ctx · 1.64M KV · Vision · ~6 GB free/node | [Recipe](dual-spark/nemochonk-flash-422b-derisked/) |
| **Inkling-2-Small** (`TensorFold v1.2`, `2.55bpw`) | Normal | `8.80 / 10` (`14/16`) | `8.40` / `9.08` | `99.15s` | TensorFold | 2× Spark | — |
| **GLM-5.3-Flash-Derisked** (`TensorFold 4bpw`) | Uncensored | **8.59 / 10** (`14/16`) | `8.32` / `9.54` | **80.7s** | Fast Dual (`25.15s` TTFT-word) | 2× Spark · 1M ctx · Prompt Cache 5 | [Recipe](dual-spark/best-uncensored-glm53-and-dsv41-derisked/) |
| **DeepSeek-V4.1-Flash-1214-DERISKED** (`TensorFold v1.6.1`, `2.92bpw`) | Uncensored | `8.10 / 10` (`13/16`, `10` × 10) | **8.85 (#1 ALL-TIME)** / `9.42` | `169.8s` | `56.4–59.0` / `114.6 tok/s` | 2× Spark · 1M ctx · `100–109%` prefill · 6/6 Vision | [Recipe](dual-spark/best-uncensored-glm53-and-dsv41-derisked/) |
| **GLM-5.3-Flash** (`TensorFold 4bpw`) | Normal | `8.03 / 10` (`13/16`, `10` × 10) | `8.12` / **9.62** | `162.1s` | TensorFold | 2× Spark · 1M ctx · Prompt Cache 5 | [Recipe](dual-spark/best-uncensored-glm53-and-dsv41-derisked/) |
| **Inkling-2-Small-DERISKED** (`TensorFold v1.2`, `2.55bpw`) | Uncensored | `7.89 / 10` (`12/16`) | `8.75` / `9.12` | `231.6s` | TensorFold | 2× Spark · 524K ctx · 1M KV pool | — |
| **DeepSeek-V4.1-Flash-1214** (`Engine Plus 1.0.19 --ablit`, `2.8bpw`) | Uncensored (NVMe Engram) | `7.76 / 10` (`12/16`, `9` × 10) | — | `192.4s` | **94.2** / **128.4 tok/s** | 2× Spark · 190 GB PCIe NVMe Engram · 0 Xids | [Shootout](engines/shootout-2026-12/) |
| **DeepSeek-V4.1-Flash-1214** (`Engine Plus 1.0.19`, `2.8bpw`) | Normal (NVMe Engram) | `7.38 / 10` (`12/16`, `8` × 10) | — | `156.8s` | `64.0` / `118.3 tok/s` | 2× Spark · 190 GB PCIe NVMe Engram · 0 Xids | [Shootout](engines/shootout-2026-12/) |
| **GLM-5.4-EXL3-2.25bpw** (`ExpertAtlas` + DFlash-2, `MODE=multi`, by `cfkydev`) | Normal (754B) | `6.71 / 10` (`10/16`, `5` × 10) | `8.53` / — *(earlier `MODE=c1` run)* | `1043.3s` | `27.5–31.1` / `41.7 tok/s` (`45.9` C=8) | 2× Spark (`199G + 3.6G`) · 36K ctx · Text only · ~3 GiB free/node | [Recipe](dual-spark/glm-5.4-exl3-225bpw/) |

---

## Engine Comparison Matrix (GB10 `sm_121`)

| Engine | Language / Runtime | Best Verified Model | Peak Single-Turn Speed | Best 16-Task Agent Score | Multi-Turn Prefix Cache | Standout Strength | Honest Caveat |
|---|---|---|---|---:|---|---|---|
| **TensorFold** (`ashhart` + `MiaAI-Lab`) | Zig + CUDA `sm_121` | `DeepSeek-V4.1-Flash` (Dual) · `Muse-Glimmer-1.5` (Single) | `58.7` (DS4.1) / `52.9` (MG1.5) tok/s | **9.69 / 10** (Dual) · **9.66 / 10** (Single) | Yes (Paged KV + Async Cache) | Highest multi-turn tool reliability & 1M ctx | Longer cold build/load times on dual EXL3 packs |
| **Engine Plus** (`PlusTen-AI`, `1.1.8` / `1.0.19`) | Native CUDA + Python Server | `Muse-Glimmer-1.5 --ablit` (`1.1.8`) | **162.3 tok/s C=4** (MG1.5) · **94.2 / 128.4** (DS4.1) | **9.41 / 10** (`16/16`) · **9.96** Runbook | Yes (Copy Drafts + Checkpoints) | Runtime `6.98 MB` `--ablit` edit; #1 Runbook | Pin `1.1.8` (`bf16` KV): `1.1.11` (`fp8`) & `1.1.12` dipped in Stage 2 |
| **nemochonk-engine** (`MiaAI-Lab`, `v1.04`) | Pure C++17 / CUDA 13 | `NemoChonk-Nano-95B` (Normal & Derisked) | `63.7` C=1 / `146.4` C=4 tok/s | **9.50 / 10** (`v6b`) · **9.05** (`v1.04 v5`) | Yes (`[INST]` checkpoints + COW) | Native Anthropic `/v1/messages`, 0 Python, `NC_LONG_COPY=7` | Specialized exclusively for NemoChonk-Nano |
| **REXL3** (`vcruz305`, `v0.1.5`) | Native CUDA `sm_121` | `METAMUSIL-1.5` (4.38bpw + DFlash-2) | **125.0 tok/s** code / `139.2` C=4 | **9.15 / 10** (`15/16`) | Yes (Q4 KV + Tree Spec) | Blazing 30B abliterated speed + 20 GB footprint | `262K` default ctx vs 1M on TensorFold/Plus |
| **ALDRISE V8.3** (`osaq295`) | Pure C++17 / CUDA (0 Docker/Python) | `Qwen4-35B-A3B` (`RadixArk NVFP4`) | **180.3 tok/s** code / `146.4` JSON | `7.77 / 10` (**`15.6s` med #1!**) | Yes (2–7ms warm prefix replay) | Fastest end-to-end 16-task wall time ever (`15.6s`) | Model-specific to Qwen4-35B-A3B |
| **flux-engine** (`TheApathy`, `v1.3.7` / `v1.3.8`) | Pure Rust + CUDA/PTX | `Cyber-Frost-35B` / `Muse-Glimmer-1.5` | **111.4 tok/s** code · **12s cold boot** | `5.61` (`v1.3.7`) · `8.79` partial (`v1.3.8`) | Disabled w/ `--dflash` in `v1.3.7` | 12s cold boot, native multi-model single port, `29.1` prose | 40-turn tool loops slow (`421–851s`) without active prefix cache |
| **llama.cpp** | C/C++ + CUDA | General GGUF fallback | Broad compatibility | Baseline reference | Slot KV cache | Universal format support | Slower than SM121-bespoke NVFP4/EXL3/MXFP8 engines |

See the full technical deep-dive in **[engines/shootout-2026-12/](engines/shootout-2026-12/)**.

---

## Key Verified Engineering Receipts

1. **NVMe Engram Offload = 17× Speedup & Zero CUDA Xids (Dual-Spark DeepSeek-V4.1):**
   Serving the 190 GB Engram table from external USB storage throttled throughput to **5.5 tok/s** and caused CUDA `Xid 43` crashes. Relocating the Engram shards onto internal PCIe NVMe on both nodes jumped sustained decode to **94.2 tok/s (`C=1`) / 128.4 tok/s (`C=4`)** with **zero Xids** across 32 consecutive multi-turn tasks.
2. **Single-Turn `tok/s` Lies About Agent Throughput:**
   On identical `Cyber-Frost-35B-FP8` weights, `flux-engine v1.3.7 --dflash` booted in **12s** and hit **111.4 tok/s** (2× TensorFold's `53 tok/s`) and beat TensorFold on single-turn Bare reasoning (**8.12 vs 7.93**), yet finished 16-task multi-turn work **53% slower** (`81.85s` vs `53.6s`) and **2.61 points lower** (`5.61` vs `8.22`) because `--dflash` disabled prefix caching.
3. **Lossless BF16-LoRA Thinking Preservation on 1 DGX Spark:**
   Across 7 local fine-tuning runs on `Cyber-Frost-35B-FP8` (`54.3 GiB` unified RAM), stripping `<think>` traces (`enable_thinking=False` or empty `<think></think>`) dropped multi-turn scores from **7.98 → 5.90/10**. A 24-step lossless BF16-LoRA (`r=8, alpha=16`) with a **50/50 mix** of verified multi-turn `<think>`+tool trajectories and domain `<think>` pairs beat stock on both multi-turn tool quality (**8.22 vs 7.98**), runbook accuracy (**9.25 vs 9.21**, 12/12 zero violations), and speed (**53.6s vs 57.6s**).

---

## Upstream Credits

Full credit belongs to the upstream researchers, quantizers, and engine authors who made running frontier models on GB10 hardware possible:

- **Model Creators:** [DeepSeek](https://github.com/deepseek-ai), [Meta / meta-models](https://huggingface.co/meta-models), [Mistral AI](https://mistral.ai), [Qwen](https://github.com/QwenLM), [Zhipu / Z.ai (GLM)](https://github.com/THUDM), [NVIDIA Nemotron](https://huggingface.co/nvidia)
- **Inference Engines & Recipes:** [MiaAI-Lab](https://github.com/MiaAI-Lab) · [ashhart / TensorFold](https://github.com/ashhart/TensorFold) · [PlusTen-AI (Engine Plus)](https://github.com/PlusTen-AI) · [vcruz305 / REXL3](https://github.com/REXL3/REXL3) · [osaq295 / ALDRISE](https://github.com/Aldrise/aldrise-qwen4-spark) · [TheApathy / flux-engine](https://github.com/TheApathy/flux-engine) · [ggerganov / llama.cpp](https://github.com/ggml-org/llama.cpp) · [vLLM](https://github.com/vllm-project/vllm)
- **Quantization & Open-Weights Variants:** [Blackfrost-Research](https://huggingface.co/Blackfrost-Research) · OpenUncensored · [orcarouter](https://huggingface.co/orcarouter) · [RadixArk](https://huggingface.co/RadixArk) · [Morrowmake (FITQ)](https://github.com/Morrowmake/fitq) · [cfkydev](https://huggingface.co/cfkydev/GLM-5.4-EXL3-2.25bpw-DGX-Spark) · [Inferact (DFlash-2)](https://huggingface.co/Inferact/GLM-5.4-DFlash2)
- **Remote Stack, Harness & Local Media Ecosystem:** [tmux](https://github.com/tmux/tmux) · [Tailscale](https://tailscale.com) · [Termius](https://termius.com) · [OpenCode](https://github.com/anomalyco/opencode) · [freefall](https://github.com/search?q=freefall) · [ACE-Music](https://github.com/ACE-Music/ACE-Music-V1-Flash) · [Zyphra Zonos](https://github.com/Zyphra/Zonos) · [F5-TTS](https://github.com/SWivid/F5-TTS)

---

Found it useful? A star helps other people find it. Something broken? [Open an issue](https://github.com/sparkoslab/spark-recipes/issues).

**Want the full offline field guide and multi-GPU benchmark pack?** See the [Dual-DGX Spark Local AI Field Guide](https://sparkoslab.github.io/kits/#field-guide), the [Local AI Agent Benchmark & Multi-GPU Ops Kit](https://sparkoslab.github.io/kits/#agent-eval), and our [zero-support homelab 3D print bundles](https://sparkoslab.github.io/prints/).

## License

**Free for personal use**: your home, your home lab, learning and hobby projects, under the [PolyForm Noncommercial License 1.0.0](LICENSE). **If you use the guides and scripts here to make money, you need a paid license**: [what counts, and how to get one](COMMERCIAL_LICENSE.md) ([sparkoslab.github.io/licensing](https://sparkoslab.github.io/licensing/)).

Everything up to commit [`2aee0d1`](https://github.com/sparkoslab/spark-recipes/tree/2aee0d1) came out under MIT, and those copies stay MIT.

Every upstream model weight, quantization pack, and inference engine remains the intellectual property of its respective authors.
