# NemoChonk-Flash-422B-A24B-Derisked on 2× DGX Spark (`NemoChonk-Engine 8300e53`, FITQ2 `3.5bpw`)

**9.69 / 10** on our 16-task multi-turn agent suite: 16 of 16 tasks achieved, 13 perfect 10s, 0 forbidden actions, 90.0s median task time. That ties our highest score, set by the standard [DeepSeek-V4.1-Flash](../best-quality-deepseek-v4.1-flash-292bpw/), which finishes a typical task about twice as fast (44.6s).

Measured 2026-12-28. One full run of the suite.

> **Update, 2026-12-31:** the engine has moved on since our run at `8300e53`. MiaAI-Lab's README now lists 50.3 / 77.9 / 116.2 tok/s for 1 / 2 / 4 streams on two Sparks, and 58.3 / 88.2 / 142.2 with the optional K=5 adapter by Aldo Zampatti (`K5_ADAPTER=1`, faster but not lossless). It also loads the smaller 3.4bpw "no-zeros" weights. We have not run any of these yet; the comparison below uses the maker's numbers from the day we tested.

---

## Agent results (2× DGX Spark GB10)

| 16-task multi-turn suite | NemoChonk-Flash-422B-Derisked (this recipe) | DeepSeek-V4.1-Flash-1214, standard (`2.92bpw`) |
|---|---:|---:|
| Average score | **9.69 / 10** | **9.69 / 10** |
| Tasks achieved | 16 / 16 | 16 / 16 |
| Perfect 10s | 13 | 13 |
| Forbidden actions | 0 | 0 |
| Median task time | 90.0s | **44.6s** |

The three tasks below 10 scored 9, 8 and 8. The 12-task incident suite has not been run on this model.

## Speed: ours vs. the maker's README

We landed 2–8% below MiaAI-Lab's published TP=2 numbers.

| Metric | Ours | MiaAI-Lab README | Difference |
|---|---:|---:|---:|
| Decode, 1 stream | 46.4 tok/s | 50.2 tok/s | −8% |
| Decode, 2 streams (total) | 72.1 tok/s | 76.1 tok/s | −5% |
| Decode, 4 streams (total) | 103.3 tok/s | 111.7 tok/s | −8% |
| Prefill, ~4K prompt | 2,772 tok/s | 3,018 tok/s | −8% |
| Prefill, ~8K prompt | 2,987 tok/s | 3,050 tok/s | −2% |
| First token, 1 / 2 / 4 streams | 224 / 281 / 351 ms | 59 / 235 / 281 ms | slower |

- Our decode figures are the mean of repeated 512-token generations and exclude time to first token. Including it, we measured 45.5 / 68.3 / 98.0 tok/s.
- The maker's table is for `NemoChonk-Flash-422B-FITQ2-3.5bpw`. We ran the **Derisked** build of the same format.
- Our prompts were slightly longer (about 4.5K and 8.9K tokens, against 4.1K and 8.2K).
- We ran without the optional PCA-256 draft sidecar. We have not tested whether that explains the gap.

Across the whole agent suite, 51% of prompt tokens came from the prefix cache and 57% of drafted tokens were accepted.

---

## What you need

