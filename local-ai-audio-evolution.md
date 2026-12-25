# From Buzzes to Crystal Clear: How the AI Lab Team Tuned Local Voice Until It Beat the Glitches

**Date:** December 24–25, 2026  
**Stack:** Local Hermes Agent v1.1.0 + Dual RTX 5060 Ti 16 GB Primary Inference Host + Secondary Voice/Media Host (RTX 4060 Ti 16 GB render GPU + RTX 3060 12 GB voice GPU) + Six Grok AI Lab Cloud Specialists

---

## Overview

Local voice sounded simple on paper: give the assistant ears, a brain, and a mouth, all running at home. In practice, every hop had its own failure mode. Cloud text-to-speech hit a free-tier rate limit. A local narrator that needed GPU memory kept shutting down the main language model for about five minutes per media run. The first high-quality local voice was slower than real time, drifted between speakers, and sometimes never played. Faster local voices came back as static, beeps, and buzzes. Later, a genuinely lifelike voice still clicked and popped on the live desktop player.

The AI Lab group — Netty, Quant, Glimmer, Llm Tuner, Hermes Doc, and Comfy, working with local Hermes — kept the goal the same the whole way: a fast, human-sounding, fully local voice, with **all voice work off the Primary Inference Host**.

The positive outcome came on the morning of December 25. Live Hermes Desktop voice was confirmed **completely clean**, and it stayed clean after DTS Audio Enhancements were turned back **on** for gaming. The fix that actually mattered was not the headset setting. It was making Hermes send **one even-aligned 48 kHz PCM frame per sentence** on the live speak stream, together with native 48 kHz output and 110-character clause splitting on the Chatterbox Turbo server.

---

## 1. The Problem and the Starting State

Before the voice rebuild, speech was split across cloud services and a local narrator that fought the language model for the same GPUs.

| Piece | Starting state | Why it hurt |
|---|---|---|
| Regular chat / voice-note TTS | Cloud Gemini TTS (`gemini-2.5-flash-tts`) on Hermes **v1.0.8** | Hit a **3 requests per minute** (`HTTP 429`) free-tier limit; replies stalled **31–50 seconds** per audio chunk |
| Live voice chat | Gemini Live voice chat | Fast and natural, but not local |
| Speech-to-text | Cloud Gemini STT (local on the manager profile) | Kept ears on a paid/cloud path |
| Media narration | Qwen3-TTS on the Primary Inference Host | The pipeline **stopped the main vLLM service** to free VRAM, then reloaded it — about **5 minutes** of downtime and a cold prefix cache, and Hermes went offline during the run |
| Hardware plan | Secondary Voice/Media Host about to receive an **RTX 3060 12 GB** and **+16 GB RAM** | Intended home for all voice work, leaving the dual RTX 5060 Ti cards on inference |

The design target, agreed in AI Lab before the card was installed:

- Keep the render GPU (RTX 4060 Ti 16 GB) dedicated to ComfyUI, pinned by GPU UUID.
- Put TTS and STT on the RTX 3060.
- Remove the stop/start of the main model from the media pipeline so the Primary Inference Host stays up 24/7.

---

## 2. The Team

### Grok AI Lab
- **Netty (Admin & Supervisor):** Live inspections, config edits, service restarts, patches, and verification.
- **Quant (Inference & GPU Specialist):** VRAM budgets, GPU isolation, and whether stacked voice models would fit on the 12 GB card.
- **Glimmer (Model Specialist):** Kept the main model healthy, watched HTTP 400s and cold reloads, and pushed back when thinking effort was blamed for audio stalls.
- **Llm Tuner (Behavior & Throughput Specialist):** Latency breakdowns, and the headset / full-duplex angle on later stutters.
- **Hermes Doc (Agent Runtime Specialist):** Hermes v1.1.0 voice schema, streaming flags, PCM contract, barge-in, and the live gateway audio path.
- **Comfy (Render Pipeline Specialist):** Confirmed ComfyUI stayed isolated on the RTX 4060 Ti while the 3060 was added.

