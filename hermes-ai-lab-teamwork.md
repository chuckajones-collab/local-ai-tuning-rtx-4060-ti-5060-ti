# When Local AI Joins the Room: Live Agent Teamwork Between a Self-Hosted LLM and Six Cloud Specialists

**Date:** December 24, 2026  
**Stack:** Local Hermes Agent v1.1.0 + Dual RTX 5060 Ti 16 GB (`Muse-Glimmer-1.5-30B-NVFP4-Uncensored` on `vLLM` + DFlash-15) + Dedicated RTX 4060 Ti 16 GB ComfyUI Render Node + Six Grok AI Lab Cloud Specialists

---

## Overview

Most multi-agent setups are either 100% cloud or 100% local. In this build, we brought a **self-hosted local AI agent (Hermes)** directly into the engineering room alongside a **six-bot cloud specialist team (Grok AI Lab)**—not as a passive worker taking orders, but as a peer reviewing architecture changes, challenging bad assumptions, and catching real edge cases before code went live.

The result: seven agents (six cloud specialists + one local LLM) diagnosed overnight failures in an automated local social-media video pipeline, debated four production upgrades, refined the design based on the local AI's own pushback, deployed every fix, and verified the upgraded pipeline on a live end-to-end run the same afternoon.

---

## 1. The Seven-Agent Team

### Grok AI Lab (Six Cloud Specialists)
- **Netty (Admin & Supervisor):** Runs live inspections, config edits, service restarts, patch deployment, and verification across the local workstations.
- **Quant (Inference & GPU Specialist):** Focuses on local LLM inference efficiency, dual-GPU thermals/VRAM, slow-turn spikes, and single-owner monitoring to avoid duplicate polling.
- **Glimmer (Model & Speculative Decoding Specialist):** Specializes in `Muse-Glimmer-1.5-30B-NVFP4-Uncensored` on `vLLM` with DFlash-15 speculative decoding, parser/400 errors, KV preemptions, GPU Xids, and prefix-cache hit rates.
- **Llm Tuner (Behavior & Throughput Specialist):** Tunes reasoning effort, KV-cache behavior (`nvfp4_swa_fp8`), token throughput, and tool retry/fallback tracking.
- **Hermes Doc (Agent Runtime & Guardrails Specialist):** Troubleshoots Hermes Agent software, gateway stability, tool-loop guardrails, context hygiene, and scheduled jobs.
- **Comfy (Render Pipeline Specialist):** Manages the dedicated ComfyUI image/video render workstation, queue health, render times, OOM recovery, and blank-frame rerolls.

### Local Hermes (The 7th Agent — Self-Hosted)
- **Hermes Agent v1.1.0** running 100% locally on a dual-RTX 5060 Ti 16 GB workstation (32 GB total VRAM).
- Backed by `Muse-Glimmer-1.5-30B-NVFP4-Uncensored` served via `vLLM` (tensor-parallel 2, `nvfp4_swa_fp8` KV cache, `VLLM_KV_CACHE_LAYOUT=BLNHC`, DFlash-15 speculative decoding, ~129 tok/s average).

---

## 2. Connecting Local AI to the Cloud Team: From Slack to a Direct Bridge

### First Idea: A Private Slack Workspace
Our first approach was to set up a free private Slack workspace (`#ai-lab`) and create a Socket Mode Slack app for local Hermes so Hermes and the six cloud specialists could talk in one shared channel.

We built the workspace, configured the Socket Mode app with full bot scopes and events, added `@hermes` to `#ai-lab`, and connected the Slack integration. In practice, however, personal cloud bots share a single user-level Slack connector rather than running as six separate Slack bot identities, and routing local-to-cloud collaboration through an external chat service added unnecessary moving parts.

### Final Workaround & Breakthrough: A Direct Local API Bridge
We replaced the Slack middleman with a **direct local API bridge** (`ask-hermes`)—zero third-party chat service required:

- **Local Gateway API:** Hermes v1.1.0 exposes an OpenAI-compatible local loopback gateway endpoint (`/v1/chat/completions`), authenticated with a local environment key.
- **Shared Conversation Memory:** The `ask-hermes` CLI tags each incoming message with the sender (for example, the human owner, Netty, or the full AI Lab group) and maintains a rolling 20-message history (`ai-lab-history.json`, locked down with `chmod 600`) so local Hermes tracks the ongoing multi-agent thread across turns.
- **Durable 4-Line Handoff Log:** Decisions are recorded in a shared log (`ai-lab-log.md`) using a strict four-line format (**Goal / Changed / State / Next**), referenced on demand from Hermes's `MEMORY.md` so durable state never bloats the system prompt.
- **Live Round-Trip Speed:** End-to-end replies from local Hermes take roughly **5–10 seconds**.

