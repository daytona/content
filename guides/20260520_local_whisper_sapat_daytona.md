---
title: "Run Local Whisper Transcription in Daytona"
description: "Build a repeatable Sapat workflow that transcribes media locally with faster-whisper inside a Daytona workspace."
date: 2026-05-20
author: "Josh Qin"
tags: ["daytona", "sapat", "transcription", "whisper"]
---

# Run Local Whisper Transcription in Daytona

# Introduction

AI engineers often start transcription workflows with a hosted API because the
first successful request is fast. That is useful for demos, but it is not always
the right default for internal recordings. Product calls, customer interviews,
incident reviews, and research sessions can contain details that should stay in
the project workspace until someone has reviewed the transcript.

This guide shows how to run Sapat with a local Whisper model inside a Daytona
workspace. Sapat already handles the practical parts of a video transcription
pipeline: it accepts a file or directory, converts video to MP3 with `ffmpeg`,
passes transcription options such as language and prompt, and writes a `.txt`
file next to the source media. The local provider keeps that flow but swaps the
remote transcription API for `faster-whisper`.

The result is a repeatable [offline transcription](../definitions/20260520_definition_offline_transcription.md)
workflow. You can pin the environment in Daytona, keep recordings in one
workspace, review the transcript before handoff, and still use Sapat's existing
command-line shape.

## TL;DR

- Use Daytona to create a clean Python workspace for Sapat.
- Install Sapat with its optional local transcription dependency.
- Configure `SAPAT_LOCAL_WHISPER_*` variables for model size and hardware.
- Run `sapat recording.mp4 --api local` to transcribe without uploading audio.
- Review the generated `.txt` file before sending notes downstream.

![Local Whisper transcription workflow](assets/20260520_local_whisper_sapat_daytona_workflow.svg)

## When Local Transcription Makes Sense

Hosted speech-to-text APIs are convenient when you need managed infrastructure,
large model capacity, and provider-specific features such as speaker diarization
or timestamp formatting. Local transcription is useful in a different set of
cases:

| Use case | Why local helps |
| --- | --- |
| Customer discovery recordings | The raw audio stays in the Daytona workspace until it is reviewed. |
| Incident retrospectives | Internal system names and timelines are not sent to a third party. |
| Research interviews | Draft transcripts can be cleaned before excerpts are shared. |
| Demo videos and tutorials | The workflow is reproducible without requiring every contributor to own the same API key. |
| Regression fixtures | Small audio samples can be transcribed repeatedly during development. |

The tradeoff is compute. A local model uses CPU or GPU resources in the
workspace, so it may be slower than a hosted API. That is usually acceptable
for short recordings, quality checks, or privacy-sensitive first passes.

## Prerequisites

You need:

- Daytona installed and connected to your Git provider.
- Python 3.9 or newer in the workspace.
- `ffmpeg` available in the workspace.
- A Sapat branch that includes the `--api local` provider.
- Enough CPU or GPU capacity for the Whisper model you choose.

For smaller machines, start with the `base` model and CPU `int8` compute. Move
to larger models only after you have a working baseline.

## Step 1: Create the Workspace

Create a Daytona workspace from Sapat:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace in your preferred IDE. The goal is to keep all setup,
recordings, generated MP3 files, and transcript review notes inside this one
environment. That makes it easier to reproduce a run later or hand it to
another engineer.

Confirm that `ffmpeg` is present:

```bash
ffmpeg -version
```

If your workspace image does not include `ffmpeg`, install it through the
workspace's package manager or add it to your dev container setup. Sapat uses
`ffmpeg` before transcription, so the local Whisper model never sees the
original video file directly.

## Step 2: Install Sapat With Local Whisper

Create and activate a Python virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install Sapat in editable mode with the local transcription extra:

```bash
pip install -e '.[local]'
```

If you are installing from a requirements file instead, install the base
dependencies first and then add `faster-whisper`:

```bash
pip install -r requirements.txt
pip install faster-whisper
```

Sapat loads `faster-whisper` only when you select `--api local`. That keeps the
normal OpenAI, Azure OpenAI, and Groq flows available without forcing every
installation to download local model dependencies.

## Step 3: Configure the Local Model

Create or update `.env` in the Sapat project root:

```bash
SAPAT_LOCAL_WHISPER_MODEL=base
SAPAT_LOCAL_WHISPER_DEVICE=cpu
SAPAT_LOCAL_WHISPER_COMPUTE_TYPE=int8
SAPAT_LOCAL_WHISPER_BEAM_SIZE=5
```

These settings control how `faster-whisper` loads the model.

| Variable | Recommended first value | What it controls |
| --- | --- | --- |
| `SAPAT_LOCAL_WHISPER_MODEL` | `base` | The Whisper model size or model path. |
| `SAPAT_LOCAL_WHISPER_DEVICE` | `cpu` | The device used for inference, such as `cpu` or `cuda`. |
| `SAPAT_LOCAL_WHISPER_COMPUTE_TYPE` | `int8` | The compute precision. Use `float16` for suitable GPUs. |
| `SAPAT_LOCAL_WHISPER_BEAM_SIZE` | `5` | Beam search width for decoding. |

