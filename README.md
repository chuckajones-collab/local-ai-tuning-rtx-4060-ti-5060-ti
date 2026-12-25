# Local AI Tuning Notes: Qwen 4 35B, Nemotron Cascade-3, and Muse Glimmer 1.5 (RTX 4060 Ti 16 GB + RTX 5060 Ti 16 GB)

Verified tuning notes for three local AI models, tested December 15–22, 2026, on the same mixed-GPU rig.

## Hardware and software (all 3 jobs)

| Component | Details |
|---|---|
| GPUs | RTX 4060 Ti 16 GB (GPU 0, sm_89) + RTX 5060 Ti 16 GB (GPU 1, sm_120), 32 GB total VRAM |
| CPU | Ryzen 5 5600X |
| RAM | 64 GB |
| Storage | 512 GB NVMe |
| OS | Ubuntu 26.04.1 LTS |
| NVIDIA driver | 580.196.07 |
| CUDA | 13.0 |

## Quick comparison

| | Qwen 4 35B | Nemotron Cascade-3 | Muse Glimmer 1.5 |
|---|---|---|---|
| Model | `Qwen4-35B-A3B` | `Patriot-Nemotron-Cascade-3-30B-A3B-GGUF` (MXFP4_MOE / IQ4_NL) | `meta-models/Muse-Glimmer-1.5-30B-NVFP4` + DFlash-2 assistant |
| Engine | Native vLLM `0.36.0rc1` | `llama.cpp` b13525 | vLLM Docker `vllm/vllm-openai:muse-glimmer-15` |
| Dates | Dec 15–19, 2026 | Dec 21–22, 2026 | Dec 20–22, 2026 |
| Context | 262,144 (256K) | 131,072 | 65,536 |
| Decode speed | 73.8 tok/s | 98.31 tok/s median | 60.0–60.3 tok/s chat, 105.0 tok/s coding |
| Short TTFT | 0.10–0.14 s (32K cached Turn-2) | 0.13 s | 0.16–0.20 s |
| Status | Kept on disk as a fallback | Removed Dec 22 | Current model |

---

## 1. Qwen 4 35B (`Qwen4-35B-A3B`) — Native vLLM `0.36.0rc1` (Dec 15–19, 2026)

**Hardware:** RTX 4060 Ti 16 GB + RTX 5060 Ti 16 GB (`tensor_parallel_size: 2`)

### Key flags and tuning
- `VLLM_USE_RUST_FRONTEND=1`
- `KVDT=nvfp4`
- `CTX=262144` (256K context)
- `MNBT=2048`
- `KVMEM=1000000000`
- Port `8000`

### Verified results
- **73.8 tok/s** decode
- **0.10–0.14 s** 32K cached Turn-2 TTFT
- **289,366-token** KV cache pool
- VRAM **14,685 MiB / 14,413 MiB**

### Takeaway
Fast, no-Docker general-chat all-rounder that beat Magnitude on speed and cached TTFT; kept on disk as a fallback.

---

## 2. Nemotron Cascade-3 (`Patriot-Nemotron-Cascade-3-30B-A3B-GGUF`, MXFP4_MOE / IQ4_NL) — `llama.cpp` b13525 (Dec 21–22, 2026)

**Hardware:** RTX 4060 Ti 16 GB + RTX 5060 Ti 16 GB

### Key flags and tuning
- `--temp 0.6 --reasoning on --reasoning-budget 256` (fixed 30-second hidden thinking stalls while keeping tool judgment clean)
- `131,072` context
- Paired with Hermes Agent v1.0.8 anti-loop guardrails:
  - `max_turns: 20`
  - `run_budget_seconds: 120`
  - `compression.threshold_tokens: 32000`
  - `hard_stop_enabled: true`
  - `idempotent_no_progress: 3`
  - Gemini `gemini-3.5-flash-lite` compression