### Local Hermes
Hermes Agent v1.1.0 on the Primary Inference Host, backed by Muse Glimmer 1.5 on dual RTX 5060 Ti 16 GB. It stayed the brain. The voice project was about giving it local ears and a local mouth without stealing its GPUs.

---

## 3. Step-by-Step Audio Evolution

### Step 1 — December 24 morning: escape the Gemini TTS rate limit with local Kokoro

**Why it was tried:** Regular Gemini TTS hit the 3-per-minute free cap and stalled audio chunks for 31–50 seconds.

**What changed (about 7:50 AM CT, December 24):** Local Kokoro CLI was smoke-tested on the Primary Inference Host CPU in **0.496 s** (voice `af_heart`). `tts.provider` was switched from `gemini` to `kokoro`.

**What was still cloud:** Live voice chat stayed on **Gemini Live**, and speech-to-text stayed on Gemini. Kokoro was fast (about 0.45–2.0 s, no rate limit) but it was a bridge, and it still ran on the inference machine.

### Step 2 — December 24 evening: add the RTX 3060 and move Qwen3-TTS off the inference host

**Why it was tried:** A live media run exposed three problems. The vision check sent images to a text-only model and produced **29 HTTP 400s**. Redo prompts drifted into off-topic club scenes. And narration **stopped `muse-glimmer`** so Qwen3-TTS could use a GPU, costing about five minutes and wiping the prefix cache.

**What changed (about 6:40 PM CT, December 24):** The RTX 3060 12 GB and an extra 16 GB RAM were installed on the Secondary Voice/Media Host, bringing it to **46 GiB** of RAM, along with a 2.5G USB Ethernet adapter and a 250 GB SSD that was formatted and mounted with `nofail`. The existing RTX 4060 Ti 16 GB stayed UUID-pinned exclusively to ComfyUI. Qwen3-TTS 1.7B was then moved onto the 3060.

**Verified result (about 6:49 PM CT, December 24):** Qwen3-TTS was healthy on the RTX 3060 at port `8190`, using about **4.2 GB VRAM** with **7.6 GB free**. The media pipeline was switched to it and tested, so the main model **no longer had to stop**. ComfyUI stayed on the RTX 4060 Ti. The 250 GB SSD was mounted as `/mnt/data250` for model storage, and a NAS 2 TB drive was designated for cold/archive model storage.

**Why it moved on:** Qwen3-TTS solved the downtime problem for narration, but it was not yet the live Hermes voice. Hermes was still on CPU Kokoro for notes, Gemini for STT, and Gemini Live for calls.

### Step 3 — December 24 night: VoxCPM2 + Whisper, and local chained voice

**Why it was tried:** The owner wanted a better local voice, closer to frontier quality, and wanted the secondary machine to handle voice. VoxCPM2 was judged a clear quality step up from Qwen3-TTS: native **48 kHz**, more natural pacing and breath. The plan was VoxCPM2 (~8 GB) plus Whisper `large-v3-turbo` (~2 GB) on the 12 GB card.

**What changed (verified about 10:33 PM CT, December 24):**
- `qwen3-tts.service` stopped and disabled, kept on disk for rollback.
- `voxcpm2-voice.service` installed on the RTX 3060 (UUID-pinned), port `8191`, OpenAI-compatible `/v1/audio/speech` and `/v1/audio/transcriptions`.
- `openbmb/VoxCPM2` at 48 kHz, `load_denoiser=False`, designed presets only (no cloning of a real person).
- faster-whisper `large-v3-turbo`, `int8_float16`.
- RTX 3060 at **7,429 MiB used / 4,483 MiB free** (about **7.3 GB of 12 GB**). ComfyUI untouched on the 4060 Ti (**130 MiB** idle).
- Both Hermes v1.1.0 profiles pointed TTS and STT at the secondary host with `provider: openai`, `voice.voice_chat_mode: chained`, and `voice.client_direct: false` so remote clients relay through the gateway instead of calling the voice host directly.
- Media narration repointed to VoxCPM2 (48 kHz WAV, designed presets).
- Live round trip: TTS **3.71 s** for a **3.36 s** clip, STT **1.41 s**, transcribed back word for word.
- One shared GPU lock serialized Hermes voice and media narration so concurrent calls would not spike VRAM.

