---
title: "Build a Resumable Sapat Queue in Daytona"
description: "Run Sapat as a recoverable AI transcription queue in a Daytona workspace with provider settings, manifests, retries, and transcript checks."
date: 2026-05-11
author: "dclawd"
tags: ["daytona", "ai", "transcription", "python"]
---

# Build a Resumable Sapat Queue in Daytona

# Introduction

Sapat is a Python command-line tool that turns video files into text transcripts
with OpenAI, Groq, or Azure OpenAI. It uses `ffmpeg` to convert each video to an
MP3 file, sends the audio to the selected provider, writes a `.txt` transcript
next to the original video, and removes the temporary MP3 file after the run.
That is enough for a single demo recording, but AI engineers usually need
something more operational: a queue that can survive interruptions, track which
provider was used, and rerun only the missing transcripts.

This guide shows how to run Sapat inside a Daytona workspace as a
[resumable transcription queue](../definitions/20260511_definition_resumable_transcription_queue.md).
You will set up the workspace, configure provider credentials, run a single
smoke test, then add a small manifest-based queue script for batches of `.mp4`
files. The result is a reproducible transcription workflow that you can reopen,
inspect, and continue without reprocessing completed work.

## TL;DR

- Create a Daytona workspace from the Sapat repository.
- Configure exactly one provider first: OpenAI, Groq, or Azure OpenAI.
- Verify `ffmpeg`, editable Python installation, and one short sample video.
- Use a queue script to skip completed transcripts and log each run to a TSV
  manifest.
- Review transcripts before sharing them, especially when using `--correct`
  because it adds a second LLM pass.

## Prerequisites

To follow along, you need:

- Daytona installed and connected to a provider that can create workspaces.
- Basic Python and shell experience.
- `ffmpeg` available in the workspace.
- API credentials for at least one Sapat provider: OpenAI, Groq, or Azure
  OpenAI.
- A few short `.mp4` files for testing.

Sapat currently exposes these CLI options in `src/sapat/script.py`:

- `--api`: required provider choice: `openai`, `groq`, or `azure`.
- `--quality`: MP3 conversion quality: `L`, `M`, or `H`.
- `--language`: audio language, defaulting to `en`.
- `--prompt`: optional vocabulary or context prompt for the transcription model.
- `--temperature`: sampling temperature, defaulting to `0.3` in the source.
- `--correct`: optional chat-model correction pass after transcription.

## Workflow Overview

![Resumable Sapat transcription queue workflow](/assets/20260511_resumable_sapat_queue.svg)

The queue does not replace Sapat. It wraps Sapat with a little operational
state:

- raw videos live in `incoming/`
- completed transcripts are moved to `transcripts/`
- each queue run writes a manifest to `runs/`
- reruns skip any transcript that already exists and has content

This is useful when a provider rate-limits a request, your terminal disconnects,
or one file needs a different prompt. You can keep the workspace, update the
input set or provider variables, and run the queue again.

## Step 1: Create the Daytona Workspace

Start from the Sapat repository so the workspace contains the tool source and
README.

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace terminal and confirm the expected project files are present.

```bash
ls
```

You should see `pyproject.toml`, `README.md`, and the `src/sapat` package. The
source layout matters because this guide uses an editable install, which lets
you inspect the CLI while running it.

## Step 2: Install System and Python Dependencies

