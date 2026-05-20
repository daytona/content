---
title: 'Run IBM Watson Transcription With Sapat'
description:
  'Build a repeatable Daytona workflow for transcribing media with Sapat and IBM Watson Speech to Text.'
date: 2026-05-20
author: 'Kat Lark'
tags: ['ai', 'speech-to-text', 'daytona']
---

# Run IBM Watson Transcription With Sapat

# Introduction

Sapat is a compact Python tool for converting video files to MP3, sending the
audio to a transcription provider, and writing the transcript beside the
original file. The project already supports OpenAI, Azure OpenAI, and Groq. A
useful next provider is IBM Watson Speech to Text because it exposes a direct
HTTP recognition API, supports multiple language models, and works well for
teams that already keep regulated workloads inside IBM Cloud.

This guide shows how to run a Sapat workflow in a [Daytona workspace](definitions/20240819_definition_daytona workspace.md)
with the companion IBM Watson provider from
[nibzard/sapat#28](https://github.com/nibzard/sapat/pull/28). You will create
a reproducible workspace, configure IBM credentials through
[environment variables](definitions/20241126_definition_environment_variables.md),
run a transcription command, and check the output before sending transcripts
downstream.

## TL;DR

- Use Daytona to open a clean Sapat workspace instead of configuring Python,
  ffmpeg, and provider credentials directly on your laptop.
- Configure `IBM_WATSON_STT_API_KEY`, `IBM_WATSON_STT_URL`, and optionally
  `IBM_WATSON_STT_MODEL` in `.env`.
- Run `sapat ./recordings/demo.mp4 --api ibm --quality M --language en` to
  convert the video to MP3, send it to IBM Watson Speech to Text, and save a
  `.txt` transcript.
- Keep `--correct` disabled for the IBM path unless you add a separate text
  correction provider.

![Workflow for running Sapat with IBM Watson in Daytona](assets/20260520_ibm_watson_sapat_transcription_daytona_img1.svg)

## Prerequisites

You need:

- A GitHub account connected to Daytona.
- Daytona installed and authenticated.
- An IBM Cloud account with a Watson Speech to Text service instance.
- An IBM Watson Speech to Text API key and service URL.
- A short `.mp4`, `.wav`, or other local media file that ffmpeg can convert to
  MP3.

The IBM Watson Speech to Text HTTP interface accepts prerecorded audio through
the synchronous `POST /v1/recognize` endpoint. Sapat's IBM provider uses that
path after its existing ffmpeg conversion step, so the workflow stays close to
the current OpenAI and Groq provider shape.

## Step 1: Create the Daytona Workspace

Start with the Sapat repository:

```bash
daytona create https://github.com/nibzard/sapat --code
```

If the IBM Watson provider PR is still under review, switch to the companion
branch after the workspace opens:

```bash
git remote add katlark https://github.com/katlark/sapat.git
git fetch katlark add-ibm-watson-transcription
git switch add-ibm-watson-transcription
```

Then install the package in editable mode:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e .
```

Daytona keeps this environment separate from your machine, which is helpful for
transcription experiments. You can install provider-specific packages, stage
test recordings, and throw the workspace away when the run is finished.

## Why Add IBM Watson to Sapat

Provider choice matters in speech-to-text workflows. The best transcription
backend for a product demo may not be the same backend a support team wants for
call-center recordings, and the best backend for a prototype may not be approved
for a regulated production environment. Sapat already makes this decision
explicit with `--api`, so adding IBM Watson fits the tool's design instead of
turning it into a separate script.

IBM Watson Speech to Text is especially useful when a team wants three things:
a managed API, region-aware IBM Cloud deployment, and a simple synchronous path
for short prerecorded files. Sapat handles the repeatable local steps: convert
input media, call the provider, write the transcript, and clean up the temporary
MP3. IBM Watson handles the speech recognition request.

This split keeps the workflow easy to reason about:

- Sapat owns local file handling and command-line ergonomics.
- Daytona owns workspace reproducibility and dependency isolation.
- IBM Watson owns the speech model and recognition response.

When you later compare providers, keep the command shape stable and only change
the `--api` value plus provider-specific environment variables. That makes
quality checks, cost comparisons, and transcript review easier to repeat.

## Step 2: Configure IBM Watson Credentials

Create a `.env` file in the Sapat project root:

```bash
cat > .env <<'EOF'
IBM_WATSON_STT_API_KEY=replace-with-your-api-key
IBM_WATSON_STT_URL=https://api.us-south.speech-to-text.watson.cloud.ibm.com/instances/replace-with-instance-id
IBM_WATSON_STT_MODEL=en-US_BroadbandModel
EOF
```

`IBM_WATSON_STT_URL` can be either the service instance URL or the full
`/v1/recognize` endpoint. The provider normalizes both forms.

Choose the model deliberately. For clear meeting, demo, or lecture audio,
`en-US_BroadbandModel` is a reasonable default. For telephony audio sampled at a
lower rate, use a narrowband model such as `en-US_NarrowbandModel`. If you need
another language, pick the matching IBM model instead of relying on Sapat's
generic `--language` flag.

**Note:** do not commit `.env`. Keep the IBM API key in the Daytona workspace
secret store, shell environment, or local `.env` only.

If several people share the same project, document the required variable names
in the repository README but keep actual values in each developer's workspace.
That gives reviewers enough information to run the workflow without leaking
credentials into commits, screenshots, terminal recordings, or issue comments.

## Step 3: Add a Test Recording

Create a predictable input directory:

```bash
mkdir -p recordings transcripts
```

Copy a short recording into `recordings/`. A two or three minute file is enough
for validation. Start with clean speech before trying noisy calls, multi-speaker
interviews, or long recordings.

The Sapat base workflow creates a temporary `.mp3` next to the input file,
submits that MP3 to the provider, writes a transcript with the same basename,
and deletes the temporary MP3. For example:

```text
recordings/demo.mp4 -> recordings/demo.txt
```

That convention makes it easy to run one command against a directory and review
the transcript files afterward.

## Step 4: Run IBM Watson Transcription

Activate the virtual environment and run Sapat:

```bash
. .venv/bin/activate
sapat recordings/demo.mp4 --api ibm --quality M --language en
```

Use `--quality H` when the source is high-fidelity and you want to preserve
stereo MP3 output before upload. Use `--quality L` for quick checks or lower
bandwidth test runs.

To process a directory of `.mp4` files:

```bash
sapat recordings --api ibm --quality M --language en
```

Sapat will iterate over the `.mp4` files in the directory and write one `.txt`
file per video.

## Step 5: Confirm the Result

Check that the transcript file exists:

```bash
ls recordings/*.txt
```

Read the first lines:

```bash
sed -n '1,20p' recordings/demo.txt
```

Then inspect the transcript against the source audio. For production use, keep a
small review checklist:

| Check | What to Look For |
| --- | --- |
| Completeness | The transcript covers the full recording, not just the opening segment. |
| Names and product terms | Proper nouns, acronyms, and technical terms are spelled consistently. |
| Audio quality | Background noise, cross-talk, or clipped speech did not remove key sections. |
| Handoff safety | The transcript contains no secrets, credentials, or private customer data. |

IBM Watson can return confidence and alternative metadata, but this Sapat
provider intentionally writes plain transcript text to match the existing Sapat
output contract. If your workflow needs confidence scoring, extend the provider
to save a sidecar JSON file rather than changing the default `.txt` behavior.

## Step 6: Make the Run Reproducible

After the first successful transcript, capture the run details in a small local
manifest. This does not need to be a formal database. A Markdown or JSON file is
enough:

```text
recording: recordings/demo.mp4
provider: ibm
model: en-US_BroadbandModel
quality: M
language: en
reviewer: initials
notes: clean audio, one speaker, product names checked
```

The manifest helps when you compare providers later. If Groq, OpenAI, Azure,
and IBM Watson all process the same recording with different quality settings,
you need a record of the exact command and model used for each transcript. Keep
the transcript text, review notes, and source recording together in the
workspace until the review is complete.

For shared teams, commit only the reusable parts of the workflow: sample
commands, review checklist, and non-sensitive configuration names. Keep raw
recordings, transcripts with private information, and `.env` values out of Git.
Daytona makes that discipline easier because workspace state can be created for
the task and then discarded when the transcription review is finished.

## Troubleshooting

**Problem:** `IBM_WATSON_STT_API_KEY is required for IBM Watson transcription.`

**Solution:** Confirm that `.env` exists in the Sapat root and that the variable
name is exactly `IBM_WATSON_STT_API_KEY`. If you set the variable in the shell,
restart the terminal or run `source .env` before invoking Sapat.

**Problem:** IBM returns an authentication or authorization error.

**Solution:** Check that the API key and service URL belong to the same Watson
Speech to Text instance. IBM Cloud service URLs are region-specific, so a
`us-south` key will not work against a different regional endpoint.

**Problem:** The transcript is empty.

**Solution:** Verify that ffmpeg can read the source file, then try a short
audio-only file. Also confirm that the selected IBM model matches the language
and sampling profile of the recording.

**Problem:** `--correct` fails for the IBM provider.

**Solution:** Leave `--correct` off for IBM Watson runs. The IBM provider
handles speech recognition only. Add a separate text correction provider if you
want a second LLM pass after transcription.

## Conclusion

With Daytona and Sapat, IBM Watson Speech to Text becomes a repeatable workspace
workflow instead of a one-off local script. Daytona gives you a clean Python
environment, Sapat handles conversion and file output, and IBM Watson provides a
direct speech recognition API for teams that need another provider option.

The companion Sapat PR keeps the provider intentionally small: environment-based
configuration, synchronous recognition, transcript extraction, and tests around
the key integration points. That makes the workflow easy to review today and
straightforward to extend later with sidecar metadata, model selection helpers,
or a separate correction pass.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [IBM Watson Speech to Text getting started](https://cloud.ibm.com/docs/speech-to-text?topic=speech-to-text-gettingStarted)
- [IBM Watson synchronous HTTP interface](https://cloud.ibm.com/docs/speech-to-text?topic=speech-to-text-http)
- [IBM Watson basic speech recognition request](https://cloud.ibm.com/docs/speech-to-text?topic=speech-to-text-basic-request)
- [Companion IBM Watson provider PR](https://github.com/nibzard/sapat/pull/28)