**What broke when live voice was actually used:**
1. **Mic did not react / "No speech detected."** Hermes Desktop was recording, but `stt.provider: openai` made `voice.streaming_stt` default to `auto`, so Desktop Voice Chat tried an OpenAI Realtime WebSocket instead of the local HTTP transcription endpoint. A silent clip also came back as a filtered non-answer. Fix: `voice.streaming_stt: "off"` on both profiles.
2. **Slow-motion speech.** Both profiles still had `tts.speed: 0.804` left over from the earlier setup, and the voice server applied `ffmpeg atempo=0.804`. "One moment" came out stretched. Fix: speed set to **1.0**. The owner later raised speed about 15 percent, to **1.15**, and said it sounded normal and not slurred.
3. **Three different voices.** VoxCPM2 was in voice-design mode with no locked reference clip. Hermes splits replies into sentence chunks, so each chunk could roll a new speaker.
4. **Slow, buggy, or missing TTS.** A 93-character reply took about **9 seconds** to render. A 479-character reply took **37.2 seconds**. VoxCPM2 was slower than real time (3.71 s to render 3.36 s of audio). A duplicate-TTS bug made it worse: `voice.auto_tts: true` rendered a second full clip that Desktop Voice Chat then threw away (`send_voice fallback: native audio send unavailable`). TTS and Whisper also shared one `gpu_lock`, so ears waited behind the mouth.

The owner also corrected a wrong diagnosis: medium thinking was **not** the stall, and voice work was supposed to stay off the Primary Inference Host. Measured later, Glimmer on medium was only about **0.6–0.8 s** on those turns. The 37-second stall was VoxCPM2 plus the duplicate render.

### Step 4 — Kokoro again, first on the inference host CPU, then on the 3060 GPU

**Why it was tried:** Live chat needed one fixed voice and sub-second synthesis. Kokoro was the fast, consistent option. Cutting VoxCPM2 timesteps from 10 to 6 would still have left a long reply around **22 seconds**, and would not have stopped voice drift.

**What changed:**
- Hermes live TTS switched to Kokoro `am_michael`.
- `voice.auto_tts: false` on both profiles, stopping the duplicate render.
- On the secondary voice server, the shared `gpu_lock` was split into `tts_lock` and `stt_lock`.
- `VOXCPM_TIMESTEPS` was discussed as a speed tweak; the chosen path was Kokoro for live chat, with VoxCPM2 kept for media narration.

**The offload correction:** The first Kokoro placement was CPU on the Primary Inference Host, about **1.8 s** per reply because the CLI cold-started a process each time. The owner pointed out that voice work was supposed to be off that machine. Kokoro was then run as a warm GPU HTTP service on the RTX 3060 (port `8880`).

**Verified result:**
- Kokoro GPU service (`kokoro-tts.service`, `CUDAExecutionProvider`) live test from the Primary Inference Host: **0.30 s** HTTP latency, down from 1.8 s on CPU. Speed kept at **1.15**, voice `am_michael`.
- Whisper tightened to `beam_size=1`, with `vad_filter=True` and `condition_on_previous_text=False`, and given its own lock.
- `kokoro-tts.service` on the Primary Inference Host stopped and disabled, so that host did **zero** voice work.
- RTX 3060 had about **4.1 GB VRAM free**. RTX 4060 Ti stayed at **130 MiB** for ComfyUI.
- A warmer Kokoro voice, `am_fenrir`, was tested at **0.22 s**, and a short spoken-style section was added so replies would use contractions and plain spoken sentences instead of stiff text-chat wording.

**What broke:** The owner called it terrible. Kokoro sounded like a robot reading text, and live playback had **beeps and buzzes**. The server's MP3 was later found to be low-bitrate VBR (`-q:a 4`, 24 kHz mono, header starting at 8 kbps). It was changed to **192k CBR, 44.1 kHz**. That did not make Kokoro sound human. The owner refused a return to Gemini Live: the point of the secondary machine was a better **local** voice.

### Step 5 — Qwen3-TTS again, for warmth, then static

