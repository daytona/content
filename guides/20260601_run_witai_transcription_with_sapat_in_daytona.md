---
title: 'Run Wit.ai Transcription With Sapat'
description: 'Use Daytona, Sapat, and Wit.ai to turn local recordings into transcript files from a reproducible workspace.'
date: 2026-06-01
author: 'Jax Assistant'
tags: ['daytona', 'sapat', 'speech-to-text', 'wit.ai']
---

# Run Wit.ai Transcription With Sapat

# Introduction

Speech-to-text experiments often start as a one-off script on a laptop. That is
fine until a teammate needs to reproduce the same run, use a different API key,
or debug why a recording was converted differently. A Daytona workspace gives
that workflow a clean boundary: the source repository, dependencies, sample
media, and output transcript all live in one disposable development environment.

This guide shows how to run [Sapat](https://github.com/nkkko/sapat) with a new
Wit.ai provider in Daytona. The companion provider implementation is in
[nibzard/sapat#64](https://github.com/nibzard/sapat/pull/64). It adds
`--provider witai`, reads a `WITAI_ACCESS_TOKEN`, sends the converted audio to
the [Wit.ai Speech API](/definitions/20260601_definition_witai_speech_api.md),
and writes the transcript next to the source video.

You will not commit API keys, private media, or generated transcripts. The
commands below use environment variables and placeholder file names so you can
adapt the workflow to a private recording inside your own workspace.

## TL;DR

- **Use Daytona for isolation**: Create a workspace from the Sapat repository so
  every run starts from a clean project checkout.
- **Add the provider branch**: Use the Sapat branch from
  [nibzard/sapat#64](https://github.com/nibzard/sapat/pull/64) until it is
  merged.
- **Pass secrets through the environment**: Configure `WITAI_ACCESS_TOKEN` in
  the shell or workspace environment, never in source control.
- **Validate before transcribing real media**: Run Sapat tests, check the
  provider is available, then transcribe one short recording before batching.

![Wit.ai Sapat workflow](assets/20260601_run_witai_transcription_with_sapat_in_daytona_img1.svg)

## What You Need

Before starting, prepare the following:

- A Daytona installation or access to a Daytona-managed workspace.
- A Wit.ai app with a server access token.
- A local audio or video file you are allowed to process.
- Basic shell familiarity.
- `ffmpeg`, which Sapat uses when converting video files to MP3 audio.

The Wit.ai provider is useful when your team already has a Wit.ai app for
intents or entities and wants transcription to feed that app-specific language
workflow. If you only need a general Whisper-style model, Sapat also supports
providers such as OpenAI, Groq, Azure, Mistral, DeepInfra, and others. The value
of this guide is the repeatable workspace pattern: one workspace, one provider,
one transcript artifact.

## Step 1: Create A Daytona Workspace

Create a workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace terminal. If you are testing the provider before the
companion PR is merged, fetch the provider branch:

```bash
git remote add jaxassistant55 https://github.com/jaxassistant55/sapat.git
git fetch jaxassistant55 codex/witai-provider
git checkout -b witai-provider jaxassistant55/codex/witai-provider
```

That branch contains only the provider code, tests, and README changes for
Wit.ai. Keeping it isolated makes review easier and avoids mixing content work
with provider implementation.

## Step 2: Install Sapat In The Workspace

Create a virtual environment and install Sapat with its development tools:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
```

Confirm the CLI is available:

```bash
sapat --help
```

You should see a `--provider` option. Provider choices are discovered
dynamically, so a provider only appears when its required environment variables
or optional packages are available.

## Step 3: Configure Wit.ai Safely

Set your Wit.ai server token in the shell. Do not add this value to `.env` if
that file may be committed later.

```bash
export WITAI_ACCESS_TOKEN='replace-with-your-server-token'
export WITAI_API_VERSION='20240304'
```

Sapat converts video to MP3 before sending it to a provider, so the Wit.ai
provider defaults to `audio/mpeg`. You can override the content type when you
feed it a different file format:

```bash
export WITAI_CONTENT_TYPE='audio/wav'
```

The provider also supports `WITAI_API_ENDPOINT` if you need to route requests
through a test endpoint or proxy during development. Most users should keep the
default endpoint.

## Step 4: Validate The Provider Without Real Secrets

The provider implementation is covered with mocked tests. Run them before you
process real audio:

```bash
python -m pytest tests/providers/test_witai.py tests/test_registry.py -q
```

For a full regression pass, run:

```bash
python -m pytest -q
python -m compileall sapat tests
black --check sapat/providers/witai.py tests/providers/test_witai.py tests/test_registry.py
git diff --check
```

The mocked tests verify the important integration points: the provider requires
`WITAI_ACCESS_TOKEN`, sends binary audio to `https://api.wit.ai/speech`, includes
the `v` API-version parameter, sets the correct authorization header, and can
parse both single JSON responses and streamed JSON payloads.

## Step 5: Run A Small Transcription

Copy a short test recording into the workspace. Keep the first run small so you
can confirm credentials, content type, and output location quickly.

```bash
mkdir -p samples
cp /path/to/your-recording.mp4 samples/standup-note.mp4
sapat samples/standup-note.mp4 --quality M --provider witai
```

Sapat will convert the video to MP3, call the Wit.ai Speech API, then write a
text file beside the input media. For this example, the transcript path should
look like:

```bash
samples/standup-note.txt
```

Open the transcript and do a quick quality review:

```bash
sed -n '1,120p' samples/standup-note.txt
```

If the transcript is blank, check whether the audio has speech, the token
belongs to the expected Wit.ai app, and the app is configured for the language
you recorded. Wit.ai language handling is tied to the app behind the token, so
the Sapat provider does not try to override language per request.

## Step 6: Review The Workspace State

Before you batch more files, take a minute to inspect the Daytona workspace.
This catches the two most common mistakes in transcription experiments:
accidentally committing generated text files and testing with the wrong media
path.

Start with the Git state:

```bash
git status --short
```

Only source changes should appear. If you see transcript files, sample media, or
temporary converted audio, move them to an ignored working directory before you
continue.

Then check file sizes. Large files are easy to miss in a terminal-only workflow:

```bash
find samples -maxdepth 1 -type f -printf '%s %p\n' | sort -nr | head
```

Use the following review checklist before running a larger job:

| Check | Why it matters | Command or action |
| --- | --- | --- |
| Token is scoped to the expected app | Wit.ai behavior depends on the app behind the token | `env | grep WITAI_ACCESS_TOKEN` |
| Transcript file exists beside the input | Confirms Sapat wrote output where reviewers expect it | `ls samples/*.txt` |
| Generated output is not tracked | Avoids publishing private transcripts | `git status --short` |
| Source audio is short enough for a trial | Keeps the first failure cheap to debug | Use a 30-60 second clip first |

This review step is also useful when you share the workspace with another
engineer. They can rerun the same commands and see whether the problem is
credentials, provider behavior, file layout, or audio quality. That makes the
Daytona workspace more than a disposable shell. It becomes the reproducible
record of how the transcription run was configured.

## Step 7: Batch A Folder Only After One Clean Run

Once one recording works, batch a directory:

```bash
mkdir -p recordings
cp /path/to/*.mp4 recordings/
sapat recordings --quality M --provider witai
```

After the batch run, inspect which transcripts were created:

```bash
find recordings -name '*.txt' -maxdepth 1 -print
```

For review workflows, keep the generated transcripts out of Git unless the
recordings are public and you are intentionally publishing the text. A good
pattern is to add a temporary output directory to `.git/info/exclude` during
local experiments:

```bash
printf 'recordings/*.txt\n' >> .git/info/exclude
```

## Troubleshooting

**Problem:** Sapat says the `witai` provider is not available.

**Solution:** Confirm the token is set in the same shell where you run Sapat:

```bash
env | grep WITAI_ACCESS_TOKEN
```

**Problem:** Wit.ai returns a 401 response.

**Solution:** Regenerate or copy the server access token from the Wit.ai app.
Client tokens are not appropriate for server-side transcription.

**Problem:** Wit.ai returns a transcript from the wrong language.

**Solution:** Check the language configured on the Wit.ai app. The Sapat
provider intentionally sends audio to the app associated with the token and
does not override the app language at request time.

**Problem:** The output text file is empty.

**Solution:** Try a shorter recording, verify the source audio is audible, and
confirm the content type matches the audio that Sapat is sending. For Sapat's
default conversion path, `audio/mpeg` is the expected value.

## Clean Up

When you are done, remove local credentials from the shell history if your shell
records exported values. Prefer secret managers or Daytona workspace environment
configuration for repeated work.

Delete private recordings and transcripts from the workspace if they are no
longer needed:

```bash
rm -rf samples recordings
```

Because the workspace is disposable, you can also delete the entire Daytona
workspace and recreate it later from the same branch.

## Conclusion

You now have a reproducible speech-to-text workflow that runs Sapat in Daytona
and routes transcription through Wit.ai. The provider branch keeps credentials
out of the repository, validates behavior with mocked tests, and produces plain
text artifacts that can be reviewed before they move into another automation
step.

The important habit is not the specific provider. It is the boundary around the
workflow: isolate the run in Daytona, configure secrets outside Git, test the
provider path with mocks, then process real media only after a small validation
run succeeds.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Companion Wit.ai provider PR](https://github.com/nibzard/sapat/pull/64)
- [Wit.ai HTTP API documentation](https://www.wit.ai/docs/http/20240304/)
- [Daytona documentation](https://www.daytona.io/docs)
