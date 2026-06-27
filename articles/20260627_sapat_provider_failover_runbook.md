---
title: 'Sapat Provider Failover in Daytona'
description:
  'Build a reproducible Daytona runbook for Sapat transcription jobs that can switch providers, recover failures, and keep transcript QA reviewable.'
date: 2026-06-27
author: 'Haodong Liu'
tags: ['daytona', 'sapat', 'transcription', 'workflow']
---

# Sapat Provider Failover in Daytona

Transcription looks simple until it becomes operational. A demo recording works
with one API key, then the next file is too large, the provider returns a rate
limit, or the model misses product names that matter to the engineering team.
At that point, speech-to-text stops being a one-command task and becomes a
runbook problem.

Sapat is useful because it already has the right shape for that runbook. It
converts video or audio with FFmpeg, routes work through a provider registry,
writes same-name `.txt` transcript files, and can split large inputs before
calling a speech-to-text backend. Running it inside a Daytona workspace gives
the team a repeatable place to store commands, logs, `.env` examples, and review
checks without leaking keys into the repository.

![Sapat provider failover workflow](assets/20260627_sapat_provider_failover_runbook_workflow.svg)

## TL;DR

- Sapat's current CLI uses `--provider`, not the older `--api` flag shown in
  parts of the README.
- Providers are discovered from `sapat/providers/` and only the available ones
  are shown, based on required environment variables and optional dependencies.
- Use Daytona to keep FFmpeg, Python dependencies, API keys, and validation
  commands consistent across transcription operators.
- Treat provider switching as a production runbook: smoke test providers, log
  every run, review transcript quality, and keep a local fallback for outages.
- Create a [transcription failover](../definitions/20260627_definition_transcription_failover.md)
  policy before the first real incident, not after an urgent customer recording
  fails.

## Why Provider Failover Matters

Most teams start with one speech-to-text provider because it is fast to set up.
That is fine for experiments, but it is fragile for work that feeds product
decisions, support escalations, release notes, or sales engineering handoffs.
The failure modes are predictable:

| Failure mode | What it looks like | Runbook response |
| --- | --- | --- |
| Rate limit | The API rejects a batch during a meeting import | Retry later or switch to a second cloud provider |
| File-size cap | A long recording exceeds the provider limit | Let Sapat split the converted audio into chunks |
| Missing credentials | The provider is absent from Sapat's available list | Check Daytona environment variables and `.env` |
| Poor vocabulary | Brand, API, or speaker names are wrong | Use a prompt and a review glossary |
| Network outage | Cloud transcription stalls | Use a local Whisper provider for the urgent pass |

The goal is not to make every provider produce identical transcripts. The goal
is to define when a transcript is good enough to move downstream and how to get
there when the default path fails.

## Materials Checklist

You need these pieces before the runbook is useful:

- A Daytona workspace created from the Sapat repository.
- Python 3.8 or newer.
- FFmpeg and FFprobe available on `PATH`.
- One or more provider credentials, such as Groq, Azure OpenAI, Cloudflare
  Workers AI, DeepInfra, or LocalAI.
- Optional local tools such as `whisper.cpp`, WhisperX, or Vosk for offline
  fallback.
- A small non-sensitive audio or video fixture for provider smoke tests.

Keep the test fixture boring. A 30-second synthetic or public-domain clip is
enough to prove that conversion, provider authentication, and transcript writing
work. Do not use customer calls or private recordings as smoke-test media.

## Create the Daytona Workspace

Start with a clean workspace so every operator begins from the same checkout:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Inside the workspace, install the project in editable mode:

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
ffmpeg -version
ffprobe -version
```

Sapat loads environment variables with `python-dotenv`, so a local `.env` file
works for development. Daytona environment variables are better for repeated
workspaces because they keep secrets out of git and make the setup easier to
recreate:

```bash
daytona env set GROQ_API_KEY=replace-me
daytona env set CLOUDFLARE_ACCOUNT_ID=replace-me
daytona env set CLOUDFLARE_API_TOKEN=replace-me
```

You can still keep a redacted `.env.example` in the workspace notes so reviewers
know which keys are required. Never commit real API keys, downloaded media, or
generated transcripts that contain private speech.

## Map the Current Sapat Provider Model

The README still describes the original `--api` interface. The code has moved
to a provider registry and the CLI now accepts `--provider` and `--model`.
Provider modules live under `sapat/providers/`, and Sapat only registers a
provider when its required environment variables and optional packages are
available.

Run this from the workspace to see what Sapat can use right now:

```bash
python - <<'PY'
from sapat.providers import get_available_providers

for name, provider in sorted(get_available_providers().items()):
    cfg = provider.config
    print(f"{name}: model={cfg.default_model} format={cfg.preferred_format.value} max={cfg.max_file_size_mb}MB")
