# Build Your Own Spark OS — Open-Source Architecture Guide

**Turn the computer already on your desk into a private, always-on personal AI system you can control from your phone anywhere on earth — starting in 5 minutes for free.**

We are builders learning right alongside the community and sharing how our own setup fits together piece by piece. No black boxes, no hype, and full credit to the open-source tools and model creators that make every layer possible.

### What Is Live & Proven Today vs. In Active Lab Build

We draw a hard line between what we already run every day with firsthand receipts and what we are still building and testing:

| Status | What's Included |
|---|---|
| **Live & Proven Today** | • `tmux` + Termius + Tailscale phone control from anywhere<br>• **Spark App** Clear Liquid Glass mobile web UI wrapping persistent sessions<br>• **Unified Frontier + Local Chat** (Claude, Gemini, Grok, ChatGPT & local `$0/mo` models side by side)<br>• **Firsthand Measured 1× & 2× DGX Spark Recipes** (including `Engine Plus 1.1.8` running `3.4×` faster than `TensorFold` on the exact same `Muse-Glimmer-1.5` model, and `DeepSeek-V4.1-Flash` hitting `9.69/10`)<br>• **spARK Cortex** (shared Markdown knowledge vault + local semantic search + 3D WebGL star-web explorer)<br>• **Local Music & Voice** (`ACE-Music`, local stems, audio-to-MIDI, `F5-TTS`, `Zyphra Zonos`)<br>• **Self-Healing Background Monitor** (local health watcher for crashes, memory pressure, and stalled tasks) |
| **In Active Lab Build** | • **Everyday 16–32 GB Apple Silicon Mac Benchmarks** — we only publish Mac recipes and `tok/s` numbers once we measure them firsthand on our own Macs.<br>• **Local Vision & Screen Control (`Skydive` via `freefall` + `Jev` routing via `NVIDIA Nemotron Decision`)** — active lab R&D; we will only publish speed or accuracy wins after side-by-side verification. |

---

## How the 4 Levels Fit Together

You do not need a rack of servers or weeks of setup to get started. Start at **Level 1** in five minutes, then add each layer only when you want it:

```text
[ Your Phone Anywhere ]
         │  (Encrypted private mesh via Tailscale)
         ▼
Level 1: Termius + tmux  ──►  Level 2: Clear Liquid Glass Mobile Web App (Spark App Pattern)
                                        │
                        ┌───────────────┴───────────────┐
                        ▼                               ▼
              Level 3: Frontier Cloud         Level 3: Local $0/mo Hardware
            (Claude, Gemini, Grok, GPT)     (1×/2× DGX Spark · Macs coming next)
                        │                               │
                        └───────────────┬───────────────┘
                                        ▼
              Level 4: Modular Local Ecosystem (Shared Markdown Memory)
        [ Model Harness ] · [ spARK Cortex 3D Vault ] · [ Local Music & Voice ]
        [ Self-Healing Monitor ] · [ Local Screen Control (Active Lab Build) ]
```

---

## Level 1 — Start in 5 Minutes (`tmux` + Termius + Tailscale)

**Status:** *Live & Proven Today*

Before building any custom app, solve the single biggest annoyance with AI coding and assistant tools: **closing your laptop lid or walking away from your desk kills your session.**

Three free tools fix that permanently:

1. **`tmux` (on your home computer):** Keeps one persistent "eternal" AI session alive in the background even when you disconnect, switch Wi-Fi, or put your phone in your pocket.
2. **`Tailscale` (on your home computer + phone):** Creates a private, encrypted WireGuard tunnel directly between your devices — no router port forwarding, no public IP exposure.
3. **`Termius` (on iPhone or Android):** Clean mobile SSH client so you can tap one button from anywhere on earth and drop straight back into your live session.

### 5-Minute Setup

**Step 1 — Install `tmux` and `Tailscale` on your home Mac or Linux machine:**

