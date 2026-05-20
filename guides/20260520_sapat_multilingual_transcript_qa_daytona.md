---
title: "Build a Multilingual Transcript QA Workflow"
description:
  "Use Sapat in a Daytona workspace to transcribe multilingual interviews,
  review quality, and prepare translation handoffs."
date: 2026-05-20
author: "7vf7gcpwsy-create"
tags: ["daytona", "sapat", "transcription", "workflow"]
---

# Build a Multilingual Transcript QA Workflow

# Introduction

Sapat is a small command-line transcription tool that converts video files to
MP3 with FFmpeg, sends the audio to a supported speech-to-text provider, and
writes the transcript beside the original file. The current implementation
supports OpenAI, Groq Cloud, and Azure OpenAI, which makes it practical for
teams that want to choose a provider based on account access, language support,
cost, or deployment policy.

In this guide, you will use a [Daytona workspace](../definitions/20240819_definition_daytona workspace.md)
as a repeatable place to run Sapat against multilingual podcast or interview
recordings. The goal is not just to get a transcript. The goal is to create a
small review loop: convert the media, transcribe it with the right language
hint, apply a correction pass when needed, inspect the output, and package
clean notes for a translator, editor, or downstream AI workflow.

This is useful for AI engineers who receive source recordings from user
research, webinars, founder interviews, conference hallway conversations, or
community podcasts. Those recordings often mix languages, proper nouns, product
names, and domain vocabulary. A raw transcript is a start; a transcript with a
quality checklist and handoff notes is far easier to reuse.

## TL;DR

- Create a Daytona workspace from the Sapat repository so the workflow is
  reproducible.
- Configure one transcription provider: OpenAI, Groq Cloud, or Azure OpenAI.
- Use `--language`, `--prompt`, `--temperature`, `--quality`, and `--correct`
  intentionally instead of treating transcription as a one-command black box.
- Store the transcript, source metadata, reviewer notes, and translation handoff
  in a predictable folder structure.
- Use a short [transcript QA](../definitions/20260520_definition_transcript_qa.md)
  checklist before sending the result to another team or model.

## Prerequisites

You will need:

- A Daytona installation and a Git provider connected to Daytona.
- Python 3.6 or later inside the workspace.
- FFmpeg available in the workspace.
- API credentials for at least one Sapat provider: OpenAI, Groq Cloud, or Azure
  OpenAI.
- One or more `.mp4` recordings that you are allowed to process.

Keep API keys out of Git. In this workflow, credentials live in a local `.env`
file inside the workspace and are never committed.

## Workflow Overview

![Sapat multilingual transcript QA workflow](assets/20260520_sapat_multilingual_transcript_qa_daytona_img1.svg)

The workflow has four review gates:

1. **Input gate**: confirm language, recording owner, and privacy constraints.
2. **Provider gate**: choose OpenAI, Groq, or Azure based on access and policy.
3. **Transcript gate**: review names, timestamps or segments, and unclear
   phrases.
4. **Handoff gate**: produce notes that a translator, editor, or AI pipeline can
   consume without guessing.

## Step 1: Create a Daytona Workspace

Start from the Sapat repository so every reviewer sees the same source code,
README, and command-line options.

```bash
daytona create https://github.com/nkkko/sapat --code
```

Inside the workspace, inspect the project shape:

```bash
ls
find src/sapat -maxdepth 3 -type f
```

The files worth knowing are:

- `README.md`: setup notes, environment variables, and CLI examples.
- `src/sapat/script.py`: the Click command and supported options.
- `src/sapat/transcription/base.py`: FFmpeg conversion and output handling.
- `src/sapat/transcription/openai.py`: OpenAI transcription provider.
- `src/sapat/transcription/groq.py`: Groq Cloud transcription provider.
- `src/sapat/transcription/azure.py`: Azure OpenAI transcription provider.

Sapat processes a single file when the input path is a file. When the input path
is a directory, it loops over `.mp4` files in that directory.

## Step 2: Prepare the Workspace Files

Create a working folder that separates raw recordings from review notes. That
keeps the output clean when several recordings share the same project.

```bash
mkdir -p workspace-media/raw workspace-media/review workspace-media/handoff
```

Put your source videos in `workspace-media/raw`. Use file names that identify
the session and the primary language without exposing private details.

```text
workspace-media/raw/
  episode-12-es-founder-interview.mp4
  episode-12-en-product-demo.mp4
```