PY
```

Some local providers have no required environment variables, so they can appear
in the list before their binaries or model files are configured. For example,
`whisper_cpp` still needs `WHISPER_CPP_BINARY` and `WHISPER_CPP_MODEL_PATH`
before a real transcription run can pass validation.

Here is a practical way to group the providers:

| Provider type | Examples in Sapat | Best use |
| --- | --- | --- |
| OpenAI-compatible hosted APIs | Groq, DeepInfra, Together, xAI, Venice, Lemonfox | Fast cloud fallback with similar request shape |
| Cloud-specific APIs | Azure OpenAI, Cloudflare Workers AI, Baidu, Oracle, Yandex | When an existing cloud account controls billing and compliance |
| Async batch APIs | Gladia, Speechmatics, Symbl | Longer media where upload, poll, and fetch is normal |
| Local or self-hosted engines | LocalAI, whisper.cpp, WhisperX, Vosk, Moonshine | Privacy-sensitive work or emergency fallback |

This grouping is more useful than memorizing provider names. It tells you which
providers can substitute for each other during an incident and which ones need a
different operational path.

## Run a Provider Smoke Test

Create a folder for fixtures and run logs:

```bash
mkdir -p samples runs
```

Place a short test video at `samples/provider-smoke.mp4`, then run the first
provider:

```bash
sapat samples/provider-smoke.mp4 \
  --provider groq \
  --model whisper-large-v3 \
  --quality M \
  --language en \
  --transcription-prompt "Product names include Daytona and Sapat." \
  2>&1 | tee runs/groq-smoke.log
```

The expected output is `samples/provider-smoke.txt`. Check that the file exists,
is not empty, and does not include obvious failure placeholders:

```bash
test -s samples/provider-smoke.txt
grep -n "transcription failed" samples/provider-smoke.txt || true
wc -w samples/provider-smoke.txt
```

Repeat the same fixture with a second provider. If you use Azure or Mistral, add
`--correct` after a successful first pass because those providers expose Sapat's
transcript correction hook. If you use a provider that does not support
correction, Sapat will warn and skip that step instead of pretending it worked.

## Add a Failover Wrapper

For ad hoc work, a human can rerun the command with another provider. For a
shared workflow, write down the fallback order and record the result. This small
wrapper is intentionally plain Bash so it can live in a team runbook or a
private operations repo:

```bash
#!/usr/bin/env bash
set -euo pipefail

input="${1:?usage: ./transcribe-with-failover.sh path/to/video.mp4}"
language="${LANGUAGE:-en}"
prompt="${TRANSCRIPTION_PROMPT:-Product names include Daytona and Sapat.}"
providers=(${SAPAT_PROVIDER_ORDER:-groq cloudflare localai whisper_cpp})

mkdir -p runs

for provider in "${providers[@]}"; do
  stamp="$(date -u +%Y%m%dT%H%M%SZ)"
  log="runs/${stamp}-${provider}.log"
  echo "Trying provider: ${provider}"

  if sapat "$input" \
      --provider "$provider" \
      --quality "${SAPAT_AUDIO_QUALITY:-M}" \
      --language "$language" \
      --transcription-prompt "$prompt" \
      2>&1 | tee "$log"; then
    echo "Provider ${provider} succeeded. Log: ${log}"
    exit 0
  fi

  echo "Provider ${provider} failed. Log: ${log}"
done

echo "All providers failed for ${input}" >&2
exit 1
```

The wrapper does not hide failures. It leaves a dated log per attempt, then
stops as soon as one provider writes the transcript. That makes the PR or ticket
reviewable: a maintainer can see which provider succeeded, which ones failed,
and what command was used.

## Review Transcript Quality Before Handoff

Provider failover is only half of the workflow. A transcript can be technically
successful and still be wrong enough to mislead the next person. Add a simple
quality gate before sharing the `.txt` file:

1. Confirm the transcript is complete enough for the recording duration.
2. Search for known product names, speaker names, API names, and acronyms.
3. Mark uncertain sections with timestamps from the source recording when
   possible.
4. Keep the raw transcript separate from edited notes.
5. Record provider, model, prompt, language, and date in the handoff ticket.

For long files, Sapat can split converted audio based on provider file-size
limits. If a chunk fails, the joined transcript can include a failure marker.
That is useful because it prevents a silent gap, but it also means the transcript
must not be treated as complete until a reviewer checks the markers.

## A Practical Provider Policy

Use a policy that fits the work, not a universal ranking. A support team might
prefer speed for public webinar recordings, while a security team might prefer
local processing for incident calls.

| Use case | First provider | Fallback | Review rule |
| --- | --- | --- | --- |
| Public webinar | Groq or DeepInfra | Cloudflare or LocalAI | Check names and section headings |
| Customer call | Azure in approved tenant | LocalAI or whisper.cpp | Remove private data before sharing |
| Long workshop | Speechmatics or Gladia | Sapat chunking with hosted Whisper | Check chunk markers and continuity |
| Offline incident | whisper.cpp or WhisperX | Vosk or Moonshine | Manual review before any external upload |

Daytona helps here because the workspace can keep the runbook, scripts, and
validation commands beside the code. When a provider changes behavior, update
the workspace and rerun the smoke fixture instead of relying on memory.

## Conclusion

Sapat already has the pieces of a resilient transcription workflow: conversion,
provider discovery, preferred audio formats, file-size-aware chunking, optional
correction, and same-name transcript output. The missing piece is usually the
operating discipline around it.

By running Sapat inside Daytona, you can turn provider choice into a repeatable
runbook. Start with a smoke fixture, keep secrets in environment variables, log
each provider attempt, define fallback order, and review transcript quality
before handoff. That is enough structure to keep speech-to-text useful when one
API key, model, or network path fails.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona repository](https://github.com/daytonaio/daytona)
- [Daytona workspaces documentation](https://www.daytona.io/docs/usage/workspaces/)
- [FFmpeg documentation](https://ffmpeg.org/documentation.html)