```bash
# macOS (Homebrew)
brew install tmux
brew install --cask tailscale

# Ubuntu / Debian Linux
sudo apt update && sudo apt install -y tmux
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

**Step 2 — Start one persistent AI session that survives disconnects:**

```bash
# Creates a session named "ai-main" (or reattaches if it already exists)
tmux new -As ai-main
```

Inside that `tmux` session, launch whichever AI CLI you already use — **Claude Code, Gemini CLI, Grok CLI, ChatGPT/Codex, or a local model via OpenCode / `llama.cpp`**.

**Step 3 — Connect from your phone anywhere:**

1. Install **Tailscale** on your iPhone/Android and sign into the same private tailnet.
2. Install **Termius** on your phone and add a host pointing to your computer's private Tailscale MagicDNS name (for example, `my-home-computer`) with your SSH key.
3. Set the Termius startup command to:

```bash
tmux new -As ai-main
```

Now your home computer can run long coding jobs, research passes, or local renders while you step away — and you can check in or steer it from your phone in two seconds.

---

## Level 2 — One Unified Phone App (The Spark App Pattern)

**Status:** *Live & Proven Today*

Raw terminal SSH is awesome on day one, but you quickly hit real-world friction on a phone screen: tiny monospace text, juggling separate apps or terminal tabs for different AIs, no easy voice input, no inline image/audio/video previews, and no push alerts when a long job finishes.

That is why we wrapped our persistent sessions in a lightweight **Clear Liquid Glass mobile web app** (PWA — tap "Add to Home Screen" on iOS/Android, zero App Store gatekeeping).

### Why the Pattern Works So Well

- **Every AI Side by Side:** **Claude, Gemini, Grok, ChatGPT, and your local `$0/mo` models** live in one calm phone interface — swipe or tap to switch without losing a single thread.
- **Built for Real Media & Voice:** Send voice messages transcribed locally, preview generated images/videos/audio inline, and get a quiet push alert when a background job completes.
- **Zero Lock-In:** The phone UI is just a thin glass window over your existing persistent sessions and local folders. If you ever close the web app, every session is still alive underneath in `tmux` and plain files on disk.

### How Anyone Can Fork or Build Their Own

You do not need a heavy cloud backend to build this pattern. The entire architecture is four lightweight pieces running on your own home machine:

```text
Phone Browser / Home-Screen PWA (over private Tailscale HTTPS)
        │
        ▼
1. Lightweight Local Web Server & Auth Gate (FastAPI / Node / Go)
        │  (Only reachable on your private tailnet, protected by a local bearer token)
        ├──► 2. Persistent Session Bridge (streams live output to/from tmux or CLI adapters)
        ├──► 3. Local Model Proxy (routes local chats to OpenAI / Anthropic-compatible ports)
        └──► 4. Shared Media & Memory Folder (serves inline previews + reads/writes Markdown)
