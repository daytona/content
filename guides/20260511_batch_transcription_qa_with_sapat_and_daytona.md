---
title: 'Batch Transcription QA with Sapat and Daytona'
description: 'Build a repeatable Daytona workflow for batch transcribing recordings with Sapat, then reviewing and correcting transcripts.'
date: 2026-05-11
author: 'devchilles'
tags: ['Daytona', 'Sapat', 'AI Transcription', 'Python']
---

# Batch Transcription QA with Sapat and Daytona

# Introduction

AI transcription is most useful when it becomes a repeatable workflow, not a
one-off command copied into a terminal. A team may need to process product demo
recordings, customer interviews, lectures, standups, or internal engineering
walkthroughs. The hard part is not only turning audio into text. It is keeping
the setup reproducible, selecting the right provider, tracking source files, and
reviewing the output before it becomes documentation or searchable knowledge.

[Sapat](https://github.com/nibzard/sapat) is a small Python command-line tool
for this workflow. It uses `ffmpeg` to convert video files to MP3, sends the
audio to OpenAI, Groq, or Azure OpenAI transcription endpoints, and writes a
`.txt` transcript next to each input file. With [Daytona](https://www.daytona.io/)
you can run the same tool in a clean workspace so the Python dependencies,
system packages, and environment variables are explicit.

This guide shows how to build a batch transcription and
[transcript quality control](../definitions/20260511_definition_transcript_quality_control.md)
workflow around Sapat. You will create a Daytona-ready project, configure
provider credentials, run single-file and directory transcriptions, use prompts
and quality settings deliberately, and review the transcript before publishing
or indexing it.

![Sapat batch transcription workflow](assets/20260511_sapat_batch_transcription_qa.svg)

## TL;DR

- Use Daytona to keep `ffmpeg`, Python, and Sapat dependencies consistent.
- Use Sapat's `--api` option to choose OpenAI, Groq, or Azure OpenAI.
- Use `--quality`, `--language`, and `--prompt` to make runs repeatable.
- Directory mode currently processes `.mp4` files, so organize batches around
  that input format.
- Keep raw, corrected, and final transcripts separate so quality review is
  auditable.

## Prerequisites

You will need:

- Daytona installed and configured on your machine.
- Docker running locally or an available Daytona provider.
- Python 3.10 or later in the workspace.
- Basic familiarity with [Python](../definitions/20240820_defintion_python.md)
  and command-line tools.
- API credentials for at least one supported provider: OpenAI, Groq, or Azure
  OpenAI.

Sapat also requires `ffmpeg`. The dev container in the next section installs it
inside the workspace so every run uses the same conversion toolchain.

## Step 1: Create a Daytona-ready Sapat workspace

Start by cloning Sapat and creating a dev container configuration for the
workspace.

```bash
git clone https://github.com/nibzard/sapat.git
cd sapat
mkdir -p .devcontainer
```

Create `.devcontainer/devcontainer.json` with a Python image and a
`postCreateCommand` that installs `ffmpeg`, upgrades packaging tools, and
installs the project in editable mode:

```json
{
  "name": "Sapat Transcription Workspace",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bookworm",
  "features": {},
  "postCreateCommand": "sudo apt-get update && sudo apt-get install -y ffmpeg && python -m pip install --upgrade pip build && pip install -e .",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance"
      ]
    }
  },
  "remoteUser": "vscode"
}
```

Commit this setup if you want the workspace to be reusable by your team:

```bash
git add .devcontainer/devcontainer.json
git commit -m "Add Daytona dev container for Sapat"
```

Then create the workspace:

```bash
daytona create . --code
```

When the workspace opens, confirm the CLI and conversion dependency are
available:

```bash
sapat --help
ffmpeg -version
```

If `sapat` is not on `PATH`, run:

```bash
python -m pip install -e .
```

## Step 2: Configure provider credentials

Sapat reads provider configuration from a `.env` file in the project root. Do
not commit this file. Add it to `.gitignore` if it is not already ignored.

```bash
touch .env
printf ".env\n" >> .gitignore
```

For OpenAI transcription, configure:

```bash
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq transcription, configure:

```bash
GROQCLOUD_API_KEY=your_groq_key
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI, configure your endpoint, deployment names, and API versions:

```bash
AZURE_OPENAI_API_KEY=your_azure_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

You only need to fill in the provider you plan to use. If you want the workflow
to support provider comparison, add more than one provider and run the same
source file through each API.

## Step 3: Organize input recordings

For a single recording, Sapat accepts a file path:

```bash
mkdir -p recordings transcripts
cp ~/Downloads/product-demo.mp4 recordings/product-demo.mp4
```

For a batch, put `.mp4` files in one directory:

```bash
recordings/
  customer-interview-01.mp4
  customer-interview-02.mp4
  internal-demo-01.mp4
```

This matters because Sapat's directory mode looks for `*.mp4` files. If your
source files are `.mov`, `.mkv`, or `.webm`, process them one at a time or
convert them to `.mp4` before batch mode.

Use descriptive file names. Transcript file names are derived from the input
file names, so `customer-interview-01.mp4` becomes
`customer-interview-01.txt`.

## Step 4: Run a single-file transcription

Start with one short recording before running a full batch. This gives you a
fast way to validate credentials, audio quality, and prompt behavior.

```bash
sapat recordings/product-demo.mp4 \
  --api groq \
  --quality M \
  --language en \
  --prompt "Product demo with Daytona, workspaces, dev containers, and Sapat" \
  --temperature 0.2
```

Sapat will:

1. Convert the video to an MP3 file using `ffmpeg`.
2. Send the MP3 to the selected transcription provider.
3. Write `recordings/product-demo.txt`.
4. Delete the temporary MP3 file after the transcript is saved.

Use `--quality H` when the source audio has overlapping speakers or important
technical terms. Use `--quality L` for quick drafts where speed and smaller
audio files matter more than fidelity.

## Step 5: Run a batch transcription

After the single-file run works, point Sapat at the directory:

```bash
sapat recordings \
  --api openai \
  --quality M \
  --language en \
  --prompt "Engineering meeting about Daytona workspaces and AI tooling" \
  --temperature 0.2
```

Each `.mp4` file in the directory will produce a neighboring `.txt` file.
After the run, move outputs into a review directory:

```bash
mkdir -p transcripts/raw
mv recordings/*.txt transcripts/raw/
```

Keeping transcripts separate from source recordings makes it easier to review,
diff, and archive them.

## Step 6: Add an optional correction pass

Sapat includes a `--correct` flag that asks a chat model to clean up the
transcript after transcription. Use it when you have provider chat credentials
configured and want a more readable draft.

```bash
sapat recordings/customer-interview-01.mp4 \
  --api groq \
  --quality H \
  --language en \
  --prompt "Customer interview about developer environments" \
  --temperature 0.1 \
  --correct
```

Treat the corrected transcript as a draft, not a source of truth. Correction can
fix punctuation and spelling, but it can also smooth over uncertainty. For
technical recordings, always compare a corrected transcript against the raw
transcript and the original audio before publishing it.

One practical pattern is to keep three folders:

| Folder | Purpose |
| --- | --- |
| `transcripts/raw` | Direct provider output from Sapat. |
| `transcripts/corrected` | LLM-corrected drafts. |
| `transcripts/final` | Human-reviewed transcripts ready for use. |

## Step 7: Review transcript quality

Create a small review checklist for every batch. This keeps the workflow useful
when more than one person contributes recordings or edits.

Check each transcript for:

- Correct names of products, speakers, projects, and APIs.
- Missing sections where audio dropped or speakers overlapped.
- Domain terms that a general speech model may mishear.
- Timestamps or headings that should be added manually.
- Privacy-sensitive content that should not be indexed or published.
- Meaning changes introduced by the correction pass.

For provider comparison, run the same short clip through two APIs and compare
the output:

```bash
sapat recordings/sample.mp4 --api openai --quality H --language en
mv recordings/sample.txt transcripts/raw/sample-openai.txt

sapat recordings/sample.mp4 --api groq --quality H --language en
mv recordings/sample.txt transcripts/raw/sample-groq.txt

diff -u transcripts/raw/sample-openai.txt transcripts/raw/sample-groq.txt
```

This is not about picking one universal winner. It helps you choose a default
provider for a specific type of recording, accent, domain vocabulary, and cost
profile.

## Step 8: Prepare transcripts for downstream use

Once the transcript is reviewed, add structure that downstream tools can rely
on. A simple Markdown wrapper is often enough:

```markdown
# Product Demo Transcript

Source file: product-demo.mp4
Provider: Groq
Quality: M
Language: en
Reviewed by: engineering

## Summary

Short summary of the recording.

## Transcript

Final reviewed transcript text.
```

From there, the final transcript can be added to documentation, imported into a
knowledge base, embedded for semantic search, or attached to a support ticket.
Because the workspace and command flags are repeatable, future transcripts can
follow the same process.

## Troubleshooting

**Problem:** `ffmpeg` is not found.

**Solution:** Rebuild the Daytona workspace after adding the dev container, or
install it manually with `sudo apt-get install -y ffmpeg`.

**Problem:** Directory mode skips files.

**Solution:** Directory mode processes `.mp4` files. Rename or convert other
video formats before using batch mode.

**Problem:** The provider returns an authentication error.

**Solution:** Check that the relevant `.env` variables are present in the
workspace shell. Make sure the endpoint and model names match the provider you
selected with `--api`.

**Problem:** A transcript loses product names or acronyms.

**Solution:** Add a focused `--prompt` with the expected terms. For example,
include project names, API names, and speaker context.

**Problem:** The corrected transcript reads well but changes meaning.

**Solution:** Keep the raw transcript and compare it with the corrected draft.
Use the corrected output only after a human review pass.

## Conclusion

Sapat gives AI engineers a practical starting point for transcription: convert
recordings, choose a provider, generate text, and optionally clean it up with a
chat model. Daytona adds the repeatability that batch work needs. By keeping the
workspace configuration, provider settings, command flags, and review checklist
in one place, you can turn recordings into reliable text without rebuilding the
workflow for every project.

The key habit is to treat transcription as a pipeline. Source recordings,
provider output, correction, human review, and final publishing each deserve
their own step. That separation makes the transcript easier to trust and easier
to improve.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [Daytona documentation](https://www.daytona.io/docs)
- [OpenAI audio transcription API](https://platform.openai.com/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI audio models documentation](https://learn.microsoft.com/azure/ai-services/openai/concepts/models)
- [ffmpeg documentation](https://ffmpeg.org/documentation.html)