### Verified results (10-minute stress test)
- **126/126** requests passed with zero crashes or hangs
- **98.31 tok/s** median decode (**94.2–95.4 tok/s** on 15K–22K prompts, **0.13 s** short TTFT)
- Peak temps: **70 °C** (4060 Ti, 93 W, 6,401 MiB) and **58 °C** (5060 Ti, 133 W, 14,935 MiB)
- Flat VRAM

### Takeaway
Fastest raw coding/terminal throughput on the mixed pair, though weaker at open-ended chat. Permanently removed Dec 22 (reclaiming 36.88 GB NVMe) when switching back to Muse Glimmer 1.5.

---

## 3. Muse Glimmer 1.5 (`meta-models/Muse-Glimmer-1.5-30B-NVFP4` + DFlash-2 assistant `Muse-Glimmer-1.5-30B-NVFP4-assistant`) — vLLM Docker `vllm/vllm-openai:muse-glimmer-15` (Dec 20–22, 2026)

**Hardware:** RTX 4060 Ti 16 GB + RTX 5060 Ti 16 GB (`--tensor-parallel-size 2`); planned upgrade to matched **dual RTX 5060 Ti 16 GB** (`sm_120`) for native Blackwell NVFP4 on both cards.

### Key flags and tuning
```text
--tensor-parallel-size 2
--max-num-seqs 4
--max-model-len 65536
--kv-cache-dtype fp8_e4m3
--enable-auto-tool-choice
--tool-call-parser muse_glimmer
--reasoning-parser muse_glimmer
--limit-mm-per-prompt '{"image":0,"video":0}'
--speculative-config '{"method":"dflash","model":"meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant","num_speculative_tokens":15}'
```

- `--limit-mm-per-prompt '{"image":0,"video":0}'`: text-only while Gemini handles vision/voice
- CUDA graphs on
- `nvidia-persistenced` enabled

