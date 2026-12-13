---
title: Ollama Offline & Bandwidth Fallback Guide
type: workflow-guide
status: active
created: 2026-12-08
tags:
  - ai-workflow
  - antigravity
  - bandwidth-fallback
  - daily-notes
  - local-llm
  - ollama
  - workflow-guide
---

# Ollama Offline & Bandwidth Fallback Guide

> **Core Principle:** Always prioritize our normal **Antigravity / Gemini Hydrogen** pipeline for heavy, multi-step, and vault-wide work. Use **Ollama** as a local bridge when Hydrogen bandwidth is temporarily exhausted (e.g., during a 1–3 day cooldown) so you keep momentum on everyday writing, summaries, and quick problem-solving without compromising your Obsidian vault's Gold Standard quality.

---

## 1. First Check Before Switching to Ollama

1. **Check Antigravity's Model Selector:** If only **Hydrogen** has hit its bandwidth limit, you may still have quota on another hosted model inside Antigravity (such as Flash or Pro).
2. **Remember Your 10-Day Catch-Up Window:** Your **Daily Note Synthesis** automation (`4:00 AM America/Los_Angeles` in `C:\Users\SparkyDesktop\.gemini\config\sidecars\daily-note-synthesis\sidecar.json`) automatically checks and catches up on the **past 10 days** of unsynthesized Daily Notes. Even a 3-day lockout will self-heal as soon as Hydrogen comes back online.
3. **Local Transcription Never Stops:** Your 3:00 AM pipeline (`run_daily_3am_pipeline.bat`) uses **faster-whisper** locally on your PC and calls **zero** cloud LLM APIs. All audio recordings continue transcribing and generating base Daily Notes normally while you wait.

---

## 2. Decision Matrix: Use Ollama Now vs. Wait for Hydrogen

| Task / Process | Use Ollama Now or Wait? | Why |
| :--- | :--- | :--- |
| **Daily Note Synthesis (Full Gold Standard)** | **Wait for Hydrogen** | Requires long-context synthesis across multiple transcripts, 15–30 exact tags, Master Subject Index routing, and strict schema compliance. The 10-day catch-up automation handles missed days automatically once Hydrogen returns. |
| **Gold Standard Dharma Talk / Retreat Reports** | **Wait for Hydrogen** | Requires deep doctrinal accuracy, canonical Pāli integrity, long transcripts, and vault cross-referencing. |
| **Multi-File Coding, Scripts, & Flood App Work** | **Wait for Hydrogen** | Needs Antigravity's full workspace tools, file editing, and terminal verification. |
| **3:00 AM Audio Transcription (`faster-whisper`)** | **Runs Automatically (No AI Quota)** | Runs 100% locally via `run_daily_3am_pipeline.bat` (`generate_unified_daily_report.py` + `verify_daily_report_health.py --no-llm`). |
| **Quick Writing, Editing & Living Mindfully Drafts** | **Use Ollama Now** | Great for drafting emails, ESCOM club notes, talk outlines, or polishing a paragraph in your gentle, inclusive `"we"` voice. |
| **Summarizing a Single Transcript or Article** | **Use Ollama Now** | Pasting one meeting note, Plaud/Linearity clip, or web article into `qwen3:8b` or `gpt-oss:20b` works well for fast takeaways and action items. |
| **Polishing a Single Voice Journal Reflection** | **Use Ollama Now** | Turning a raw Whisper dictation into clean prose (you can archive it into the monthly compendium later when Hydrogen is back). |
| **Everyday Tech / Windows / Android Questions** | **Use Ollama Now** | Fast offline Q&A for PowerShell commands, Samsung Galaxy S24 settings, Obsidian Markdown tables, or small Python snippets. |

---

## 3. Your PC Hardware & Best Local Models

Your desktop runs **CPU + System RAM** inference (no dedicated NVIDIA/AMD GPU VRAM):

- **CPU:** `Intel(R) Core(TM) i9-10850K CPU @ 3.60GHz`
- **RAM:** `31.84 GB` (~32 GB)
- **GPU:** `Intel(R) UHD Graphics 630` (integrated graphics)

Because inference runs on CPU and DDR4 RAM, **8B–12B dense models** and **Mixture-of-Experts (MoE) models** (which only activate ~3B parameters per token) give the best balance of intelligence and speed.

