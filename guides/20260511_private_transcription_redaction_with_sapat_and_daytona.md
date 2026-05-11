---
title: "Redact Meeting Transcripts with Sapat in Daytona"
description: "Build a repeatable Sapat workflow in Daytona that transcribes recordings, reviews sensitive text, and ships sanitized notes."
date: 2026-05-11
author: "John Vouros"
tags: ["daytona", "sapat", "transcription", "privacy"]
---

# Redact Meeting Transcripts with Sapat in Daytona

# Introduction

AI transcription is easy to start and surprisingly easy to mishandle. A meeting recording can include customer names, personal emails, access tokens read aloud during a demo, private roadmap names, billing details, and offhand comments that should not be copied into tickets or shared summaries.

The useful output is not just "a transcript"; it is a reviewed artifact that is safe enough to pass to teammates, support engineers, or an AI summarizer.

This guide shows a reproducible workflow for running Sapat in a [Daytona workspace](../definitions/20240819_definition_daytona%20workspace.md), producing a transcript from a recording, and then applying a local redaction pass before the transcript leaves the workspace.

The goal is practical: keep the original recording and raw transcript private, create a sanitized transcript for downstream work, and document the review gate so another developer can repeat it.

Sapat already handles the transcription basics: it converts video files to MP3 with FFmpeg, sends the audio to OpenAI, Groq, or Azure OpenAI, and writes a `.txt` transcript beside the source file.

Daytona gives that workflow a disposable, consistent [development environment](../definitions/20240819_definition_development%20environment.md), so the same commands and local scripts can be reused across recordings without polluting your laptop.

## TL;DR

- Use Daytona to create an isolated workspace from the Sapat repository.
- Configure one Sapat provider in `.env`, keeping API keys out of Git.
- Run Sapat with an explicit `--api`, `--quality`, `--language`, and optional `--correct` flag.
- Redact the generated `.txt` file locally before sharing it.
- Keep raw recordings private and ship only the `.redacted.txt` artifact.

![Private transcription workflow with Sapat and Daytona](assets/20260511_private_transcription_redaction_with_sapat_and_daytona_img1.svg)

## Prerequisites

You need:

- Daytona installed and authenticated.
- Python available inside the workspace.
- FFmpeg available in the workspace because Sapat converts video to MP3 before transcription.
- A Sapat-supported transcription provider: OpenAI, Groq, or Azure OpenAI.
- One recording to test with, preferably a short `.mp4` meeting clip.

The Sapat repository declares Python `>=3.6`, but using a current Python 3 release keeps virtual environments and dependency installation predictable.

## Step 1: Create the Daytona workspace

Create a workspace directly from the current Sapat repository:

```bash
daytona create https://github.com/nibzard/sapat --code
```

Open the workspace terminal and install Sapat in editable mode:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Confirm that the CLI is available:

```bash
sapat --help
```

The current CLI expects an input file or directory and requires the `--api` option. Supported values are `openai`, `groq`, and `azure`.

## Step 2: Configure provider secrets

Create a local `.env` file in the workspace root. Do not commit it.

For Groq:

```bash
GROQCLOUD_API_KEY=replace_me
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For OpenAI:

```bash
OPENAI_API_KEY=replace_me
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Azure OpenAI:

```bash
AZURE_OPENAI_API_KEY=replace_me
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

Sapat loads these [environment variables](../definitions/20241126_definition_environment_variables.md) with `python-dotenv`. Keep the provider section narrow: add only the provider you are testing, and leave the rest unset so failures are easier to diagnose.

## Step 3: Add a recording folder

Create a local folder for recordings. This keeps input, raw transcript, and redacted transcript easy to inspect.

```bash
mkdir -p recordings redacted
```

Copy one short test recording into `recordings/`. This guide uses:

```bash
recordings/sprint-demo.mp4
```

If you are testing with real customer calls, use a short clip first. A two-minute sample is enough to confirm the workspace, provider, and redaction loop without sending a full call to an API while your setup is still unverified.

## Step 4: Run Sapat on one file

Run Sapat with explicit options:

```bash
sapat recordings/sprint-demo.mp4 \
  --api groq \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, Whisper. Keep speaker names literal." \
  --temperature 0.2 \
  --correct
```

What each option controls:

| Option | Why it matters |
| --- | --- |
| `--api groq` | Selects the provider implementation. Use `openai` or `azure` if that is your configured provider. |
| `--quality M` | Converts the audio with medium MP3 settings. Use `H` for noisy recordings, and `L` for quick checks. |
| `--language en` | Gives the transcription model a language hint. |
| `--prompt` | Helps preserve product names and project terms. |
| `--temperature 0.2` | Keeps output stable for review workflows. |
| `--correct` | Runs the provider chat model over the transcript for spelling and punctuation cleanup. |

Sapat writes a transcript next to the input file:

```text
recordings/sprint-demo.txt
```

It also removes the temporary MP3 after processing, so the workspace keeps the source recording and transcript without retaining an extra audio copy.

## Step 5: Add a local redaction script

Create a small script in the workspace. This is intentionally local and deterministic: it does not send the transcript to another API.

```bash
mkdir -p tools
touch tools/redact_transcript.py
```

Paste this script into `tools/redact_transcript.py`:

```python
from pathlib import Path
import re
import sys