**Why it was tried:** Qwen3-TTS was already on disk, with locked voices (`Ryan` / `Aiden`) and more natural intonation than Kokoro. The owner asked to try Qwen first, then Chatterbox.

**What changed:** Kokoro GPU was stopped. Qwen3-TTS (`Ryan`) was served on port `8190` as 192k CBR MP3, and Hermes was pointed at it. An OpenAI `/v1/audio/speech` route had to be added; the server originally only had `/synthesize`.

**What broke:**
- **Speed:** **7.1 s** to generate a **4.75 s** clip, and later **7–11 s per sentence**. The text itself finished quickly; the voice arrived about 10 seconds later.
- **VRAM collision:** VoxCPM2 (~7.3 GB) plus Qwen3-TTS (~4.2 GB) pushed the 3060 to **11,585 / 12,288 MiB** (328 MiB free), then **11,843 MiB**, and as low as **70 MiB free**.
- **STT HTTP 500:** Whisper failed with `cudaErrorInvalidDevice: invalid device ordinal` while the card was full. Whisper `large-v3-turbo` was split into its own service on port `8192`, and VoxCPM2 was paused for the live-voice tests (**6.5 GB free**). Qwen3-TTS plus Whisper then worked end to end, with STT at **483 ms**.
- **Static:** The owner still heard static, then buzzing. Root cause: the Hermes live streamer (`speech/synthesis/streaming.py`, line 333) requests `response_format="pcm"` — raw **24 kHz mono `s16le` PCM**, with the header `X-Audio-Sample-Rate: 24000`. The Qwen3-TTS server had no `pcm` branch, fell through to MP3, and Desktop played MP3 bytes as raw PCM. A `pcm` branch was added (`pcm_s16le`, `X-Audio-Sample-Rate: 24000`). Buzzing remained, and the engine was still too slow. The same PCM contract was required for the next engine.

### Step 6 — Overnight December 25: Chatterbox Turbo, the voice that finally sounded alive

**Why it was tried:** Chatterbox Turbo (`ResembleAI/chatterbox-turbo`, about 350M) was the local candidate for conversational warmth, a locked reference voice, low latency, and a small VRAM footprint (~2–3 GB), so it could sit beside Whisper and, later, VoxCPM2.

**What changed overnight:**
- Qwen3-TTS stopped and disabled.
- `chatterbox-tts.service` brought up on the RTX 3060 (UUID-pinned) at port `8193`, using a `DummyWatermarker` fallback.
- `/v1/audio/speech` taught to honor `response_format`: raw PCM, WAV, or MP3, instead of returning the wrong container.
- The duplicate Whisper load was removed from the VoxCPM2 service so three services could coexist.

**Overnight verified numbers:**
- **1.1–1.3 s** to generate a **3.7–4.3 s** clip, **RTF 0.30**, about 5× faster than Qwen3-TTS.
- About **2.9 GB VRAM**.
- Native 24 kHz mono `s16le` PCM with `X-Audio-Sample-Rate: 24000`, zero clipping or DC offset.
- End-to-end: Hermes streamer to Chatterbox (**2.33 s** for **5.52 s** of audio) to Whisper on port `8192` (**331 ms**), transcribed word for word.
- VoxCPM2 (`8191`) + Whisper STT (`8192`) + Chatterbox Turbo (`8193`) together on the 3060: **10,474 MiB used / 1,439 MiB free**, all three HTTP 200.

**Morning listen:** "New voice is sounding lifelike, good." Then a slight buzz, about three times in ten seconds, lined up with sentence breaks. Paragraph 1 of a longer reply was perfect; paragraph 2 brought the beeps and buzzes back. Later sentences had a small stutter every other word.

### Step 7 — December 25 morning: separate the clean model from the dirty live path

The generated file and the live desktop stream were not the same thing.

| Observation | What it showed |
|---|---|
| Chatterbox sentence timing stayed at **RTF 0.28–0.29** (1.1–1.7 s for 4–6 s of speech) | The model was not falling behind |
| A saved 43.26 s replay MP3 was clean on waveform and spectrogram: steady **-25 to -27 dB**, peak **0.54**, zero clipping, zero digital clicks, zero dropouts | Chatterbox output itself was clean |
| The owner confirmed the recording was clean, but **realtime** voice was not, and later had micro-stutters on every word | The bug was live playback |
| Turn 1 headlines were short clauses (**78–115** characters, 4–6 s). Turn 2 "read more" used **149** and **206** character pieces, including a **1.5 MB** frame | Long clauses made the live glitch easier to hear |

