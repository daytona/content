---
title: "Use Google Speech-to-Text with Sapat in Daytona"
description: "Extend Sapat with Google Speech-to-Text and run a reproducible transcription workflow in a Daytona workspace."
date: 2026-05-13
author: "Imaan Mulji"
tags: ["daytona", "sapat", "speech-to-text", "google-cloud"]
---

# Use Google Speech-to-Text with Sapat in Daytona

## Introduction

Sapat is a small command-line transcription tool that turns video files into MP3
audio with `ffmpeg`, sends the audio to a transcription provider, and writes a
sidecar `.txt` transcript. The project already supports Azure OpenAI, Groq, and
OpenAI. That is enough for many experiments, but AI engineers often need a
provider matrix: one provider for cost, another for language support, another
for compliance, and another for long-form media quality.

This guide shows how to run Sapat inside a Daytona workspace and use a companion
provider patch that adds Google Cloud Speech-to-Text. The workflow is designed
for a practical AI engineering loop: clone the repo in Daytona, keep provider
secrets in `.env`, run a transcription command, review the transcript, and
record enough evidence that another engineer can reproduce the same result.

You will also see why the patch uses Google Cloud's `v1p1beta1` synchronous
recognition endpoint. Sapat converts source media to MP3, and Google's
RecognitionConfig reference notes that MP3 support belongs to that beta REST
surface. That detail matters because a provider integration that works for WAV
or FLAC can still fail after Sapat's conversion step if the endpoint does not
accept MP3.

## TL;DR

- Use Daytona to run Sapat in a clean, repeatable workspace.
- Apply the companion Sapat provider PR that adds `--api google`.
- Configure Google Speech-to-Text with `GOOGLE_SPEECH_*` environment variables.
- Run Sapat against a short video or audio sample and save the `.txt` transcript.
- Review the transcript with a simple evidence checklist before sending it to
  an AI agent, summary workflow, or engineering handoff.

## What You Will Build

