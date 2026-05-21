---
title: "Run Fireworks Transcription With Sapat in Daytona"
description: "Build a reproducible Daytona workflow for transcribing recordings with Sapat and Fireworks AI."
date: 2026-05-21
author: "Landis Code"
tags: ["daytona", "sapat", "fireworks", "transcription"]
---

# Run Fireworks Transcription With Sapat in Daytona

# Introduction

Engineering teams collect a lot of useful spoken context.
Product demos, support calls, release walkthroughs, incident reviews, and architecture discussions often contain decisions that never make it into an issue or design document.
A [pre-recorded transcription](../definitions/20260521_definition_pre_recorded_transcription.md) workflow turns those files into searchable text before the details fade.

This guide shows how to run that workflow in a Daytona workspace with [Sapat](https://github.com/nkkko/sapat) and Fireworks AI.
Sapat handles the local file workflow: it accepts a media file, converts it to MP3 with `ffmpeg`, sends the audio to a provider, and writes a sidecar `.txt` transcript.
The companion Sapat pull request adds a Fireworks provider so the same CLI can call Fireworks' pre-recorded transcription API.

The value of Daytona here is repeatability.
Instead of keeping a transcription script on one laptop with unknown package versions and shell state, you can keep the setup in a workspace and document the [environment variables](../definitions/20241126_definition_environment_variables.md).
That makes the transcript pipeline easier to review and safer to hand to another engineer.

## TL;DR

- Sapat can be extended with `--api fireworks` to call Fireworks AI's pre-recorded transcription endpoint.
- Fireworks supports `whisper-v3` on `audio-prod` and `whisper-v3-turbo` on `audio-turbo`.
- Keep `FIREWORKS_API_KEY` in `.env`, never in source control.
- Run Sapat inside Daytona so setup, commands, and validation stay reproducible.
- Review transcripts before sharing them because recordings can contain customer data, credentials, names, or internal plans.

![Fireworks Sapat workflow](assets/20260521_fireworks_sapat_transcription_daytona_workflow.svg)

## What You Will Build

You will create a workspace that can run Sapat with Fireworks AI as the transcription backend. The workflow has four parts:

- A Daytona workspace created from the Sapat repository.
- A `.env` file that stores Fireworks configuration locally.
- A Sapat branch with the Fireworks provider implementation.
- A repeatable command for turning one recording, or a directory of recordings, into `.txt` transcript files.

The companion implementation is in [nibzard/sapat#40](https://github.com/nibzard/sapat/pull/40).
It adds a `FireworksTranscription` provider, wires `--api fireworks` into the CLI, documents the provider in the README, and includes mocked unit tests.
You can use that pull request as the code reference while following this guide.

## Prerequisites

Install the Daytona CLI and make sure Docker is running. If you are new to Daytona, start with the official [installation guide](https://www.daytona.io/docs/installation/installation/).

You also need:

- A Fireworks AI account and API key.
- GitHub access to clone Sapat.
- Python available in the workspace.
- `ffmpeg`, because Sapat converts input media to MP3 before sending it to the provider.
- A short test recording that does not contain secrets or private customer data.

For the first smoke test, use a short recording. A 20-second clip is enough to validate authentication, file conversion, provider routing, and transcript output.

## Create the Daytona Workspace

Create a workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace shell and install Sapat in editable mode:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e .
```

If `ffmpeg` is not available in the workspace image, install it before running Sapat. On a Debian-based image, use:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Check that the CLI is available:

```bash
sapat --help
```

After the Fireworks provider branch is applied, the `--api` option should include `fireworks` alongside the existing providers.

## Add Fireworks Configuration

Create a `.env` file in the Sapat project root. Keep it out of commits. Sapat loads this file locally so provider keys do not need to appear in command history or source files.

```bash
cat > .env <<'EOF'
FIREWORKS_API_KEY=replace-with-your-fireworks-key
FIREWORKS_MODEL=whisper-v3
EOF
```

The provider chooses the endpoint from the model by default:

- `whisper-v3` uses `https://audio-prod.api.fireworks.ai/v1/audio/transcriptions`.
- `whisper-v3-turbo` uses `https://audio-turbo.api.fireworks.ai/v1/audio/transcriptions`.

Only set `FIREWORKS_API_ENDPOINT` if you intentionally want to override that default, such as when testing a custom deployment.

You can also configure optional Fireworks ASR controls:

```bash
FIREWORKS_VAD_MODEL=silero
FIREWORKS_ALIGNMENT_MODEL=mms_fa
FIREWORKS_PREPROCESSING=soft_dynamic
```

Use these only when you have a reason. For example, `soft_dynamic` is a reasonable preprocessing option for speech-heavy recordings such as podcasts, demos, and voice-over style walkthroughs.

## Understand the Provider Patch

The Fireworks provider follows the same shape as the existing Sapat providers:

1. Validate the local audio file.
2. Build a multipart request with `file`, `model`, `response_format`, `temperature`, and optional language or prompt settings.
3. Send the request with the `Authorization` header set to the Fireworks API key.
4. Return either JSON text or plain text based on `response_format`.

The provider also keeps two practical guardrails:

- It raises a clear error if `FIREWORKS_API_KEY` is missing.
- It does not pretend to support Sapat's `--correct` chat pass. Fireworks ASR returns transcripts, but Sapat's correction flow expects a chat-completion provider. The patch raises a direct `NotImplementedError` if someone asks Fireworks to run correction.

That second choice matters. Silent fallback behavior can make transcript pipelines hard to debug. A clear unsupported-feature error is better than generating an unreviewed transcript with a different provider or skipping correction without telling the user.

## Run a Single Transcription

Place a short test recording in the workspace. Then run:

```bash
sapat ./recordings/demo.mp4 \
  --api fireworks \
  --quality M \
  --language en \
  --prompt "Product demo with API names and command output"
```

Sapat will create `demo.mp3`, send it to Fireworks, save `demo.txt`, and remove the temporary MP3 file. Open the transcript and check three things:

- The transcript exists beside the original recording.
- Product names and acronyms look reasonable.
- The text does not contain material that should be redacted before sharing.

For a directory of recordings, pass the directory path instead:

```bash
sapat ./recordings --api fireworks --quality M --language en
```

Current Sapat directory processing looks for `.mp4` files. If your source files are WAV or M4A, run them one file at a time or convert them to MP4 before batch processing.

## Pick a Model and Quality Policy

Fireworks exposes two practical model choices for this workflow:

| Model | Endpoint | Best fit |
| --- | --- | --- |
| `whisper-v3` | `audio-prod.api.fireworks.ai` | Higher accuracy review transcripts |
| `whisper-v3-turbo` | `audio-turbo.api.fireworks.ai` | Faster pass for routine recordings |

Start with `whisper-v3` for incident reviews, customer calls, and technical demos where names and command output matter. Use `whisper-v3-turbo` for first-pass indexing or large batches where speed is more important than perfect phrasing.

Sapat's `--quality` flag controls the MP3 conversion before upload:

- `L` creates smaller mono audio for rough drafts.
- `M` is the default and works well for most spoken recordings.
- `H` keeps stereo and a higher bitrate for recordings where audio quality varies.

Do not blindly use the highest setting for every file. Larger uploads can increase runtime without improving the transcript if the source recording was already compressed or noisy.

## Validate Before a Team Uses It

Before handing this workflow to a team, run the implementation checks from the companion Sapat PR:

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
PYTHONPATH=src python -m py_compile \
  src/sapat/script.py \
  src/sapat/transcription/fireworks.py \
  tests/test_fireworks_transcription.py
sapat --help
git diff --check
```

Those tests do not call Fireworks live. They mock the HTTP request and verify request construction, endpoint selection, CLI routing, missing-key behavior, and the unsupported correction path. That keeps local validation cheap and safe.

Then run one live smoke test with a non-sensitive recording. Keep the input short, confirm the transcript, and save the command in your team notes.

## Troubleshooting

**Problem:** `FIREWORKS_API_KEY is required to use the Fireworks provider.`

**Solution:** Create `.env` in the project root, add `FIREWORKS_API_KEY`, and rerun the command from the same workspace shell. Do not commit `.env`.

**Problem:** The transcript is empty or unexpectedly short.

**Solution:** Confirm the source recording has audible speech, rerun with `--quality H`, and try `FIREWORKS_PREPROCESSING=soft_dynamic` for speech-heavy but uneven audio.

**Problem:** The command fails on `ffmpeg`.

**Solution:** Install `ffmpeg` in the workspace or use a dev container image that includes it. Sapat depends on `ffmpeg` before it calls any transcription provider.

**Problem:** `--correct` fails with Fireworks.

**Solution:** Run Fireworks without `--correct`, then review the transcript manually or pass the transcript through a separate approved correction workflow. The Fireworks provider is intentionally scoped to ASR.

## Review and Security Checklist

Transcription turns speech into data that is easier to copy, search, and leak. Add a short review checklist to your workflow:

- Keep raw recordings in a workspace folder that is ignored by Git.
- Keep provider keys in `.env` or Daytona-managed secrets, not in Markdown files.
- Review transcripts for credentials, customer names, private URLs, and incident details.
- Commit only sanitized notes, not raw media.
- Record the exact Sapat command used for each transcript batch.

This keeps the transcript useful without treating it as harmless text.

## Conclusion

You now have a reproducible Daytona workflow for Fireworks-backed Sapat transcription. The workspace contains the same package setup, the same provider settings, and the same validation commands, so another engineer can rerun the process instead of guessing how the transcript was produced.

The companion provider PR adds the missing Fireworks integration to Sapat. From there, the team can choose `whisper-v3` for accuracy, `whisper-v3-turbo` for speed, and a clear review process before transcripts move into issues, release notes, incident reports, or internal knowledge bases.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Companion Fireworks provider PR](https://github.com/nibzard/sapat/pull/40)
- [Fireworks AI pre-recorded transcription API](https://fireworksai-docs.mintlify.app/api-reference/audio-transcriptions)
- [Fireworks AI speech-to-text guide](https://fireworksai.mintlify.app/guides/querying-asr-models)
- [Daytona installation guide](https://www.daytona.io/docs/installation/installation/)