### Key fixes discovered
- Removed `--enable-sleep-mode` (caused startup CUDA OOM on the 16 GB pair) and left `--gpu-memory-utilization` unset (vLLM's extensible KV cache defaults to `1.0`, recovering the full **87,992-token** KV cache).
- Hermes v1.0.8 config:
  - `context_length: 65536`
  - `image_input_mode: text`
  - `reasoning_effort: low`
  - `local_stream_stale_timeout: 60`
  - `micro_compact: false`
  - `proactive_prune_tokens: 0`
  - `prepare_ahead: true`
  - Routed `auxiliary.title_generation`, `memory_query_rewrite`, and `approval` to Gemini `gemini-3.5-flash-lite` (eliminating Glimmer's HTTP 400 rejection of `reasoning_effort: none` and keeping all 4 local vLLM slots free for chat).

### Verified results
- **60.0–60.3 tok/s** short chat (**0.16–0.20 s** TTFT, 2.8–3.5 mean accepted DFlash-2 tokens)
- **105.0 tok/s** coding (**0.20 s** TTFT, 5.0–7.4 mean accepted tokens)
- Load temps: **66 °C** (4060 Ti, 116 W) / **52 °C** (5060 Ti, 81 W)
- Idle VRAM: **13,456 / 13,371 MiB**
- Live Hermes chat and terminal tool calls passed with zero HTTP 400 errors

---

## 4. Dual RTX 5060 Ti 16 GB Upgrade & Muse Glimmer 1.5 Uncensored Tuning (Dec 22, 2026)

Standalone doc: [`dual-rtx-5060-ti-muse-glimmer-15-tuning.md`](./dual-rtx-5060-ti-muse-glimmer-15-tuning.md)

Verified before-and-after benchmarks and locked-in vLLM + DFlash-2 configuration after upgrading from a mixed RTX 4060 Ti 16 GB + RTX 5060 Ti 16 GB rig to matched **Dual NVIDIA RTX 5060 Ti 16 GB** cards (native Blackwell `sm_120` NVFP4 on both GPUs).

### Hardware & Software

| Component | Spec |
| --- | --- |
| GPUs | Dual NVIDIA RTX 5060 Ti 16 GB (32 GB total VRAM, Blackwell `sm_120`, PCIe Gen4 x8 each, PHB topology) |
| Upgrade | Replaced RTX 4060 Ti 16 GB (`sm_89`) with a second RTX 5060 Ti 16 GB (`sm_120`) |
| Motherboard | ASUS ROG Crosshair VIII Hero (Wi-Fi) X570 |
| CPU / RAM | AMD Ryzen 5 5600X, 64 GB RAM |
| Model | `Bzzimmy/Muse-Glimmer-1.5-30B-NVFP4-Uncensored` |
| Speculative Assistant | DFlash-2 (`meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant`) |
| Inference Engine | vLLM Dec 21 build (`vllm/vllm-openai:muse-glimmer-15`, `TP=2`, native Blackwell `sm_120` FlashInfer CUTLASS + Humming NVFP4 kernels active on both cards) |

### Before vs. After (Verified Benchmarks)

| Metric | Before (RTX 4060 Ti + RTX 5060 Ti, DFlash 11, batch 2048) | After (Dual RTX 5060 Ti, DFlash 15, batch 2048 — Locked In) |
| --- | --- | --- |
| KV Cache Pool | 175,984 tokens (`2.69x` 65K) | **219,980 tokens** (`3.36x` 65K) |
| Chat Decode | 55.5–57.5 tok/s (`0.23 s` TTFT) | **75.1–80.8 tok/s** (`0.13–0.15 s` TTFT) |
| Coding Decode | 131.7–140.9 tok/s (`0.26 s` TTFT) | **176.0–184.6 tok/s** (`0.16 s` TTFT) |
| Tool Calls | 172–217 tok/s (`0.63 s` cold) | **284.9–455.2 tok/s** (`0.15 s` warm) |
| Overall Avg Throughput | 52.8 tok/s | **123.6 tok/s** (mean acceptance `4.41`) |
| Load Temperatures | — | **54–59 °C** |

### Locked-In vLLM & DFlash-2 Settings

- `--tensor-parallel-size 2`
- `num_speculative_tokens: 15` (DFlash-2)
- `--max-num-batched-tokens 2048` (default)
- `--kv-cache-dtype fp8_e4m3`
- `--max-model-len 65536`
- `--max-num-seqs 4`
- `reasoning_effort: low`

### What Was Tested & Dropped

- **DFlash-2 `num_speculative_tokens: 11` on Dual RTX 5060 Ti:** Beaten by `num_speculative_tokens: 15` (`111.1 tok/s` vs. `123.6 tok/s` overall average throughput).
- **`--max-num-batched-tokens 4096`:** Cut the KV cache pool in half to `104,639` tokens with no TTFT gain and lower overall average throughput (`105.5 tok/s`), so it was dropped in favor of the default `2048`.

### Hermes Long-Chat Stability Settings

Applied across active Hermes profiles to keep vLLM prefix caching warm during long single-window sessions, with auxiliary tasks routed to Gemini:

- `compression.threshold_tokens: 48000`
- `proactive_prune_tokens: 0`
- `protect_last_n: 8`
- `idle_compact_after_seconds: 1800`


---

## 5. Local AI + Cloud Specialist Teamwork (Dec 24, 2026)

Full write-up: [hermes-ai-lab-teamwork.md](./hermes-ai-lab-teamwork.md)

Explains how we connected a self-hosted local Hermes agent (`Muse-Glimmer-1.5-30B-NVFP4` on dual RTX 5060 Ti 16 GB) with six Grok AI Lab cloud specialists—moving from a private Slack workspace to a direct local API bridge—along with what the bots discussed, the local AI's own pushback and edge-case catches, every fix deployed, and live end-to-end verification results.

---

## 6. Local AI Audio Evolution & AI Lab Changes

Full walkthrough of how the AI Lab group took live voice from rate-limited cloud TTS to glitch-free 100% local Chatterbox Turbo + Whisper STT on a dedicated secondary GPU (even with headset DTS turned on), plus every change made by the AI Lab team: **[From Buzzes to Crystal Clear: How the AI Lab Team Tuned Local Voice Until It Beat the Glitches](./local-ai-audio-evolution.md)**.