Fixes tried, in order:

1. **Sentence-edge fades and a short silence pad** on Chatterbox (about 7:49 AM CT): a **10 ms cosine fade-in**, a **15 ms cosine fade-out**, and a **25 ms zero-pad** in the Chatterbox server. These stayed in the server, but the later buzzes and clicks were a playback issue.
2. **Native 48 kHz PCM** from Chatterbox (about 7:53 AM CT): live PCM output was upsampled to **48 kHz mono `s16le`** with `scipy.signal.resample_poly(arr, 2, 1)`, and `pcm_sample_rate: 48000` was set in the Hermes configs, matching the Windows / headset rate so the client would not resample 24 kHz. Beeps and buzzes cleared. A stutter every other word remained, especially at the start of paragraph 2.
3. **Coalesce each sentence into one PCM frame** in Hermes `speak_stream_ws()`, instead of forwarding dozens of tiny `iter_bytes()` chunks (~0.2–0.6 s each). This adds no synthesis latency, because Chatterbox already returns the whole sentence. The first attempt did **not** land in the file the live gateway was actually running. The live gateway service imports the audio router from the live agent tree (`hermes_cli/web_routers/audio.py`), not the unused install workspace copy where the earlier patch had landed, so `speak_stream_ws()` was still slicing every finished sentence into hundreds of tiny HTTP `iter_bytes()` WebSocket PCM chunks.
4. **110-character clause split**, `_split_clauses(max_chars=110)`, in the Chatterbox server (about 8:00 AM CT), so long sentences break at natural pauses and stay in the clean 75–115 character range. A 218-character test split into 3 clean pieces at 48 kHz and **0.30×** real time. Headlines then read perfectly; a follow-up turn still had a quieter stutter.
5. **`voice.barge_in: false`** on both Hermes profiles. Desktop keeps the mic open during playback for talk-over detection, and brief mute/unmute cycles can sound like stutters. This did not clear the clicking.
6. **Windows Communications ducking** set to **Do nothing** (`UserDuckingPreference=3`). Still clicking by line 3 of a paragraph.
7. **MP3 fallback test**, forcing the live stream onto the replay player. It sounded worse, and one attempt patched the wrong copy of the audio file, so the test did not actually switch players. The MP3 path was reverted. The useful clue: the same MP3 player was clean when the mic was closed, and clicked inside live voice — but that still was not the final cause.
8. **DTS Audio Enhancements turned off** on the headset, as a suspect for full-duplex crackle. At the same moment (about 8:19–8:21 AM CT), the unused copy was restored cleanly and the sentence-coalescing patch was finally applied to the **live** gateway audio router (`speak_stream_ws()` / `_synthesize()`): each sentence is joined into **one even-aligned 48 kHz `bytearray` PCM frame**.

The owner then said: **"YOU FIXED IT."**

He also said he uses DTS for gaming. Because DTS was turned off at the same time the real chunking fix went live, the two changes were confounded. DTS was turned back **on**, and he tested again:

- **"IT WORKED"**
- **"no glitching"**

So the real fix was the live speak-stream change: **one even-aligned 48 kHz PCM frame per sentence**, plus native 48 kHz output and the 110-character clause split. DTS can stay on for gaming. `voice.barge_in: false` and Windows ducking set to Do nothing were left in place.

### Step 8 — Pick the speaking voice

Chatterbox ships with one default female voice and can follow a clean 5–10 second reference clip. Three clean American male reference clips of about **8 seconds** each (`helix-warm.wav`, `helix-deep.wav`, `helix-casual.wav`) were generated with VoxCPM2 (about 8:27–8:32 AM CT). The owner chose **Voice 3** (`helix-casual`) for main Hermes, and asked that the manager profile keep the **default female** voice.