Create a small metadata file before running transcription. This prevents
reviewers from having to reconstruct context later.

```markdown
# Recording Metadata

Source file: episode-12-es-founder-interview.mp4
Primary language: Spanish
Secondary language: English product names
Speaker count: 2
Review priority:
- Company names
- Product names
- Numbers, prices, and dates
- Sentences marked unclear by reviewer

Privacy notes:
- Do not publish raw audio.
- Remove personal phone numbers from public excerpts.
```

Save this as:

```text
workspace-media/review/episode-12-es-founder-interview-notes.md
```

## Step 3: Configure a Provider

Sapat loads API credentials from `.env`. Choose one provider first. Avoid putting
all credentials into the workspace if you only need one.

For OpenAI:

```bash
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq Cloud:

```bash
GROQCLOUD_API_KEY=your_groq_api_key_here
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI:

```bash
AZURE_OPENAI_API_KEY=your_azure_api_key_here
AZURE_OPENAI_ENDPOINT=https://DEPLOYMENTENDPOINTNAME.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

Add `.env` to `.gitignore` if it is not already ignored in your working copy.
The transcript can be committed when it is public content, but API credentials
should never be part of a PR.

## Step 4: Choose Language, Prompt, and Quality

Sapat exposes a few options that matter a lot for multilingual recordings:

- `--language`: tells the provider the dominant language of the source audio.
- `--prompt`: gives the model names, terms, and context that should be spelled
  carefully.
- `--temperature`: controls variability. For transcripts, keep this low.
- `--quality`: controls MP3 conversion quality before upload.
- `--correct`: runs a provider-specific chat correction pass after transcription.
- `--api`: selects `openai`, `groq`, or `azure`.

For a Spanish interview that includes English product names, a prompt can be
more useful than a long instruction:

```text
Names and terms: Daytona, Sapat, Groq, Azure OpenAI, Whisper, dev container,
workspace, transcript QA.
```

Use low temperature for transcription:

```bash
sapat workspace-media/raw/episode-12-es-founder-interview.mp4 \
  --quality H \
  --language es \
  --prompt "Names and terms: Daytona, Sapat, Groq, Azure OpenAI, Whisper, dev container, workspace, transcript QA." \
  --temperature 0 \
  --api openai
```

Sapat writes a `.txt` file beside the video. For the example above, the output
is:

```text
workspace-media/raw/episode-12-es-founder-interview.txt
```

Move or copy the transcript into the review folder so raw media and review
artifacts stay separate:

```bash
cp workspace-media/raw/episode-12-es-founder-interview.txt \
  workspace-media/review/episode-12-es-founder-interview-transcript.txt
```

## Step 5: Use the Correction Pass Carefully

The `--correct` flag asks the selected provider to transcribe, then run a chat
completion that cleans up spelling, punctuation, capitalization, and product
names. Use it when the first transcript is understandable but messy.

```bash
sapat workspace-media/raw/episode-12-es-founder-interview.mp4 \
  --quality H \
  --language es \
  --prompt "Names and terms: Daytona, Sapat, Groq, Azure OpenAI, Whisper, dev container, workspace, transcript QA." \
  --temperature 0 \
  --correct \
  --api groq
```

Do not treat correction as proof that the transcript is correct. A correction
pass can improve readability, but it may also smooth over uncertainty. For
important recordings, keep both files:

```text
episode-12-es-founder-interview-transcript-raw.txt
episode-12-es-founder-interview-transcript-corrected.txt
```

Then review the differences manually. Pay special attention to:

- Names and organizations.
- Numbers, dates, and currencies.
- Mixed-language phrases.
- Product names that sound like common words.
- Sentences where the corrected version adds confidence that was not in the raw
  transcript.

## Step 6: Build a Transcript QA Checklist

Create a short checklist for every recording. It can live next to the transcript
and travel with the handoff.

```markdown
# Transcript QA Checklist

Source file: episode-12-es-founder-interview.mp4
Transcript file: episode-12-es-founder-interview-transcript-corrected.txt
Provider: Groq Cloud
Language hint: es
Quality: H
Correction pass: yes

## Checks

- [ ] Speaker names are correct.
- [ ] Product and company names are correct.
- [ ] Dates, prices, and version numbers are checked.
- [ ] Unclear phrases are marked with `[unclear]`.
- [ ] Private information is removed or marked for redaction.
- [ ] Translator notes explain slang, acronyms, and domain terms.

