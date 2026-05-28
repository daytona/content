---
title: 'Run xAI Speech-to-Text with Sapat in Daytona'
description: 'Create a reproducible Daytona workspace for transcribing audio and video through Sapat and xAI Speech-to-Text.'
date: 2026-05-27
author: 'Emad Ibrahim'
tags: ['daytona', 'sapat', 'xai', 'speech-to-text']
---

# Run xAI Speech-to-Text with Sapat in Daytona

Audio and video files are easy to collect and hard to reuse.
A product demo, support call, founder interview, lecture, or incident review may contain the exact details a team needs, but those details stay trapped unless the recording becomes searchable text.
A [Speech-to-Text API](../definitions/20260527_definition_speech_to_text_api.md) gives developers a practical way to turn those recordings into transcripts that can be indexed, reviewed, summarized, or attached to project notes.

This guide shows how to run an xAI-backed transcription workflow with [Sapat](https://github.com/nibzard/sapat) inside a Daytona workspace.
Sapat handles the repeatable command-line flow: it converts media to MP3 with `ffmpeg`, sends the audio to a selected transcription provider, and writes a `.txt` transcript next to the original file.
The companion provider implementation for this guide is available in [nibzard/sapat#55](https://github.com/nibzard/sapat/pull/55), which adds `--api xai` support using xAI's documented `POST https://api.x.ai/v1/stt` endpoint.

The goal is not just to call an API once. The goal is to make the workflow reviewable. A Daytona workspace gives the team a clean environment, `.env` keeps credentials out of Git, and Sapat gives the same command shape for a single clip or a directory of recordings.

![Daytona Sapat xAI workflow](assets/20260527_xai_sapat_daytona_workflow.svg)

## TL;DR

- Create a Daytona workspace from the Sapat repository and use the xAI provider branch until the companion PR is merged.
- Configure `XAI_API_KEY` and optional xAI Speech-to-Text settings in `.env`.
- Run `sapat path/to/video.mp4 --api xai --language en` to create a transcript next to the media file.
- Keep private audio, API keys, generated transcripts, and provider credits out of the repository.
- Use the local mocked tests before changing the provider code so request construction remains stable.

## Prerequisites

You need a Daytona installation, a GitHub provider configured in Daytona, Python 3.9 or newer in the workspace, `ffmpeg`, and an xAI API key.
You also need a short local audio or video sample that you are allowed to send to xAI.
Do not use customer recordings, internal meetings, or regulated data for a first smoke test.

Install or confirm Daytona on your machine, then make sure it can create workspaces from GitHub repositories. If you already use Daytona daily, the only new requirement is xAI API access.

```bash
daytona --version
daytona git-provider list
```

Sapat converts input media before transcription, so the workspace also needs `ffmpeg`. The existing Sapat README documents this dependency, and you can confirm it after opening the workspace:

```bash
ffmpeg -version
```

## Why use Daytona for transcription experiments

A transcription workflow touches three kinds of state that are easy to mix up on a laptop: source code, provider credentials, and media files.
Source code belongs in Git.
Provider credentials belong in local environment variables.
Media files usually belong outside Git until someone has reviewed whether they can be shared.
Daytona helps keep those boundaries clear because the workspace can be created from the repository, configured with a local `.env`, and discarded after the experiment.

That separation matters when testing a new provider.
If the request fails, you can inspect the source and mocked tests without exposing a recording.
If the request succeeds, the generated transcript is still a local artifact until you decide to move it into documentation.
The same pattern is useful for teams: one person can open the same workspace, run the same command, and review the same provider code without inheriting another developer's global Python packages or shell configuration.

## Create the Daytona workspace

Start from the Sapat repository. The xAI provider is currently proposed in a companion PR, so this guide checks out the contributor branch explicitly. After the PR is merged, you can use the upstream `main` branch instead.

```bash
daytona create https://github.com/eibrahim/sapat --code
```

Inside the workspace terminal, switch to the xAI provider branch:

```bash
git fetch origin codex/xai-transcription-provider
git checkout codex/xai-transcription-provider
```

Create a virtual environment and install the package in editable mode. Editable installation keeps the `sapat` command pointed at the checked-out source, which is helpful while the provider is under review.

```bash
python -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e .
```

Confirm the command includes the new provider:

```bash
sapat --help
```

The `--api` option should list `xai` alongside the existing `openai`, `groq`, and `azure` choices.

## Configure xAI Speech-to-Text

Copy the example environment file and edit the xAI section. Keep `.env` local; it is already ignored by the Sapat repository.

```bash
cp .env.example .env
```

Add your API key and review the optional settings:

```bash
XAI_API_KEY=your_xai_api_key_here
XAI_STT_API_ENDPOINT=https://api.x.ai/v1/stt
XAI_STT_FORMAT=true
XAI_STT_KEYTERMS=Daytona,Sapat
XAI_STT_DIARIZE=false
XAI_STT_MULTICHANNEL=false
```

`XAI_STT_FORMAT=true` asks xAI to format numbers, currencies, and units when a `--language` value is present.
`XAI_STT_KEYTERMS` is a comma-separated list of product names, acronyms, or proper nouns that the model should bias toward.
For example, a developer-tool demo might include `Daytona`, `Sapat`, and the name of the project being shown.

The provider maps these values into the multipart form described in the [xAI Speech-to-Text docs](https://docs.x.ai/developers/model-capabilities/audio/speech-to-text).
xAI documents that the `file` field must come after the other multipart fields, so the provider sends data fields first and the file part separately through `requests`.

## Run a single transcription

Place a short test file in the workspace. This example assumes the file is `samples/demo.mp4`. The file can be `.mp4`, `.mp3`, `.wav`, `.flac`, `.ogg`, `.opus`, `.aac`, `.m4a`, or `.mkv`, but Sapat's normal flow converts the input to a temporary MP3 before sending it to the provider.

```bash
mkdir -p samples
```

Copy your local test media into `samples/demo.mp4`, then run:

```bash
sapat samples/demo.mp4 --api xai --language en --quality M
```

Sapat will print progress messages, create `samples/demo.mp3` if it does not already exist, send that MP3 to xAI Speech-to-Text, write `samples/demo.txt`, and remove the temporary MP3. Open the transcript:

```bash
sed -n '1,120p' samples/demo.txt
```

If the transcript contains a domain term that xAI consistently mishears, add it to `XAI_STT_KEYTERMS` and rerun the same command. Keep the first sample small while tuning. You should not need to raise quality to `H` unless the recording has stereo content that matters.

## Process a folder of recordings

Sapat can process a directory of `.mp4` files. This is useful for short demo clips, release-note walkthroughs, user-interview snippets, or lecture segments that have already been separated into manageable files.

```bash
sapat samples --api xai --language en --quality M
```

The command creates one `.txt` file per `.mp4` file.
For a reviewable workflow, keep the source media outside Git and decide explicitly whether transcripts should be committed.
In many teams, transcripts are useful artifacts but still private, because they may contain customer names, credentials spoken aloud, or details from unreleased features.

A simple folder layout works well:

```text
samples/
  incoming/
  reviewed/
  rejected/
notes/
  transcript-summary.md
```

Move the generated `.txt` files into `reviewed/` only after a human has scanned them. That review step catches transcription errors and avoids pushing noisy or sensitive output into documentation.

## Validate the provider before changing it

The xAI Sapat provider includes mocked tests so you can change request construction without spending credits or sending real audio. Run them before editing and again before opening a PR:

```bash
python -m unittest discover -s tests -v
python -m compileall src tests
git diff --check
```

The tests cover the default endpoint, Bearer authorization header, `format` and `language` mapping, repeated `keyterm` fields, missing `XAI_API_KEY`, the 500 MB file limit from xAI's request body docs, and CLI routing for `--api xai`.

This is deliberately narrower than a live end-to-end test.
A live test proves credentials and account access, but it can leak private audio if run carelessly.
The mocked tests prove the code builds the request Sapat intends to send, while the guide's manual smoke test is reserved for a short non-sensitive sample.

## Troubleshooting

**Problem:** `ValueError: XAI_API_KEY is required for xAI transcription.`

**Solution:** Confirm `.env` exists in the repository root and contains `XAI_API_KEY`. If you are running from a different directory, either move back to the Sapat root or export the variable in the shell before running `sapat`.

**Problem:** xAI returns an authentication or permission error.

**Solution:** Check that the key was created in the xAI console, that it has current access to Speech-to-Text, and that the key was not copied with leading or trailing whitespace. Rotate the key if it was exposed in shell history or logs.

**Problem:** `ffmpeg` is not found.

**Solution:** Install `ffmpeg` in the Daytona workspace image or add it through the dev container configuration. Sapat needs it before any provider-specific transcription happens.

**Problem:** The transcript is mostly correct but misses product names.

**Solution:** Add those names to `XAI_STT_KEYTERMS` as a comma-separated list. Keep each term short and specific. For example, `XAI_STT_KEYTERMS=Daytona,Sapat,Grok`.

**Problem:** Speaker labels are needed.

**Solution:** Set `XAI_STT_DIARIZE=true` and rerun the file.
xAI returns speaker information on words when diarization is enabled.
The current Sapat `process_file` path writes the plain transcript text to `.txt`, so inspect the raw JSON in provider tests or extend Sapat if your workflow needs speaker-level output files.

## Conclusion

You now have a reproducible Daytona workspace for turning media files into text through Sapat and xAI Speech-to-Text.
The important pieces are small but durable: a clean workspace, local-only credentials, an explicit provider flag, mocked request tests, and a short manual smoke test with non-sensitive audio.

That structure makes the workflow easier to review than a one-off script. It also keeps room for future improvements, such as writing JSON sidecar files for timestamps, adding transcript redaction, or routing reviewed transcripts into release notes and project documentation.

## References

- [Companion Sapat xAI provider PR](https://github.com/nibzard/sapat/pull/55)
- [Sapat repository](https://github.com/nibzard/sapat)
- [xAI Speech-to-Text documentation](https://docs.x.ai/developers/model-capabilities/audio/speech-to-text)
- [Daytona documentation](https://www.daytona.io/docs/)