### Models Available for Your Setup

| Ollama Model | Status | Size | Best Use Case |
| :--- | :--- | :--- | :--- |
| **`qwen3:8b`** | **Already installed** | ~5 GB | Fastest usable everyday model for drafting, summarizing, and Q&A. |
| **`qwen2.5:3b`** | **Already installed** | ~2 GB | Ultra-fast lightweight tasks (simple cleanup, quick lists). |
| **`gpt-oss:20b`** | Optional pull | ~12–14 GB | Strongest **reasoning, structured logic, and careful analysis** per GB on CPU. |
| **`gemma4:12b`** | Optional pull | ~8 GB | Very clean **prose, instruction following, and tone matching** with plenty of RAM headroom. |
| **`qwen3:30b-a3b`** | Optional pull (MoE) | ~19 GB | Higher quality writing/reasoning (~3.3B active params per token), though initial prompt loading is slower on DDR4. |

To download an optional model when you have internet access:

```powershell
ollama pull gpt-oss:20b
# or
ollama pull gemma4:12b
```

---

## 4. Step-by-Step: How to Engage Ollama + Open WebUI

### Step 1: Make Sure Ollama Is Running in the Background
1. Open the **Start Menu**, type **Ollama**, and launch the **Ollama** app.
2. Newer versions of Ollama (`0.40.x`) open a desktop window showing a list of apps/integrations—you can simply **minimize or close that window** (Ollama stays running in your Windows system tray).

### Step 2: Open Your Docker Web Interface (Open WebUI)
Your **Open WebUI** Docker container (`open-webui` on `ghcr.io/open-webui/open-webui:main`) is already set up on port `8080`:
1. Open your browser and go to: **`https://chat.local/`** (via Caddy proxy, or `http://localhost:8080` directly)
2. Select your model from the top-left dropdown (e.g., `qwen3:8b`, `gemma3:12b`, or `gpt-oss:20b`).
3. Chat normally—much easier than PowerShell for pasting long transcripts or drafting essays!

*(Note: If `http://localhost:8080` ever doesn't load, open Docker Desktop or run `docker start open-webui` in PowerShell.)*

### Step 3: Optional — Pull Gemma 3 or Other Models
Right now you have `qwen3:8b` and `qwen2.5:3b` installed. To add **Gemma 3** (or **Gemma 4** / **gpt-oss:20b**) so it shows up in Open WebUI, run in PowerShell:

```powershell
ollama pull gemma3:12b
# or
ollama pull gemma4:12b
```

### Step 4: Alternative — Terminal Chat (If You Prefer PowerShell)
```powershell
ollama run qwen3:8b
```
- Type `/bye` when finished to exit and free up RAM.
- Check installed models anytime with `ollama list`.

---

## 5. Ready-to-Use Prompts for Local Ollama Sessions

### A. Living Mindfully Writing / Editing Prompt
> Use a gentle, non-prescriptive, inviting tone with the inclusive human "we" (no imperative commands like "do this" or "stop doing that"). Use simple, grounded everyday phrasing. Help me draft or refine the following text:

### B. Single Transcript / Meeting Summary Prompt
> Summarize the following transcript into: (1) Key Decisions & Action Items, (2) Main Topics Discussed, and (3) Any Notable Quotes. Do not invent details that are not in the text. Use clean Markdown tables where helpful.

### C. Clean Up Raw Dictation into Prose
> Clean up stuttered fragments and repetitive false starts into natural, readable paragraphs without changing my meaning or adding dramatic phrasing:

---

## 6. How to Resume Normal Operations When Hydrogen Returns

Once your Hydrogen bandwidth resets:
1. Close Ollama (or exit with `/bye`) so your 32 GB RAM is free.
2. Your `Daily Note Synthesis` scheduled automation will automatically catch up on up to **10 missed days** at 4:00 AM, or you can open Antigravity and ask:
   > *"Run our Daily Note catch-up & synthesis for any unsynthesized days while Hydrogen was out."*
3. Note that `llm_daily_synthesizer.py` currently only holds local file helpers (`gather_day_transcripts`, `apply_synthesis_to_daily_note`) plus the disabled legacy `GEMINI_API_KEY` function—normal operation never uses `GEMINI_API_KEY`.
