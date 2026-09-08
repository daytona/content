---
title: 'Building an AI Transcription Tool with Sapat'
description:
  'Set up sapat, a Python CLI that transcribes video files through OpenAI, Groq,
   and dozens of other speech-to-text providers, with Whisper in depth.'
date: 2026-09-08
author: 'Saurav Sharma'
tags: ['transcription', 'whisper', 'groq', 'openai', 'python']
---

# Building an AI Transcription Tool with Sapat

Transcribing video and audio by hand is slow and error-prone. Speech-to-text
APIs solve this, but every provider has its own SDK, rate limits, file size
caps, and pricing. Jumping between them usually means rewriting glue code for
each backend.

[Sapat](https://github.com/nkkko/sapat) (Speech And Processing Audio
Transcription) is a small open-source Python CLI that unifies those backends
behind one command. Point it at a video file or a directory, and it converts
the media to audio, sends it to your chosen provider, and writes the transcript
to a text file. It ships with support for over 30 providers, including OpenAI,
Groq, Azure OpenAI, Gemini, ElevenLabs, DeepInfra, Speechmatics, and many more.

Most of the cloud providers behind sapat run some version of OpenAI's
[Whisper](https://github.com/openai/whisper) model, so this guide spends extra
time on how Whisper-based transcription works and how to tune it through sapat's
options.

## TL;DR

- **What you build**: an AI transcription pipeline powered by the sapat CLI.
- **Providers**: OpenAI, Groq, Azure OpenAI, and 30+ more, auto-detected from
  your environment variables.
- **Workflow**: create a Daytona workspace, install sapat, add API keys, run
  `sapat` against a video file or folder.
- **Output**: a `.txt` transcript next to each input video.

## Prerequisites

- Docker running on your machine
- [Daytona](https://www.daytona.io/) installed
- ffmpeg (installed automatically inside the Daytona workspace below)
- An API key for at least one provider, for example an
  [OpenAI API key](https://platform.openai.com/api-keys) or a
  [Groq Cloud API key](https://console.groq.com/keys)

## Step 1: Create a Daytona workspace

Daytona gives you a reproducible, containerized dev environment. Clone the
sapat repository into a fresh workspace and open it in your IDE:

- **Step 1.1**: Create the workspace:

```bash
daytona create https://github.com/nkkko/sapat --code
```

- **Step 1.2**: Wait for the workspace to build. Daytona clones the repo,
  builds the container, and attaches your configured IDE.

Run the remaining steps inside that workspace terminal.

## Step 2: Install sapat and ffmpeg

Sapats pipeline depends on ffmpeg for media conversion, so grab the system
dependency first:

```bash
sudo apt-get update && sudo apt-get install -y ffmpeg
```

Then install the Python dependencies and the package itself:

```bash
pip install -r requirements.txt
pip install -e .
```

The second command registers the `sapat` executable on your PATH. Verify it:

```bash
sapat --version
```

## Step 3: Understand the pipeline

Before adding API keys, it helps to know what happens when you run the tool.
For every input file, sapat runs the following chain:

![Sapat transcription pipeline](assets/20260908_guide_ai_transcription_tool_with_sapat_img1.png)

- **Step 3.1**: **Convert.** Sapat extracts the audio track from the video
  with ffmpeg and re-encodes it in the format the selected provider prefers
  (MP3 by default). The `--quality` flag maps to audio bitrate: `L`, `M`, or `H`.
- **Step 3.2**: **Split.** Each provider declares a maximum file size (25 MB
  for most hosted Whisper APIs). If the converted audio is larger, sapat splits
  it into chunks and transcribes them one by one, then stitches the results
  together.
- **Step 3.3**: **Transcribe.** The audio goes to the provider API and returns
  a transcript.
- **Step 3.4**: **Correct (optional).** With `--correct`, providers that expose
  a chat model (such as Azure OpenAI with GPT-4o) can clean up the raw
  transcript.
- **Step 3.5**: **Write.** The final text lands in a `.txt` file named after
  the input video. Temporary audio files are cleaned up automatically.

## Step 4: Whisper under the hood

Whisper is OpenAI's speech recognition model. It takes log-mel spectrograms of
audio and decodes them into text token by token. Hosted Whisper endpoints such
as OpenAI's `whisper-1` and Groq's `whisper-large-v3` accept the same request
shape: a multipart POST to an `/audio/transcriptions` endpoint with a model
name, language code, temperature, and optional prompt.

Each setting changes behavior in specific ways:

- **Language (`--language`)**: an ISO-639-1 code like `en`, `es`, or `fr`.
  Telling Whisper the language avoids detection errors and speeds up the
  request.
- **Prompt (`--transcription-prompt`)**: a short style hint. Whisper conditions
  its decoding on the prompt, so you can nudge spelling of names, add domain
  glossary terms, or prefer punctuation style. It is not an instruction like in
  chat models.
- **Temperature (`--temperature`)**: controls sampling randomness. Keep it at
  `0` for the most deterministic, usually most accurate, transcript. Higher
  values can recover from unclear audio but may hallucinate words.
- **Model (`--model`)**: Groq exposes helpful aliases. `w` maps to
  `whisper-large-v3`, and `dw` maps to `distil-whisper-large-v3-en`, a faster
  English-only distilled variant. Pass `w` as the `-m` value for the default.

Here is the actual request sapat sends for Groq, from `sapat/providers/groq.py`:

```python
data = {
    "model": model,
    "response_format": "json",
    "temperature": temperature,
    "language": language,
}
if prompt:
    data["prompt"] = prompt
```

OpenAI, and any other provider speaking the OpenAI-compatible schema, share a
mixin (`OpenAICompatProvider`) that does the same multipart POST. That is why
adding "what else" providers to sapat is often a few lines of subclassing.

## Step 5: Configure API keys

Sapat discovers which providers are usable by checking environment variables.
Create a `.env` file in the project root (the CLI loads it on startup):

```bash
# OpenAI
OPENAI_API_KEY=sk-your-openai-key

# Groq (Whisper large v3)
GROQ_API_KEY=gsk-your-groq-key

# Azure OpenAI (optional)
AZURE_OPENAI_API_KEY=your-azure-key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_DEPLOYMENT=whisper
```

Any provider whose required variables are absent simply stays unregistered, so
you only configure the services you actually plan to use. Run `sapat` without
arguments in a scratch directory and it lists the available providers when it
fails on the missing input; or check providers by watching the CLI's error
message, which always enumerates the detected backends.

## Step 6: Run a transcription

Transcribe a single video through Groq at high audio quality:

```bash
sapat my_video.mp4 --provider groq --model w --language en --quality H
```

Batch a whole directory of `.mp4` files through OpenAI with a style prompt:

```bash
sapat ./recordings/ --provider openai \
  --transcription-prompt "A product demo about Daytona's dev environments." \
  --temperature 0
```

If you pass no `--provider`, sapat prefers Azure when configured, otherwise it
falls back to the first provider alphabetically. The CLI echoes the active
provider, model, and language before starting, so you always know what you are
spending credits on.

## Step 7: Choose and compare providers

The right provider depends on speed, language coverage, and data policies.
Rough guidance for the three flagship backends:

| Provider            | Default model          | Strength                                   |
| ------------------- | ---------------------- | ------------------------------------------ |
| OpenAI              | whisper-1              | High accuracy, broad language support      |
| Groq                | whisper-large-v3       | Very fast inference, generous free tier    |
| Azure OpenAI        | whisper (deployment)   | Enterprise compliance, plus LLM correction |

Beyond those, the `sapat/providers` directory contains implementations for
Baidu, Cloudflare, DeepInfra, ElevenLabs, fal.ai, Gemini, Gladia, LemonFox,
LocalAI, Mistral, Moonshine, NVIDIA, Oracle, Picovoice, Replicate, Sarvam,
Soniox, Speechmatics, Symbl, Together, Venice, Vosk, whisper.cpp, WhisperX,
xAI, and Yandex. Local options like Vosk, whisper.cpp, and Moonshine keep audio
on your machine entirely.

## Step 8: Add a new provider

Contributing a new backend means two things: a class inheriting
`TranscriptionProvider`, and a `@register` decorator so discovery picks it up.

- **Step 8.1**: Subclass `OpenAICompatProvider` if the API mirrors OpenAI, or
  `TranscriptionProvider` for custom protocols.
- **Step 8.2**: Fill a `ProviderConfig` with `required_env_vars`,
  `max_file_size_mb`, `preferred_format`, and `default_model`.
- **Step 8.3**: Implement `transcribe()` and return a `TranscriptionResult`.
  Optionally implement `correct_transcript()` and set
  `supports_correction=True`.
- **Step 8.4**: Drop the module into `sapat/providers/`. The registry walks the
  directory at runtime, so no central list needs editing.

## Confirmation

1. Run `sapat --version` successfully.
2. Transcribe a short clip and confirm a `.txt` file appears next to the input
   video.
3. Open the transcript and check that the text is readable and roughly matches
   the spoken content.
4. Re-run with a different `--provider` to verify fallback behavior.

## Common Issues and Troubleshooting

**Problem:** `No providers available. Set API keys in .env or install optional
dependencies.`

**Solution:** Your `.env` is missing or not loaded. Recreate it in the project
root and rerun.

**Problem:** `Provider 'xyz' is not available.`

**Solution:** The CLI prints the providers that did register. Either set the
required environment variables for your target provider, or pick one from the
printed list.

**Problem:** ffmpeg errors during conversion.

**Solution:** Confirm `ffmpeg -version` works in the workspace, and that the
input file extension is a real video container (`.mp4`, `.mkv`, `.mov`).

**Problem:** Transcript looks garbled on quiet or noisy audio.

**Solution:** Raise `--quality` to `H` so more bitrate survives the conversion,
and try `--temperature 0` with a short `--transcription-prompt` describing the
topic.

**Problem:** Large videos fail against the provider size limit.

**Solution:** Sapat automatically splits files above the provider's declared
`max_file_size_mb`. If you still see errors, lower the source bitrate before
transcription.

## Conclusion

You now have a working AI transcription tool inside a clean Daytona workspace.
Sapat converts videos, routes audio through OpenAI, Groq, Azure, or any of 30+
other providers, and writes plain-text transcripts, all from one CLI. Because
providers self-register from environment variables, the same workflow scales
from a single Whisper API key to a multi-provider setup without code changes.

## References

- [Sapat on GitHub](https://github.com/nkkko/sapat)
- [OpenAI Whisper](https://github.com/openai/whisper)
- [Groq Whisper API docs](https://console.groq.com/docs/speech-text)
- [Daytona documentation](https://www.daytona.io/docs/)

<!-- Definitions note -->
<!-- Terms linked inline should resolve to files under /definitions/ where available. -->
