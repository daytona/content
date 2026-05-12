---
title: 'Extend Sapat with Rev AI in Daytona'
description:
  'Use Daytona to add and test a Rev AI transcription backend for Sapat with a reproducible Python workspace.'
date: 2026-05-12
author: '137985990'
tags: ['daytona', 'sapat', 'rev-ai', 'transcription']
---

# Extend Sapat with Rev AI in Daytona

# Introduction

[Sapat](https://github.com/nibzard/sapat) is a compact Python command-line tool
for turning video files into transcripts. It converts video to MP3 with
`ffmpeg`, sends the audio to a transcription provider, and writes a `.txt` file
next to the original media. At the moment, the project focuses on
OpenAI-compatible providers such as OpenAI, Groq, and Azure OpenAI. That is a
good base, but production transcription workflows often need provider
diversity: different pricing, latency, language coverage, compliance posture,
and failure behavior.

This guide walks through adding Rev AI as a new Sapat provider inside a
[Daytona workspace](https://www.daytona.io). The implementation is based on a
real companion pull request:
[nibzard/sapat#13](https://github.com/nibzard/sapat/pull/13). The important
part is not just adding another `if` branch. Rev AI uses an
[asynchronous transcription job](/definitions/20260512_definition_asynchronous_transcription_job.md)
flow, so Sapat needs to submit the audio, poll the job status, handle failures,
and download the completed transcript.

## TL;DR

- Create a Daytona workspace for Sapat so the Python package, `ffmpeg`, and
  tests run in a clean environment.
- Add a `RevAITranscription` backend that submits local MP3 audio to Rev AI,
  waits for the job to finish, and downloads plain-text transcripts.
- Route `sapat --api revai` through the new provider and document the required
  `REVAI_*` environment variables.
- Validate the provider with unit tests that mock Rev AI responses, then run
  compile and CLI checks before opening a pull request.

## Step 1: Create a Reproducible Sapat Workspace

Start from the Sapat repository. If the Rev AI pull request has already merged,
use the upstream repository directly:

```bash
daytona create https://github.com/nibzard/sapat --code
```

If you want to inspect the work while the pull request is still under review,
create the workspace from the fork and check out the branch:

```bash
daytona create https://github.com/137985990/sapat --code
git checkout add-revai-provider
```

Install the package in editable mode:

```bash
python -m pip install -e .
```

The editable install matters because the `sapat` console command points at the
working tree. When you edit `src/sapat/script.py` or add a new provider module,
the command sees those changes without rebuilding the wheel.

Confirm the existing command shape before changing anything:

```bash
python -m sapat.script --help
```

Before the Rev AI provider is added, `--api` only accepts the existing provider
choices. After the implementation, the help output should include `revai`:

```text
-a, --api [openai|groq|azure|revai]
```

## Step 2: Understand the Provider Boundary

Sapat keeps provider-specific logic under `src/sapat/transcription/`. The base
class handles file conversion and `.txt` output. Each provider implements
`transcribe_audio`, and optional correction support is handled through
`generate_corrected_transcript`.

That boundary keeps the Rev AI addition small:

- `src/sapat/transcription/revai.py` contains the Rev AI request flow.
- `src/sapat/script.py` imports the provider and routes `--api revai`.
- `.env.example` documents the required Rev AI settings.
- `README.md` explains the new provider option.
- `tests/test_revai.py` and `tests/test_script.py` cover provider behavior and
  command-line routing.

This design also keeps the Rev AI flow separate from OpenAI-compatible
providers. Rev AI does not return a transcript from the initial upload request.
The code has to treat transcription as a job lifecycle.

![Rev AI workflow in Daytona](assets/20260512_extend_sapat_with_rev_ai_in_daytona_img1.png)

## Step 3: Add Rev AI Configuration

Add the Rev AI settings to `.env.example` so a new contributor can copy the
file and fill in only the secret token:

```bash
REVAI_ACCESS_TOKEN=
REVAI_API_ENDPOINT=https://api.rev.ai/speechtotext/v1
REVAI_POLL_INTERVAL_SECONDS=5
REVAI_TIMEOUT_SECONDS=900
```

The access token is the only secret. The endpoint is public provider
configuration, and the polling settings make the behavior explicit. A short
poll interval helps in local demos, while a longer timeout prevents Sapat from
giving up on legitimate long audio too early.

For a local run, create your `.env` file:

```bash
cp .env.example .env
```

Then add your Rev AI token:

```bash
REVAI_ACCESS_TOKEN=replace-with-your-token
```

Keep `.env` out of commits. The repository already ignores local environment
files, and the guide never requires putting secrets into Daytona project
configuration unless your team has a separate secret-management standard.

## Step 4: Implement the Asynchronous Rev AI Flow

The provider class follows four steps.

First, validate configuration and audio input. Sapat converts video into MP3
before calling the provider, so the Rev AI class should accept common audio
formats such as `.mp3`, `.wav`, `.flac`, and `.m4a`.

Second, submit the job:

```python
response = requests.post(
    f"{self.endpoint}/jobs",
    headers={"Authorization": f"Bearer {self.access_token}"},
    data={"options": json.dumps(options)},
    files={"media": media},
)
```

The response body contains a job id. Store that id and use it for polling.
Provider APIs fail in real ways: missing tokens, bad audio, unexpected payloads,
and unavailable services. A useful integration raises clear errors at each
boundary instead of silently writing an empty transcript.

Third, poll the job endpoint:

```python
response = requests.get(
    f"{self.endpoint}/jobs/{job_id}",
    headers={"Authorization": f"Bearer {self.access_token}"},
)
```

Stop polling when the status becomes `transcribed`. If the status becomes
`failed`, surface the failure detail. If the job never finishes before
`REVAI_TIMEOUT_SECONDS`, raise a timeout so the caller can retry or inspect the
job in Rev AI.

Fourth, download the transcript as plain text:

```python
response = requests.get(
    f"{self.endpoint}/jobs/{job_id}/transcript",
    headers={
        "Authorization": f"Bearer {self.access_token}",
        "Accept": "text/plain",
    },
)
```

Returning plain text matches Sapat's current write path. The base class writes
the returned string to the `.txt` output file.

## Step 5: Route `--api revai`

Add the provider import in `src/sapat/script.py`:

```python
from .transcription.revai import RevAITranscription
```

Then expand the `click.Choice` list:

```python
click.Choice(["openai", "groq", "azure", "revai"], case_sensitive=True)
```

Finally, route the new API choice:

```python
elif api.lower() == "revai":
    transcriber = RevAITranscription(temperature=temperature)
```

This keeps the command consistent with the existing provider choices:

```bash
sapat demo.mp4 --api revai --quality H --language en
```

Rev AI correction is intentionally not added in the first pass. Sapat's
correction path uses chat-completion models, while Rev AI is being added here
as a transcription backend. If your workflow needs correction, run the Rev AI
transcript through a separate OpenAI-compatible cleanup step or add a dedicated
post-processing command later.

## Step 6: Test Without Spending API Credits

The unit tests mock Rev AI's HTTP responses. That gives you repeatable coverage
without sending audio or using paid API credits.

Run the focused tests:

```bash
python -m unittest tests.test_revai tests.test_script -v
```

The Rev AI tests should cover:

- submitting a local MP3 file with bearer-token authentication;
- polling the job endpoint until the job is `transcribed`;
- downloading the transcript with `Accept: text/plain`;
- rejecting missing `REVAI_ACCESS_TOKEN`;
- surfacing provider failure messages;
- routing `--api revai` to the new provider from the CLI.

Run the full local verification set:

```bash
python -m unittest discover -s tests -v
python -m compileall src tests
python -m sapat.script --help
git diff --check
```

These checks do different jobs. Unit tests validate behavior. `compileall`
guards against syntax errors in files that a focused test might not import.
The help command confirms the console interface advertises the new provider.
`git diff --check` catches whitespace problems before review.

## Step 7: Try a Live Rev AI Run

After the tests pass, use a short sample video to confirm the full path. Keep it
small while testing because Sapat converts the file and sends the MP3 to the
provider.

```bash
sapat sample.mp4 --api revai --quality M --language en
```

Expected behavior:

1. Sapat prints that it is processing `sample.mp4`.
2. Sapat creates `sample.mp3` if it does not already exist.
3. The Rev AI provider submits a transcription job.
4. The provider polls until the job is complete.
5. Sapat writes `sample.txt`.
6. Sapat removes the temporary MP3 file.

Open `sample.txt` and scan the transcript for obvious provider or encoding
issues. The first live run is not about perfect transcript quality. It is about
confirming that Daytona, Sapat, `ffmpeg`, local environment variables, Rev AI
job submission, polling, transcript retrieval, and file output all work
together.

## Troubleshooting

**Problem:** `REVAI_ACCESS_TOKEN is required to use Rev AI.`

**Solution:** Create `.env` from `.env.example` and add your Rev AI access
token. Restart the terminal or rerun the command from the repository root so
`python-dotenv` can load the file.

**Problem:** The command accepts `openai`, `groq`, and `azure`, but not
`revai`.

**Solution:** Check that you are on the branch or commit that contains the Rev
AI provider. Then rerun `python -m pip install -e .` in the Daytona workspace.

**Problem:** The transcription job times out.

**Solution:** Increase `REVAI_TIMEOUT_SECONDS` for longer audio. If the job is
large, keep the poll interval modest instead of polling too aggressively.

**Problem:** The provider says the job failed.

**Solution:** Read the failure message from Rev AI. Common causes include
unsupported audio, an expired token, or a file that did not upload correctly.
Retry with a short known-good sample before testing a long recording.

## Conclusion

Adding Rev AI to Sapat is a useful example of how Daytona helps with small but
real provider integrations. You get a clean workspace, repeatable Python
installation, a focused test loop, and a command-line workflow that matches how
the tool will be used after merge.

The companion Sapat pull request adds the provider, tests, and documentation.
The important engineering pattern is the provider boundary: keep file
conversion in the base class, keep provider-specific job handling in the Rev AI
class, and keep the CLI route obvious. That makes the next provider easier to
add without turning Sapat into a pile of special cases.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [Rev AI asynchronous speech-to-text API](https://docs.rev.ai/api/asynchronous/)
- [Companion Sapat Rev AI pull request](https://github.com/nibzard/sapat/pull/13)
- [Daytona](https://www.daytona.io)
