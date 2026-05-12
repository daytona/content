---
title: "Review Sapat Transcripts in Daytona"
description: "Build a repeatable review workflow for Sapat transcripts in a Daytona workspace."
date: 2026-05-12
author: "Simon Rave"
tags: ["daytona", "sapat", "transcription", "ai"]
---

# Review Sapat Transcripts in Daytona

## Introduction

Machine transcription is useful when it shortens the path from a recording to
something a team can act on. The hard part is rarely the first draft. The hard
part is making the workflow repeatable enough that another engineer can rerun
the same command, check the same output file, and understand which transcript
is ready to share.

This guide shows how to run
[Sapat](https://github.com/nkkko/sapat), a small Python video transcription
tool, inside a Daytona workspace and turn its `.txt` outputs into a
[transcript review queue](../definitions/20260512_definition_transcript_review_queue.md).
The result is a practical workflow for AI engineers who need to transcribe demo
recordings, interviews, lectures, or customer calls and then review the output
before it becomes an engineering handoff.

Sapat currently converts videos to MP3 with `ffmpeg`, sends the audio to
OpenAI, Groq, or Azure OpenAI, and writes a sidecar text file beside each input
video. Daytona gives the project a reproducible workspace so the setup is not
hidden on one laptop.

## TL;DR

- Create a Daytona workspace from the Sapat repository.
- Install Sapat and `ffmpeg` inside the workspace.
- Configure one transcription provider with environment variables.
- Process either one `.mp4` file or a directory of `.mp4` files.
- Keep generated `.txt` files in a small review queue before sharing them.

![Sapat transcript review workflow](assets/20260512_review_sapat_transcripts_in_daytona_img1.svg)

## Prerequisites

You need the following before starting:

- A GitHub account connected to Daytona.
- Daytona installed and authenticated.
- Docker running on the machine that hosts Daytona.
- Access to one supported provider: OpenAI, Groq, or Azure OpenAI.
- One or more `.mp4` files that you are allowed to transcribe.

You also need basic comfort with a shell, Python virtual environments, and
[environment variables](../definitions/20241126_definition_environment_variables.md).
Do not commit real API keys to the repository.

## Step 1: Create the Daytona Workspace

Start by creating a workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace in your preferred IDE. The important thing is that the
commands below run inside the Daytona workspace terminal, not in an unrelated
local checkout.

Confirm that you are in the Sapat project root:

```bash
pwd
ls
```

You should see `README.md`, `pyproject.toml`, and the `src/sapat` directory.

## Step 2: Install System and Python Dependencies

Sapat shells out to `ffmpeg` before calling a transcription API, so install it
in the workspace:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Create a virtual environment and install Sapat in editable mode:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -e .
```

Check that the CLI is available:

```bash
sapat --help
```

The help output should include these options:

- `--api`, required, with `openai`, `groq`, or `azure`.
- `--quality`, with `L`, `M`, or `H`.
- `--language`, defaulting to English.
- `--prompt`, for provider-specific transcription guidance.
- `--temperature`, for sampling control.
- `--correct`, for an optional correction pass.

## Step 3: Configure a Provider

Create a `.env` file in the Sapat project root. The Sapat source loads this
file at runtime, so the variable names must match the provider you choose.

For OpenAI:

```bash
cat > .env <<'EOF'
OPENAI_API_KEY=replace_me
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
EOF
```

For Groq:

```bash
cat > .env <<'EOF'
GROQCLOUD_API_KEY=replace_me
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
EOF
```

For Azure OpenAI, use the Azure variables shown in the Sapat README. Azure
needs deployment names and API versions as well as an endpoint.

Keep `.env` out of source control. If you create a tutorial repository around
this workflow, commit a `.env.example` file instead of real credentials.

## Step 4: Prepare the Review Queue

Put your source recordings in one directory:

```bash
mkdir -p recordings
```

Use descriptive file names. This makes the sidecar transcript files easier to
review later:

```text
recordings/customer-onboarding-demo.mp4
recordings/release-retro.mp4
recordings/model-evaluation-call.mp4
```

Now create a small review file:

```bash
cat > transcript-review.md <<'EOF'
# Transcript Review Queue

| Recording | Provider | Status | Reviewer | Notes |
| --- | --- | --- | --- | --- |
| customer-onboarding-demo.mp4 | groq | pending |  |  |
| release-retro.mp4 | groq | pending |  |  |
| model-evaluation-call.mp4 | groq | pending |  |  |
EOF
```

This file is intentionally simple. The goal is to make transcript ownership
visible, not to build a new content management system.

## Step 5: Transcribe One Recording

Run Sapat on one file first. This verifies credentials, `ffmpeg`, and provider
behavior before you process a full directory.

```bash
sapat recordings/customer-onboarding-demo.mp4 \
  --api groq \
  --quality M \
  --language en \
  --prompt "Product demo with developer tooling terms" \
  --temperature 0
```

Sapat converts the video to MP3, sends the MP3 to the selected provider, writes
`recordings/customer-onboarding-demo.txt`, and removes the temporary MP3 file.

Open the generated transcript and check three things:

- Does it contain the expected topic and speaker intent?
- Are product names, API names, and commands spelled correctly?
- Are there obvious gaps caused by silence, noise, or overlapping speakers?

If the transcript is usable, update `transcript-review.md`:

```markdown
| customer-onboarding-demo.mp4 | groq | approved | Simon | Corrected product names. |
```

If it needs another pass, mark it as `needs edits` and note the exact problem.

## Step 6: Process a Directory

After one file works, process the full folder:

```bash
sapat recordings \
  --api groq \
  --quality M \
  --language en \
  --prompt "Developer workflow discussion with product names" \
  --temperature 0
```

When the input path is a directory, Sapat processes each `.mp4` file in that
directory. Each transcript is saved beside its source video with the same base
name and a `.txt` extension.

List the generated files:

```bash
find recordings -maxdepth 1 -name '*.txt' -print
```

At this point your workspace should contain:

- Source videos in `recordings/`.
- Generated transcript files in `recordings/`.
- Review status in `transcript-review.md`.

## Step 7: Run a Correction Pass Carefully

Sapat has a `--correct` flag that asks the selected provider's chat model to
clean up the transcript after transcription. Use it when the raw transcript is
close but needs spelling, punctuation, or product-name cleanup.

```bash
sapat recordings/customer-onboarding-demo.mp4 \
  --api openai \
  --quality M \
  --language en \
  --prompt "Daytona, Sapat, dev container, API key" \
  --temperature 0 \
  --correct
```

Treat this as a second draft, not as an approval step. A correction model can
make confident changes that sound good but alter meaning. Review the corrected
file against the recording before marking it approved.

For sensitive recordings, keep a copy of the raw transcript before running a
correction pass:

```bash
cp recordings/customer-onboarding-demo.txt \
  recordings/customer-onboarding-demo.raw.txt
```

Then rerun Sapat with `--correct` and compare the files:

```bash
diff -u recordings/customer-onboarding-demo.raw.txt \
  recordings/customer-onboarding-demo.txt
```

## Step 8: Turn the Transcript Into a Handoff

Once a transcript is approved, turn it into a short handoff file. This is where
the transcript becomes useful to another engineer.

Create a handoff directory:

```bash
mkdir -p handoffs
```

For each approved transcript, write a Markdown note with:

- Source recording name.
- Provider and command used.
- Summary of the recording.
- Decisions or requirements mentioned.
- Follow-up tasks.
- Transcript link or path.

Example:

```markdown
# Customer Onboarding Demo Handoff

- Source: recordings/customer-onboarding-demo.mp4
- Transcript: recordings/customer-onboarding-demo.txt
- Provider: Groq
- Command: sapat recordings/customer-onboarding-demo.mp4 --api groq
- Status: approved

## Summary

The recording walks through onboarding a new developer to a Daytona workspace.

## Follow-up Tasks

- Add an `.env.example` file to the sample repository.
- Document where transcript files are written.
- Add a review checklist before sharing generated notes.
```

Keep the handoff short. The full transcript is there for detail; the handoff is
there so the next developer knows what to do.

## Troubleshooting

**Problem:** `ffmpeg` is not found.

**Solution:** Install it in the Daytona workspace with `sudo apt-get install -y
ffmpeg`, then rerun the Sapat command.

**Problem:** Sapat says the API option is missing.

**Solution:** Pass `--api openai`, `--api groq`, or `--api azure`. The CLI marks
this option as required.

**Problem:** No `.txt` file appears after processing a directory.

**Solution:** Check that the directory contains `.mp4` files. Sapat's directory
mode currently scans for `.mp4` inputs.

**Problem:** A provider rejects the request.

**Solution:** Check that `.env` contains the provider-specific variables, that
the API key is valid, and that your account has access to the configured model.

**Problem:** The transcript gets worse after `--correct`.

**Solution:** Keep raw transcript backups and compare them with `diff -u`.
Approve the corrected transcript only after human review.

## Conclusion

Sapat gives you a compact CLI for turning recordings into text. Daytona makes
that CLI workflow reproducible by putting the install steps, provider
configuration, and generated files in one workspace.

The review queue is the practical layer between those two pieces. It records
which files were processed, who checked them, and which outputs are ready to
become engineering notes. That keeps AI transcription useful without pretending
that the first draft is always correct.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona documentation](https://www.daytona.io/docs)
- [OpenAI audio transcription API](https://platform.openai.com/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI speech documentation](https://learn.microsoft.com/azure/ai-services/openai/whisper-quickstart)
