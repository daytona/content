---
title: 'AI Video Transcription With SAPAT and Daytona'
description:
  'A step-by-step guide to transcribing video files using SAPAT, an AI-powered
  transcription tool supporting Azure OpenAI, Groq, and OpenAI Whisper APIs,
  inside a Daytona workspace.'
date: 2026-06-02
author: 'Bishal Gharti'
tags: ['daytona', 'whisper', 'openai', 'groq', 'transcription', 'python']
---

# AI Video Transcription With SAPAT and Daytona

## Introduction

Turning spoken words into text used to require expensive software or hours of
manual effort. Today, AI-powered transcription services have made the process
fast, affordable, and surprisingly accurate — even across multiple languages.
[SAPAT](https://github.com/nkkko/sapat) (Speech Audio Processing And
Transcription Technology) is an open-source Python tool that brings together
three of the most capable transcription APIs — Azure OpenAI, Groq, and OpenAI —
behind a single command-line interface. Feed it a video file, choose your API,
and get back a clean text file in seconds.

Running SAPAT inside a [Daytona](https://github.com/daytonaio/daytona) workspace
removes the usual setup friction. Daytona provisions a reproducible development
container with all dependencies pre-installed, so you spend your time
transcribing rather than debugging environment issues. This guide walks you
through setting up the workspace, configuring each supported API, and running
SAPAT on your video files — including a close look at how the Whisper model
works under the hood.

## TL;DR

- **What SAPAT Does**: Converts video files to MP3 using `ffmpeg`, sends the
  audio to a Whisper-powered transcription API, and saves the result as a `.txt`
  file.
- **Supported APIs**: Azure OpenAI (Whisper deployment), Groq Cloud
  (`whisper-large-v3-turbo`), and OpenAI (`whisper-1`).
- **Daytona Workspace**: One command to clone the repo and start a fully
  configured container.
- **Single-File or Batch**: Transcribe one video or an entire directory of
  `.mp4` files at once.

## Step 1: Understand How Whisper Works

Before touching any configuration, it helps to understand what runs behind each
API option.

[Whisper](https://openai.com/research/whisper) is an open-source
automatic speech recognition (ASR) model released by OpenAI. It was trained on
680,000 hours of multilingual audio from the internet, making it robust against
accents, background noise, and domain-specific vocabulary. The model converts
raw audio into a sequence of text tokens, and it can detect the spoken language
automatically or accept a language hint to improve accuracy.

All three APIs SAPAT supports use Whisper or a Whisper-derived model:

| API | Model | Notes |
|---|---|---|
| **OpenAI** | `whisper-1` | The original hosted Whisper endpoint from OpenAI. |
| **Azure OpenAI** | Custom deployment name (e.g., `whisper`) | A Whisper model deployed on Azure's infrastructure with enterprise SLA. |
| **Groq** | `whisper-large-v3-turbo` | Whisper Large v3 optimized for Groq's LPU hardware; significantly faster inference. |

SAPAT also uses a companion chat model (GPT-4o or LLaMA 3) for optional
post-processing steps, but the core transcription relies entirely on Whisper.

## Step 2: Prerequisites

You need the following before creating the workspace:

- **Daytona** installed on your machine. Follow the
  [Daytona installation guide](https://www.daytona.io/docs/installation/installation/).
- **Docker** installed and running. Download it from
  [docker.com](https://www.docker.com/).
- **An IDE** such as [VS Code](https://code.visualstudio.com/).
- **At least one API key** from the services below:
  - [OpenAI API key](https://platform.openai.com/api-keys)
  - [Groq Cloud API key](https://console.groq.com/keys)
  - Azure OpenAI resource with a Whisper model deployed (see the
    [Azure OpenAI quickstart](https://learn.microsoft.com/en-us/azure/ai-services/openai/quickstart))
- Basic familiarity with
  [Python](../definitions/20240820_defintion_python.md) and
  [development environments](../definitions/20240819_definition_development%20environment.md).

You do not need to install `ffmpeg` or Python locally — the Daytona container
handles that automatically.

## Step 3: Create the Daytona Workspace

Start the Daytona server if it is not already running:

```bash
daytona server
```

Then create a workspace from the SAPAT repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Daytona clones the repository, builds the
[development container](../definitions/20240819_definition_development%20container.md)
defined in `.devcontainer/devcontainer.json`, installs all Python dependencies,
and opens the project in your IDE. The container includes `ffmpeg`, which SAPAT
uses to extract and convert audio from video files.

Once the workspace is ready, open an integrated terminal inside VS Code (or
your chosen IDE) — the remaining steps run inside the container.

## Step 4: Configure Your API Credentials

SAPAT reads credentials from a `.env` file in the project root. Create that
file from the provided example:

```bash
cp .env.example .env
```

Open `.env` and fill in the credentials for the API (or APIs) you plan to use.

### OpenAI

```env
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

`whisper-1` is the standard transcription model. The `OPENAI_MODEL_NAME_CHAT`
value is used only if SAPAT invokes a chat completion for post-processing — you
can leave it as `gpt-4o` or switch to `gpt-4o-mini` to reduce cost.

### Groq

```env
GROQCLOUD_API_KEY=your_groq_api_key_here
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

Groq's `whisper-large-v3-turbo` is a distilled version of Whisper Large v3,
optimized for throughput on Groq's LPU (Language Processing Unit) architecture.
It is noticeably faster than the standard OpenAI endpoint and is a good default
for high-volume workloads.

### Azure OpenAI

```env
AZURE_OPENAI_API_KEY=your_azure_api_key_here
AZURE_OPENAI_ENDPOINT=https://DEPLOYMENTENDPOINTNAME.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

Replace `DEPLOYMENTENDPOINTNAME` with your actual Azure resource name. The
`AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER` must match the deployment name you
created in Azure AI Studio — it is often simply `whisper`, but yours may differ.

**Note:** You only need to populate the section for the API you intend to use.
SAPAT selects the provider at runtime via the `--api` flag.

## Step 5: Install and Verify the Package

Inside the workspace terminal, install the SAPAT package:

```bash
pip install -e .
```

Verify the installation:

```bash
sapat --help
```

You should see output similar to:

```
usage: sapat [-h] [--language LANGUAGE] [--prompt PROMPT]
             [--temperature TEMPERATURE] [--quality {L,M,H}]
             [--api {azure,groq,openai}]
             input
```

If the command is not found, add the local bin directory to your path:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Step 6: Transcribe a Video File

Place a video file inside the workspace (for example, `demo.mp4`) and run SAPAT:

### Using OpenAI

```bash
sapat demo.mp4 --api openai
```

### Using Groq

```bash
sapat demo.mp4 --api groq
```

### Using Azure OpenAI

```bash
sapat demo.mp4 --api azure
```

SAPAT converts the video to an MP3 file, sends the audio to the selected API,
and writes the transcript to `demo.txt` in the same directory. The temporary
MP3 file is deleted automatically after a successful transcription.

### Processing an Entire Directory

To transcribe every `.mp4` file in a folder:

```bash
sapat ./recordings/ --api groq
```

Each video gets its own `.txt` file with a matching name.

## Step 7: Fine-Tune the Transcription

SAPAT exposes several flags that directly influence Whisper's behavior:

| Flag | Default | Description |
|---|---|---|
| `--language` | `en` | ISO 639-1 language code of the audio. Providing the correct language prevents Whisper from spending time on language detection and improves accuracy. |
| `--prompt` | _(none)_ | A short hint about the audio content, such as `"This is a software engineering podcast"`. Whisper uses this as context, which reduces hallucinations on technical vocabulary. |
| `--temperature` | `0` | Controls randomness in token selection (0–1). Keep this at `0` for the most deterministic output. Increase it slightly if Whisper gets stuck repeating itself on challenging audio. |
| `--quality` | `M` | MP3 encoding quality: `L` (low, smaller file), `M` (medium), `H` (high, better fidelity). Use `H` for recordings with quiet speakers or heavy background noise. |

**Example — a Spanish technical presentation with high audio quality:**

```bash
sapat presentation.mp4 \
  --api groq \
  --language es \
  --prompt "Technical presentation about container orchestration" \
  --quality H
```

## Step 8: Compare the Three APIs

Choosing the right API depends on your priorities:

| | **OpenAI** | **Groq** | **Azure OpenAI** |
|---|---|---|---|
| **Speed** | Moderate | Fastest (LPU hardware) | Moderate |
| **Accuracy** | High (`whisper-1`) | High (`whisper-large-v3-turbo`) | High |
| **Cost** | $0.006/min | Free tier available | Pay-per-use (Azure pricing) |
| **Privacy** | Data sent to OpenAI | Data sent to Groq | Data stays in your Azure region |
| **Best for** | General use | High-volume or time-sensitive workloads | Enterprise, compliance-sensitive projects |

For most developers getting started, **Groq** is the easiest path: its free tier
is generous, the model is fast, and setup requires only a single API key.

## Troubleshooting

**`ffmpeg` not found**

This should not happen inside the Daytona container, but if it does:

```bash
sudo apt-get update && sudo apt-get install -y ffmpeg
```

**`sapat: command not found`**

The package installed correctly but the script is not on your PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Add this line to your shell profile (`~/.bashrc` or `~/.zshrc`) to make it
permanent.

**`AuthenticationError` from OpenAI or Groq**

Double-check that your `.env` file is in the project root and that the key
value has no trailing spaces or quotes.

**Transcription is inaccurate or contains hallucinations**

- Add a `--prompt` that describes the topic or speaker style.
- Use `--quality H` to provide cleaner audio to the model.
- Specify the `--language` explicitly rather than relying on auto-detection.

**Large video file times out**

Audio files above 25 MB are often rejected by the API. SAPAT's `--quality L`
or `--quality M` setting usually keeps files within the limit. If your source
video is very long, split it with `ffmpeg` before passing it to SAPAT.

## Conclusion

SAPAT turns a multi-step process — extracting audio, encoding it, calling a
transcription API, and writing the result — into a single CLI command. Running
it inside a Daytona workspace means every team member works with an identical
environment: the same Python version, the same `ffmpeg` build, and the same
dependencies, with no manual setup.

From here you can go further: pipe the `.txt` output into a summarization
script using the GPT-4o or LLaMA 3 models already configured in your `.env`
file, or add SAPAT to a CI workflow that transcribes recorded meetings and
stores them in a searchable knowledge base.

## References

- [SAPAT GitHub Repository](https://github.com/nkkko/sapat)
- [OpenAI Whisper Research](https://openai.com/research/whisper)
- [Groq Cloud Documentation](https://console.groq.com/docs/openai)
- [Azure OpenAI Whisper Quickstart](https://learn.microsoft.com/en-us/azure/ai-services/openai/whisper-quickstart)
- [Daytona Documentation](https://www.daytona.io/docs/)
