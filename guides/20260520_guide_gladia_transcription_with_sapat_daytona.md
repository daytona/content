---
title: 'Run Gladia transcription with Sapat in Daytona'
description:
  'Set up a Daytona workspace, add Gladia API credentials, and transcribe video
  files with Sapat from a reproducible cloud dev environment.'
date: 2026-05-20
author: 'Josh Paler Lin'
tags: ['daytona', 'sapat', 'gladia', 'speech-to-text']
---

# Run Gladia transcription with Sapat in Daytona

# Introduction

Video content is easy to record and hard to reuse. A useful transcript turns a
meeting, interview, demo, lecture, or creator video into searchable text that
can be summarized, quoted, indexed, translated, and repurposed. The fastest way
to build that workflow is to keep the moving parts small: one tool to extract
audio from the video, one speech-to-text provider to produce the transcript, and
one reproducible development environment so the setup works the same way every
time.

[Sapat](https://github.com/nkkko/sapat) is a Python command-line tool that
converts video files to MP3 with `ffmpeg`, sends the audio to a transcription
provider, and writes a `.txt` transcript beside the original video. It already
supports providers such as Azure OpenAI, Groq, and OpenAI. This guide uses the
companion [Gladia provider pull request](https://github.com/nibzard/sapat/pull/25)
to run the same workflow with Gladia's pre-recorded speech-to-text API.

You will set up Sapat inside a
[Daytona workspace](../definitions/20240819_definition_daytona%20workspace.md),
configure Gladia credentials, run a transcription, and verify the implementation
with local tests. Daytona keeps the Python, `ffmpeg`, and repository setup in a
repeatable workspace, which is especially helpful when you are testing
transcription code across multiple machines or teammates.

## TL;DR

- Sapat converts video files to MP3, sends the audio to a transcription API, and
  saves the result as a text file.
- The Gladia provider flow uploads audio, creates a pre-recorded transcription
  job, then polls until the transcript is ready.
- Daytona gives the project a clean workspace so contributors do not have to
  rebuild the same Python setup by hand on every machine.
- The companion Sapat branch adds `--api gladia`, Gladia environment variables,
  and mocked unit tests for the provider.

## Prerequisites

Before starting, make sure you have:

- A GitHub account with access to create a Daytona workspace.
- Daytona installed locally. Follow the
  [Daytona installation guide](https://www.daytona.io/docs/installation/installation/)
  if you do not have it yet.
- A Gladia API key from the
  [Gladia dashboard](https://app.gladia.io/).
- Basic comfort with Python command-line tools and environment variables.
- A short `.mp4` file you can use as a safe transcription sample.

The guide does not require you to send a real file to Gladia while validating the
code. You can run the test suite with mocked HTTP responses first, then use a
real API key only when you are ready to transcribe your own media.

## How the workflow fits together

Sapat is intentionally small and portable. You point it at a video file or a directory, choose
a transcription provider, and let the tool handle the audio conversion and text
output. For Gladia, the provider flow has three steps:

1. Upload the generated MP3 file to Gladia's upload endpoint.
2. Create a pre-recorded transcription job using the returned `audio_url`.
3. Poll the result endpoint until Gladia returns the final transcript.

The companion branch keeps those provider-specific details inside
`GladiaTranscription`, while the Sapat CLI only needs a new `--api gladia`
choice. That means the user-facing command stays consistent with the existing
provider options.

![Gladia transcription flow](assets/20260520_gladia_sapat_daytona_flow.svg)

## Why use Daytona for this project

Transcription tools often fail for reasons that have nothing to do with the API
itself. One developer may have `ffmpeg` installed globally, another may use a
different Python version, and a third may have old packages left over from a
previous experiment. Those small differences can make a simple command-line
tool feel unreliable.

Daytona reduces that friction by putting the project in a workspace that can be
created from the repository and reopened later. For a tool like Sapat, that is
useful in three practical ways:

- The setup is repeatable for contributors testing the same provider branch.
- The workspace can keep media-processing dependencies separate from your main
  machine.
- The project remains easy to inspect because the code, tests, and sample files
  live together in one place.

This is especially helpful when you are comparing speech-to-text providers. You
can keep the video file and command the same, change only the provider flag,
environment variables, and sample prompt, then compare the resulting transcripts.
That makes it easier to judge accuracy, speed, formatting, and cost without
wondering whether your local setup changed between runs.

## Create the Daytona workspace

Start the Daytona server if it is not already running:

```bash
daytona server
```

Create a workspace from the upstream Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

When the workspace opens, fetch the companion branch that adds Gladia support:

```bash
git remote add jpl https://github.com/JPL-Jarvis/sapat.git
git fetch jpl codex/gladia-provider
git checkout -b gladia-provider jpl/codex/gladia-provider
```

This keeps the guide transparent while the Sapat pull request is under review.
After the provider is merged upstream, you can use the main Sapat repository
without fetching the branch.

## Install Sapat dependencies

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install Sapat's Python dependencies:

```bash
pip install -r requirements.txt
```

Install the project in editable mode so the `sapat` command points at your
workspace checkout:

```bash
pip install -e .
```

Sapat also needs `ffmpeg` available in the workspace. Check whether it is already
installed:

```bash
ffmpeg -version
```

If the command is missing, install it using the package manager available in
your Daytona workspace image. For a Debian or Ubuntu based workspace, use:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

## Configure Gladia credentials

Create a `.env` file in the Sapat project root:

```bash
touch .env
```

Add the Gladia configuration:

```bash
GLADIA_API_KEY=your_gladia_api_key_here
GLADIA_UPLOAD_ENDPOINT=https://api.gladia.io/v2/upload
GLADIA_TRANSCRIPTION_ENDPOINT=https://api.gladia.io/v2/pre-recorded
GLADIA_POLL_INTERVAL_SECONDS=2
GLADIA_TIMEOUT_SECONDS=600
```

`GLADIA_API_KEY` is the only required secret. The endpoint and polling values are
kept configurable so you can tune the provider for tests, staging, or future API
changes without editing the CLI code.

The Gladia API expects the key in the `x-gladia-key` header. The provider uses
the upload endpoint for multipart audio upload, then sends the returned
`audio_url` to the pre-recorded transcription endpoint with a language
configuration payload.

## Run a transcription

Place a short `.mp4` file in the workspace. For example:

```text
samples/interview.mp4
```

Run Sapat with Gladia:

```bash
sapat samples/interview.mp4 --quality H --language en --api gladia
```

Sapat will:

- Convert `samples/interview.mp4` to an MP3 file.
- Upload that MP3 file to Gladia.
- Create a pre-recorded transcription job.
- Poll until the job is done.
- Write the transcript to `samples/interview.txt`.
- Remove the temporary MP3 file after processing.

If you want to process every `.mp4` file in a directory, pass the directory path
instead of a single video file:

```bash
sapat samples --quality M --language en --api gladia
```

That pattern is useful for batching creator clips, user interviews, product
demos, or internal calls without changing the command for each file.

## Verify before using real media

Before sending real audio to any external API, run the local tests:

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

The Gladia test uses mocked HTTP responses. It verifies that the provider uploads
audio, creates a transcription job, polls the result endpoint, and returns
`full_transcript` from the response body.

You can also compile the source and test files:

```bash
python3 -m compileall src tests
```

These checks do not prove that your Gladia account has credits or that a real
audio file will finish successfully, but they do prove the local provider wiring
before you spend API quota.

## Troubleshooting

**Problem:** `sapat` is not found after installation.

**Solution:** Make sure your virtual environment is activated. If you installed
outside a virtual environment, confirm that your Python user scripts directory is
on your `PATH`.

**Problem:** `ffmpeg` is not found.

**Solution:** Install `ffmpeg` in the Daytona workspace and re-run
`ffmpeg -version`. Sapat cannot extract audio from video files until `ffmpeg` is
available.

**Problem:** Gladia returns an authentication error.

**Solution:** Recheck `GLADIA_API_KEY` in `.env`. Do not wrap the value in extra
spaces, and restart the shell session if you exported an old key earlier.

**Problem:** The transcription keeps polling for too long.

**Solution:** Use a shorter sample file while testing, then increase
`GLADIA_TIMEOUT_SECONDS` for longer recordings. Longer videos can take more time
because Gladia has to process the uploaded audio before the final transcript is
available.

## Conclusion

Sapat gives you a small video-to-transcript CLI, Gladia provides the
pre-recorded speech-to-text API, and Daytona makes the setup reproducible. With
the companion Gladia provider branch, the workflow stays simple: create a
workspace, install dependencies, add your Gladia key, and run `sapat` with
`--api gladia`.

That combination is a practical foundation for content repurposing, meeting
notes, podcast workflows, interview analysis, and internal video search. Once the
provider is merged into Sapat, the same Daytona workflow can run from the
upstream repository without fetching the review branch.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Gladia pre-recorded transcription quickstart](https://docs.gladia.io/chapters/pre-recorded-stt/quickstart)
- [Gladia provider pull request for Sapat](https://github.com/nibzard/sapat/pull/25)
- [Daytona installation guide](https://www.daytona.io/docs/installation/installation/)
