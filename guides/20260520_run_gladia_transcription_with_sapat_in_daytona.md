---
title: "Run Gladia Transcription with Sapat in Daytona"
description:
  "Build a reproducible Daytona workflow for transcribing video files with Sapat
  and Gladia's pre-recorded speech-to-text API."
date: 2026-05-20
author: "Ness"
tags: ["ai", "transcription", "daytona", "python"]
---

# Run Gladia Transcription with Sapat in Daytona

# Introduction

Transcription work usually starts with a small request: turn this meeting, demo,
lecture, or customer call into text. The hard part is not always the speech
model. The hard part is making the workflow repeatable, keeping credentials out
of local shell history, converting media files in the same way every time, and
making sure the transcript that leaves your machine is tied to the exact input
file you meant to process.

[Sapat](https://github.com/nkkko/sapat) is a small Python command line tool for
that workflow. It converts video files to MP3 with `ffmpeg`, sends the audio to a
selected transcription provider, and writes a `.txt` transcript next to the
source file. Running it inside a [Daytona workspace](https://www.daytona.io/)
keeps the Python, `ffmpeg`, and environment-variable setup isolated from the
developer laptop. Adding Gladia gives the workflow a provider built for
[pre-recorded speech-to-text](../definitions/20260520_definition_pre_recorded_speech_to_text.md):
upload audio, create a transcription job, poll for completion, and save the
finished transcript.

This guide walks through a Gladia-backed Sapat workflow in Daytona. It is
written around a companion Sapat implementation that adds `--api gladia`,
environment-based Gladia configuration, and a mocked unit test for the upload,
job creation, and polling path.

## TL;DR

- Use Daytona to create a disposable workspace for Sapat instead of configuring
  Python and `ffmpeg` directly on your laptop.
- Add `GLADIA_API_KEY` and optional Gladia endpoint settings in `.env`.
- Run Sapat with `--api gladia` to convert an MP4 to MP3, upload it to Gladia,
  poll the pre-recorded job, and write the transcript to a `.txt` file.
- Keep transcripts reviewable by storing input media, generated text, and run
  notes together in the workspace.
- Validate the integration without burning API credits by testing the provider
  with mocked HTTP responses.

## Workflow Overview

![Gladia and Sapat workflow](./assets/20260520_run_gladia_transcription_with_sapat_in_daytona_img1.svg)

Sapat already provides the useful local shape for transcription work:

- It accepts a file or a directory of `.mp4` files.
- It converts each file to MP3 before calling the selected provider.
- It writes each transcript as a sibling `.txt` file.
- It removes the temporary MP3 when the run is complete.

Gladia fits this flow because its pre-recorded API is asynchronous. The provider
first uploads the generated MP3 file, then creates a transcription job from the
returned `audio_url`, then polls the result URL until the job reaches `done`.
The final value Sapat needs is only the text transcript, so the provider can
extract `result.transcription.full_transcript` and hand that string back to
Sapat's existing file-writing path.

## Prerequisites

You need four things before starting:

- A Daytona installation that can create a workspace from a GitHub repository.
- A Gladia account and API key.
- A local video file for testing, preferably a short MP4 first.
- Basic familiarity with Python command line tools and `.env` files.

For the companion implementation, Gladia is configured through environment
variables only. Do not commit `.env`, API keys, transcripts with private data, or
raw customer recordings unless your repository policy explicitly allows it.

## Step 1: Create a Daytona Workspace

Create a Daytona workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace in your editor. The clean workspace matters because media
processing tends to accumulate local state: generated MP3 files, transcripts,
test fixtures, and provider credentials. Keeping that work inside Daytona makes
it easier to reproduce the same setup later or remove the workspace when the
transcription job is done.

If you are testing the Gladia branch from the companion implementation, fetch the
branch in the workspace:

```bash
git remote add enes https://github.com/EnesBrt/sapat.git
git fetch enes codex/gladia-transcription-provider
git switch -c gladia-transcription enes/codex/gladia-transcription-provider
```

The companion pull request is available at
[nibzard/sapat#26](https://github.com/nibzard/sapat/pull/26).

## Step 2: Install the Tooling

Sapat needs Python dependencies and `ffmpeg`. Install Python packages from the
project root:

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

Then confirm that `ffmpeg` is available:

```bash
ffmpeg -version
```

If the command is missing, install it inside the workspace using the package
manager available in your Daytona image. On Debian or Ubuntu based containers,
that usually looks like:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Keep this setup in the workspace rather than on the host system. That makes the
guide repeatable for teammates who later need the same transcription pipeline.

## Step 3: Configure Gladia

Create a `.env` file in the Sapat project root:

```bash
GLADIA_API_KEY=your_gladia_api_key_here
GLADIA_UPLOAD_ENDPOINT=https://api.gladia.io/v2/upload
GLADIA_TRANSCRIPTION_ENDPOINT=https://api.gladia.io/v2/pre-recorded
GLADIA_POLL_INTERVAL_SECONDS=5
GLADIA_TIMEOUT_SECONDS=900
```

Only `GLADIA_API_KEY` is required. The endpoint variables are useful when you
want configuration to be explicit, or when you are testing against a mock server.
The polling interval controls how often Sapat checks the Gladia result URL. The
timeout protects long-running jobs from hanging forever in automation.

The provider sends the API key through the `x-gladia-key` header. It never needs
the key in a command argument, and it should never be written into the guide,
commit message, issue comment, or transcript output.

## Step 4: Run a Short Transcription

Start with a short file. A one or two minute sample is enough to verify the
workflow before sending a large recording:

```bash
sapat ./samples/product-demo.mp4 --api gladia --language en --quality M
```

Under the hood, Sapat will:

1. Convert `product-demo.mp4` to `product-demo.mp3`.
2. Upload the MP3 file to Gladia.
3. Create a pre-recorded transcription job from Gladia's `audio_url`.
4. Poll the result URL until the job is complete.
5. Write `product-demo.txt`.
6. Delete the temporary MP3 file.

For a directory of MP4 files, point Sapat at the directory:

```bash
sapat ./recordings --api gladia --language en --quality M
```

Use `--quality H` when the source file has multiple speakers, background noise,
or low volume. Use `--quality L` for quick checks where turnaround matters more
than audio fidelity.

## Step 5: Review the Output

Open the generated `.txt` file before treating it as source material. A practical
review pass should answer four questions:

- Does the transcript cover the full recording?
- Are product names, customer names, and acronyms spelled correctly?
- Are speaker turns or topic shifts clear enough for the next workflow?
- Does the transcript contain private information that should be removed before
  sharing?

For engineering teams, the most useful output is often not only the raw
transcript. Add a short run note next to the transcript:

```text
source: product-demo.mp4
provider: gladia
language: en
quality: M
reviewer: <name>
notes: verify roadmap acronym spelling before publishing
```

This gives future readers enough context to understand how the transcript was
created without reopening the whole workspace.

## Step 6: Validate Without Calling Gladia

Provider integrations should be testable without sending real audio or spending
provider credits. The companion Sapat implementation includes a mocked unit test
that checks the important control flow:

```bash
PYTHONPATH=src python -m unittest tests.test_gladia
```

The test fakes:

- The upload response that returns `audio_url`.
- The job creation response that returns `result_url`.
- One queued polling response.
- One done response containing `full_transcript`.

It also checks that `GLADIA_API_KEY` is required. This is not a replacement for
one real smoke test with a short audio file, but it catches accidental changes to
headers, payload shape, or result extraction before a provider call is made.

## Common Issues and Troubleshooting

**Problem:** `GLADIA_API_KEY is required for Gladia transcription.`

**Solution:** Make sure `.env` exists in the Sapat project root and that the
workspace terminal is running commands from that root. The implementation uses
`python-dotenv` to load `.env`.

**Problem:** `ffmpeg` is not found.

**Solution:** Install `ffmpeg` inside the Daytona workspace image. Re-run
`ffmpeg -version` before running Sapat again.

**Problem:** The transcription job times out.

**Solution:** Increase `GLADIA_TIMEOUT_SECONDS` for longer recordings. Also test
with a shorter clip to confirm the API key and upload path are valid.

**Problem:** The transcript is empty or missing expected sections.

**Solution:** Re-run with `--quality H`, verify the source audio track plays
correctly, and test a shorter excerpt. If the file has silence or multiple audio
tracks, normalize it with `ffmpeg` before running the full job.

**Problem:** You need the same flow in CI or a scheduled worker.

**Solution:** Keep the same `.env` contract, but inject secrets through your CI
secret manager rather than committing `.env`. Use the mocked test in CI and run
real provider smoke tests only when you intentionally allow external API calls.

## Why Daytona Helps

The transcription pipeline touches several pieces of state: a Python package,
system-level media tooling, local audio files, generated transcripts, and API
credentials. Daytona gives those pieces a clear boundary. You can create a
workspace for the job, run Sapat, review the transcript, export the useful
artifacts, and remove the workspace when the task is finished.

That boundary is especially helpful for AI engineering teams. Audio data often
contains customer details, roadmap discussion, or internal debugging context. A
workspace-based flow makes it easier to define where files live, which commands
were run, and which generated artifacts should be shared downstream.

## Conclusion

Adding Gladia to Sapat gives teams another provider option for pre-recorded
speech-to-text while preserving the simple Sapat workflow: convert, transcribe,
write text, clean up. Running that workflow in Daytona keeps setup and secrets
contained, which is exactly what you want when recordings move from ad hoc local
files into repeatable engineering operations.

The useful pattern is small but durable: keep provider keys in `.env`, start with
short smoke-test audio, review transcripts before sharing them, and keep a run
note next to every generated text file. Once that habit is in place, Sapat can
become a dependable intake tool for demos, interviews, lectures, QA recordings,
and meeting archives.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Gladia pre-recorded transcription docs](https://docs.gladia.io/api-reference/v2/pre-recorded/init)
- [Gladia upload endpoint docs](https://docs.gladia.io/api-reference/v2/upload/audio-file)
- [Companion Gladia provider PR](https://github.com/nibzard/sapat/pull/26)
- [Daytona](https://www.daytona.io/)