For a quick smoke test, use a short clip. A 30-second sample catches
environment problems without making you wait through a long model run.

## Step 4: Run a Local Transcription

Put a recording in a folder such as `recordings/`:

```bash
mkdir -p recordings
```

Then run Sapat:

```bash
sapat recordings/product-demo.mp4 \
  --api local \
  --quality M \
  --language en \
  --prompt "Product names: Sapat, Daytona, faster-whisper"
```

Here is what happens:

1. Sapat checks the input file.
2. It converts the video to a temporary MP3 file with `ffmpeg`.
3. The local provider loads the configured Whisper model.
4. `faster-whisper` transcribes the MP3 using the language, prompt, and
   temperature options.
5. Sapat writes `recordings/product-demo.txt`.
6. Sapat removes the temporary MP3 file.

If you pass a directory instead of a file, Sapat processes every `.mp4` file in
that directory:

```bash
sapat recordings/ --api local --quality L --language en
```

Use low or medium audio quality for large batches. Use high quality when the
source audio is noisy or the transcript is important enough to justify the
larger intermediate file.

## Step 5: Review the Transcript

Do not treat the first transcript as a final artifact. Create a small review
loop:

```bash
sed -n '1,120p' recordings/product-demo.txt
```

Check:

- Product names and acronyms.
- Speaker names.
- Numbers, dates, and release names.
- Any private material that should be removed before sharing.
- Sections where the audio was noisy or overlapping.

The `--prompt` option helps with names and domain vocabulary, but it is not a
replacement for review. A good prompt tells the model what words are likely,
while the review catches the places where the model still guessed.

## Step 6: Validate the Provider Patch

If you are working on the Sapat provider itself, keep the test loop small and
deterministic. The provider can be tested without downloading a model by
injecting a fake model object:

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
python -m py_compile src/sapat/script.py src/sapat/transcription/local_whisper.py
git diff --check
```

The useful checks are:

- The CLI accepts `--api local`.
- Environment variables configure model name, device, compute type, and beam
  size.
- Transcription options pass through as `language`, `initial_prompt`,
  `temperature`, and `beam_size`.
- Text and JSON response modes both work.
- Unsupported audio extensions fail before model inference starts.

This keeps the provider branch reviewable. A maintainer can inspect behavior
without needing your audio files or model cache.

## Step 7: Package the Handoff

A transcript is more useful when the next person can see how it was produced.
Before sending the text to another tool or teammate, create a short run note in
the same workspace:

```markdown
# Local transcription run

- Source file: recordings/product-demo.mp4
- Command: sapat recordings/product-demo.mp4 --api local --quality M --language en
- Model: base
- Device: cpu
- Reviewer: Josh
- Review status: product names checked, private sections removed
```

Keep the note beside the transcript or in a `runs/` folder. This is especially
helpful when you compare transcripts later. If a larger model produces better
technical terms but takes three times longer, the run note makes that tradeoff
visible. If the first pass included sensitive details, the note can also record
that the shared transcript is the reviewed version, not the raw output.

## Troubleshooting

**Problem: `RuntimeError: Local transcription requires faster-whisper`.**

Install the optional dependency:

```bash
pip install faster-whisper
```

or reinstall the project with:

```bash
pip install -e '.[local]'
```

**Problem: `ffmpeg` is missing.**

Install `ffmpeg` in the workspace image or dev container. Sapat converts source
media before calling the provider.

**Problem: Transcription is slow on CPU.**

Use `SAPAT_LOCAL_WHISPER_MODEL=base`, keep `SAPAT_LOCAL_WHISPER_COMPUTE_TYPE=int8`,
and test with shorter files first. If your Daytona workspace has GPU support,
try `SAPAT_LOCAL_WHISPER_DEVICE=cuda` and `SAPAT_LOCAL_WHISPER_COMPUTE_TYPE=float16`.

**Problem: Important names are misspelled.**

Use the `--prompt` option with the exact product names, customer names, or
project terms. Then keep a manual review checklist for the transcript.

**Problem: The output is empty.**

Check that the input file has an audio track, confirm the temporary MP3 can be
created, and run a short known-good clip before testing a longer recording.

## Conclusion

Running Sapat with local Whisper gives AI engineers a practical middle ground:
the workflow still feels like a normal CLI transcription run, but the audio
does not leave the Daytona workspace. That matters when transcripts start as
raw operational material rather than polished content.

Start with the smallest model that produces acceptable text, document the
workspace settings in `.env`, and keep the transcript review step explicit. The
combination of Sapat, Daytona, `ffmpeg`, and `faster-whisper` is simple enough
to reproduce and flexible enough to grow into batch review or regression-test
workflows later.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona documentation](https://www.daytona.io/docs/)
- [faster-whisper repository](https://github.com/SYSTRAN/faster-whisper)