Sapat shells out to `ffmpeg` before it calls a transcription provider. If your
Daytona image does not already include `ffmpeg`, install it first.

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
ffmpeg -version
```

Then install the Python package from the workspace checkout.

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

The editable install should place the `sapat` command on the active Python
environment path.

```bash
sapat --help
```

If `sapat` is not found, run the command through Python's module environment or
check that your shell is using the same interpreter where you installed the
package.

## Step 3: Configure One Provider

Sapat loads credentials from a `.env` file in the current working directory.
Configure one provider first and leave the other values blank until you need
them.

For OpenAI:

```bash
cat > .env <<'ENV'
OPENAI_API_KEY=replace_me
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
ENV
```

For Groq:

```bash
cat > .env <<'ENV'
GROQCLOUD_API_KEY=replace_me
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
ENV
```

For Azure OpenAI, use your deployment names and API versions:

```bash
cat > .env <<'ENV'
AZURE_OPENAI_API_KEY=replace_me
AZURE_OPENAI_ENDPOINT=https://YOUR-RESOURCE.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
ENV
```

Do not commit `.env`. Keep it local to the workspace or use your team's normal
secret manager.

## Step 4: Run a Single Smoke Test

Before building a queue, test one short video. Put a small `.mp4` in an
`incoming/` directory.

```bash
mkdir -p incoming transcripts runs
cp /path/to/sample.mp4 incoming/sample.mp4
```

Run Sapat directly. This example uses Groq, medium MP3 quality, English audio,
and a vocabulary prompt that includes product names.

```bash
sapat incoming/sample.mp4 \
  --api groq \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, OpenAI, Groq, Azure OpenAI." \
  --temperature 0.2
```

After a successful run, Sapat creates `incoming/sample.txt`. The implementation
also deletes the temporary `incoming/sample.mp3` file after it writes the
transcript.

Check the transcript before proceeding.

```bash
sed -n '1,80p' incoming/sample.txt
```

If the output is empty, incorrect, or cut off, solve that now. Common causes are
bad credentials, missing `ffmpeg`, unsupported input media, or audio that became
too large after conversion. The OpenAI and Groq classes in Sapat validate a 25
MB maximum audio file size before submitting the request.

## Step 5: Add a Resumable Queue Script

Create `scripts/transcribe_queue.sh` in your workspace. This script calls Sapat
once per `.mp4`, moves each transcript into `transcripts/`, and writes a TSV
manifest for the run.

```bash
mkdir -p scripts
cat > scripts/transcribe_queue.sh <<'SH'
#!/usr/bin/env bash
set -euo pipefail

INPUT_DIR="${1:-incoming}"
API="${SAPAT_API:-groq}"
LANGUAGE="${SAPAT_LANGUAGE:-en}"
QUALITY="${SAPAT_QUALITY:-M}"
TEMPERATURE="${SAPAT_TEMPERATURE:-0.2}"
PROMPT="${SAPAT_PROMPT:-Product names: Daytona, Sapat, OpenAI, Groq, Azure OpenAI.}"
CORRECT_FLAG="${SAPAT_CORRECT:-false}"

mkdir -p runs transcripts
MANIFEST="runs/$(date +%Y%m%d)-${API}-manifest.tsv"
printf "source\toutput\tapi\tquality\tstatus\n" > "$MANIFEST"

find "$INPUT_DIR" -maxdepth 1 -type f -name '*.mp4' -print0 | sort -z |
while IFS= read -r -d '' video; do
  base="$(basename "${video%.*}")"
  sapat_output="${video%.*}.txt"
  final_output="transcripts/${base}-${API}.txt"

  if [ -s "$final_output" ]; then
    printf "%s\t%s\t%s\t%s\tskipped\n" "$video" "$final_output" "$API" "$QUALITY" >> "$MANIFEST"
    continue
  fi

  args=(
    "$video"
    --api "$API"
    --quality "$QUALITY"
    --language "$LANGUAGE"
    --prompt "$PROMPT"
    --temperature "$TEMPERATURE"
  )

  if [ "$CORRECT_FLAG" = "true" ]; then
    args+=(--correct)
  fi

  if sapat "${args[@]}" && [ -s "$sapat_output" ]; then
    mv "$sapat_output" "$final_output"
    printf "%s\t%s\t%s\t%s\tdone\n" "$video" "$final_output" "$API" "$QUALITY" >> "$MANIFEST"
  else
    printf "%s\t%s\t%s\t%s\tfailed\n" "$video" "$final_output" "$API" "$QUALITY" >> "$MANIFEST"
  fi
done