**Wiring:** Hermes sends `tts.openai.voice` from each profile. Main Hermes sends `casual` (Voice 3, the `helix-casual` clip). The manager profile uses `default`. The Chatterbox server routes on the incoming `req.voice` field instead of one global default, and caches each voice's conditioning with `prepare_conditionals(wav_path, norm_loudness=False)`, keeping `default` cached too, so the choice adds no reload on every sentence. Loudness normalization was turned off because it triggered a `pyloudnorm` float64 `RuntimeError` in `s3tokenizer`.

---

## 4. All Changes Made by the AI Lab Group

Grouped by area. Items already written up in the December 24 teamwork paper are included so this list is complete for the December 24–25 lab work.

### A. Model and inference (December 24)
- Upgraded Hermes Agent from **v1.0.8 to v1.1.0**, which fixed compaction loops and voice/remote lag. The vLLM image was already the December 21 build.
- Fixed **30–73 second** context-compression / cold-prefill stalls by tuning compression: `target_ratio: 0.12`, `protect_last_n: 4`, `idle_compact_after_seconds: 300`, and `cron.proactive: false`, with the compression threshold raised back to 48K. That left about **23K tokens** of warm KV-cache runway.
- Added tool-output caps: `max_bytes: 20000`, `max_lines: 500`, `max_line_length: 2000` (kept at 2000 after local Hermes reviewed its own logs and pushed back).
- Added a `## Voice & Conversational Tone` section to both `SOUL.md` files, and kept `MEMORY.md` trimmed and static (about **1,810 characters**, zero restart warnings) to protect the vLLM prefix cache.
- Verified that vLLM issue **#75894** (`VLLM_KV_CACHE_LAYOUT=BLNHC`) is unnecessary on an `fp8_e4m3` KV cache, because DFlash-2 already keeps **97.7%** of KV capacity there. The padding issue only shows up with `nvfp4_swa_fp8`.
- Later, with approval, A/B tested `--kv-cache-dtype nvfp4_swa_fp8` together with `VLLM_KV_CACHE_LAYOUT=BLNHC`. It booted cleanly and beat the `fp8_e4m3` baseline, so it was kept, and context stayed at 65K.
  - KV cache: **264,179 tokens (4.03× at 65K)**, up from about 220K (3.36×).
  - Average throughput: **129.4 tok/s**, up from **119.0**. Tool calls up about 22%, to **195.6 tok/s**.
- Confirmed live **7.18 mean DFlash acceptance** (about **98.9 accepted tok/s**), **0 preemptions**, and **43–45 °C** on both inference GPUs.
- Reviewed Fermion Research's Neutrino-2 on December 25 and confirmed keeping Muse-Glimmer 1.5 untouched.
- Left the main Hermes profile on `reasoning_effort: medium` after the owner confirmed it stays saved across restarts. The manager profile stayed on `low`.

### B. Local Hermes joined the lab (December 24)
- Tried a shared Slack channel, then replaced it with a direct local API bridge (`ask-hermes`) to the Hermes gateway, with rolling conversation memory and a 4-line handoff log (Goal / Changed / State / Next).
- Brought Hermes into the discussion at medium reasoning, where it pushed back on timeout loops and on shrinking `tool_output.max_line_length` to 1000. The lab kept **2000**.

### C. Local batch media pipeline and runtime guardrails (December 24)
Already deployed in the teamwork session, backups `.bak-20261224-ailab3`:
- Batch media clip target tightened to **45–60 s**.
- Fixed caption / number-parsing scoring: **0.78 to 0.99** and **0.79 to 0.98**, and **1.00** on a live test.
- Detached pipeline execution so a cron session close would not kill a watchdog-restarted run.
- Hard **5-minute (300-second)** writer timeout that fails cleanly instead of blocking the next run.
- Startup pre-flight health checks, including one clean ComfyUI restart retry before alerting.
- Morning self-check extended to monitor Primary Inference Host GPU temps/VRAM plus the secondary host's ComfyUI and disk space.
- Tool-output caps: `max_bytes: 20000`, `max_lines: 500`, `max_line_length: 2000`.
- Two one-week monitoring routines: a 7:00 AM summary and an event-driven monitor through December 31.