The workflow has two parts. First, a code contribution adds a Google provider to
Sapat. Second, this guide turns that provider into a repeatable Daytona process.
The companion provider PR is available at
[nibzard/sapat#14](https://github.com/nibzard/sapat/pull/14).

![Google Speech-to-Text workflow in Daytona](/assets/20260513_google_speech_sapat_daytona_img_1.png)

The provider patch keeps Sapat's current shape. It adds a
`GoogleSpeechTranscription` class, wires `--api google` into the CLI, documents
the required variables, and includes a mocked unit test that checks request
construction and transcript extraction. It intentionally avoids adding another
Python dependency because Sapat already depends on `requests`.

## Prerequisites

Before starting, prepare these accounts and tools:

- A Daytona account and the Daytona CLI installed locally.
- A Google Cloud project with Speech-to-Text enabled.
- A Google API key with permission to call the Speech-to-Text API.
- A short `.mp4` file for testing. Start with a clip under one minute.
- Basic familiarity with [speech-to-text APIs](/definitions/20260513_definition_speech-to-text_api.md),
  Python virtual environments, and `.env` files.

Daytona's CLI documentation explains that the `daytona` command is the main
interface for creating and managing workspaces. If you are new to the CLI,
install it first and confirm your account is authenticated before cloning Sapat.

```bash
daytona --help
```

## Step 1: Create a Daytona Workspace for Sapat

Create the workspace from the upstream repository:

```bash
daytona create https://github.com/nibzard/sapat --code
```

Open the workspace in your editor. The point of using Daytona here is not just
convenience. It also gives you a disposable, documented environment where the
commands in this guide can be repeated without depending on packages already
installed on your laptop.

Inside the workspace, install Sapat in editable mode:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

On Windows PowerShell inside a local clone, activation would look like this:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -e .
```

Confirm the current CLI before applying the provider patch:

```bash
sapat --help
```

At this point, the upstream CLI should list the existing providers. After the
patch is applied, the same help output should also list `google`.

## Step 2: Apply the Google Provider Patch

If the companion PR has not been merged yet, fetch it into your workspace:

```bash
git fetch origin pull/14/head:google-speech-provider
git checkout google-speech-provider
pip install -e .
```

If the PR has already merged, stay on the default branch and pull the latest
changes instead:

```bash
git checkout main
git pull
pip install -e .
```

Now check the CLI again:

```bash
sapat --help
```

You should see `google` in the `--api` choices:

```text
--api [openai|groq|azure|google]
```

The provider sends a JSON request to Google's synchronous recognition method.
It builds a request with `encoding: MP3`, a BCP-47 `languageCode`, automatic
punctuation, and the `latest_long` model by default. The API returns sequential
recognition results, and the provider joins the top transcript alternative from
each result into Sapat's usual text output.

## Step 3: Configure Google Speech-to-Text

Create a `.env` file in the Sapat workspace. Do not commit this file.

```bash
cat > .env <<'EOF'
GOOGLE_SPEECH_API_KEY=replace-with-your-key
GOOGLE_SPEECH_API_ENDPOINT=https://speech.googleapis.com/v1p1beta1/speech:recognize
GOOGLE_SPEECH_MODEL=latest_long
GOOGLE_SPEECH_LANGUAGE=en-US
GOOGLE_SPEECH_USE_ENHANCED=false
EOF
```

The endpoint is explicit on purpose. Google documents synchronous recognition
at `v1p1beta1/speech:recognize`, and the RecognitionConfig reference notes that
MP3 encoding is available on the `v1p1beta1` surface. Since Sapat creates MP3
files before sending the request, aligning the endpoint with the generated audio
format avoids a subtle provider mismatch.

Choose the language code intentionally. Sapat's historical default is `en`, but
Google expects BCP-47 style values such as `en-US`, `es-ES`, or `fr-FR`. The
provider normalizes a few common short codes, but the clearest workflow is to
pass the exact language you expect.

## Step 4: Run a Transcription

Copy a short media file into the workspace. For example:

```bash
mkdir -p samples
cp ~/Downloads/product-demo.mp4 samples/product-demo.mp4
```

Run Sapat with the Google provider:

```bash
sapat samples/product-demo.mp4 \
  --api google \
  --language en-US \
  --quality M
```

Sapat will create an MP3 file next to the source media, send that MP3 to Google,
write `samples/product-demo.txt`, and remove the temporary MP3. Keep the source
media and the generated transcript together while you review the result.

For directory mode, place multiple `.mp4` files in the same folder:

```bash
sapat samples \
  --api google \
  --language en-US \
  --quality M
```

Directory mode is useful for a batch of product demos, customer interviews, or
QA recordings. Keep the first batch small so you can verify cost, output shape,
and language quality before running through a longer queue.

## Step 5: Review the Transcript Before Using It

Transcription should not jump straight from API output into an AI agent. Treat
the `.txt` file as evidence that needs a lightweight review step.

Use this checklist:

| Check | What to verify | Why it matters |
| --- | --- | --- |
| Source match | The `.txt` file matches the intended media file | Prevents summaries from citing the wrong recording |
| Names and products | Proper nouns are spelled correctly | Keeps release notes and bug reports searchable |
| Key timestamps | Important moments are easy to find in the source media | Helps reviewers confirm claims |
| Missing audio | Silence, music, or cross-talk did not hide key details | Avoids false confidence |
| Provider notes | Language, model, and command are recorded | Makes the result reproducible |

For an AI engineering workflow, add a short review note next to the transcript:

```text
source: samples/product-demo.mp4
command: sapat samples/product-demo.mp4 --api google --language en-US --quality M
provider: Google Speech-to-Text latest_long
reviewer: <name>
notes: product name corrected from "Data Tona" to "Daytona"
```

Those few lines make the transcript much safer to use as input for issue
creation, customer summary generation, agent memory, or release-note drafting.

## Step 6: Decide When Google Is the Right Provider

Adding a provider does not mean it should become the default for every file.
Use Google Speech-to-Text when you want a second provider for comparison, when
your team already standardizes on Google Cloud, or when `latest_long` performs
well on meeting and demo recordings.

Use another Sapat provider when you need features that the Google patch does not
cover yet. For example, Sapat's `--correct` flag currently relies on provider
classes that implement a chat-based correction method. The Google provider in
the companion patch focuses on transcription, so do not use `--correct` with
`--api google` until a separate correction path is added.

For longer recordings, consider splitting input media into smaller sections or
extending Sapat with Google's asynchronous recognition method. The synchronous
method is simple and fits Sapat's current structure, but long-running queues need
clearer retry, timeout, and cost controls.

## Troubleshooting

**Problem:** `GOOGLE_SPEECH_API_KEY is required for Google transcription.`

**Solution:** Confirm `.env` exists in the workspace root and contains
`GOOGLE_SPEECH_API_KEY`. Restart the shell or rerun the command from the
repository root so `python-dotenv` can load the file.

**Problem:** Google returns an invalid argument error for the audio encoding.

**Solution:** Confirm the endpoint is
`https://speech.googleapis.com/v1p1beta1/speech:recognize`. Sapat sends MP3
audio after conversion, so using a REST surface that does not support MP3 will
fail even if the original video file is valid.

**Problem:** The transcript is empty.

**Solution:** Test with a shorter, clearer clip. Check that `ffmpeg` is
installed in the Daytona workspace and that the source media actually contains
speech. Then inspect the API response in a temporary debug branch before making
more provider changes.

**Problem:** The transcript works locally but another engineer cannot reproduce
it.

**Solution:** Record the command, provider variables without secrets, language
code, source filename, and review notes. Daytona makes the environment
reproducible, but the transcript is only reproducible if the operational details
are captured too.

## Conclusion

With the companion provider patch, Sapat becomes a better provider comparison
tool for AI engineers. Daytona supplies the clean workspace, Sapat supplies the
repeatable CLI, and Google Speech-to-Text supplies another transcription path
for teams that already work in Google Cloud or need a second opinion on
long-form recordings.

The main lesson is that transcription workflows are only partly about the API
call. The stronger workflow is the one that records source media, provider
configuration, commands, transcript output, and human review notes together.
That package gives downstream agents and teammates enough context to trust,
debug, and improve the transcript.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [Google Cloud Speech-to-Text `speech.recognize` REST method](https://cloud.google.com/speech-to-text/docs/reference/rest/v1p1beta1/speech/recognize)
- [Google Cloud Speech-to-Text RecognitionConfig reference](https://cloud.google.com/speech-to-text/docs/v1/reference/rest/v1/RecognitionConfig)
- [Daytona CLI documentation](https://www.daytona.io/docs/en/tools/cli/)
- [Companion Sapat Google provider PR](https://github.com/nibzard/sapat/pull/14)