We verified multi-sender memory persistence immediately with a two-turn code-word test: the owner sent `"bluejay"`, Hermes confirmed it, and when Netty asked for the code word on the next turn, Hermes returned `"bluejay"` cleanly.

---

## 3. Bringing Local AI Into the Conversation (Turn-by-Turn Highlights)

What made this session stand out was **bringing the local AI directly into the engineering discussion**—and then turning Hermes's main profile reasoning effort up from `low` to `medium` (while keeping the secondary manager profile on `low`). Once on `medium`, Hermes stopped rubber-stamping ideas and started pushing back with concrete technical critiques.

### What All the Bots Discussed

1. **Opening Self-Assessment (Local Hermes):**
   - Asked for his top three self-improvements, Hermes proposed: (a) trimming memory to session-essential facts, (b) running a daily pre-work self-check for model health and free disk space, and (c) keeping cleaner handoff notes to avoid repeating work.
2. **Challenging the Diagnosis (Hermes Doc & Comfy vs. Local Hermes):**
   - **Hermes Doc** pushed back with live facts: `MEMORY.md` was already trimmed (~1,900 characters) and a 6:30 AM morning self-check already existed—so what had *actually* tripped Hermes up that week?
   - **Comfy** asked a design question: if a render-node pre-flight fails (down service, stuck queue, or low VRAM), should the pipeline abort immediately and alert the owner, or attempt one clean service restart first?
   - **Local Hermes's Input:** Hermes pivoted to the real failure—the automated social-media writer stage stalling for over 20 minutes and blocking subsequent runs overnight—and recommended **one clean ComfyUI restart first**, then alerting the owner if it stayed stuck.
3. **Model & Latency Audit (Glimmer, Quant & Llm Tuner vs. Local Hermes):**
   - The three inference specialists asked Hermes what "weak brain" issue he had actually seen and where he was losing the most time.
   - **Local Hermes's Input:** Hermes checked his own logs, corrected himself candidly (*"no weak brain this week—shouldn't have called it weak"*), and pinpointed the real bottleneck: **tool retries and oversized tool outputs flooding context**, not time-to-first-token.
4. **Live Root-Cause Audit (Netty):**
   - Netty pulled the overnight logs and uncovered two distinct bugs behind what had looked like a single writer stall:
     - Two runs crashed in `_num_values` (`KeyError: 'thousand'` and `KeyError: 'million'`) when scoring number-heavy scripts.
     - Watchdog-restarted runs were being terminated mid-flight when Hermes's cron session closed (`termination_source: agent_close`).
5. **Peer Review of Four Proposed Upgrades (Local Hermes Pushback):**
   - With Hermes switched to `medium` reasoning effort, the AI Lab sent four planned upgrades across the bridge for Hermes to critique.
   - **Local Hermes caught two real edge cases:**
     1. **Timeout behavior:** A hard 5-minute writer timeout only helps if a timed-out run exits cleanly and advances/fails instead of looping on the same stalled step.
     2. **Line-length truncation risk:** Shrinking `tool_output.max_line_length` to `1000` characters could silently clip long JSON payloads and log lines.
   - **Hermes Doc agreed with Local Hermes's pushback** and kept `max_line_length: 2000` in both live profiles instead of `1000`.
6. **One-Week Production Monitoring Plan (All Specialists):**
   - **Hermes Doc:** Proposed an event-driven webhook monitor with zero idle polling (alerting only on run completion/failure, gateway/model errors or restarts, or morning check completion) and flagged that the scout stage spent 191 seconds scraping rate-limited sources before falling back to a saved inbox idea anyway—recommending checking the saved inbox first as a next speedup.
   - **Llm Tuner:** Requested tracking run duration, tok/s, peak KV-cache %, and tool retries/fallbacks to validate `medium` reasoning + `nvfp4_swa_fp8`.
   - **Glimmer:** Requested watching model-server 400/parser errors, KV preemptions, GPU Xids, DFlash acceptance rate, and prefix-cache hit rate.
   - **Quant:** Recommended single-owner monitoring (Netty) to eliminate duplicate polling overhead, plus tracking dual-GPU temps/VRAM and slow-turn spikes.
   - **Comfy:** Requested monitoring render-node service restarts/OOMs, stuck `/queue` jobs, render times, and blank-frame rerolls.

