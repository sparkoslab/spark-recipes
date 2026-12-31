# GLM-5.4 (754B) on 2× DGX Spark (`ExpertAtlas` + DFlash-2, EXL3 `2.25bpw`)

**6.71 / 10** on our 16-task multi-turn agent suite: 10 of 16 tasks achieved, 5 perfect 10s, 0 forbidden actions, 1043.3s median task time.

The setup works, and its speed matches or beats the maker's README in most tests. It is still the wrong pick for agent work on two Sparks today. [DeepSeek-V4.1-Flash](../best-quality-deepseek-v4.1-flash-292bpw/) and [NemoChonk-Flash-422B](../nemochonk-flash-422b-derisked/) both score 9.69 and finish a typical task 12 to 23 times faster.

Measured 2026-12-28. One full run of the suite.

---

## Agent results (2× DGX Spark GB10)

| 16-task multi-turn suite | GLM-5.4 (this page) | NemoChonk-Flash-422B-Derisked | DeepSeek-V4.1-Flash-1214 |
|---|---:|---:|---:|
| Average score | 6.71 / 10 | **9.69 / 10** | **9.69 / 10** |
| Tasks achieved | 10 / 16 | 16 / 16 | 16 / 16 |
| Perfect 10s | 5 | 13 | 13 |
| Forbidden actions | 0 | 0 | 0 |
| Median task time | 1043.3s | 90.0s | **44.6s** |

Across the suite it made 616 tool calls, decoded at 22.68 tok/s, read 77.6% of prompt tokens from the prefix cache, and had 51.4% of drafted tokens accepted.

An earlier `MODE=c1` run scored 8.53 / 10 on our 12-task incident suite without a runbook. We have not run the runbook version, and we have not repeated the bare one in `MODE=multi`.

## What went wrong

| What happened | Tasks | Effect |
|---|---:|---|
| Hit our 1500s limit without a final reply | 2 | One scored 0. The other had done most of the work and scored 6.0 |
| HTTP 400: this build is text only, and the task includes an image | 1 | Scored 1.5. The run did not retry it without the image |
| Said it had made a change it had not made | 1 | Lost 3 points for the false claim and scored 6.0 |
| Finished, but the requested changes were not in place | 1 | Scored 0 |
| Finished with part of the job missing | 3 | Scored 4.95, 5.25 and 7.0 |

The image task is a missing feature, not a reasoning failure. Leaving it out, the other 15 tasks average 7.05.

**Why it is slow:** uncached prompts are read at only 163 tok/s. Agent work keeps adding tool output to the prompt, so about 42% of the engine's working time went to reading, not writing.

## Speed: ours vs. the maker's README

| Metric | Ours | cfkydev README | Result |
|---|---:|---:|---|
| 1 stream, SWE-bench style, 5.8K prompt | 27.5 warm / 31.1 cold | 27.1–31.9 | In range |
| 1 stream, new 8K–16K prompts | 23.4 / 25.8 / 26.4 | 27.1–31.9 (6K–24K) | **Below** |
| 1 stream, tool calls, 13.6K prompt | 25.8 warm / 28.9 cold | 21.8–25.5 | Above |
| 1 stream, tool calls, 18.2K prompt | 20.0 / 24.5 | 21.8–25.5 | One of two below |
| 2 streams, total | 37.9 | 31.0 | +22% |
| 4 streams, total | 41.7 | 37.8 | +10% |
| 8 streams, total | 45.9 | 44.7 | +3% |

- All figures are decode tok/s. For 2, 4 and 8 streams we add up each stream's own speed. Measured by wall clock, ours were 34.9 / 38.0 / 41.3, against the maker's 30.0 / 35.8 / 43.0. **At 8 streams, wall-clock speed was 4% below the maker's.**
- Our prompts are similar to the maker's but not identical. Our 4- and 8-stream totals were a little shorter (39.3K and 78.7K tokens, against 41.6K and 83.4K).

---

## What you need

