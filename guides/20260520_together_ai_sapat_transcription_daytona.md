---
title: 'Run Together AI Transcription With Sapat'
description:
  'Use Daytona, Sapat, and Together AI speech-to-text models to build a repeatable transcription workflow.'
date: 2026-05-20
author: 'Kat Lark'
tags: ['ai', 'speech-to-text', 'daytona']
---

# Run Together AI Transcription With Sapat

# Introduction

Sapat is a Python command-line tool that turns video files into transcripts. It
converts local media to MP3 with ffmpeg, sends that audio to a selected
provider, and writes a `.txt` file beside the original recording. The project
already supports OpenAI, Azure OpenAI, and Groq. A useful next option is
Together AI because its speech-to-text API can run models such as Whisper Large
v3 behind a single multipart transcription endpoint.

This guide shows how to run Sapat with the companion Together AI provider from
[nibzard/sapat#29](https://github.com/nibzard/sapat/pull/29) inside a
[Daytona workspace](definitions/20240819_definition_daytona workspace.md). You
will configure Together AI credentials, run a local media file through Sapat,
review the transcript, and keep enough run metadata to compare providers later.

## TL;DR

- Open Sapat in Daytona so Python dependencies, ffmpeg, recordings, and test
  runs stay isolated from your laptop.
- Configure `TOGETHER_API_KEY`, optional `TOGETHER_MODEL`, and optional
  `TOGETHER_API_ENDPOINT`.
- Run `sapat recordings/demo.mp4 --api together --quality M --language en` to
  convert the media, call Together AI, and save `recordings/demo.txt`.
- Use Sapat's `--prompt` option with Whisper-family models when the recording
  includes product names, acronyms, or domain-specific vocabulary.

![Workflow for running Sapat with Together AI in Daytona](assets/20260520_together_ai_sapat_transcription_daytona_img1.svg)

## Prerequisites

You need:

- A GitHub account connected to Daytona.
- Daytona installed and authenticated.
- A Together AI account with an API key.
- A local `.mp4`, `.wav`, `.m4a`, `.webm`, `.flac`, `.ogg`, `.opus`, or `.aac`
  recording that you can use for testing.
- Enough provider credits to run a short transcription.

Together AI's audio transcription API accepts multipart audio uploads or a
public URL and returns transcript text in JSON. The companion Sapat provider
uses the upload path because Sapat already converts local media to an MP3 file
before sending it to a provider.

## Why Together AI Fits This Workflow

Sapat is most useful when the transcription provider can be swapped without
rewriting the rest of the workflow. Together AI fits that pattern because its
audio transcription API accepts a local audio upload, a model name, a language
setting, an optional prompt, and a response format. Those map cleanly to the
same command-line options Sapat already exposes for other providers.

That gives you a practical comparison workflow. You can run the same recording
through Groq, OpenAI, Azure OpenAI, and Together AI while keeping the input
file, MP3 conversion quality, language, and prompt stable. The only thing that
changes is `--api` and the provider-specific credentials.

Together AI is also useful when you want one account to test several
speech-to-text model families. Its documentation describes both batch
transcription and real-time streaming, but this Sapat integration deliberately
starts with batch transcription. That narrower scope is easier to test, easier
to document, and more consistent with Sapat's existing "local file in,
transcript file out" behavior.

Use this workflow when you want repeatable transcripts for demos, meetings,
lectures, release walkthroughs, or support calls. Use a streaming workflow
instead when you need live captions, voice agents, or low-latency turn-taking.

## Step 1: Create the Daytona Workspace

Create a Sapat workspace:

```bash
daytona create https://github.com/nibzard/sapat --code
```

If the Together AI provider PR is still under review, switch to the companion
branch:

```bash
git remote add katlark https://github.com/katlark/sapat.git
git fetch katlark add-together-ai-transcription
git switch add-together-ai-transcription
```

Install Sapat in editable mode:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e .
```

Daytona gives you a clean place to run this workflow repeatedly. That matters
for transcription work because provider experiments often leave behind test
recordings, generated transcripts, temporary audio files, and provider-specific
configuration. Keeping those in a disposable workspace reduces local setup
drift.

## Step 2: Configure Together AI

Create a `.env` file in the Sapat project root:

```bash
cat > .env <<'EOF'
TOGETHER_API_KEY=replace-with-your-api-key
TOGETHER_MODEL=openai/whisper-large-v3
TOGETHER_API_ENDPOINT=https://api.together.xyz/v1/audio/transcriptions
EOF
```

`TOGETHER_MODEL` defaults to `openai/whisper-large-v3` in the companion
provider. Keep it explicit in `.env` when you are comparing providers or trying
multiple Together speech-to-text models. That way the transcript review notes
can point to the exact model used.

Do not commit `.env`. Share the variable names in documentation and keep actual
values in Daytona workspace secrets, local shell exports, or untracked `.env`
files.

## Step 3: Choose a Provider Routing Policy

A [speech-to-text provider routing policy](definitions/20260520_definition_speech_to_text_provider_routing.md)
is a short rule for deciding which provider and model should handle a recording.
For Together AI, start with a simple policy:

| Recording Type | Suggested Setting | Why |
| --- | --- | --- |
| Product demo | `TOGETHER_MODEL=openai/whisper-large-v3`, `--language en` | Strong baseline for clear speech. |
| Multilingual clip | `--language auto` | Let the model detect language when the speaker switches. |
| Domain-heavy call | Add `--prompt "Product names: ..."` | Bias Whisper-family models toward your vocabulary. |
| Provider comparison | Keep `--quality M` fixed | Avoid comparing models with different audio conversion settings. |

The goal is not to create a complicated rules engine. The goal is to make each
transcription run explainable when a reviewer asks why one provider or model was
used.

## Step 4: Add a Test Recording

Create an input folder:

```bash
mkdir -p recordings
```

Copy a short recording into that folder. Start with one clean file, then expand
to harder cases after you confirm the basic path:

```text
recordings/demo.mp4
```

Sapat writes the transcript next to the input:

```text
recordings/demo.mp4 -> recordings/demo.txt
```

This convention makes batch runs easy to audit because each source file and its
transcript share the same basename.

## Step 5: Run the Transcription

Activate the virtual environment:

```bash
. .venv/bin/activate
```

Run Sapat against one file:

```bash
sapat recordings/demo.mp4 --api together --quality M --language en
```

If the file includes product names or unusual terms, add a prompt:

```bash
sapat recordings/demo.mp4 \
  --api together \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, Together AI"
```

To process a directory of `.mp4` files:

```bash
sapat recordings --api together --quality M --language en
```

Sapat will convert each `.mp4` file, upload the temporary MP3 to Together AI,
write a `.txt` transcript, and remove the temporary MP3.

## Step 6: Review the Output

Confirm that the transcript exists:

```bash
ls recordings/*.txt
```

Read the opening lines:

```bash
sed -n '1,25p' recordings/demo.txt
```

Then check the transcript against the source audio:

| Check | What to Look For |
| --- | --- |
| Coverage | The transcript covers the full recording, not just the first segment. |
| Vocabulary | Product names, acronyms, and technical terms match the prompt. |
| Speaker context | The transcript is readable even if it does not label speakers. |
| Handoff safety | The transcript does not contain secrets, credentials, or private data. |

The companion provider returns plain transcript text to match Sapat's existing
output contract. Together AI supports richer speech-to-text options, including
verbose JSON and diarization fields, but those are better added as explicit
sidecar outputs in a follow-up change.

## Step 7: Keep a Run Manifest

For repeatable reviews, keep a lightweight manifest beside the recording:

```text
recording: recordings/demo.mp4
provider: together
model: openai/whisper-large-v3
quality: M
language: en
prompt: Product names: Daytona, Sapat, Together AI
reviewer: initials
notes: one speaker, clean audio, product names checked
```

This is especially useful when you compare Together AI against Groq, OpenAI, or
Azure OpenAI. If the transcript quality changes, you can tell whether the
difference came from the provider, the model, the language setting, the prompt,
or the MP3 conversion quality.

Commit reusable workflow notes and sample commands. Do not commit raw
recordings, private transcripts, or `.env` values.

## Troubleshooting

**Problem:** `TOGETHER_API_KEY is required for Together AI transcription.`

**Solution:** Confirm that `.env` exists in the project root or export the key
in the current shell before running Sapat.

**Problem:** The API returns an authorization error.

**Solution:** Check that the key is active in Together AI and that no extra
spaces were copied into `.env`. If you override `TOGETHER_API_ENDPOINT`, confirm
that it points to the audio transcription endpoint.

**Problem:** The transcript misses product names.

**Solution:** Add a short `--prompt` with the names, acronyms, or phrases that
matter. Together AI documents prompt support for Whisper-family transcription
models.

**Problem:** `--correct` fails.

**Solution:** Leave `--correct` off for Together AI runs. The companion provider
adds speech recognition, not a second text-correction pass.

## Conclusion

Together AI gives Sapat another practical speech-to-text route while keeping the
CLI workflow familiar. Daytona provides the clean workspace, Sapat handles local
media conversion and transcript output, and Together AI handles the model
inference behind the transcription endpoint.

The useful habit is to treat each transcription as a reproducible run: provider,
model, language, prompt, quality, transcript, and reviewer notes. Once that
habit is in place, you can compare providers without turning every test into a
new local setup project.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [Companion Together AI provider PR](https://github.com/nibzard/sapat/pull/29)
- [Together AI speech-to-text guide](https://docs.together.ai/docs/speech-to-text)
- [Together AI audio transcription API reference](https://docs.together.ai/reference/audio-transcriptions)