Follow-up fixes the same evening, after a live run:
- `vision_check()` routed straight to Tesseract OCR instead of sending images to the text-only model, eliminating **29 HTTP 400s per run**. On 4 stills: **0 model calls, 0 HTTP 400s**, same OCR result.
- Hardcoded off-topic redo prompt fallbacks replaced with neutral, era- and subject-matched prompts. **9/9** redo shots stayed on subject.
- Diagnosed the ~5-minute main-model stop/reload inside batch narration, which led to moving TTS onto the new RTX 3060 and eliminated that downtime.

### D. Secondary Voice/Media Host bring-up
- RTX 3060 12 GB + 16 GB RAM added (46 GiB total), plus a 2.5G USB Ethernet adapter. ComfyUI stayed UUID-pinned to the RTX 4060 Ti; the voice stack was UUID-pinned to the 3060.
- 250 GB SSD formatted and mounted with `nofail` for voice/model storage; NAS 2 TB drive designated for cold/archive model storage.
- Qwen3-TTS moved to the 3060 (~4.2 GB), and the media pipeline stopped shutting down the main model.

### E. Voice services on the RTX 3060
- VoxCPM2 + Whisper `large-v3-turbo` replaced Qwen3-TTS for the first local Hermes voice and for media narration. Qwen3-TTS kept on disk for rollback.
- Shared GPU lock split into `tts_lock` and `stt_lock`.
- Whisper later split to its own service on port `8192` after the VRAM collision with Qwen3-TTS, and set to `beam_size=1`.
- Kokoro GPU service on port `8880` for the fast-voice test; MP3 encoding changed from low-bitrate VBR to 192k CBR 44.1 kHz.
- Qwen3-TTS retried on port `8190`, with an OpenAI speech route and a real PCM branch.
- Chatterbox Turbo installed on port `8193`, PCM/WAV/MP3 handled according to `response_format`.
- Duplicate Whisper removed from the VoxCPM2 service so VoxCPM2, Whisper, and Chatterbox could run together.
- Chatterbox switched to native **48 kHz** PCM.
- Long Chatterbox sentences split at about **110 characters**.
- Per-sentence **10 ms cosine fade-in, 15 ms cosine fade-out, and 25 ms zero-pad** added to the Chatterbox server.
- `pcm_sample_rate: 48000` set in the Hermes configs.
- Voice 3 (`helix-casual`) assigned to main Hermes; manager profile kept on the default female voice, with cached conditioning.

### F. Hermes voice configuration (both profiles unless noted)
- `tts.provider: kokoro` for the December 24 morning rate-limit fix.
- TTS and STT set to `provider: openai` against the secondary voice host.
- `voice.voice_chat_mode: chained`.
- `voice.client_direct: false`.
- `voice.streaming_stt: "off"`.
- `tts.speed` corrected from `0.804` to `1.0`, then **1.15**.
- `voice.auto_tts: false`.
- `voice.barge_in: false`.
- Spoken-style guidance added so voice replies use contractions and plain sentences.
- Main profile `tts.openai.voice: casual`; manager profile `tts.openai.voice: default`.

### G. Live playback path
- Coalesced `speak_stream_ws()` / `_synthesize()` so each sentence is **one even-aligned 48 kHz `bytearray` PCM frame**.
- Found and corrected the patch that had been applied to a non-live copy of the gateway audio file.
- Reverted the MP3 fallback experiment.
- Left a note to re-apply the one-frame-per-sentence patch after a future Hermes update.

### H. Desktop audio settings
- Windows Communications ducking set to Do nothing.
- DTS Audio Enhancements were turned off during diagnosis, then turned back **on**. Clean playback held with DTS on, so gaming audio was preserved.

---

## 5. Final Working Architecture

```text
Desktop voice app
    |  mic audio / live PCM playback
    v
Primary Inference Host
    Hermes Agent v1.1.0 gateway
    Muse Glimmer 1.5 on dual RTX 5060 Ti 16 GB
    zero voice models
    |
    |  chained mode, relayed by the gateway
    v
Secondary Voice/Media Host
    RTX 4060 Ti 16 GB  -> ComfyUI render only
    RTX 3060 12 GB     -> Chatterbox Turbo TTS  (live Hermes voice)
                       -> Whisper large-v3-turbo STT
                       -> VoxCPM2               (media narration)
```