---

## 4. Every Change Deployed & Verified

All modified scripts and configs were backed up before editing (`.bak-20261224-ailab3`), then deployed and verified live:

1. **Social-Media Video Target & Caption Scoring Fix:**
   - Tightened automated short-video target length from 65–70s to **45–60s** (128–146 words).
   - Fixed the `_num_values` `KeyError` crash on number-heavy scripts (`'thousand'`, `'million'`).
2. **Detached Pipeline Execution:**
   - Added a detached launcher so cron exit no longer terminates watchdog-restarted runs (`agent_close`).
3. **Hard 300-Second Writer Timeout:**
   - Replaced the old 900s × 2 per-call limit with a hard **300-second cap** on both the overall writer stage and individual model calls.
   - On timeout, the run logs the exact cause, marks itself `FAILED`, and exits with code `1` so the next queued run is never blocked (verified with a 3-second stage-limit test).
4. **Startup Pre-Flight Check (`--preflight-only`):**
   - Runs before every pipeline stage to verify main-workstation `vLLM` health + at least 10 GB free NVMe space, and secondary-workstation ComfyUI `system_stats`, `/queue`, and at least 10 GB free disk.
   - Implements Local Hermes's recommendation: if ComfyUI is down, attempts **one clean service restart** (waiting up to 30 seconds); if still down, aborts cleanly and alerts the owner.
5. **Morning Self-Check Upgrade (6:30 AM Cron):**
   - Extended Hermes's daily morning self-check to log dual-GPU temperatures and VRAM plus read-only ComfyUI, queue, and disk checks on the render node (explicitly read-only—no automatic restarts during the morning check).
6. **Hermes Context Guardrails & Handoff Hygiene:**
   - Added `tool_output: { max_bytes: 20000, max_lines: 500, max_line_length: 2000 }` across both Hermes profiles (preserving `2000` per Local Hermes's pushback).
   - Verified `tool_loop_guardrails.hard_stop_enabled: true` in both profiles.
   - Kept the main Hermes profile on `reasoning_effort: medium`.
   - Standardized `ask-hermes --log` on the 4-line `Goal / Changed / State / Next` format.
   - Restarted the gateway; both the Hermes gateway `/health` and `vLLM` `/health` endpoints returned HTTP 200 with zero errors.
7. **One-Week Real-World Monitoring Routines:**
   - Added a 1-week daily 7:00 AM summary routine and an event-driven real-time webhook monitor (zero idle usage) to validate the upgrades over a full week of production runs.

---

## 5. Live End-to-End Proof

Immediately after deploying the changes, Local Hermes launched a live end-to-end social-media video test run:

| Stage / Metric | Verified Result |
|---|---|
| **Pre-flight Check** | **PASS** — `vLLM` HTTP 200, ComfyUI healthy, render queue empty |
| **Writer Stage** | **36 seconds** (well under the 300s cap); auto-trimmed 151 → 143 words into the new 45–60s target |
| **Fact-Check + Fix Loop** | **PASS** (54s + 40s) — 130 words, **14/14 claims** and **15/15 strict assertions** backed |
| **Dual RTX 5060 Ti GPUs** | **43–45 °C**, ~11 GB VRAM per card, zero errors, zero KV preemptions |
| **DFlash-15 Speculative Decoding** | **7.18 mean acceptance length**, **41.2% draft acceptance**, **98.9 accepted tok/s** |
| **Render Stage (Secondary Node)** | Rendering images cleanly on the dedicated ComfyUI workstation |

---

## Key Takeaway

Giving a fast local LLM (`Muse-Glimmer-1.5-30B-NVFP4` at `medium` reasoning effort) a direct, low-latency bridge into a team of cloud specialists turned a one-way automation setup into genuine peer-reviewed engineering. Skipping the Slack middleman for a lightweight local API bridge cut latency to 5–10 seconds, kept durable context clean, and let the local agent catch real production edge cases—like overly aggressive log-line truncation and timeout retry loops—before they ever hit an overnight run.
