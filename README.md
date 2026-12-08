# Automated Media Pipeline

> 🇩🇪 [Deutsche Version](README.de.md)

A modular Python CLI pipeline for automated video ingestion, transcription, highlight extraction, and rendering—built with deterministic stages, schema validation, and human-in-the-loop approval.

## Problem

Processing long-form video content into short, subtitled clips typically involves brittle one-off scripts, manual FFmpeg commands, and inconsistent intermediate formats that are hard to test or resume.

## Solution

This pipeline breaks video processing into isolated, testable stages connected by a central `PipelineContext`:

1. **Stage 00 — Source Resolution:** Discover available source videos via `yt-dlp`.
2. **Stage 01 — Ingest:** Download video and metadata streams reliably.
3. **Stage 02 — Transcribe:** Run speech recognition and generate synchronized subtitles.
4. **Stage 03 — Highlight Extraction:** Extract relevant segments validated against strict JSON schemas (`config/schemas/`).
5. **Stage 04 — Rendering & Formatting:** Crop to vertical format (9:16), burn in subtitles, and generate thumbnails via `ffmpeg`.

### Key Design Principles
- **Dependency Injection:** `PipelineContext` allows isolated unit testing per stage.
- **Schema Validation:** AI-assisted intermediate outputs are validated against JSON schemas before downstream rendering.
- **Human-in-the-Loop:** Content is prepared automatically, while final review and publishing remain manual.
- **Secret Hygiene:** Cookies and tokens stay in memory or local `.env` (excluded via `.gitignore`).

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/Awoss04/automated-media-pipeline.git
cd automated-media-pipeline

# 2. Create a virtual environment and install dependencies
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. Configure local environment variables
cp .env.example .env

# 4. Check pipeline status or run a dry-run
PYTHONPATH=src python -m media_pipeline status
PYTHONPATH=src python -m media_pipeline run --dry-run
```

## License

[MIT License](LICENSE) — Copyright (c) 2026 Artur Walz