PATTERNS = [
    (re.compile(r"\b[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}\b", re.I), "[EMAIL]"),
    (re.compile(r"\b(?:\+?\d[\d .()/-]{7,}\d)\b"), "[PHONE]"),
    (re.compile(r"\b(?:sk|ghp|gho|glpat|xoxb|xoxp)_[A-Za-z0-9_\-]{16,}\b"), "[TOKEN]"),
    (re.compile(r"\beyJ[A-Za-z0-9_\-]+\.[A-Za-z0-9_\-]+\.[A-Za-z0-9_\-]+\b"), "[JWT]"),
    (re.compile(r"\b(?:\d[ -]*?){13,16}\b"), "[CARD_LIKE_NUMBER]"),
]

CUSTOM_REDACTIONS = {
    "Alice Example": "[PERSON_1]",
    "Project Cobalt": "[PROJECT]",
    "Acme Corp": "[CUSTOMER]",
}


def redact(text: str) -> str:
    for original, replacement in CUSTOM_REDACTIONS.items():
        text = text.replace(original, replacement)

    for pattern, replacement in PATTERNS:
        text = pattern.sub(replacement, text)

    return text


def main() -> int:
    if len(sys.argv) != 3:
        print("Usage: python tools/redact_transcript.py input.txt output.txt")
        return 1

    source = Path(sys.argv[1])
    target = Path(sys.argv[2])
    target.parent.mkdir(parents=True, exist_ok=True)

    text = source.read_text(encoding="utf-8")
    target.write_text(redact(text), encoding="utf-8")
    print(f"Redacted transcript written to {target}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Update `CUSTOM_REDACTIONS` before each review pass. Put names, unreleased project names, customer names, and internal codenames there. The regex patterns catch obvious sensitive text, but the custom map catches the context-specific terms that generic patterns cannot know.

## Step 6: Redact and compare

Run the redaction pass:

```bash
python tools/redact_transcript.py \
  recordings/sprint-demo.txt \
  redacted/sprint-demo.redacted.txt
```

Review the diff before sharing the transcript:

```bash
diff -u recordings/sprint-demo.txt redacted/sprint-demo.redacted.txt
```

The diff is the review gate. If sensitive text still appears in the redacted file, update `CUSTOM_REDACTIONS`, rerun the script, and inspect again.

Use this checklist before sending the sanitized transcript downstream:

| Check | Pass condition |
| --- | --- |
| Provider key exposure | `.env` is untracked and no API keys appear in the transcript. |
| Personal data | Emails, phone numbers, and full names that should not travel are removed. |
| Customer context | Company names and private project names are replaced with neutral labels. |
| Transcript quality | Technical terms are readable after the `--prompt` and optional `--correct` pass. |
| Shareable artifact | Only the `.redacted.txt` file is copied into tickets, docs, or AI summarizers. |

## Step 7: Process a folder safely

Sapat can process a directory of `.mp4` files. Use this only after your single-file test works.

```bash
sapat recordings \
  --api groq \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, Whisper. Keep speaker names literal." \
  --temperature 0.2
```

Then redact each generated transcript:

```bash
for file in recordings/*.txt; do
  name="$(basename "$file" .txt)"
  python tools/redact_transcript.py "$file" "redacted/$name.redacted.txt"
done
```

Folder processing is useful for weekly customer-call review, lecture transcription, or demo-archive cleanup. It is also where the redaction gate matters most, because one missed recording can leak the term you remembered to remove from every other file.

## Troubleshooting

**Problem:** `sapat --help` is not found.

**Solution:** Activate the virtual environment and reinstall Sapat with `python -m pip install -e .`.

**Problem:** FFmpeg is missing.

**Solution:** Add FFmpeg to the workspace image or install it in the workspace before running Sapat. Sapat shells out to FFmpeg before calling the transcription provider.

**Problem:** Sapat says `--api` is required.

**Solution:** Pass one supported provider explicitly: `--api openai`, `--api groq`, or `--api azure`.

**Problem:** The transcript has product names spelled incorrectly.

**Solution:** Add a tighter `--prompt` with the exact spellings, then rerun the file. Use `--correct` for a cleanup pass, but still inspect the final text manually.

**Problem:** The redaction script removes too much.

**Solution:** Move project-specific terms from regex patterns into `CUSTOM_REDACTIONS`. The generic patterns should stay conservative, and the custom map should carry the context.

## Conclusion

The useful part of a transcription workflow is the repeatable handoff. Daytona gives you an isolated workspace, Sapat gives you provider-backed transcription, and a local redaction pass gives you a safer artifact to share.

Keep the raw recording and raw transcript inside the workspace, review the diff, and move only the redacted transcript into your issue tracker, docs, or AI summarization pipeline.

This pattern also scales. Start with one recording, tune the prompt and redaction map, then move to folder processing once the workflow is boring. The result is not just faster meeting notes; it is a transcript pipeline that respects the data inside the recording.

## References

- [Sapat repository](https://github.com/nibzard/sapat)
- [Daytona documentation](https://www.daytona.io/docs/)
- [OpenAI audio transcription guide](https://developers.openai.com/api/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI audio concepts](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/audio)
