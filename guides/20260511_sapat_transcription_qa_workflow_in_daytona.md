---
title: 'Build a Transcription QA Workflow With Sapat'
description: 'Use Daytona and Sapat to transcribe video files, review output quality, and keep provider configuration reproducible.'
date: 2026-05-11
author: 'saim256'
tags: ['daytona', 'sapat', 'transcription', 'ai']
---

# Build a Transcription QA Workflow With Sapat

Teams often treat transcription as a one-click task: upload a video, wait for a text file, and paste the result into a knowledge base. That works for quick notes. It breaks down when the transcript is going into documentation, a searchable archive, customer research, or training material.

The missing step is [transcription quality review](/definitions/20260511_definition_transcription_quality_review.md).
You need a repeatable way to run the same files through the same toolchain, compare provider behavior, preserve the settings that produced each transcript, and check the output before publishing it.

In this guide, you will set up a Sapat workflow inside a Daytona workspace.
Sapat is a small Python tool that converts video files to MP3 with `ffmpeg`, sends the audio to Azure OpenAI, Groq, or OpenAI, and writes a `.txt` transcript next to each source video.
Daytona keeps that process isolated so every engineer on the project can use the same commands, dependencies, and environment variable names.

## TL;DR

- **Sapat handles the pipeline**: It converts `.mp4` files to MP3, calls a selected transcription provider, and saves transcript files.
- **Daytona makes the workflow reproducible**: The project, Python packages, `ffmpeg`, and provider credentials live in a workspace instead of a local laptop setup.
- **Provider choice is a runtime option**: Use `--api azure`, `--api groq`, or `--api openai` depending on your credentials and quality needs.
- **Quality review should be explicit**: Record provider, language, prompt, temperature, and quality settings for every transcript batch.

![Sapat transcription QA workflow](assets/20260511_sapat_transcription_qa_workflow_img1.svg)

## Prerequisites

You need the following before starting:

- A Daytona installation and access to a workspace-capable target.
- GitHub access to clone the Sapat repository.
- Python 3.6 or newer.
- `ffmpeg` available inside the workspace.
- Credentials for at least one supported transcription provider: Azure OpenAI, Groq, or OpenAI.
- One or more `.mp4` files to transcribe.

Sapat reads provider credentials from a `.env` file, so you can keep the commands consistent while switching providers. Do not commit real keys to Git.

## Create the Daytona Workspace

Start from the upstream Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace terminal in your preferred IDE. Daytona gives you a clean project directory where the rest of the setup can happen without changing your host machine.

Confirm the repository layout:

```bash
ls
```

You should see the Sapat source files, including `README.md`, `pyproject.toml`, and the `src/sapat` package directory.

## Install System and Python Dependencies

Sapat uses `ffmpeg` to extract audio from video files before calling a transcription API. Install it inside the workspace if it is not already present:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
ffmpeg -version
```

Then install Sapat in editable mode:

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

Check that the command-line entry point is available:

```bash
sapat --help
```

If `sapat` is not found, run it through Python after installation:

```bash
python -m sapat.script --help
```

## Configure Provider Credentials

Create a `.env` file in the project root. Add only the provider blocks you plan to use.

```bash
touch .env
```

For OpenAI:

```env
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq:

```env
GROQCLOUD_API_KEY=your_groq_api_key_here
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI:

```env
AZURE_OPENAI_API_KEY=your_azure_api_key_here
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

Use provider-specific keys rather than shared team keys when possible. It makes quota errors and billing easier to trace.

## Prepare a Review-Friendly Folder Structure

A small folder convention makes batches easier to audit:

```bash
mkdir -p samples/videos samples/transcripts samples/review-notes
```

Put source `.mp4` files in `samples/videos`. Sapat writes transcript files next to the input files, so keeping source videos in a dedicated folder prevents generated `.txt` files from mixing with project code.

Example:

```bash
cp ~/Downloads/product-demo.mp4 samples/videos/
```

## Run a Single-File Transcription

Start with one short file before processing a full directory. That makes credential, quota, and audio conversion problems obvious.

```bash
sapat samples/videos/product-demo.mp4 \
  --quality H \
  --language en \
  --prompt "Technical product demo with developer tooling terms" \
  --temperature 0 \
  --api openai
```

The options matter:

