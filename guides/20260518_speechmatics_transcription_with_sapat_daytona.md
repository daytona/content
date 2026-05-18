---
title: 'Transcribe With Speechmatics in Daytona'
description: 'Run Sapat with Speechmatics Batch transcription inside a Daytona workspace and keep the workflow reproducible.'
date: 2026-05-18
author: 'Nicolas Zheng'
tags: ['speech-to-text', 'daytona', 'python']
---

# Transcribe With Speechmatics in Daytona

# Introduction

Sapat is a small Python command-line tool that converts video files to MP3 with
FFmpeg and sends the audio to a transcription provider. It already supports
OpenAI, Groq, and Azure OpenAI. A companion implementation PR adds Speechmatics
Batch API support through the same `sapat` command, so an AI engineer can switch
providers with one flag instead of rewriting the workflow.

This guide shows how to run that Speechmatics-backed Sapat workflow inside a
[Daytona workspace](../definitions/20240819_definition_daytona workspace.md).
The goal is not just to produce one transcript. The goal is to make the setup
repeatable: credentials stay in environment variables, provider behavior is
documented, and the same command can be re-run against a sample video or a whole
folder of recordings.

The companion Sapat implementation is available in
[nibzard/sapat#18](https://github.com/nibzard/sapat/pull/18). It adds
`--api speechmatics`, documents `SPEECHMATICS_API_KEY`, and tests the job
creation, polling, transcript retrieval, and CLI routing path with mocked HTTP
responses.

## TL;DR

- Use Daytona to open Sapat in a clean, reproducible Python workspace.
- Configure `SPEECHMATICS_API_KEY` and run `sapat sample.mp4 --api speechmatics`.
- Sapat converts the file to MP3, creates a Speechmatics batch job, polls until
  completion, and saves the plain text transcript beside the source video.
- Keep a smoke-test clip and validate the CLI before running larger batches.

## How the Workflow Fits Together

![Speechmatics Sapat Daytona workflow](assets/20260518_speechmatics_sapat_daytona_workflow.svg)

Speechmatics Batch transcription is a [batch transcription job](../definitions/20260518_definition_batch_transcription_job.md)
workflow. The service accepts an uploaded media file and a JSON config, returns a
job ID, and exposes endpoints for status checks and transcript retrieval. The
official Speechmatics quickstart describes using an API key, submitting a file,
and reading the returned transcript text from a completed batch job.

Sapat wraps that flow in a developer-friendly command. The command is still the
same command you use for other providers:

```bash
sapat recordings/product-demo.mp4 --api speechmatics --language en --quality M
```

The difference is the provider adapter behind the flag. With Speechmatics, Sapat
submits a config like this to the Batch API:

```json
{
  "type": "transcription",
  "transcription_config": {
    "language": "en",
    "operating_point": "standard"
  }
}
```

That is enough for a first provider integration. You can add more Speechmatics
features later, such as diarization or enhanced models, but the first step should
stay small: send the audio, wait for the job, retrieve `format=txt`, and write
the transcript to disk.

## Prerequisites

Before starting, make sure you have:

- A Daytona account and the Daytona CLI installed.
- A Speechmatics API key from the Speechmatics portal.
- A short `.mp4` file for a smoke test.
- Git and Python basics.

This guide assumes the Speechmatics provider patch from
[nibzard/sapat#18](https://github.com/nibzard/sapat/pull/18) is available in
your Sapat checkout. Until the PR is merged, you can test against that branch.

## Step 1: Create a Daytona Workspace

Create the workspace from your Sapat fork or from the upstream repository. If
you are testing the companion provider branch before it is merged, switch to the
branch after the workspace opens.

```bash
daytona create https://github.com/zhengjynicolas/sapat --code
git switch codex/sapat-speechmatics-provider
```

Once the workspace opens, check that the project has the expected Python package
files:

```bash
ls
ls src/sapat/transcription
```

You should see the provider modules, including `speechmatics.py` on the
companion branch.

## Step 2: Install Sapat in Editable Mode

Install Sapat so the `sapat` console command points at the current workspace
code:

```bash
python -m pip install -e .
sapat --help
```

The help output should include the provider list:

```text
--api [openai|groq|azure|speechmatics]
```

If `speechmatics` is missing, you are on a branch that does not include the
provider patch yet.

## Step 3: Configure Speechmatics Credentials

Create a local `.env` file or export the variables directly in the workspace
terminal:

```bash
export SPEECHMATICS_API_KEY="your_api_key"
export SPEECHMATICS_API_ENDPOINT="https://asr.api.speechmatics.com/v2/jobs"
export SPEECHMATICS_OPERATING_POINT="standard"
```

The endpoint value points to the Speechmatics Batch Jobs API. The operating
point is kept as a variable so you can choose `standard` by default and move to a
different model tier only when your account supports it.

Do not commit `.env`. The key belongs in the workspace environment, a Daytona
secret, or another managed secret store.

## Step 4: Run a Smoke Transcription

Start with a short clip. A 10 to 30 second video is enough to validate provider
routing, FFmpeg conversion, and transcript retrieval.

```bash
mkdir -p recordings
cp ~/Downloads/sample-demo.mp4 recordings/sample-demo.mp4
sapat recordings/sample-demo.mp4 --api speechmatics --language en --quality M
```

Sapat will:

1. Convert `sample-demo.mp4` to `sample-demo.mp3`.
2. Create a Speechmatics batch job with the language config.
3. Poll the job until it reaches `done`.
4. Fetch the transcript with `format=txt`.
5. Write `recordings/sample-demo.txt`.
6. Remove the temporary MP3 file.

Open the transcript and make sure the output matches the clip:

```bash
sed -n '1,80p' recordings/sample-demo.txt
```

If you see a provider error, verify the API key first. If the job times out,
repeat the command with a shorter clip to separate account/API problems from
long media processing time.

## Step 5: Batch a Folder of Recordings

After the smoke test passes, you can point Sapat at a directory. Sapat processes
each `.mp4` file in that folder.

```bash
sapat recordings --api speechmatics --language en --quality M
```

For real engineering workflows, keep the folder small enough that failures are
easy to inspect. A practical layout is:

```text
recordings/
  smoke-test.mp4
  sprint-review-2026-05-18.mp4
  customer-demo-clip.mp4
```

Each video receives a sibling `.txt` file. Those text files can be reviewed,
committed to an internal notes repository, or passed into a later summarization
pipeline.

## Step 6: Validate the Provider Patch Locally

The Speechmatics provider patch includes mocked tests so you can validate the
integration without spending API credits:

```bash
python -m unittest discover -s tests -v
python -m compileall src tests
python -m sapat.script --help
```

The tests check the important contract boundaries:

- The CLI routes `--api speechmatics` to the new provider.
- The provider submits a multipart job request with `config` and `data_file`.
- The provider polls a job status endpoint.
- The provider fetches a plain text transcript with `format=txt`.

This is the right level of local proof for a provider adapter. A live API smoke
test is still useful when you have credentials, but the mocked tests catch the
request-shape and routing regressions that would otherwise break every user.

## Step 7: Keep the Transcript Workflow Reviewable

Transcription output becomes more useful when the surrounding workflow is easy
to audit. Treat the generated `.txt` file as an artifact, not as a final source
of truth. Keep the original recording, the Sapat command, and the transcript
together so another engineer can reproduce the run when a summary or quote is
questioned later.

A simple review packet can look like this:

```text
recordings/
  sprint-review-2026-05-18.mp4
  sprint-review-2026-05-18.txt
  sprint-review-2026-05-18.notes.md
```

Use the notes file for human review. Mark names, product terms, timestamps that
need another listen, and any sections that should not be shared outside the
team. Speech-to-text systems can produce confident-looking mistakes, especially
around acronyms, proper nouns, and overlapping speakers. A short review pass is
usually cheaper than debugging a bad downstream summary.

If you use transcripts as context for another AI tool, pass the reviewed notes
or the reviewed transcript rather than the raw first pass. That habit keeps the
provider integration focused on capture and leaves editorial judgment with the
engineer who understands the project.

## Common Issues and Troubleshooting

**Problem:** `SPEECHMATICS_API_KEY is required for Speechmatics transcription.`

**Solution:** Export the key in the workspace terminal or add it to `.env`.
Restart the shell if your environment loader does not pick up the new value.

**Problem:** Sapat says `Unsupported audio file format`.

**Solution:** Run Sapat against the original `.mp4` file or a supported audio
file. The provider accepts common audio formats, but Sapat's normal path is to
convert video to MP3 before upload.

**Problem:** The job never completes.

**Solution:** Try a shorter file first. If short clips work, split long
recordings before sending them. Batch APIs are designed for asynchronous jobs,
but a small smoke test gives you a faster signal when credentials or provider
configuration are wrong.

**Problem:** The transcript is empty.

**Solution:** Confirm the input file has audible speech, confirm the language
code, and check whether the clip was converted successfully. A silent source or
wrong language hint can still produce a completed job with little usable text.

## Conclusion

Adding Speechmatics to Sapat gives AI engineers another transcription backend
without changing the workflow they already use. Daytona keeps the environment
reproducible, Sapat keeps the CLI simple, and the provider adapter keeps the
Speechmatics job lifecycle in one small module.

Use a short smoke clip first, validate the CLI and tests, then move to the
recordings that matter. That sequence keeps transcription work predictable and
turns video artifacts into text that can be searched, reviewed, and reused.

## References

- [Sapat Speechmatics provider PR](https://github.com/nibzard/sapat/pull/18)
- [Speechmatics Batch transcription quickstart](https://docs.speechmatics.com/speech-to-text/batch/quickstart)
- [Speechmatics ASR REST API reference](https://legacy.docs.speechmatics.com/en/cloud/saasv2api/)
- [Daytona installation docs](https://www.daytona.io/docs/installation/installation/)
