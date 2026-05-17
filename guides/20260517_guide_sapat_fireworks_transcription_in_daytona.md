---
title: "Transcribe Audio in Daytona with Sapat and Fireworks"
description: "Step-by-step guide to run Sapat in a Daytona workspace using Fireworks AI for fast audio and video transcription."
date: 2026-05-17
author: "Ardjo"
tags: ["daytona", "python", "fireworks", "transcription", "ai"]
---

# Transcribe Audio in Daytona with Sapat and Fireworks

# Introduction

When you need fast, repeatable transcription for audio or video files, a
containerized development workflow helps a lot. You keep your tooling stable,
you avoid local setup drift, and your team can reproduce exactly the same run.

In this guide, you will use a Daytona workspace to run
[Sapat](https://github.com/daytonaio-examples/sapat) with Fireworks AI as the
transcription backend. By the end, you will transcribe a media file from the
CLI and understand the minimum environment variables needed for production-like
usage.

## TL;DR

- Use Daytona to run Sapat in a reproducible Python environment.
- Configure Fireworks credentials with environment variables.
- Run `sapat --api fireworks` to transcribe a local audio or video file.
- Verify output quality and troubleshoot the common failure modes.

## Prerequisites

- A Daytona installation: [Install Daytona](https://www.daytona.io/docs/installation/installation/)
- Basic familiarity with [Python](definitions/20240820_defintion_python.md)
- A Fireworks API key
- A sample audio or video file (for example, `sample.mp3` or `sample.mp4`)

## Step 1: Create a Daytona Workspace

Start by creating a clean workspace and opening a terminal inside it.

```bash
daytona create --name sapat-fireworks
daytona code sapat-fireworks
```

Confirm your Python runtime:

```bash
python3 --version
```

## Step 2: Clone and Install Sapat

Clone Sapat and install dependencies.

```bash
git clone https://github.com/daytonaio-examples/sapat.git
cd sapat
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Step 3: Configure Fireworks Variables

Create your local `.env` file from the example and set credentials.

```bash
cp .env.example .env
```

Set these variables in `.env`:

```env
FIREWORKS_API_KEY=your_fireworks_api_key
FIREWORKS_MODEL=whisper-v3
FIREWORKS_API_ENDPOINT=https://audio-prod.api.fireworks.ai/v1/audio/transcriptions
FIREWORKS_CHAT_BASE_URL=https://api.fireworks.ai/inference/v1
FIREWORKS_MODEL_NAME_CHAT=accounts/fireworks/models/llama-v3p1-8b-instruct
```

Notes:
- `FIREWORKS_MODEL_NAME_CHAT` is required only when you use text correction.
- `FIREWORKS_API_ENDPOINT` can switch to the turbo endpoint when needed.

## Step 4: Run Transcription

Run Sapat with the Fireworks provider.

```bash
sapat sample.mp3 --api fireworks --language en --quality H
```

If your file is video:

```bash
sapat sample.mp4 --api fireworks --language en --quality H
```

Optional post-correction example:

```bash
sapat sample.mp3 --api fireworks --language en --quality H --correct
```

## Step 5: Confirm the Result

Expected behavior:
- The CLI runs without provider-selection errors.
- Output text is generated in the default output location.
- Timestamps and language quality should match your input settings.

If you compare multiple runs, keep `--language`, `--quality`, and model settings
constant for fair output comparisons.

## Common Issues and Troubleshooting

**Problem:** `FIREWORKS_API_KEY must be set.`

**Solution:** Ensure `.env` is loaded and contains `FIREWORKS_API_KEY`.

**Problem:** Unsupported media format error.

**Solution:** Convert your file to a supported format (`.mp3`, `.wav`, `.mp4`,
`.m4a`) and rerun.

**Problem:** `FIREWORKS_MODEL_NAME_CHAT must be set` when using `--correct`.

**Solution:** Add `FIREWORKS_MODEL_NAME_CHAT` in `.env`, or run without
`--correct`.

## Conclusion

You now have a repeatable Daytona workflow for AI transcription with Sapat and
Fireworks. This setup is useful for developer tooling demos, internal content
pipelines, and fast transcript generation in isolated environments.

## References

- [Daytona Documentation](https://www.daytona.io/docs/)
- [Fireworks AI Docs](https://docs.fireworks.ai/)
- [Sapat Repository](https://github.com/daytonaio-examples/sapat)
