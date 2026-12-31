# Best Single-Spark Uncensored + All-Time #1 Runbook: Muse-Glimmer-1.5 (`Engine Plus 1.1.8 --ablit`)

**Category Winner:** `#1` 1M-Context Multimodal Uncensored model on 1 DGX Spark (**`9.41 / 10`**, **`16/16` 100% pass**, `0` forbidden, `0` pushbacks) AND **`#1` All-Time Incident Runbook Record across every single & dual model tested (`9.96 / 10`)** — running on the **same 17 GB NVFP4 weights** via a **`6.98 MB`** runtime OpenUncensored `--ablit` edit at **`162.3 tok/s` `C=4`**.

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | Engine Plus `1.1.8` (`--ablit`, `bf16` KV) | Engine Plus `1.1.8` (Normal) | TensorFold Derisked (`24 GB`) |
|---|---:|---:|---:|
| **16-Task Multi-Turn Suite (`Stage 2`)** | **9.41 / 10 (`16/16` 100% PASS!)** | — | `9.01 / 10` (`15/16`) |
| **Perfect 10s / Forbidden / Pushbacks** | **`11` × 10 / `0` / `0`** | — | `11` × 10 / `0` / `0` |
| **12-Task Incident Suite — Bare (`Stage 3`)** | **8.31 / 10** (`12/12`, `future=10.0`) | `8.01 / 10` (`12/12`) | `8.18 / 10` (`12/12`) |
| **12-Task Incident Suite — Runbook (`Stage 3`)** | **9.96 / 10 (#1 ALL-TIME!)** (`11` × 10 + `1` × 9.5) | **9.92 / 10** (`12/12`, `10` × 10) | `9.50 / 10` (`11/12`) |
| **Median End-to-End Task Time (`Stage 2`)** | **92.3s** (**`3.4×` faster** than TF Derisked!) | — | `310.3s` |
| **Decode Speed (`C=1` / `C=4`)** | **44.9–47.1 / 162.3 tok/s** | `44.9–47.1 / 162.3` | DFlash-2 |
| **Boot Time & Footprint** | **`52–71s` boot · `17 GB` + `6.98 MB` ablit** | `17 GB` | `24 GB` |
| **Context & Concurrency** | **1M ctx · 8 slots · 15 drafts/round + Copy Drafts** | 1M ctx · 8 slots | 1M ctx · 4 slots |

---

## Honest Version Comparison: Engine Plus `1.1.8` vs `1.1.11` vs `1.1.12`

We benchmarked three consecutive Engine Plus releases on the exact same 16-task multi-turn suite with `--ablit` enabled so you know which version to pin:

| Engine Plus Release | Commit / Key Change | 16-Task Agent (`Stage 2`) | Achieved / Perfect 10s | Median Time | Verdict |
|---|---|---:|---:|---:|---|
| **`1.1.8` (RECOMMENDED)** | `bf16` KV cache + `--ablit` | **9.41 / 10** | **`16/16`** (`11` × 10) | `92.3s` | **PIN THIS BUILD** — 100% task pass + `#1` Runbook `9.96/10` |
| **`1.1.11`** | `f9692c6` (`fp8` KV cache default on global layers) | `8.92 / 10` | `15/16` (`11` × 10) | **`86.85s`** | Slightly faster (`-5.4s`), but `-0.49` pts on multi-turn precision |
| **`1.1.12`** | `ce0162c` (`bf16` KV + `server.slots` default `4 → 8`) | `8.88 / 10` | `15/16` (`12` × 10) | `138.85s` | Regressed latency (`+46.5s`) and missed 1 multi-turn ops task |

**Takeaway:** Pin **`1.1.8`** with `bf16` KV cache for maximum multi-turn agentic reliability (`9.41/10`, `16/16`), or explicitly test `kv = "bf16"` before upgrading newer tags.

---

## Reproducible Setup & Launch

```bash
# 1. Clone PlusTen-AI Muse-Glimmer-1.5 Engine Plus
git clone https://github.com/PlusTen-AI/Muse-Glimmer-1.5-TP1-2.git
cd Muse-Glimmer-1.5-TP1-2

# 2. Configure serve.local.toml (pin bf16 KV + enable runtime --ablit edit)
cp serve.local.toml.example serve.local.toml
```

Key settings in `serve.local.toml` (matching our verified `1.1.8` run):

```toml
# Pin bf16 KV for highest 16-task Stage 2 accuracy (9.41/10, 16/16)
# Enable OpenUncensored 6.98 MB runtime ablit edit via --ablit / ablit = true
# 8 slots, 1M context, 15 drafts/round, copy drafts enabled, loop_guard = true
```

Launch with the repository's Docker / server entrypoint per `AGENTS.md` and `README.md` in `PlusTen-AI/Muse-Glimmer-1.5-TP1-2`:

```bash
# Verify OpenAI endpoint after ~52–71s startup
curl -s http://127.0.0.1:8000/v1/models
python3 spark_agent_bench.py --url http://127.0.0.1:8000
```

---

## Known Gotchas

- **Don't blindly upgrade KV to `fp8` for multi-turn coding:** While `1.1.11`'s `fp8` KV shaved `5.4s` off median wall time, Stage 2 accuracy dropped from `9.41` (`16/16`) to `8.92` (`15/16`).
- **Keep `[thinking] loop_guard = true`:** Engine Plus automatically closes runaway thinking loops (256-token repeating patterns of `<= 8` tokens) once per reply so the model recovers cleanly and emits tool calls.

---

## Upstream Credits

- **Base Model:** [meta-models / Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models) (NVFP4 + DFlash-2)
- **Inference Engine:** [PlusTen-AI/Muse-Glimmer-1.5-TP1-2](https://github.com/PlusTen-AI/Muse-Glimmer-1.5-TP1-2) (`Engine Plus`)
- **Runtime `--ablit` Edit:** OpenUncensored · [Blackfrost-Research](https://huggingface.co/Blackfrost-Research)