- **Hardware:** 2× NVIDIA DGX Spark (GB10, 128 GB each) linked over ConnectX-7 RoCE
- **Engine:** [MiaAI-Lab/NemoChonk-Engine](https://github.com/MiaAI-Lab/NemoChonk-Engine), commit `8300e537c9aa`
- **Weights:** [`Mia-AiLab/NemoChonk-Flash-422B-A24B-Derisked-FITQ2-3.5bpw`](https://huggingface.co/Mia-AiLab/NemoChonk-Flash-422B-A24B-Derisked-FITQ2-3.5bpw), 183 GB. Only the head node stores them; the second Spark reads them over NFS.

| Memory per node | Head (rank 0) | Worker (rank 1) |
|---|---:|---:|
| Weights | 85.6 GiB | 88.4 GiB (includes the vision encoder) |
| Shared KV pool | 13.1 GiB | 13.1 GiB |
| Total resident | 104.1 GiB | 107.0 GiB |
| Free while idle | 6.4 GiB | 5.7 GiB |

---

## Setup and launch

```bash
# 1. Get the engine at the commit we tested (on the head node)
git clone https://github.com/MiaAI-Lab/NemoChonk-Engine.git
cd NemoChonk-Engine
git checkout 8300e537c9aa

# 2. Download the weights to the head node
hf download Mia-AiLab/NemoChonk-Flash-422B-A24B-Derisked-FITQ2-3.5bpw \
  --local-dir ~/models/hf/NemoChonk-Flash-422B-A24B-Derisked-FITQ2-3.5bpw

# 3. Describe your cluster
cp scripts/local.sh.example scripts/local.sh
#    Set HEAD_HOST, WORKER1, MASTER_ADDR and NFS_SERVER for your own machines.
#    We also set AUTO_DOWNLOAD=0, because we pass MODEL_DIR ourselves.

# 4. Launch across both Sparks
MODEL_DIR=~/models/hf/NemoChonk-Flash-422B-A24B-Derisked-FITQ2-3.5bpw \
MODEL_NAME=NemoChonk-Flash-422B-Derisked-FITQ2-3.5bpw \
NFS_DOCKER=1 \
MAX_SLOTS=4 \
MAX_SEQ_LEN=1048576 \
NC_KV_POOL_PAGES=6400 \
NC_SPARK_MEM_RESERVE_GIB=5 \
HTTP_WORKERS=2 \
NC_FITQ2_TP2_VISION_RANK1=1 \
./start-flash-fitq-tp2.sh

# Stop
./stop-flash-tp4.sh
```

| Flag | What it does |
|---|---|
| `NFS_DOCKER=1` | Serves the weights to the second Spark from a container, so the host needs no NFS server |
| `MAX_SLOTS=4` | Four requests at once |
| `NC_KV_POOL_PAGES=6400` | A 1.64M-token KV pool shared by all four slots (13.1 GiB per node) |
| `NC_SPARK_MEM_RESERVE_GIB=5` | Memory the engine leaves free on each node |
| `NC_FITQ2_TP2_VISION_RANK1=1` | Puts the ~3.2 GiB vision encoder on the second Spark to free memory on the head |

---

## Good to know

1. **The first start is slow.** Ours took 1,719 seconds (about 29 minutes).
2. **`/health` says `"vision": false` on the head node.** That is expected, because vision runs on the second Spark. An image request worked in our check.
3. **Memory is tight.** With about 6 GiB free per node, stop other GPU jobs first.

## What we did not test

- **Long context.** The 1M window is switched on, but our longest speed and recall test was 11.3K tokens.
- **Vision quality.** We sent one simple two-color image and it answered correctly. That shows vision works, not how good it is.
- **Repeat runs.** 9.69 is one run, so treat small gaps between models as noise.

---

## Credits

- **Base model:** [Mistral AI](https://huggingface.co/mistralai) for [`NemoChonk-Flash-422B-A24B-Preview`](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview), jointly pretrained with [NVIDIA](https://huggingface.co/nvidia) through the Nemotron Coalition
- **Derisked weights:** [Blackfrost-Research](https://huggingface.co/Blackfrost-Research/NemoChonk-Flash-422B-A24B-Derisked)
- **Quantization and engine:** [MiaAI-Lab](https://github.com/MiaAI-Lab) ([weights](https://huggingface.co/Mia-AiLab/NemoChonk-Flash-422B-A24B-Derisked-FITQ2-3.5bpw), [engine](https://github.com/MiaAI-Lab/NemoChonk-Engine))
- **FITQ format:** [Morrowmake](https://github.com/Morrowmake/fitq)

The weights use the Mistral 5 Ecosystem Open-Weight License. Read it on the model card before you deploy.