| Option | Why it matters |
| ------ | -------------- |
| `--quality H` | Uses a higher-quality MP3 extraction path before transcription. |
| `--language en` | Helps the provider avoid unnecessary language detection mistakes. |
| `--prompt` | Gives the model domain vocabulary, product names, and context. |
| `--temperature 0` | Keeps the output more deterministic for documentation work. |
| `--api openai` | Selects the provider block from your `.env` configuration. |

When the command finishes, look for a transcript beside the video:

```bash
ls samples/videos
```

For `product-demo.mp4`, Sapat should create `product-demo.txt`.

## Process a Directory Batch

After the single-file test passes, process every `.mp4` in the folder:

```bash
sapat samples/videos \
  --quality M \
  --language en \
  --prompt "Developer interview. Preserve product names, commands, and acronyms." \
  --temperature 0 \
  --api groq
```

Directory mode is useful for meeting archives, event recordings, and course modules. Keep batches small at first. If a provider rate-limits the request, smaller batches make retries easier.

## Compare Providers Without Changing the Workflow

Because Sapat selects providers with `--api`, you can compare output quality without changing your folder structure.

Run the same file through two providers:

```bash
sapat samples/videos/product-demo.mp4 --quality H --language en --temperature 0 --api openai
mv samples/videos/product-demo.txt samples/transcripts/product-demo.openai.txt

sapat samples/videos/product-demo.mp4 --quality H --language en --temperature 0 --api groq
mv samples/videos/product-demo.txt samples/transcripts/product-demo.groq.txt
```

Then compare the outputs:

```bash
diff -u samples/transcripts/product-demo.openai.txt samples/transcripts/product-demo.groq.txt
```

This does not decide which provider is universally better. It shows which one handles your audio, vocabulary, accents, and noise profile better for a specific use case.

## Add a Transcript Review Note

Create a short note for every batch. This is the part most teams skip, and it is what makes the transcript usable later.

```bash
cat > samples/review-notes/product-demo.md <<'NOTE'
# product-demo.mp4 transcription review

- Provider: openai
- Quality: H
- Language: en
- Prompt: Technical product demo with developer tooling terms
- Temperature: 0
- Reviewer:
- Source length:
- Transcript file: samples/transcripts/product-demo.openai.txt

## Checks

- [ ] Product names are spelled correctly.
- [ ] CLI commands are preserved as commands, not prose.
- [ ] Speaker changes are understandable.
- [ ] No obvious hallucinated sections appear in quiet audio.
- [ ] The transcript covers the whole video.

## Corrections

- Add corrections here before publishing.
NOTE
```

Review at least the first minute, the last minute, and any sections with music, overlapping speakers, or screen-share explanations. If the transcript will be published, review the whole file.

## Troubleshooting

**Problem:** `ffmpeg` is not found.

**Solution:** Install `ffmpeg` in the Daytona workspace and rerun `ffmpeg -version`.

**Problem:** The transcript file is empty.

**Solution:** Check that the video has an audio stream. You can inspect it with:

```bash
ffprobe samples/videos/product-demo.mp4
```

**Problem:** Provider authentication fails.

**Solution:** Confirm the right `.env` variables exist for the provider selected with `--api`. For example, `--api groq` needs the Groq variables, not only `OPENAI_API_KEY`.

**Problem:** Domain terms are repeatedly wrong.

**Solution:** Add the expected vocabulary to `--prompt`, lower `--temperature`, and try a higher audio quality setting.

**Problem:** Directory processing stops partway through a batch.

**Solution:** Move the completed `.txt` files to `samples/transcripts`.
Keep the source videos in place, and rerun the batch after fixing the provider or quota error.

## Production Handoff Checklist

Before using the transcript downstream, confirm:

- The source video and transcript have matching names.
- The provider and settings are recorded in a review note.
- The transcript was sampled or fully reviewed based on risk.
- Sensitive content was removed if the transcript will be shared publicly.
- The `.env` file is excluded from commits.
- Reviewed transcript files are committed or uploaded to the team knowledge base.

## Conclusion

Sapat is intentionally small, which makes it easy to understand and easy to run in a Daytona workspace.
The important improvement is not just generating a transcript.
It is making the process repeatable enough that another engineer can rerun the same batch, compare providers, and understand why a transcript was accepted.

With Daytona handling the workspace and Sapat handling conversion plus provider calls, you can turn raw video files into reviewed text assets without building a custom transcription service from scratch.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona documentation](https://www.daytona.io/docs)
- [OpenAI audio transcription API](https://platform.openai.com/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI audio models documentation](https://learn.microsoft.com/azure/ai-services/openai/)
