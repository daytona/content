---
title: "AI Transcription with Google Gemini in Daytona"
description: "Build a reproducible AI transcription pipeline using Sapat and Google Gemini inside a Daytona workspace."
date: 2026-06-18
author: "zeroknowledge0x"
tags: ["transcription", "gemini", "ai", "daytona", "sapat", "speech-to-text"]
---

# AI Transcription with Google Gemini in Daytona

# Introduction

Audio transcription has become a critical workflow for AI engineers building
meeting summarizers, podcast indexers, accessibility tools, and knowledge-base
pipelines. Google Gemini brings a multimodal approach to transcription: instead
of a dedicated speech-to-text model, Gemini's `generateContent` endpoint
accepts inline base64 audio alongside a text prompt, letting you combine
transcription with summarization, translation, or structured extraction in a
single API call.

[Sapat](https://github.com/nibzard/sapat) is an open-source transcription CLI
that converts media files with ffmpeg and routes the resulting audio to a
pluggable provider registry. It already ships a Gemini provider that wraps the
`generateContent` REST flow, so you can run `sapat --provider gemini` without
writing custom HTTP code.

This guide walks you through setting up a fully reproducible [Daytona](https://www.daytona.io/)
workspace that installs Sapat, configures a Google API key as a workspace
secret, transcribes audio files with Gemini, and validates the output. By the
end you will have a containerized environment that any teammate can clone and
run in under five minutes.

## TL;DR

- **Install Daytona and create a workspace** from the Sapat repository.
- **Set `GOOGLE_API_KEY`** as an environment variable inside the workspace.
- **Run `sapat <file> --provider gemini`** to transcribe audio with Google Gemini.
- **Verify** the `.txt` transcript output alongside the original media file.

## Prerequisites

To follow this guide you will need:

- A Google Cloud account with the [Generative Language API](https://ai.google.dev/docs) enabled.
- A `GOOGLE_API_KEY` (create one in the [Google AI Studio](https://aistudio.google.com/apikey)).
- [Docker](https://www.docker.com/) installed on your machine.
- [Daytona](https://www.daytona.io/docs/installation/installation/) v0.30+ installed.
- Basic familiarity with [Python](../definitions/20240820_defintion_python.md) and the command line.

## Step 1: Create a Daytona Workspace

Daytona provisions [Development Environments](../definitions/20240819_definition_development environment.md)
from Git repositories. Start the Daytona server and create a workspace from the
Sapat repository.

### Step 1.1: Start the Daytona Server

```bash
daytona server
```

The server runs in the foreground. Open a second terminal for the remaining
steps.

### Step 1.2: Add a Git Provider

If you have not already added GitHub as a Git provider, run:

```bash
daytona git-provider add
```

Select **GitHub** and paste a personal access token with `repo` scope.

### Step 1.3: Create the Workspace

```bash
daytona create https://github.com/nibzard/sapat --code
```

Daytona will pull the repository, build the container image defined in
`.devcontainer/`, and open the workspace in your preferred IDE. If you have not
set an IDE preference yet, run `daytona ide` first.

## Step 2: Configure the Google API Key

Sapat's Gemini provider reads `GOOGLE_API_KEY` (or the alias `GEMINI_API_KEY`)
from the environment. You must set this variable inside the workspace without
committing it to version control.

### Step 2.1: Export the Key in the Workspace Shell

Open the workspace terminal and run:

```bash
export GOOGLE_API_KEY="your-api-key-here"
```

For persistence across sessions, add the export to `~/.bashrc` or
`~/.profile` inside the container:

```bash
echo 'export GOOGLE_API_KEY="your-api-key-here"' >> ~/.bashrc
source ~/.bashrc
```

### Step 2.2: Verify the Variable Is Set

```bash
echo "${GOOGLE_API_KEY:0:6}..."
```

You should see the first six characters of your key followed by `...`. Never
print the full key in logs or shared terminals.

## Step 3: Install Sapat

Sapat can be installed from the cloned repository using pip.

```bash
cd /workspaces/sapat
pip install -e .
```

This installs the `sapat` CLI and all dependencies listed in
`requirements.txt`, including `requests` for HTTP calls to the Gemini API.

Verify the installation:

```bash
sapat --help
```

You should see usage information including the `--provider` flag.

## Step 4: Transcribe Audio with Gemini

Sapat accepts individual files or directories. It automatically converts
non-MP3 media to MP3 using ffmpeg before sending the audio to the selected
provider.

### Step 4.1: Transcribe a Single File

Place an audio or video file in your workspace (or copy one in), then run:

```bash
sapat recording.mp4 --provider gemini
```

Sapat will:

1. Convert `recording.mp4` to `recording.mp3` using ffmpeg.
2. Base64-encode the MP3 data.
3. Send a `POST` request to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`
   with the audio as inline data and a transcription prompt.
4. Extract the text from the Gemini response and write it to `recording.txt`.

### Step 4.2: Specify a Language

For non-English audio, pass the `--language` flag:

```bash
sapat interview_es.mp4 --provider gemini --language es
```

Gemini's prompt will include `Language: es`, guiding the model toward Spanish
transcription.

### Step 4.3: Add a Custom Prompt

Use `--prompt` to give Gemini additional context about the audio content. This
is especially useful for domain-specific vocabulary:

```bash
sapat medical_lecture.mp4 --provider gemini \
  --prompt "This is a cardiology lecture. Use standard medical terminology."
```

### Step 4.4: Adjust Quality and Temperature

- `--quality` controls MP3 bitrate: `L` (low), `M` (medium, default), `H`
  (high). Higher quality increases file size but may improve accuracy.
- `--temperature` (0 to 1) controls generation randomness. Use `0` for
  deterministic output.

```bash
sapat keynote.mp4 --provider gemini --quality H --temperature 0
```

### Step 4.5: Batch-Process a Directory

Point Sapat at a directory to transcribe every `.mp4` file:

```bash
sapat ./recordings/ --provider gemini
```

Each file produces a corresponding `.txt` transcript in the same directory.

## Step 5: Review the Output

After transcription, Sapat creates a text file alongside the original media.
Open it in your IDE or cat it from the terminal:

```bash
cat recording.txt
```

The transcript contains only the spoken text. If you passed a custom prompt,
Gemini may also include speaker labels or section headers depending on your
instructions.

## How the Gemini Provider Works

Understanding the provider internals helps with troubleshooting and
customization.

### Request Flow

The Gemini provider in `sapat/providers/gemini.py` follows this sequence:

1. **Audio encoding**: The provider reads the MP3 file and base64-encodes it.
2. **Prompt construction**: A system-level prompt instructs Gemini to
   transcribe the audio and return only the text. Language and custom prompt
   are appended.
3. **API call**: The provider sends a `POST` request to the Gemini
   `generateContent` endpoint with `x-goog-api-key` authentication.
4. **Response parsing**: The provider extracts text from the first candidate's
   `content.parts[].text` field. If no candidates are returned, it raises a
   `RuntimeError` with the `promptFeedback` for debugging.

### Supported Models

The Gemini provider supports model aliases:

| Alias | Model |
|---|---|
| `gemini-2.0-flash` (default) | `gemini-2.0-flash` |
| `flash` | `gemini-2.0-flash` |
| `pro` | `gemini-2.0-pro` |
| `flash15` | `gemini-1.5-flash` |

To use a specific model:

```bash
sapat recording.mp4 --provider gemini --model pro
```

### Supported Audio Formats

The Gemini provider accepts these formats for inline upload:

- `.mp3` (`audio/mp3`)
- `.wav` (`audio/wav`)
- `.flac` (`audio/flac`)

Other formats (`.mp4`, `.mkv`, `.webm`) are automatically converted to MP3
by ffmpeg before reaching the provider.

### File Size Limit

The Gemini provider has a 14 MB file size limit for inline base64 audio. For
longer recordings, consider splitting the audio with ffmpeg or using a
different provider that supports streaming uploads.

## Common Issues and Troubleshooting

**Problem:** `RuntimeError: Gemini transcription failed with status 400`

**Solution:** This usually means the audio file is too large for inline upload
or the format is unsupported. Convert to MP3 manually and ensure the file is
under 14 MB:

```bash
ffmpeg -i large_file.wav -b:a 64k small_file.mp3
sapat small_file.mp3 --provider gemini
```

**Problem:** `RuntimeError: Gemini transcription returned no candidates`

**Solution:** Gemini's safety filters may have blocked the request. Check the
`promptFeedback` in the error message. If the audio contains content that
triggers safety filters, try a different model (`--model flash15`) or adjust
the prompt to be more neutral.

**Problem:** `RuntimeError: Gemini transcription request failed: ConnectionError`

**Solution:** Verify network connectivity and that the Generative Language API
is enabled in your Google Cloud project. Test with curl:

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models?key=$GOOGLE_API_KEY" | head
```

If you see a list of models, the API is enabled. If you see an error, enable
the API in the [Google Cloud Console](https://console.cloud.google.com/apis/library/generativelanguage.googleapis.com).

**Problem:** The transcript is in the wrong language

**Solution:** Explicitly set the `--language` flag to match the audio:

```bash
sapat japanese_meeting.mp4 --provider gemini --language ja
```

**Problem:** `GOOGLE_API_KEY` is not recognized

**Solution:** Ensure the environment variable is exported in the current shell
session. Run `echo $GOOGLE_API_KEY` to verify. If empty, re-export it or
source your shell profile.

## Using Gemini for Advanced Workflows

Gemini's multimodal nature lets you go beyond simple transcription.

### Transcription + Summarization

Use a custom prompt to ask Gemini to both transcribe and summarize:

```bash
sapat meeting.mp4 --provider gemini \
  --prompt "Transcribe this meeting. After the transcript, provide a 3-bullet summary of key decisions."
```

### Translation + Transcription

Ask Gemini to transcribe and translate in one call:

```bash
sapat spanish_talk.mp4 --provider gemini \
  --prompt "Transcribe this audio in Spanish, then provide an English translation below."
```

### Speaker Diarization

While Gemini does not natively perform speaker diarization, you can prompt it
to attempt speaker identification:

```bash
sapat podcast.mp4 --provider gemini \
  --prompt "Identify different speakers. Label each segment with Speaker A, Speaker B, etc."
```

Results vary depending on audio quality and speaker distinctiveness.

## Comparison with Other Providers

Gemini differs from dedicated speech-to-text providers in several ways:

- **Multimodal prompts**: Unlike Whisper-based providers, Gemini accepts
  instructions alongside the audio, enabling combined tasks.
- **No fine-tuning**: Gemini is a general-purpose model. For specialized
  vocabulary, use the `--prompt` flag rather than fine-tuning.
- **Rate limits**: Google enforces per-minute request quotas. Check your
  [quota page](https://console.cloud.google.com/apis/api/generativelanguage.googleapis.com/quotas)
  if you hit rate limits during batch processing.
- **Cost**: Gemini pricing is per-token (input + output). Long audio files
  generate many input tokens. Monitor usage in the
  [Google AI Studio dashboard](https://aistudio.google.com/).

## Conclusion

You have set up a reproducible Daytona workspace that transcribes audio files
using Google Gemini through Sapat. The workspace can be shared with teammates,
committed to version control (without secrets), and rebuilt identically on any
machine with Docker.

The Gemini provider's multimodal approach lets you combine transcription with
summarization, translation, or structured extraction in a single API call,
making it a versatile choice for AI engineers building audio processing
pipelines.

## References

- [Sapat GitHub Repository](https://github.com/nibzard/sapat)
- [Google Gemini API Documentation](https://ai.google.dev/docs)
- [Google AI Studio](https://aistudio.google.com/)
- [Daytona Documentation](https://www.daytona.io/docs/)
- [Daytona Installation Guide](https://www.daytona.io/docs/installation/installation/)
- [ffmpeg Documentation](https://ffmpeg.org/documentation.html)