```

Keep it simple:
- Serve the UI over Tailscale HTTPS (`tailscale serve`) so microphone access, home-screen PWA install, and push notifications work natively without opening a single router port.
- Keep session state in plain append-only logs and Markdown files so every agent (cloud or local) can read the same project history.

---

## Level 3 — Bridging Frontier Cloud + Local Home Intelligence

**Status:** *Live & Proven Today on 1× & 2× DGX Spark · Everyday Mac Benchmarks In Active Lab Build*

One of the biggest myths in local AI is that you have to go "100% local overnight" or stay "100% cloud forever." In practice, **hybrid wins on day one**:

- Keep **frontier cloud models** (Claude, Gemini, Grok, ChatGPT) right next to your local stack for the moments where frontier cloud reasoning shines.
- Shift heavy, private, always-on, and repetitive work onto **your own `$0/mo` hardware** so you never hit 5-hour usage lockouts, never pay per-token bills for background loops, and keep sensitive files strictly on your own desk.

### Verified Local Hardware Stepping Stones

| Hardware Tier | Current Lab Status | What Works Today |
|---|---|---|
| **Everyday Macs (16 GB & 24–32 GB Apple Silicon)** | **In Active Lab Build** | We are running controlled firsthand benchmarks on our own Apple Silicon Macs (`mlx-lm`, `llama.cpp`, `Ollama`) and will only publish recipes and `tok/s` numbers once verified firsthand. Track updates in [mac-everyday/](../mac-everyday/). |
| **1× NVIDIA DGX Spark (128 GB Unified Memory)** | **Live & Proven Today** | Runs compact 17–20 GB daily drivers like **`Muse-Glimmer-1.5`** (`9.66/10` on `TensorFold`; **`9.41/10` & `92.3s` median on `Engine Plus 1.1.8`** — **`3.4×` faster** than `TensorFold Derisked` on the exact same model!), **`ALDRISE Qwen4-35B`** (`180.3 tok/s`, `15.6s` median), and **`NemoChonk-Nano-95B`** (`9.50/10` v6b, native `/v1/messages`) with plenty of RAM left for voice and tools. |
| **2× NVIDIA DGX Spark (256 GB Unified Memory)** | **Live & Proven Today** | Runs **`DeepSeek-V4.1-Flash-1214`** (`TensorFold v1.6.1`, `2.92bpw`) at **`9.69/10` (`16/16` pass, `44.55s` median, `120.3 tok/s` C=4, 1M context)** — bringing a frontier coding and operations experience home at `$0/mo`. |

Browse every verified launch flag and benchmark receipt in the **[Spark OS Lab Leaderboard](../README.md)**.

---

## Level 4 — The Full Local Ecosystem (How Everything Connects)

Spark OS is not one giant monolith — it is a set of small, swappable open-source building blocks connected by plain files and standard HTTP APIs. Swap any piece anytime.

### 1. Model Serving + Agent Harness *(Live & Proven Today)*
The model is the engine; the harness is the car.
- **Serving Engines:** Verified local inference servers exposing standard OpenAI `/v1/chat/completions` or Anthropic `/v1/messages` APIs (`TensorFold`, `Engine Plus`, `nemochonk-engine`, `REXL3`, `ALDRISE`, `llama.cpp`, and `MiaAI-Lab` recipes).
- **Agent Harness:** Open harnesses like **`OpenCode`** paired with auto-compacting memory ("automatic transmission" so long chats never hit a wall), verified tool execution, and loop guards that stop models from repeating failed commands.
- Read the full plain-English breakdown in **[harness-ux/README.md](../harness-ux/)**.

### 2. Local 3D Memory & Knowledge Vault — `spARK Cortex` *(Live & Proven Today)*
When you use multiple AIs (Claude, Gemini, Grok, ChatGPT, and local models), the worst failure mode is repeating yourself to every model.
- **Plain Markdown First:** Store notes, decisions, and project logs as ordinary `.md` files with wikilinks (`[[topic]]`) in one local folder — zero proprietary database lock-in.
- **Local Semantic Search:** Index those Markdown notes locally so any agent can search past decisions in milliseconds without uploading your history to a third party.
- **3D WebGL Star-Web Explorer (`spARK Cortex`):** Visualize how your notes, projects, and memories cluster together as an interactive local 3D constellation in the browser.

### 3. Local Music, Audio & Voice Studio *(Live & Proven Today)*
Unified-memory hardware has room to run creative audio tools completely offline alongside compact chat models:
- **Local Music Generation:** **`ACE-Music`** (`ACE-Music-V1-Flash`) for local instrumental and song generation.
- **Local Stems & Audio-to-MIDI:** Open-source stem separation and audio-to-MIDI transcription for remixing, backing tracks, and sound design without cloud subscriptions.
- **Local Speech & Voice Synthesis:** Studio-grade local TTS with **`F5-TTS`** and **`Zyphra Zonos`**, paired with local speech-to-text so voice chat and narration stay 100% private on your desk.

### 4. Self-Healing Background Monitor *(Live & Proven Today)*
Running an always-on home AI rig means catching small issues before you ever notice them:
- A lightweight local health watcher checks active model endpoints, memory pressure, disk headroom, and stalled background tasks on a quiet schedule.
- When a container stalls or memory climbs too high, it logs the exact cause, restarts only the affected service cleanly, and alerts your phone only if a real problem needs human attention.

### 5. Local Vision & Screen Control — `Skydive` + `Jev` *(In Active Lab Build)*
Today, desktop/UI automation still relies heavily on slow cloud vision loops. Our active lab R&D is focused on bringing fast, private screen control local using open building blocks:
- **`Skydive` (built on open-source `freefall` concepts):** Local vision grounding that looks at a screen frame and pinpoints exact UI coordinates without streaming your screen to the cloud.
- **`Jev` (exploring `NVIDIA Nemotron Decision` routing concepts):** A lightweight local decision router that chooses when a simple local click/action can handle a task versus escalating to a larger reasoning model.
- **Honest Lab Bar:** This layer is **in active build**. We will publish open recipes and claim speed or accuracy wins *only* after side-by-side benchmarks prove it beats our current baselines cleanly.

---

## Full Open-Source Credits

Everything in Spark OS stands on the shoulders of generous open-source builders, researchers, and toolmakers. Full credit belongs to every upstream project:

- **Remote Access & Sessions:** [tmux](https://github.com/tmux/tmux) · [Tailscale](https://tailscale.com) · [Termius](https://termius.com)
- **Agent Harnesses:** [OpenCode](https://github.com/anomalyco/opencode)
- **Open-Weight Model Creators:** [DeepSeek](https://github.com/deepseek-ai) · [Qwen](https://github.com/QwenLM) · [Meta / meta-models](https://huggingface.co/meta-models) · [Mistral AI](https://mistral.ai) · [NVIDIA Nemotron](https://huggingface.co/nvidia) · [Zhipu / Z.ai (GLM)](https://github.com/THUDM)
- **Inference Engines & Recipes:** [MiaAI-Lab](https://github.com/MiaAI-Lab) · [ashhart / TensorFold](https://github.com/ashhart/TensorFold) · [ggerganov / llama.cpp](https://github.com/ggml-org/llama.cpp) · [PlusTen-AI (Engine Plus)](https://github.com/PlusTen-AI) · [vcruz305 / REXL3](https://github.com/REXL3/REXL3) · [osaq295 / ALDRISE](https://github.com/Aldrise/aldrise-qwen4-spark) · [TheApathy / flux-engine](https://github.com/TheApathy/flux-engine)
- **Local Vision, Music & Voice:** [freefall](https://github.com/search?q=freefall) · [ACE-Music](https://github.com/ACE-Music/ACE-Music-V1-Flash) · [Zyphra Zonos](https://github.com/Zyphra/Zonos) · [F5-TTS](https://github.com/SWivid/F5-TTS)

---

*Explore verified benchmarks at **[sparkoslab.github.io](https://sparkoslab.github.io)** · Read the Harness Guide in **[harness-ux/](../harness-ux/)** · Follow daily lab receipts on **[@sparkoslab](https://x.com/sparkoslab)**.*
