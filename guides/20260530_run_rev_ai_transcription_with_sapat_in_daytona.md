---
title: 'Run Rev AI transcription with Sapat'
description:
  'Build a reproducible Daytona workspace for Sapat and transcribe existing
  video files with a Rev AI provider.'
date: 2026-05-30
author: 'Attaboy11'
tags: ['daytona', 'sapat', 'rev-ai', 'speech-to-text']
---

# Run Rev AI transcription with Sapat

## Introduction

Transcribing a single video from a browser upload page is easy. Repeating that
same transcription workflow across a team is harder. Engineers need a clean
environment, a pinned code branch, predictable provider settings, and a way to
rerun the same media fixture when a command, model, or provider integration
changes.

This guide shows how to run Sapat inside a Daytona workspace and route
pre-recorded video through Rev AI. Sapat is a Python command-line tool that
converts local video files to audio, sends the audio to a selected
speech-to-text provider, and writes the transcript beside the source file.
Daytona gives the project a reproducible development environment so a teammate
can start from the same repository, dependencies, and system tools instead of
debugging a laptop-specific setup.

The Rev AI provider used here is implemented in the companion Sapat pull
request [nibzard/sapat#61](https://github.com/nibzard/sapat/pull/61). It uses
Rev AI's asynchronous Speech-to-Text API: upload a local media file with
`POST /jobs`, poll `GET /jobs/{id}` until the job is transcribed, then fetch the
plain text transcript from `GET /jobs/{id}/transcript`. After the provider lands
upstream, you can use the main Sapat repository instead of the feature branch.

## TL;DR

- Create a Daytona workspace from the Sapat repository or the Rev AI provider
  branch.
- Install Sapat in editable mode and verify that `ffmpeg` is available.
- Set `REVAI_ACCESS_TOKEN` in a private `.env` file or Daytona secret.
- Run Sapat with `--provider revai` against one `.mp4` file or a folder.
- Review the generated `.txt` transcript and keep media, transcripts, and API
  keys out of Git.

![Rev AI Sapat workflow in Daytona](assets/20260530_run_rev_ai_transcription_with_sapat_in_daytona_workflow.svg)

## Prerequisites

You need a working Daytona installation, Git, Python 3.10 or newer, and a Rev AI
account with an access token. You also need a short `.mp4` test file that your
team is allowed to process with a third-party transcription provider.

This workflow uses an
[asynchronous transcription job](../definitions/20260530_definition_asynchronous_transcription_job.md).
That means the first Rev AI request returns a job ID, not the final transcript.
Sapat handles the wait loop for you, but you should still start with a small
recording so the first validation run is fast and inexpensive.

## Step 1: Create the Daytona workspace

Start from a clean workspace so the run does not depend on packages already
installed on your machine. Until the Rev AI provider PR has merged, create the
workspace from the fork that contains the provider branch:

```bash
daytona create https://github.com/attaboy11/sapat --code
git checkout attaboy11-revai-provider
```

After [nibzard/sapat#61](https://github.com/nibzard/sapat/pull/61) is merged,
use upstream Sapat instead:

```bash
daytona create https://github.com/nibzard/sapat --code
```

Open the workspace terminal and check the branch:

```bash
git status --short --branch
python --version
```

The branch should be clean before you add local media. Transcription runs often
create temporary audio files and `.txt` outputs, so a clean starting point makes
it obvious which files are source changes and which files are runtime artifacts.

## Step 2: Install Sapat and ffmpeg

Sapat converts each video to the provider's preferred audio format before
transcription. For the Rev AI provider, the preferred format is MP3. Confirm
that `ffmpeg` is available:

```bash
ffmpeg -version
```

If the command is missing in a Debian or Ubuntu based workspace, install it:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Install Sapat in editable mode so the local provider branch is used by the CLI:

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Confirm that the command-line interface loads:

```bash
sapat --version
sapat --help
```

Sapat's current provider-registry CLI uses `--provider` or `-p`. Some older
examples use `--api`; prefer `--provider revai` for this workflow.

## Step 3: Configure Rev AI credentials

Create a local `.env` file or set these variables through Daytona's secret
management. Do not commit real keys.

```bash
REVAI_ACCESS_TOKEN=replace-with-your-rev-ai-token
REVAI_JOB_POLL_INTERVAL_SECONDS=5
REVAI_JOB_TIMEOUT_SECONDS=3600
```

The provider also accepts `REVAI_API_BASE_URL` if you need to target a custom
or test endpoint. Most users should leave it unset so Sapat calls the standard
Rev AI asynchronous Speech-to-Text base URL:

```text
https://api.rev.ai/speechtotext/v1
```

Rev AI supports two file submission formats for the async API. The Sapat
provider uses the local-file path: it posts `multipart/form-data` to `/jobs`
with the audio attached as `media`. This keeps the workflow simple in a Daytona
workspace because you do not need to publish the media file at a public URL.

## Step 4: Add a small video fixture

Create a samples folder and copy in a short video:

```bash
mkdir -p samples
cp ~/Downloads/demo-call.mp4 samples/demo-call.mp4
```

Use a 15 to 60 second clip for the first run. A small fixture proves the
provider path, reduces cost, and makes error messages easier to inspect. If the
recording contains customer data, use a sanitized internal fixture instead.

Before running Sapat, make sure `.gitignore` or your normal review process keeps
local media and generated transcripts out of the PR:

```bash
git status --short
```

## Step 5: Transcribe one file with Rev AI

Run Sapat with the Rev AI provider:

```bash
sapat samples/demo-call.mp4 \
  --provider revai \
  --model async \
  --language en \
  --quality H
```

The `--model async` value is a Sapat CLI placeholder for this provider. Rev AI's
async transcription endpoint chooses the transcription engine on the service
side, while Sapat keeps the command shape consistent across providers.

During the run, Sapat converts the video to MP3, submits the audio to Rev AI,
polls the job status, fetches the plain text transcript, writes
`samples/demo-call.txt`, and removes the temporary MP3 file. If you see a
timeout, increase `REVAI_JOB_TIMEOUT_SECONDS` for longer media or use a smaller
fixture while validating the setup.

## Step 6: Review the transcript

Open the generated `.txt` file:

```bash
sed -n '1,80p' samples/demo-call.txt
```

Check that the transcript matches the fixture and that the language setting is
appropriate. Then verify the working tree:

```bash
git status --short
```

The source branch should only contain intentional code or documentation
changes. Generated files such as `samples/demo-call.txt` are useful for local
validation, but they should not be committed unless the project explicitly asks
for a fixture.

## Step 7: Process a folder of videos

Sapat can also process every `.mp4` file in a directory:

```bash
sapat samples \
  --provider revai \
  --model async \
  --language en \
  --quality M
```

Use this mode after the single-file run works. Batch processing can submit
multiple Rev AI jobs, so review your provider quota, file sizes, and data
handling requirements before pointing it at a large folder.

## Troubleshooting

**Problem:** `Provider 'revai' is not available.`

**Solution:** Confirm that `REVAI_ACCESS_TOKEN` is exported in the same shell
where you run Sapat. If you use a `.env` file, restart the shell or reload the
workspace after adding the token.

**Problem:** `ffmpeg` is not found.

**Solution:** Install `ffmpeg` in the Daytona workspace and rerun
`ffmpeg -version`. Sapat needs it before it can convert `.mp4` files to MP3.

**Problem:** The Rev AI job times out.

**Solution:** Start with a shorter fixture. For longer recordings, increase
`REVAI_JOB_TIMEOUT_SECONDS`. Rev AI's official guidance recommends using
webhooks for production server workflows, but polling is practical for a local
CLI run in a development workspace.

**Problem:** The transcript is empty or incomplete.

**Solution:** Verify the input file plays locally, rerun with a higher quality
setting, and confirm that the file was converted successfully before upload.
Also check the Rev AI dashboard for job-level errors if the API returned a
failed status.

## Conclusion

You now have a repeatable Daytona workflow for running Sapat with Rev AI:
workspace creation, dependency installation, private credential setup, a
single-file transcription run, and a safe batch-processing path. The same
pattern can be reused for other Sapat providers, but the Rev AI async flow is a
good fit for local media because Sapat can submit the file, poll the job, and
fetch a plain text transcript without exposing the media through a public URL.

## References

- [Companion Sapat Rev AI provider PR](https://github.com/nibzard/sapat/pull/61)
- [Rev AI asynchronous API get started guide](https://docs.rev.ai/api/asynchronous/get-started)
- [Rev AI file submission documentation](https://docs.rev.ai/api/asynchronous/files)
- [Rev AI asynchronous API reference](https://docs.rev.ai/api/asynchronous/reference)
- [Daytona documentation](https://www.daytona.io/docs/)
