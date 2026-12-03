# CCSVP - Transcription Studio v.02

An open-source, local, audit-preserving qualitative Machine Learning (Whisper) transcription, verification, and LLM (optional and user-supplied) refinement suite.

**No installation • Uses On-Device WebGPU Acceleration • Privacy Aware**

Use with EDGE AND CHROME BROWSERS ONLY
---

*App designed December 2026 by: Dennis Mares, Center for Crime Science and Violence Prevention, Southern Illinois University Edwardsville.*  
*Gemini Flash 3.8 was used to generate most of the code base.*

**Contact us:** ccsvpbelleville@siue.edu | **Website:** [www.siue.edu/ccsvp](https://www.siue.edu/ccsvp)

# Quick Start
1. Open Chrome or Edge and navigate to page (https://maresccsvp.github.io/Transcription-Studio/) or locally save copy. Chrome works best (highest transcription speeds)
   
2. On first start assign a project folder. Whenever you transcribe a file a copy of the audio/video file will be sent there along with anything done in the studio; this allows you to go back later and continue working on files

3. To transcribe. Select a whisper model (the first time it will download the weights but should retain them for some time afterwards (depending on cache/privacy settings of browser) and select the timestamp format you want (or don't) in the output. Then either record audio or open an existing audio/video file (eg .wav, .mp3, .mp4 etc) and it will begin automatically with transcription job

4. After any manual cleanup you can have a local or cloud based LLM do further cleanup and/or translation. To do this set up the LLM in LLM config. Ollama models should be autodetected if you are running Ollama in your system tray, or you can specify any other endpoint you wish.



---

## Why This Tool Was Built

Qualitative researchers frequently face an impossible choice when transcribing audio:

* **Commercial Cloud Services (Otter, Descript, OpenAI, etc.):** Fast and easy, but violate Institutional Review Board (IRB) and ethics protocols by uploading sensitive human-subject interview audio to third-party servers.
* **Local Python/AI Packages (Whisper, WhisperX):** Private, but difficult to set up and generalize, requiring command-line tools, virtual environments, and C++ runtimes that are routinely blocked by locked-down enterprise IT policies.

**CCSVP Qualitative Studio** eliminates most problems. It executes OpenAI's Whisper model and local Large Language Models (LLMs) 100% inside your web browser using WebGPU hardware acceleration. The only install is the Whisper model(s) you want to use, which are placed in your browser cache for reuse. 

> *Note:* In a future release, we will add a Python version of this software that can be run locally and, with the correct hardware, will achieve much faster transcript speeds (up to 60x real-time). This HTML version is intended for users who just want it to work with minimal technical friction.

---

## Requirements

* **Browser:** Microsoft Edge or Google Chrome (Version 113+ with WebGPU enabled). As of now, this will **NOT** work on Firefox. Anecdotally, Chrome seems to perform best on speed (we achieved up to 11x real-time speeds in testing).
* **Hardware:** Any recent laptop or desktop with integrated or dedicated graphics should be able to run transcription (4GB+ VRAM/RAM). 
  * LLM elements require a fairly decent model for optimum accuracy; we recommend `Gemma4:26b` or similar. Smaller models may work but have a tendency to hallucinate. 
  * For local LLM functionality, a 12–16GB+ VRAM card is optimal (e.g., RTX 5070 or better). 
  * A LAN-connected GPU/cluster also functions (tested on an NVIDIA DGX Spark mini AI PC). 
  * OpenAI-compatible APIs work as well, but note that this involves sending data to the cloud.

---

## Launching the App

👉 **https://maresccsvp.github.io/Transcription-Studio/**

Alternatively, to run entirely offline locally, save the page in a local directory and open with Chrome or Edge from location 

---

## Functionality: The 4 Stages

### STAGE 1: Setup and Transcription
We recommend assigning a project folder at the start. This ensures all your exports live in one place and can be retrieved for later editing. For example, you can conduct a field interview, transcribe it, and hit **Save Session**. Later, open **Prior Session**, review the transcription, and add manual edits or LLM refinements. 

You can select multiple Whisper models. The `base` model is generally fine for English audio with acceptable sound quality. More challenging audio conditions and other languages may require heavier models (note that larger models run more slowly). 

The initial transcription cannot be edited in this window—this is an intentional design choice to preserve an immutable record of what the ML Whisper model recognized out of the box.

    [Audio File / Mic] 
           │
           ▼
    [Stage 1: Raw ASR] ─────────► Verbatim acoustic baseline (Read-Only)

---

### STAGE 2: Manual Refinement
Step two gives you an audio player and key bindings that allow you to mirror traditional pedal controls and speed. You can add edits and changes in the second text window as you like (click **Save Session** to commit). This stage gives the user full manual control; results can be used as-is or sent to Stages 3 and 4 for LLM processing.

           │
           ▼
    [Stage 2: Verified] ────────► Human listening, editing & diff tracking

---

### LLM Setup (Prior to Stages 3 and 4)
Prior to running Stages 3 and 4, ensure you have set up your LLM using the **LLM Setup** button. 

The easiest configuration is pulling local models running via [Ollama](https://ollama.com/). Ollama is free to run and provides open-weight models that download directly to your PC. Because it uses a predictable API, our app will scan your available models (click **Test & Pull Models**) and populate a dropdown list. 

* **LAN Servers:** You can connect to a server over Wi-Fi or wired networks by providing the server's IP address and port configured to receive OpenAI payloads.
* **Custom/Cloud APIs:** You can specify custom endpoints or commercial APIs, but be aware this breaks local data isolation and may violate IRB protocols.
* **Chunk-Safe Execution:** The studio automatically slices long transcripts into ~1,000-word paragraph-aware chunks before sending them to the LLM. It will never blow out context windows or hit token-length cutoffs on 60-minute interviews.
* **Emergency Interrupt:** If an LLM begins hallucinating or looping, hit the ⏹️ Stop button in Step 3 or 4 to immediately halt generation while keeping all text processed up to that point. Smaller models may occasionally get stuck repeating words or hallucinating tokens; this is your escape hatch to avoid wasted GPU cycles. If this happens, interrupt, save your session, close the browser, and restart to clear the GPU status.

---

### STAGE 3: LLM Refinement (Optional)
Step 3 refines the text to your preferences. LLMs excel at attributing speaker turns (Person A, B, C, etc.), removing filler words ("uh", "eh", etc.), and generally cleaning up conversational flow and common whisper hallucinations. 

This step provides several presets, but you can also add custom instructions that are injected directly into the LLM prompt. 

> *Note on Model Selection:* LLM results vary significantly based on model size. Small models are often unreliable at determining speaker turns and may hallucinate. Very large cloud models and certain APIs may trigger commercial safety guardrails when processing sensitive interview topics (e.g., violence, suicide, explicit language). Open-weight models in the 30B–120B range (such as Gemma, Qwen, or Llama) run on local/LAN hardware are ideal and respond well to the embedded prompts.

           │
           ▼
    [Stage 3: Refined] ─────────► Local LLM cleans stutters & sequences turns

---

### STAGE 4: LLM Translations (Optional)
Step 4 provides translation support. LLMs are generally adept at translating between major world languages, though they may struggle with localized dialects or low-resource languages. For translation tasks, larger and more capable models yield the best results.

           │
           ▼
    [Stage 4: Translated] ──────► Qualitative research translation (18+ languages)

---

## Specific Highlights

### Transcription & Replay Ergonomics
Designed specifically for the physical act of qualitative listening and transcribing:
* **Continuous Segment Timestamps:** Whisper naturally divides audio into speech clauses. Each clause receives its own exact timestamp (e.g., `[00:00:04]`, `[00:00:09]`).
* **CAQDAS Native Syntax:** Choose between NVivo (`[00:00:30]`), MAXQDA (`#00:00:30#`), or continuous raw text.
* **Interactive Audio Seeking:** Every timestamp marker in the workspace is an interactive token. Clicking any timestamp instantly seeks the audio player to that exact millisecond.
* **Auto-Rewind Context (1.5s):** Whenever you pause the audio to type and hit play again, the player automatically rewinds 1.5 seconds so you never lose conversational context.
* **Keyboard Ergonomics:**
  * `Ctrl + Space` : Play / Pause audio.
  * `Ctrl + Left Arrow` : Jump backward 3 seconds.
  * `Ctrl + Right Arrow` : Jump forward 3 seconds.
* **Playback Speed Toggles:** Instantly switch between `1.0x`, `0.75x`, `0.5x`, and `0.25x` pitch-preserved playback.
* **On-the-Fly Microphone Recording:** Hit **🎙️ Record Mic** to record live interviews or voice memos directly into the browser buffer with zero intermediate file saving.

### Local Project Folders & Session Persistence
The studio uses the browser's File System Access API to deliver true desktop-like file management:
* **Connect a Project Folder:** Click **📁 Project Folder...** and select any local directory on your computer (e.g., `D:\ResearchProjects\Study_Alpha\`).
* **One-Click Session Saving:** Click **💾 Save Session**. The application writes `<session_id>.session.json` directly into your folder and automatically saves an archived copy of the audio file alongside it.
* **Recall Anytime:** Click **⏮️ Prior Sessions**. The studio scans your project folder, lists all past sessions with participant IDs and completion tags, and reloads any session with one click—restoring all four transcript boxes, the audio player, and interactive timestamps.
* **Quick Export:** Clicking **📄 Export .txt** saves a plain text audit file directly to your downloads folder if you prefer not to manage project folders and just need a fast transcription.

---

## Standardized Evidentiary Audit Trail Sample

Clicking **📄 Export .txt** generates a structured audit log suitable for qualitative research archives:

    ===============================================================================
    CCSVP Transcription Studio: AUDIT TRAIL
    ===============================================================================
    Generated:            2026-12-01T21:30:00.000Z
    Session ID:           Participant_01_20261201_143000
    Archived Audio File:  Interview_Audio_P01.mp3
    Audio Duration:       00:42:15
    Cryptographic SHA256: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
    Whisper Engine:       WebGPU ONNX (onnx-community/whisper-base)
    Acoustic Speed:       8.4x Real-Time (301.2s)
    LLM Engine:           llama3.1:latest @ http://localhost:11434/v1
    Manual Word Edits:    14 edits relative to verbatim acoustic baseline
    Target Language:      English
    ===============================================================================

    --- 1. STAGE 1: RAW TRANSCRIPT (VERBATIM EVIDENTIARY RECORD) ---
    [00:00:04] Um, well, I think we first started the project back in 2021.
    [00:00:09] And it was, uh, really difficult to get everyone together.

    --- 2. STAGE 2: MANUALLY VERIFIED & EDITED TRANSCRIPT ---
    [00:00:04] Um, well, I think we first started the project back in 2021.
    [00:00:09] And it was, uh, really difficult to get everyone together on Zoom.

    --- 3. STAGE 3: LLM EDITED TRANSCRIPT ---
    Speaker A: We first started the project back in 2021. It was really difficult to get everyone together on Zoom.

    --- 4. STAGE 4: LLM TRANSLATED TRANSCRIPT ---
    [Optional: Translated text output]

---

## License

Distributed under the permissive **MIT License**. Free for academic, non-profit, and commercial research.