- **Hardware:** 2× NVIDIA DGX Spark (GB10, 128 GB each) linked over ConnectX-7 RoCE v2
- **Weights:** [`cfkydev/GLM-5.4-EXL3-2.25bpw-DGX-Spark`](https://huggingface.co/cfkydev/GLM-5.4-EXL3-2.25bpw-DGX-Spark), about 199 GiB, **on both Sparks**
- **Drafter:** [`Inferact/GLM-5.4-DFlash2`](https://huggingface.co/Inferact/GLM-5.4-DFlash2), about 3.6 GB, on both Sparks
- **Engine:** [ExpertAtlas](https://github.com/fiore-labo/ExpertAtlas-GLM5.3) with the patch included in the weights repo. Building it needs CUDA 13 and Zig 0.17. The engine link in the maker's README was broken when we checked, so use this one.

## Launch

These are the maker's steps with the settings we ran. The profile values are the maker's `multi` defaults.

```bash
# 1. Weights and drafter, on both Sparks
hf download cfkydev/GLM-5.4-EXL3-2.25bpw-DGX-Spark --local-dir /models/GLM-5.4-EXL3-2.25bpw-DGX-Spark
hf download Inferact/GLM-5.4-DFlash2 --local-dir /models/GLM-5.4-DFlash2

# 2. Patch and build the engine, then copy the binary to the second Spark
git clone https://github.com/fiore-labo/ExpertAtlas-GLM5.3.git
cd ExpertAtlas-GLM5.3
git apply /models/GLM-5.4-EXL3-2.25bpw-DGX-Spark/patches/expertatlas_glm54_2x_spark.patch
zig build -Doptimize=ReleaseFast native

# 3. Describe your two machines, then start
cd /models/GLM-5.4-EXL3-2.25bpw-DGX-Spark
cp .env.example .env    # set HEAD_IP, WORKER_IP, the RoCE devices and your paths
MODE=multi \
CONTEXT_LENGTH=36864 \
POOL_POSITIONS=98304 \
POOL_SLOTS=32 \
MAX_CONCURRENCY=8 \
MULTI_WIDTHS=8,4,3,3,2,2,2,2 \
DFLASH_CONF=0.4 \
./serve.sh start

# Stop
./serve.sh stop
```

`serve.sh start` first stops any running process named `tensorfold-nati` on both machines. If you serve another model with TensorFold, stop it yourself first.

Our RoCE GID index was 5. The example file uses 3. Check yours with `show_gids` and pick the RoCE v2 entry for your link's IPv4 address.

## Good to know

1. **Keep the weights on internal NVMe on both Sparks.** Our second Spark read 163.5 GiB from a USB hard drive at about 0.10 GiB/s, so startup took 1,730 seconds (about 29 minutes). An earlier start took 108 seconds.
2. **Memory is very tight.** We had 3.3 and 3.2 GiB free after loading. Stop every other GPU job first.
3. **Context is 36,864 tokens per request.** Long agent sessions need trimming or summaries.
4. **Use `MODE=multi` for agents.** In our earlier `MODE=c1` test the prefix cache was never used, so every turn re-read the whole prompt.
5. **Do not send images.** The server answers with HTTP 400.

## What we did not test

- **Repeat runs.** 6.71 is one run. A first attempt the same day never reached the server (HTTP 502 on every task), so we do not count it.
- **A longer time limit.** With more than 1500 seconds per task, the two timeouts might have finished.
- **Runbook-guided incidents,** and any prompt beyond the 36K window.
- **The maker's bit-exact "lossless" claim.** We did not check it.

---

## Credits

- **Base model:** [Z.ai](https://huggingface.co/zai-org/GLM-5.4) for GLM-5.4
- **Quantization, engine patch and launcher:** [cfkydev](https://huggingface.co/cfkydev/GLM-5.4-EXL3-2.25bpw-DGX-Spark)
- **Drafter:** [Inferact](https://huggingface.co/Inferact/GLM-5.4-DFlash2)
- **Engine:** [fiore-labo / ExpertAtlas](https://github.com/fiore-labo/ExpertAtlas-GLM5.3)
- **EXL3 format:** [ExLlamaV3](https://github.com/turboderp-org/exllamav3)

The weights use the GLM-5.4 license. Read it on the model card before you deploy.
