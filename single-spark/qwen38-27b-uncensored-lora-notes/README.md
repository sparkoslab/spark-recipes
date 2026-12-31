# LoRA notes: Qwen3.8-27B-Uncensored on 1× DGX Spark

Our best local LoRA raised this model from **7.68 to 8.40 / 10** on our 16-task multi-turn agent suite. The first attempt made it worse, and so did the two that came after the best one. These notes cover all of it.

These are engineering notes, not a model release. The weights and training examples are private and not published.

---

## Every round, including the bad ones

| Round | Score | Achieved | Perfect 10s | Forbidden actions | Median task time |
|---|---:|---:|---:|---:|---:|
| Stock model | 7.68 | 12 / 16 | 5 | 1 | 173.3s |
| v20 adapter | **6.55** | 11 / 16 | 4 | 1 | 148.1s |
| v21 adapter | 8.23 | 13 / 16 | 9 | 0 | 154.6s |
| **v21 merged into the weights** | **8.40** | 15 / 16 | 9 | 0 | 181.8s |
| v22 adapter | **7.44** | 12 / 16 | 8 | 0 | 184.9s |
| v23 adapter | **7.11** | 12 / 16 | 8 | 0 | 241.2s |

Each row is one run of the suite, measured 2026-12-27 and 12-28 at temperature 0.6. The gap between 8.23 and 8.40 is probably noise: it is the same LoRA, loaded two ways.

## What changed between v20 and v21

| Setting | v20 (worse than stock) | v21 (better than stock) |
|---|---:|---:|
| Tool names and arguments in the examples | Did not match the test harness | Matched it exactly |
| Maximum training length | 2,048 tokens | 8,192 tokens |
| Training examples | 532 | 84 |
| Learning rate | 2.5e-5 | 1e-5 |
| LoRA rank / alpha | 16 / 32 | 16 / 16 |
| Steps | 24 | 32 |

**Our best explanation is the first two rows.**

- **Tool format.** v20 was trained on tool names the harness does not have. v21 used the exact names and argument layout the model sees when it works.
- **Length.** A multi-turn tool task rarely fits in 2K tokens. At 8K, an example can keep the whole path: think, call a tool, check the result, answer.

**This is not proof.** At least six things changed at once and we did not test them one at a time.

## Why v22 and v23 matter

Both kept the matched tool format and the 8K length, and both scored below the stock model.

- **v22** dropped 28 of v21's 103 collected examples and added 12 new ones: 7.44.
- **v23** kept 82 of them and added 26 new or rewritten ones: 7.11.

So the two fixes are not enough on their own. With about 100 examples, a modest change in the data, or plain run-to-run variation, can move the score by a full point.

**Validation loss did not warn us.** It improved in every round, including the three that scored below stock:

| Round | Validation loss before → after | Agent score vs. stock |
|---|---:|---:|
| v20 | 1.825 → 1.695 | −1.14 |
| v21 | 1.126 → 1.117 | +0.55 |
| v22 | 1.468 → 1.449 | −0.25 |
| v23 | 1.122 → 1.111 | −0.57 |

Each round had its own validation set, so compare within a row, not between rows.

## What did not improve

- **Tool calls that completed:** 86.5% for stock, 82.9% for merged v21.
- **Speed:** 16.0 tok/s for stock, 14.8 tok/s for merged v21, averaged over the whole suite.
- **One task still failed outright** (0 / 10): the model claimed a fix that had not happened.

---

## Serving flags

This is how we served the merged model for the 8.40 run, with our local names replaced. Any FP8-capable Qwen3.8-27B checkpoint that still has its MTP tensors should fit the same command. We only tested ours.

```bash
docker run -d --name qwen38-27b \
  --gpus all --ipc=host \
  -p 127.0.0.1:8000:8000 \
  -e HF_HUB_OFFLINE=1 \
  -e VLLM_ENGINE_READY_TIMEOUT_S=1800 \
  -v /path/to/your-merged-model:/model:ro \
  vllm/vllm-openai:v0.36.0 \
  /model \
  --served-model-name qwen38-27b \
  --host 0.0.0.0 \
  --port 8000 \
  --trust-remote-code \
  --quantization fp8 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3}' \
  --enable-auto-tool-choice \
  --tool-call-parser qwen3_coder \
  --reasoning-parser qwen3 \
  --max-model-len 65536 \
  --enable-prefix-caching \
  --gpu-memory-utilization 0.85
```

- **To load an adapter instead of merging,** add `--enable-lora --max-lora-rank 16 --lora-modules my_lora=/lora/adapter` and mount the adapter folder.
- **Requests** used temperature 0.6, top-p 0.95, medium reasoning effort, a 2,048-token thinking budget and up to 40 steps per task.
- `--trust-remote-code` runs Python shipped with the model. Use it only with weights you trust.

## Before you try this

1. **Score the stock model first,** on the same tasks and flags. Without that, v20 would have looked like progress.
2. **Copy your tool schema from the live system.** Names, argument keys and nesting should all match.
3. **Keep whole tasks.** Drop an example that does not fit; do not cut off its ending.
4. **Judge by real tasks, not loss.**
5. **After merging, check that vision and MTP tensors survived.** Ours merged 400 LoRA pairs and kept all 333 vision and 15 MTP tensors.

Training took 2.2 hours and peaked at 74 GB of memory for v21, on one DGX Spark.

---

## Credits

- **Base model:** [Qwen](https://huggingface.co/Qwen/Qwen3.8-27B)
- **Uncensored weights:** [orcarouter](https://huggingface.co/orcarouter/Qwen3.8-27B-Uncensored) (access request required)
- **Serving:** [vLLM](https://github.com/vllm-project/vllm)