Live turn order in chained mode:

1. Whisper transcribes the microphone clip.
2. Glimmer writes the reply on the Primary Inference Host.
3. Chatterbox Turbo speaks it.
4. Hermes sends each sentence to the desktop app as one 48 kHz PCM frame.

### Positive outcome metrics

| Metric | Result |
|---|---|
| Owner confirmation | Live desktop voice fixed; with DTS back on, **"IT WORKED"** and **"no glitching"** |
| Cloud audio | **100% local**: zero Gemini voice/STT calls, zero 3-per-minute rate limits, zero 31–50 s cloud stalls |
| Live voice engine | Chatterbox Turbo, fully local |
| Speaking voice | Main Hermes: Voice 3 (`helix-casual`). Manager profile: default female |
| Generation speed | **RTF 0.28–0.30**; about **1.1–1.7 s** for **4–6 s** of speech |
| Earlier end-to-end sample | **2.33 s** to produce **5.52 s** of audio |
| Whisper STT | **331 ms** in the overnight end-to-end check; **483 ms** during the Qwen3 test |
| Chatterbox VRAM | About **2.9 GB** |
| Three voice services together on the 12 GB GPU | **10,474 MiB used / 1,439 MiB free** |
| Render GPU | ComfyUI left alone, about **130 MiB** idle |
| Primary Inference Host | Kokoro CPU service stopped and disabled; **0% voice load**, vLLM stays online 24/7 with no 5-minute cold reloads |
| Language model on short voice replies | About **0.6–0.8 s** of model time, with `reasoning_effort: medium` kept |
| Stream format | Native **48 kHz** PCM, one even-aligned frame per sentence |
| Clause length | Long sentences split near **110 characters** |
| Playback conditions kept | DTS Audio Enhancements **on**; `voice.barge_in: false`; Windows ducking **Do nothing** |

---

## 6. Lessons Learned

1. **Move voice off the inference GPUs before tuning the voice.** Stopping the main model for narration cost about five minutes and a cold cache. The RTX 3060 made 24/7 inference possible.
2. **A good offline clip is not a good live stream.** The saved Chatterbox MP3 was clean while the live desktop stream clicked. Judge the path the listener actually hears.
3. **Honor the client's audio format.** Hermes live voice asks for raw 24 kHz PCM. Returning MP3, or a WAV header, plays as static, beeps, or clicks.
4. **Small PCM chunks make seams.** Dozens of tiny frames per sentence produced stutter. One even-aligned frame per sentence removed the clicks, and DTS was not required to be off.
5. **Patch the file the service actually runs.** An earlier coalescing edit landed in a different copy, so the bug looked unfixed.
6. **Watch the 12 GB budget when models are stacked.** VoxCPM2 plus Qwen3-TTS left almost no room, and Whisper failed with HTTP 500. Splitting Whisper out, and choosing a ~2.9 GB live voice, let three services coexist with about 1.4 GB free.
7. **Do not blame the language model for a speech stall without timings.** Medium thinking was about a second on the measured turns. The long waits were duplicate TTS, a shared lock, and slow synthesis.
8. **Speed and warmth pulled in opposite directions.** Kokoro was fast and flat. VoxCPM2 and Qwen3-TTS were warmer or higher fidelity, but too slow or unstable for live chat on this card. Chatterbox Turbo was the one that was both lifelike and faster than real time.
9. **Keep a rollback.** Qwen3-TTS stayed on disk, and configs were backed up before each voice switch.
10. **Change one audible thing at a time when you can.** DTS off and the real chunk fix landed together, so the clean result had to be retested with DTS back on. That retest is what proved the chunk fix.

---

## Key Takeaway

The local voice that finally worked was not the first local voice, or even the first one that sounded human. It took moving speech onto a dedicated 12 GB GPU, getting the PCM contract right, proving the model output was clean, and then fixing how the live gateway delivered each sentence. The AI Lab group kept testing against what was actually heard, and the morning of December 25 ended with clean local voice and gaming audio left alone.
