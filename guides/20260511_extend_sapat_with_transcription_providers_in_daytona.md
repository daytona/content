---
title: 'Extend Sapat with transcription providers'
description: 'Build and verify a provider-ready Sapat transcription workflow in Daytona, then add AssemblyAI as a new backend.'
date: 2026-05-11
author: 'imyago9'
tags: ['daytona', 'sapat', 'ai', 'transcription']
---

# Extend Sapat with transcription providers

# Introduction

AI transcription projects are easy to demo and surprisingly easy to make
messy. A video file becomes an audio file, the audio is sent to a model, the
model returns text, and then a language model may clean up the result. That
sounds simple until every teammate has a different Python version, a different
FFmpeg install, a different `.env` file, and a different idea of which speech
API should be used for the next batch.

This guide shows how to use a Daytona workspace as a clean lab for
[Sapat](https://github.com/nibzard/sapat), a small Python CLI for transcribing
video files with OpenAI, Groq, and Azure OpenAI. Then it goes one level deeper:
you will inspect the provider interface and add AssemblyAI as a fourth
[transcription provider](../definitions/20260511_definition_transcription_provider.md).
The result is not only a working transcription command, but also a repeatable
pattern for testing future speech APIs without changing the rest of the
workflow.

![Provider-ready transcription workflow](/assets/20260511_extend_sapat_transcription_providers_img1.svg)

## TL;DR

- Create a Daytona workspace from the Sapat repository so setup is isolated and
  repeatable.
- Install Sapat with a modern Python version and verify the CLI before adding
  credentials.
- Use Sapat's existing `TranscriptionBase` interface to understand where
  provider-specific code belongs.
- Add an AssemblyAI adapter that uploads audio, creates a transcript job, and
  polls until the transcript completes.
- Run the same `sapat` command shape across providers, then review transcript
  quality with a small checklist before passing the text to downstream AI
  systems.

## Prerequisites

You will need:

- Daytona installed locally. Follow the
  [Daytona CLI guide](https://www.daytona.io/docs/en/tools/cli/)
  if you do not already have the CLI.
- A GitHub account with access to fork or clone repositories.
- Python 3.10 or newer inside the workspace.
- FFmpeg available in the workspace.
- At least one API key for OpenAI, Groq, Azure OpenAI, or AssemblyAI.

Sapat's `pyproject.toml` declares Python 3.6 or newer, but current dependency
versions are friendlier to modern Python. Use Python 3.10 or 3.11 in Daytona to
avoid resolver issues with recent `requests`, `openai`, and `groq` releases.

## Step 1: Open Sapat in a Daytona workspace

Create a workspace directly from the Sapat repository:

```bash
daytona create https://github.com/nibzard/sapat --code
```

When the workspace opens, confirm the project layout:

```bash
ls
find src/sapat -maxdepth 3 -type f | sort
```

The important files are:

| File | Why it matters |
| --- | --- |
| `src/sapat/script.py` | Defines the CLI options and chooses the provider class. |
| `src/sapat/transcription/base.py` | Converts video to MP3 and writes the final `.txt` file. |
| `src/sapat/transcription/openai.py` | Provider adapter for OpenAI. |
| `src/sapat/transcription/groq.py` | Provider adapter for Groq. |
| `src/sapat/transcription/azure.py` | Provider adapter for Azure OpenAI. |

This separation is useful. `base.py` owns the shared workflow. The individual
provider files only need to know how their API accepts audio and returns text.
That is exactly the boundary you want when experimenting with another provider.

## Step 2: Install and verify the CLI

Create a virtual environment and install Sapat in editable mode:

```bash
python --version
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

On Windows PowerShell, activate the environment with:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

Verify the command surface:

```bash
python -m sapat.script --help
```

You should see options for language, prompt, temperature, MP3 quality,
correction, and provider selection. The provider flag is required:

```bash
sapat path/to/video.mp4 --api openai
```

Before sending real media to an API, check FFmpeg too:

```bash
ffmpeg -version
```

Sapat uses FFmpeg to create an MP3 next to the source video. It deletes that MP3
after the transcript is saved, so a failed run is easier to inspect if you keep
a copy of your source media and rerun with a short clip first.

## Step 3: Configure provider credentials

Create a `.env` file in the workspace root. Do not commit it.

```bash
cat > .env <<'EOF'
# OpenAI
OPENAI_API_KEY=replace_me
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o

# Groq
GROQCLOUD_API_KEY=replace_me
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192

# Azure OpenAI
AZURE_OPENAI_API_KEY=replace_me
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
EOF
```

Only fill the providers you plan to run. The existing Sapat adapters read from
the same `.env` file, so the CLI command stays small:

```bash
sapat meeting.mp4 --api groq --language en --quality M
```

For OpenAI and Groq, Sapat validates the converted audio file size before
uploading. If you are working with long recordings, start with a short sample
or split the video before running the full batch.

## Step 4: Understand the provider interface

The provider contract is intentionally small. Each adapter subclasses
`TranscriptionBase` and implements `transcribe_audio`.

```python
class SomeProviderTranscription(TranscriptionBase):
    def transcribe_audio(self, audio_file: str, **kwargs):
        # Send the MP3 to the provider.
        # Return either a string or a dict with a "text" field.
```

That return shape matters. `TranscriptionBase.process_file` writes the final
output like this:

```python
if isinstance(corrected_text, dict):
    f.write(corrected_text.get("text", ""))
else:
    f.write(corrected_text)
```

So a provider can return the raw JSON response as long as the transcript lives
under `text`. That works well for APIs such as AssemblyAI, which return a
structured transcript object with status, metadata, and text.

The CLI provider list is in `script.py`:

```python
@click.option(
    "--api",
    "-a",
    type=click.Choice(["openai", "groq", "azure"], case_sensitive=True),
    required=True,
)
```

Adding a backend means adding a provider class, importing it in `script.py`, and
adding one more choice to that list.

## Step 5: Add AssemblyAI as a provider

AssemblyAI uses an asynchronous flow:

1. Upload the local audio file to AssemblyAI.
2. Create a transcript job from the returned `upload_url`.
3. Poll the transcript endpoint until the status is `completed` or `error`.

The implementation is available as a working upstream pull request:
[nibzard/sapat#11](https://github.com/nibzard/sapat/pull/11).
To test that branch before it is merged, fetch it into your workspace:

```bash
git remote add imyago9 https://github.com/imyago9/sapat.git
git fetch imyago9 add-assemblyai-provider
git checkout -b add-assemblyai-provider imyago9/add-assemblyai-provider
python -m pip install -e .
```

The new adapter lives at `src/sapat/transcription/assemblyai.py`. The core flow
looks like this:

```python
class AssemblyAITranscription(TranscriptionBase):
    def transcribe_audio(self, audio_file: str, **kwargs):
        self._validate_configuration()
        upload_url = self._upload_file(audio_file)
        transcript_id = self._create_transcript(
            upload_url=upload_url,
            language_code=kwargs.get("language"),
        )
        return self._wait_for_transcript(transcript_id)
```

Then `script.py` gets a new import and a new provider branch:

```python
from .transcription.assemblyai import AssemblyAITranscription

elif api.lower() == "assemblyai":
    transcriber = AssemblyAITranscription(temperature=temperature)
```

The CLI choice becomes:

```python
type=click.Choice(
    ["openai", "groq", "azure", "assemblyai"],
    case_sensitive=True,
)
```

This is a clean extension because no FFmpeg, file naming, directory traversal,
or transcript writing code changes. Only provider-specific API behavior is new.

## Step 6: Configure AssemblyAI

Add AssemblyAI settings to `.env`:

```bash
cat >> .env <<'EOF'

# AssemblyAI
ASSEMBLYAI_API_KEY=replace_me
ASSEMBLYAI_API_ENDPOINT=https://api.assemblyai.com/v2
ASSEMBLYAI_POLL_INTERVAL_SECONDS=3
ASSEMBLYAI_TIMEOUT_SECONDS=600
EOF
```

Run the help command again. The provider list should now include AssemblyAI:

```bash
python -m sapat.script --help
```

Expected provider list:

```text
openai|groq|azure|assemblyai
```

Now run a short transcription:

```bash
sapat samples/product-demo.mp4 --api assemblyai --language en --quality M
```

Sapat will create `samples/product-demo.mp3`, upload it, poll AssemblyAI, write
`samples/product-demo.txt`, and then remove the temporary MP3.

## Step 7: Choose a quality preset deliberately

Sapat exposes three FFmpeg presets:

| Preset | FFmpeg shape | When to use it |
| --- | --- | --- |
| `L` | 22.05 kHz mono, 96 kbps | Quick checks, low-stakes recordings, or large batches. |
| `M` | 44.1 kHz mono, 96 kbps | Default choice for most meetings, demos, and interviews. |
| `H` | 44.1 kHz stereo, 192 kbps | Noisy rooms, music-heavy video, or clips you may reprocess. |

The best preset is not always the largest file. Speech models generally care
more about clean voices than stereo channels. For most product demos and
meetings, start with `M`, then switch to `H` only when the transcript misses
words that are audible in the original.

Use `ffprobe` to inspect a source file before sending it to a paid API:

```bash
ffprobe -hide_banner samples/product-demo.mp4
```

If the file has multiple audio tracks, extract a short test clip first:

```bash
ffmpeg -i samples/product-demo.mp4 -t 60 samples/product-demo-60s.mp4
sapat samples/product-demo-60s.mp4 --api assemblyai --language en --quality M
```

That one-minute pass is a cheap quality gate. It catches missing credentials,
wrong language codes, provider limits, and bad source audio before you spend
money on a full archive.

## Step 8: Use prompts and correction where they fit

OpenAI and Groq support Sapat's optional `--prompt` value for transcription, and
Sapat's `--correct` flag uses a chat model to clean up spelling and punctuation.
That is useful when the source contains product names, speaker names, or terms
that a speech model often mishears.

Example:

```bash
sapat launch-call.mp4 \
  --api groq \
  --language en \
  --quality M \
  --prompt "Daytona, Sapat, AssemblyAI, OpenAI, Groq" \
  --correct
```

Keep prompts short and factual. Do not paste private meeting notes or secrets
into a transcription prompt. A good prompt is a vocabulary hint, not a second
document.

The AssemblyAI adapter in the example PR focuses on transcription only. If you
need correction for that provider, run the saved `.txt` file through your
preferred LLM step separately. This makes the provider boundary explicit:
AssemblyAI produces the transcript, and a chat model cleans it up only if your
workflow requires it.

## Step 9: Process directories safely

Sapat can process a directory of `.mp4` files:

```bash
sapat recordings/ --api openai --language en --quality M
```

Before you run that against a real folder, list the files:

```bash
find recordings -maxdepth 1 -name '*.mp4' -print | sort
```

For production work, keep raw videos, transcripts, and reviewed transcripts in
separate directories:

```text
recordings/raw/
recordings/transcripts-machine/
recordings/transcripts-reviewed/
```

Sapat currently writes the `.txt` next to the source video. If you want a
separate output directory, add that as a small follow-up feature rather than
moving files manually after every run. In a team workflow, predictable output
paths are just as important as the transcription provider.

## Step 10: Review transcript quality

Do not treat the generated text as final just because the command succeeded.
Use a small review checklist:

| Check | What to look for |
| --- | --- |
| Completeness | Does the transcript cover the full recording from start to finish? |
| Names | Are product, person, and company names spelled correctly? |
| Numbers | Are dates, prices, percentages, and version numbers accurate? |
| Speaker context | Are speaker changes obvious enough for downstream use? |
| Sensitive text | Should any secret, credential, or personal data be removed before sharing? |

For AI engineering workflows, this review step matters because transcripts often
become inputs to summarizers, search indexes, support bots, or training data
pipelines. A small transcription error can become a confident downstream answer
if no one checks the source text.

## Common issues and troubleshooting

**Problem:** `sapat --help` does not show `assemblyai`.

**Solution:** Confirm you checked out the provider branch and reinstalled the
package in editable mode:

```bash
git branch --show-current
python -m pip install -e .
python -m sapat.script --help
```

**Problem:** The install fails while resolving dependencies.

**Solution:** Use Python 3.10 or newer in the workspace. The current dependency
set pulls modern package versions that may not install cleanly on older Python
interpreters.

**Problem:** FFmpeg is missing.

**Solution:** Install it inside the workspace image or choose a Daytona project
image that already includes it. On Debian-based images, use:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

**Problem:** AssemblyAI polling times out.

**Solution:** Increase `ASSEMBLYAI_TIMEOUT_SECONDS` for long files, or test with
a shorter clip first. Also confirm the transcript appears in your AssemblyAI
dashboard so you can distinguish a local timeout from a provider-side failure.

**Problem:** The transcript is empty.

**Solution:** Check whether the provider returned text under a different field,
then normalize the provider response before returning it from `transcribe_audio`.
Sapat's writer expects either a string or a dict with a `text` field.

## Conclusion

You now have a Daytona workspace that can run Sapat, inspect its provider
interface, and test a new AssemblyAI backend without disturbing the shared
transcription pipeline. The key design choice is keeping provider code narrow:
upload audio, request a transcript, normalize the response, and let
`TranscriptionBase` handle the rest.

That pattern scales. Once a provider adapter is small and testable, adding the
next backend is no longer a rewrite. It is a focused integration task with a
clear quality gate: install cleanly, show up in `--help`, transcribe a short
clip, and produce a transcript your team can review before it enters a larger
AI system.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [AssemblyAI transcription docs](https://www.assemblyai.com/docs/getting-started/transcribe-an-audio-file)
- [AssemblyAI provider pull request](https://github.com/nibzard/sapat/pull/11)
- [Daytona CLI guide](https://www.daytona.io/docs/en/tools/cli/)
- [FFmpeg documentation](https://ffmpeg.org/documentation.html)