echo "Manifest written to $MANIFEST"
SH
chmod +x scripts/transcribe_queue.sh
```

Run it against the `incoming/` directory:

```bash
SAPAT_API=groq ./scripts/transcribe_queue.sh incoming
```

If the run stops halfway through, use the same command again. Files with
non-empty transcript outputs are recorded as `skipped`, while missing outputs
are retried.

## Step 6: Tune Quality, Prompt, and Correction

Sapat's `--quality` flag controls the MP3 conversion before transcription:

- `L`: mono, 22050 Hz, 96 kbps. Use it for rough notes and lower bandwidth.
- `M`: mono, 44100 Hz, 96 kbps. Use it as a balanced default.
- `H`: stereo, 44100 Hz, 192 kbps. Use it when the audio source needs more
  detail and the final MP3 remains within provider limits.

For AI engineering work, the prompt is often more important than the quality
setting. Use it to supply names, acronyms, product terms, repository names, and
domain vocabulary that the speech model may otherwise miss.

```bash
SAPAT_PROMPT="Terms: Daytona, dev container, Sapat, Whisper, Groq, Azure OpenAI, API key." \
SAPAT_API=openai \
./scripts/transcribe_queue.sh incoming
```

Use `SAPAT_CORRECT=true` only after the raw path works. In Sapat, correction
performs a transcription and then sends the text to a chat model for spelling
and punctuation cleanup. OpenAI and Groq expose that path directly in the
current source; test Azure correction on one short file before queueing it. The
extra pass can improve readability, but it also adds cost, latency, and another
model step that should be reviewed.

```bash
SAPAT_API=openai SAPAT_CORRECT=true ./scripts/transcribe_queue.sh incoming
```

## Step 7: Review and Hand Off the Outputs

The queue produces two kinds of artifacts:

- `transcripts/*.txt`: the human-readable transcript files.
- `runs/*.tsv`: the operational manifest for the batch.

Inspect the manifest first.

```bash
column -t -s $'\t' runs/*-manifest.tsv
```

Then inspect transcript quality. For a real production queue, sample at least
the beginning, middle, and end of each transcript. Look for missing sections,
incorrect names, repeated text, hallucinated cleanup from correction, and places
where speaker changes matter.

A simple review checklist is:

- Does every expected video have a transcript?
- Does the transcript preserve product and person names from the prompt?
- Are timestamps or speaker labels required by the downstream workflow?
- Did any files fail because the converted audio exceeded provider limits?
- Should sensitive content be redacted before the transcript leaves the
  workspace?

## Troubleshooting

**Problem:** `sapat` is not found.

**Solution:** Re-run `python -m pip install -e .` in the workspace and confirm
that your shell is using the same Python environment.

**Problem:** The command fails before calling the provider.

**Solution:** Run `ffmpeg -version` and test conversion with a tiny sample file.
Sapat depends on `ffmpeg` for MP4-to-MP3 conversion.

**Problem:** OpenAI or Groq rejects the file.

**Solution:** Use `--quality L` or split long recordings before transcription.
Sapat's OpenAI and Groq implementations validate audio files against a 25 MB
limit.

**Problem:** Directory mode is hard to resume.

**Solution:** Use the queue script instead of Sapat's built-in directory loop.
The built-in loop processes every `.mp4` in a directory; the queue adds skip
logic and a run manifest.

**Problem:** Corrected transcripts sound too polished.

**Solution:** Run once without `--correct`, review the raw transcript, and only
enable correction for final copies. Correction uses a chat model after the
initial transcription, so it should be treated as an editable cleanup pass.

## Conclusion

Sapat already provides the core transcription path: convert MP4 to MP3, call a
provider, write a sidecar `.txt`, and clean up the temporary audio. Daytona adds
a reproducible workspace around that path, and the queue script adds the small
amount of state needed for real batch work.

With this setup, an AI engineer can process a folder of recordings, recover from
interrupted runs, compare provider behavior across manifests, and hand off
transcripts with enough context to understand how they were produced.

## References

- [Sapat GitHub repository](https://github.com/nkkko/sapat)
- [Daytona installation documentation](https://www.daytona.io/docs/installation/installation/)
- [OpenAI audio transcription API](https://platform.openai.com/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI audio documentation](https://learn.microsoft.com/azure/ai-services/openai/)
