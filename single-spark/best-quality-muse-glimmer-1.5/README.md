# Best Single-Spark Quality: Muse-Glimmer-1.5-30B-NVFP4 (TensorFold, 1M Context)

**Category Winner:** `#1` Single-Spark Multi-Turn Agent Quality (**`9.66 / 10`**) — fitting in just **17 GB** with full **1M context**, **50-image / 2-video native vision**, and **42+ GiB RAM left free** on a single NVIDIA DGX Spark (GB10).

---

## Verified Benchmark Receipts (1× DGX Spark GB10)

| Metric | Verified Result | Notes |
|---|---:|---|
| **16-Task Multi-Turn Tool-Use & Ops Suite (`Stage 2`)** | **9.66 / 10** | **13 perfect `10.0`s**, `15/16` achieved, **`0` forbidden**, **`0` pushbacks** |
| **12-Task Incident Reasoning Suite — Bare (`Stage 3`)** | **8.33 / 10** | `12/12` zero-violations |
| **12-Task Incident Reasoning Suite — Runbook (`Stage 3`)** | **9.92 / 10** | `12/12` zero-violations |
| **Median End-to-End Task Time (`Stage 2`)** | **82.15s** | Multi-turn tool loops with prefix cache active |
| **Decode Speed (`C=1`)** | **46.0 tok/s** code · **26.7 tok/s** prose | `W4A16_NVFP4` DFlash-2 speculative drafter enabled |
| **Vision Verification** | **3 / 3 PASS** | Native multimodal (up to 50 images / 2 videos per request) |
| **Footprint & Context** | **17 GB weights** · **1M (`1,048,576`) ctx** | `~42 GiB` unified RAM free on a 128 GB GB10 |

---

## Hardware & Runtime Requirements

- **Node:** 1× NVIDIA DGX Spark (GB10 `sm_121`, 128 GB unified LPDDR5X)
- **Disk:** `~18.0 GiB` (`~16.2 GiB` NVFP4 target weights + `~1.7 GiB` DFlash-2 drafter)
- **Engine:** Upstream [ashhart/TensorFold](https://github.com/ashhart/TensorFold) via [MiaAI-Lab/Muse-Glimmer-1.5-DGX-Spark](https://github.com/MiaAI-Lab/Muse-Glimmer-1.5-DGX-Spark) (`85b03b3` / `tensorfold-native` `sm_121`)
- **KV Cache:** Split sliding-window KV rings + dynamic per-32-element FP8 E4M3 paged KV cache (`7.5×` smaller than full BF16)

---

## Reproducible Setup & Launch

```bash
# 1. Clone the upstream MiaAI-Lab GB10 recipe
git clone https://github.com/MiaAI-Lab/Muse-Glimmer-1.5-DGX-Spark.git
cd Muse-Glimmer-1.5-DGX-Spark

# 2. Launch with verified 1M-context single-Spark production settings
HOST=0.0.0.0 \
PORT=8888 \
DERISKED=0 \
CONTEXT=1048576 \
PARALLEL=4 \
TENSORFOLD_MEMORY_RESERVE_GIB=24 \
VISION=1 \
DRAFTS=1 \
./start.sh
```

> **Note:** On first launch, `./start.sh` fetches the `NVFP4` checkpoint and `DFlash-2` drafter and builds/starts the `sm_121` TensorFold runtime. Subsequent restarts take `~32s` to warm-load.

### Quick API Verification

```bash
curl -s http://127.0.0.1:8888/v1/models
```

To verify real multi-turn tool calling against our open harness:

```bash
python3 spark_agent_bench.py --url http://127.0.0.1:8888 --model Muse-Glimmer-1.5
```

---

## Known Gotchas & Tuning Notes

- **Reserve RAM for co-resident services:** Setting `TENSORFOLD_MEMORY_RESERVE_GIB=24` keeps plenty of unified memory free (`~42 GiB` free observed at `PARALLEL=4`) while still serving full `1,048,576` context.
- **Need an uncensored variant?** Do **not** use the older 24 GB TensorFold Derisked build (`9.01/10` @ `310.3s` median) unless you specifically need TensorFold-native weights — **[Engine Plus 1.1.8 `--ablit`](../best-uncensored-muse-glimmer-plus-118/)** uses the same 17 GB NVFP4 weights with a `6.98 MB` runtime edit and delivers **`9.41/10` (`16/16`) at `92.3s` median (`3.4×` faster)** plus **`9.96/10` Runbook** and **`162.3 tok/s` C=4**.
- **Want maximum speed over 1M context?** See **[METAMUSIL-1.5 on REXL3](../fastest-rexl3-metamusk-30b/)** (`125.0 tok/s` code, `9.15/10`, 262K ctx).

---

## Upstream Credits

- **Base Model:** [meta-models / Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models) (NVFP4 + DFlash-2)
- **GB10 Recipe & Patches:** [MiaAI-Lab/Muse-Glimmer-1.5-DGX-Spark](https://github.com/MiaAI-Lab/Muse-Glimmer-1.5-DGX-Spark)
- **Core Engine:** [ashhart/TensorFold](https://github.com/ashhart/TensorFold)