## Reviewer Notes

- 00:03:12: Confirm spelling of customer name before publishing.
- 00:18:40: Product acronym may be "DEM", not "DM".
- 00:27:05: Good quote candidate after translation review.
```

If your transcription provider does not return timestamps, use approximate time
markers from the player while reviewing. The goal is to make issues easy to find
again, not to create broadcast-grade subtitles.

## Step 7: Prepare a Translation Handoff

A translator or editor should receive more than a transcript. They need context,
rules, and a clear output target.

Create a handoff file:

```markdown
# Translation Handoff

Project: Episode 12 founder interview
Source language: Spanish
Target language: English
Audience: AI engineers evaluating Daytona workflows
Tone: Clear, technical, conversational

## Keep These Terms in English

- Daytona
- Sapat
- Groq Cloud
- Azure OpenAI
- Whisper
- dev container

## Translate These Concepts Consistently

- entorno de desarrollo -> development environment
- espacio de trabajo -> workspace
- transcripcion -> transcript

## Deliverables

- Clean English transcript
- 5 quote candidates
- 8-10 bullet summary
- List of unresolved unclear phrases

## Review Rules

- Do not invent missing words.
- Mark uncertain phrases as `[unclear]`.
- Preserve technical terms listed above.
- Keep speaker intent over literal word order.
```

Save it as:

```text
workspace-media/handoff/episode-12-es-founder-interview-translation-handoff.md
```

This makes the transcript usable by another human, a localization team, or a
retrieval pipeline.

## Step 8: Run a Small Provider Comparison

If the recording matters, run a short sample through two providers before
processing the whole batch. Cut a 60-90 second clip from the recording, then
transcribe the sample with the same prompt and language settings.

```bash
sapat workspace-media/raw/sample-es-interview.mp4 \
  --quality M \
  --language es \
  --prompt "Names and terms: Daytona, Sapat, Groq, Azure OpenAI, Whisper." \
  --temperature 0 \
  --api openai

sapat workspace-media/raw/sample-es-interview.mp4 \
  --quality M \
  --language es \
  --prompt "Names and terms: Daytona, Sapat, Groq, Azure OpenAI, Whisper." \
  --temperature 0 \
  --api groq
```

Compare the outputs with a simple scoring table:

| Check | OpenAI | Groq |
| --- | --- | --- |
| Product names correct | Yes | Partial |
| Spanish accents preserved | Partial | Yes |
| Technical acronyms correct | Yes | Yes |
| Needs correction pass | Low | Medium |
| Best fit for full file | Yes | No |

This is not a benchmark. It is a practical routing decision for a specific
recording.

## Common Issues and Troubleshooting

**Problem:** Sapat cannot find FFmpeg.

**Solution:** Install FFmpeg in the workspace and confirm it is on `PATH`:

```bash
ffmpeg -version
```

**Problem:** The transcript is in the wrong language.

**Solution:** Set `--language` to the dominant source language and use `--prompt`
for the words that should stay in another language.

**Problem:** The upload fails because the converted file is too large.

**Solution:** Try `--quality M` or split the recording into smaller source files.
The OpenAI and Groq provider implementations in Sapat validate audio files with
a 25 MB maximum size before upload.

**Problem:** The correction pass changes meaning.

**Solution:** Keep the raw transcript and corrected transcript side by side.
Only accept corrections that are supported by the source audio or your reviewer
notes.

**Problem:** Directory processing misses files.

**Solution:** Sapat currently loops over `.mp4` files when the input is a
directory. Convert or rename other supported media types into `.mp4`, or process
individual files explicitly.

## Conclusion

Sapat is intentionally small, which makes it a good fit for a Daytona workspace:
the inputs, credentials, commands, and review artifacts can all live in one
repeatable project folder. For multilingual recordings, the difference between a
rough transcript and a useful transcript is the QA loop around the command.

By adding language hints, domain prompts, correction review, provider comparison,
and a translation handoff, you turn Sapat from a one-off transcription script
into a practical workflow for interviews, podcasts, demos, and multilingual
research material.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona repository](https://github.com/daytonaio/daytona)
- [FFmpeg documentation](https://ffmpeg.org/documentation.html)
- [OpenAI audio transcription API](https://platform.openai.com/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI audio documentation](https://learn.microsoft.com/azure/ai-services/openai/)
