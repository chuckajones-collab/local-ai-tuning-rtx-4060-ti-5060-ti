# Local AI Tuning Notes: Dual RTX 5060 Ti 16 GB Upgrade & Muse Glimmer 1.5 Uncensored Tuning (Dec 22, 2026)

Verified before-and-after benchmarks and locked-in vLLM + DFlash-2 configuration after upgrading from a mixed RTX 4060 Ti 16 GB + RTX 5060 Ti 16 GB rig to matched **Dual NVIDIA RTX 5060 Ti 16 GB** cards (native Blackwell `sm_120` NVFP4 on both GPUs).

## Hardware & Software

| Component | Spec |
| --- | --- |
| GPUs | Dual NVIDIA RTX 5060 Ti 16 GB (32 GB total VRAM, Blackwell `sm_120`, PCIe Gen4 x8 each, PHB topology) |
| Upgrade | Replaced RTX 4060 Ti 16 GB (`sm_89`) with a second RTX 5060 Ti 16 GB (`sm_120`) |
| Motherboard | ASUS ROG Crosshair VIII Hero (Wi-Fi) X570 |
| CPU / RAM | AMD Ryzen 5 5600X, 64 GB RAM |
| Model | `Bzzimmy/Muse-Glimmer-1.5-30B-NVFP4-Uncensored` |
| Speculative Assistant | DFlash-2 (`meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant`) |
| Inference Engine | vLLM Dec 21 build (`vllm/vllm-openai:muse-glimmer-15`, `TP=2`, native Blackwell `sm_120` FlashInfer CUTLASS + Humming NVFP4 kernels active on both cards) |

## Before vs. After (Verified Benchmarks)

| Metric | Before (RTX 4060 Ti + RTX 5060 Ti, DFlash 11, batch 2048) | After (Dual RTX 5060 Ti, DFlash 15, batch 2048 — Locked In) |
| --- | --- | --- |
| KV Cache Pool | 175,984 tokens (`2.69x` 65K) | **219,980 tokens** (`3.36x` 65K) |
| Chat Decode | 55.5–57.5 tok/s (`0.23 s` TTFT) | **75.1–80.8 tok/s** (`0.13–0.15 s` TTFT) |
| Coding Decode | 131.7–140.9 tok/s (`0.26 s` TTFT) | **176.0–184.6 tok/s** (`0.16 s` TTFT) |
| Tool Calls | 172–217 tok/s (`0.63 s` cold) | **284.9–455.2 tok/s** (`0.15 s` warm) |
| Overall Avg Throughput | 52.8 tok/s | **123.6 tok/s** (mean acceptance `4.41`) |
| Load Temperatures | — | **54–59 °C** |

## Locked-In vLLM & DFlash-2 Settings

- `--tensor-parallel-size 2`
- `num_speculative_tokens: 15` (DFlash-2)
- `--max-num-batched-tokens 2048` (default)
- `--kv-cache-dtype fp8_e4m3`
- `--max-model-len 65536`
- `--max-num-seqs 4`
- `reasoning_effort: low`

## What Was Tested & Dropped

- **DFlash-2 `num_speculative_tokens: 11` on Dual RTX 5060 Ti:** Beaten by `num_speculative_tokens: 15` (`111.1 tok/s` vs. `123.6 tok/s` overall average throughput).
- **`--max-num-batched-tokens 4096`:** Cut the KV cache pool in half to `104,639` tokens with no TTFT gain and lower overall average throughput (`105.5 tok/s`), so it was dropped in favor of the default `2048`.

## Hermes Long-Chat Stability Settings

Applied across active Hermes profiles to keep vLLM prefix caching warm during long single-window sessions, with auxiliary tasks routed to Gemini:

- `compression.threshold_tokens: 48000`
- `proactive_prune_tokens: 0`
- `protect_last_n: 8`
- `idle_compact_after_seconds: 1800`
