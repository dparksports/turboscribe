# TurboScribe

**GPU-accelerated audio transcription and meeting detection for Windows.**

TurboScribe uses OpenAI's Whisper models to transcribe long-form audio files (hours of content) with high accuracy. It includes an AI-powered meeting detector that uses local LLMs to distinguish real conversations from hallucinated transcripts.

![TurboScribe Screenshot](turboscribe_dark_ui_v160_1770686953675.png)

## Download

**[📥 Download TurboScribe-v2.0.0.zip](https://github.com/dparksports/turboscribe/releases/download/v2026.02.09.1/TurboScribe-v2.0.0.zip)** — the newest release that still ships a file. Extract the zip and run `TurboScribe.exe` — no installation required.

The tags from v2026.02.09.2 through v2026.02.10.6 exist but currently have **no downloadable files**. To run the code as it stands in this repository, build from source (below).

## Features

### 🎙️ Transcription
- **Batch transcription** of entire directories (supports MP3, WAV, M4A, FLAC, OGG, WMA)
- **12 Whisper models** in the UI, from `tiny` to `large-v3` plus `turbo` (faster-whisper)
- **GPU acceleration** via CUDA, with automatic CPU fallback
- **Adjustable beam size** for speed/accuracy tradeoff
- **Multi-version support** — keep transcripts for multiple models per file (`filename_transcript_modelname.txt`)

### 🤖 AI Meeting Detection
- **Local LLM** (llama-cpp-python GGUF models) or cloud APIs (Gemini, OpenAI, Claude — you supply the key)
- **Real-time progress** updates during detection
- **Skip checked files** to resume interrupted scans
- **Cancel anytime** without losing progress

### 🔍 Search & Analysis
- **Semantic search** across transcripts using sentence embeddings (all-MiniLM-L6-v2)
- **Keyword search** with context snippets
- **Timestamp extraction** for video files with burned-in clocks (`timestamp_engine.py`, a Qwen2.5-VL vision model; needs `ffmpeg` on PATH)

### ⚙️ Developer-Friendly
- **Python backend** (`fast_engine.py`) with a standalone CLI
- **WPF frontend** for Windows desktop
- **Persistent engine server** mode (`server`) for faster repeated operations
- **JSON reports** for batch results

## System Requirements

- **OS**: Windows 10/11 (64-bit)
- **GPU**: NVIDIA GPU with CUDA (optional — falls back to CPU)
- **Python** on PATH with the packages the engine imports (the app installs `torch`/`faster-whisper` for you on first run via a built-in `PipInstaller`)
- **RAM**: 8 GB minimum, 16 GB recommended for large models
- **Storage**: roughly 10 GB for models and dependencies

## Quick Start

1. **Launch** `TurboScribe.exe`
2. **Select a directory** containing audio files
3. **Choose a Whisper model** (start with `base.en` for testing, `large-v3` for production)
4. **Click "Transcribe All Files"** — transcripts are saved as `filename_transcript_modelname.txt`
5. **Optional**: Click "Detect Meetings" to use AI to filter out hallucinated transcripts

Supported models (the UI's model list): `tiny`, `tiny.en`, `base`, `base.en`, `small`, `small.en`, `medium`, `medium.en`, `large-v1`, `large-v2`, `large-v3`, `turbo`. The CLI defaults to `large-v1` for batch modes and `large-v3` for single-file transcription; beam size defaults per model category if not specified.

## CLI Usage

The Python backend can be used standalone (modes: `scan`, `batch_scan`, `vad_scan`, `transcribe`, `batch_transcribe`, `batch_transcribe_dir`, `transcribe_file`, `search_transcripts`, `semantic_search`, `analyze`, `detect_meetings`, `load_llm`, `server`):

```bash
# Transcribe a single file
python fast_engine.py transcribe_file "audio.mp3" --model large-v3 --beam-size 5

# Batch transcribe a directory
python fast_engine.py batch_transcribe_dir --dir "C:\Audio" --model large-v1

# Detect meetings in transcripts (local LLM — one of the built-in GGUF models)
python fast_engine.py detect_meetings --dir "C:\Audio" --provider local --model llama-3.1-8b

# Or with a cloud provider
python fast_engine.py detect_meetings --dir "C:\Audio" --provider gemini --api-key <key>

# Semantic search across transcripts
python fast_engine.py semantic_search --dir "C:\Audio" --query "quarterly earnings"
```

Local LLM choices built into the engine: `llama-3.1-8b`, `mistral-7b`, `phi-3-mini`, `qwen2-7b`, `gemma-2-2b` (downloaded from their GGUF repos on first use).

## Configuration

### GPU Settings
- **Auto (default)**: Uses GPU if available, falls back to CPU (`--device auto|cuda|cpu` on the CLI)
- **GPU (CUDA)**: Forces GPU mode (requires CUDA-enabled PyTorch)
- **CPU Only**: Disables GPU acceleration

### Beam Size
- **1 (Fast)**: Greedy decoding
- **3 / 5**: More accurate, slower
- **Auto (default)**: Picks per model category if not specified

## Privacy and network

**Google Analytics is on by default.** The WPF app sends usage events (app start, session start, feature use such as a transcription run, analytics-opt changes) to Google's Measurement Protocol endpoint, together with the app version, screen resolution, OS language, and a random client id. The Measurement ID comes from `firebase_config.json` in the app folder; the on/off choice and the client id are stored in `analytics_state.json` next to the exe, and the checkbox in the main window turns the sending off. The Python engine and CLI make no analytics calls. The only other network traffic is the models you choose to download (Whisper/CTranslate2 models, local GGUF LLMs) and any cloud LLM you configure with your own API key.

## Building from Source

```bash
git clone https://github.com/dparksports/turboscribe.git
cd turboscribe
dotnet publish -c Release LongAudioApp/LongAudioApp.csproj -o publish
```

Python dependencies are auto-installed on first run via the built-in `PipInstaller` (CUDA wheels from PyTorch's cu126 index, then `faster-whisper`); `setup_env.bat` does the same by hand.

## Credits

- **Whisper**: OpenAI's speech recognition model
- **llama-cpp-python**: Python bindings for llama.cpp
- **faster-whisper**: CTranslate2-based Whisper implementation
- **sentence-transformers**: Semantic search embeddings

---

Copyright © 2026 Dan Park.
Released under the [Apache License 2.0](LICENSE).
Made with ❤️ in California.
