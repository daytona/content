---
title: 'Turn Recordings into Developer Briefs with Sapat and Daytona'
description: 'Use Daytona and Sapat to convert demo, QA, and meeting recordings into developer-ready briefs with reproducible context.'
date: 2026-05-11
author: 'worjs'
tags: ['Daytona', 'Sapat', 'AI Transcription', 'Developer Workflow']
---

# Turn Recordings into Developer Briefs with Sapat and Daytona

# Introduction

Teams record product demos, QA walkthroughs, user interviews, incident calls, and
engineering handoffs because video captures detail that written notes miss. The
problem starts after the meeting. A raw recording is hard to search, slow to
review, and awkward to turn into a GitHub issue, a runbook update, or a task for
another developer.

[Sapat](https://github.com/nkkko/sapat) is a compact Python command-line tool
that helps with the first step. It converts video files to MP3 with `ffmpeg`,
sends the audio to OpenAI, Groq, or Azure OpenAI, and writes a transcript next
to the original video. [Daytona](https://www.daytona.io/) gives you a repeatable
workspace around that workflow so `ffmpeg`, Python, dependencies, and provider
environment variables are not hidden on one person's laptop.

This guide uses Sapat to build a practical developer workflow: turn recordings
into a [developer transcription brief](../definitions/20260511_definition_developer_transcription_brief.md).
The brief keeps the useful engineering context from the transcript: reproduction
steps, commands, environment details, decisions, blockers, owners, and follow-up
tasks. The result is easier to move into a ticket, pull request description,
runbook, or internal knowledge base.

![Sapat developer brief workflow](assets/20260511_sapat_developer_brief_workflow.svg)

## TL;DR

- Run Sapat inside a Daytona workspace so transcription setup is reproducible.
- Keep recordings, raw transcripts, corrected transcripts, and briefs in
  separate folders.
- Use Sapat's `--api`, `--language`, `--prompt`, `--quality`, and `--correct`
  flags intentionally instead of treating transcription as a black box.
- Review the transcript before creating a ticket or runbook entry.
- Convert each transcript into a short developer brief with source links,
  reproduction steps, decisions, and next actions.

## Prerequisites

You need:

- Daytona installed and configured.
- Docker running locally or a configured Daytona provider.
- Python 3.10 or later.
- API credentials for OpenAI, Groq, or Azure OpenAI.
- A few `.mp4` recordings from a demo, bug report, QA session, or engineering
  meeting.

Sapat processes a single file or every `.mp4` file in a directory. If your
recording is in another format, convert it to `.mp4` before using directory
mode, or pass the individual file path if your local `ffmpeg` setup supports the
input.

## Step 1: Create a Daytona workspace for Sapat

Start from the Sapat repository:

```bash
git clone https://github.com/nkkko/sapat.git
cd sapat
mkdir -p .devcontainer
```

Add a Daytona-friendly dev container at `.devcontainer/devcontainer.json`:

```json
{
  "name": "sapat-developer-briefs",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bookworm",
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

Then create and open the workspace:

```bash
daytona create . --code
```

Inside the workspace, check that the command and media converter are available:

```bash
sapat --help
ffmpeg -version
```

If `sapat` is missing, reinstall the package in editable mode:

```bash
python -m pip install -e .
```

## Step 2: Configure provider credentials

Sapat reads provider settings from `.env`. Create the file locally and keep it
out of version control:

```bash
touch .env
grep -qxF ".env" .gitignore || printf "\n.env\n" >> .gitignore
```

For OpenAI, add:

```env
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq, add:

```env
GROQCLOUD_API_KEY=your_groq_key
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI, add:

```env
AZURE_OPENAI_API_KEY=your_azure_key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

You only need to configure the provider you plan to use. Use one provider for a
batch when you want comparable output across files.

## Step 3: Organize recordings for engineering handoff

Create a small folder structure before running transcription:

```bash
mkdir -p work/recordings work/transcripts/raw work/transcripts/corrected work/briefs
```

Place each `.mp4` file in `work/recordings` with a descriptive name:

```text
work/recordings/
  checkout-bug-report-2026-05-11.mp4
  mobile-filter-demo-2026-05-11.mp4
  incident-followup-cache-timeout.mp4
```

Good file names matter because Sapat writes a `.txt` file with the same base
name. The transcript for `checkout-bug-report-2026-05-11.mp4` becomes
`checkout-bug-report-2026-05-11.txt`.

If the recording came from a bug report, put any existing context next to it:

```text
work/recordings/
  checkout-bug-report-2026-05-11.mp4
  checkout-bug-report-2026-05-11-notes.md
```

The notes file can include browser, device, branch, build number, and links to
logs. The transcript will be better when you already know which terms and
commands should appear.

## Step 4: Transcribe one recording first

Run a single file before processing a full folder. This gives you a quick check
on credentials, audio quality, provider behavior, and output format.

```bash
sapat work/recordings/checkout-bug-report-2026-05-11.mp4 \
  --api openai \
  --language en \
  --quality H \
  --temperature 0 \
  --prompt "This is a software bug report. Preserve product names, command names, error messages, URLs, and step-by-step reproduction details."
```

Useful flags:

- `--api` selects `openai`, `groq`, or `azure`.
- `--language` gives the transcription provider a language hint.
- `--quality` controls MP3 conversion quality. Use `H` for recordings that will
  become tickets or runbooks.
- `--temperature 0` keeps output deterministic.
- `--prompt` tells the model which terms matter.

After the run, move the generated transcript into the raw transcript folder:

```bash
mv work/recordings/checkout-bug-report-2026-05-11.txt work/transcripts/raw/
```

Open the transcript and scan for three things:

- Product and feature names.
- Commands, flags, URLs, IDs, and error messages.
- Speaker intent, especially around "expected" and "actual" behavior.

If the transcript misses terms that are obvious in the audio, rerun the file
with a tighter prompt.

## Step 5: Batch transcribe a folder

When the single-file run looks good, process the whole folder:

```bash
sapat work/recordings \
  --api groq \
  --language en \
  --quality H \
  --temperature 0 \
  --prompt "Engineering recordings. Preserve CLI commands, file paths, API names, version numbers, log messages, issue IDs, and explicit decisions."
```

Directory mode currently loops through `.mp4` files. If you have `.mov`, `.mkv`,
or `.webm` recordings, normalize them first:

```bash
mkdir -p work/normalized
for file in work/recordings/*.{mov,mkv,webm}; do
  [ -e "$file" ] || continue
  base="$(basename "${file%.*}")"
  ffmpeg -i "$file" -c:v libx264 -c:a aac "work/normalized/${base}.mp4"
done
```

Then run Sapat on `work/normalized`.

Move the generated text files:

```bash
mv work/recordings/*.txt work/transcripts/raw/ 2>/dev/null || true
mv work/normalized/*.txt work/transcripts/raw/ 2>/dev/null || true
```

## Step 6: Use correction without losing the raw transcript

Sapat includes a `--correct` flag that asks a chat model to clean up the
transcript after transcription. This is useful when the recording has filler
words, repeated phrases, or obvious punctuation problems.

Do not overwrite your raw transcript when you use correction. Run correction on
a copy or rerun the source recording and move the corrected result separately:

```bash
sapat work/recordings/checkout-bug-report-2026-05-11.mp4 \
  --api openai \
  --language en \
  --quality H \
  --temperature 0 \
  --correct \
  --prompt "Correct punctuation and obvious transcription mistakes, but do not summarize. Preserve commands, file paths, stack traces, and IDs exactly."

mv work/recordings/checkout-bug-report-2026-05-11.txt \
  work/transcripts/corrected/checkout-bug-report-2026-05-11.corrected.txt
```

Keep both files:

```text
work/transcripts/raw/checkout-bug-report-2026-05-11.txt
work/transcripts/corrected/checkout-bug-report-2026-05-11.corrected.txt
```

The raw transcript is your audit trail. The corrected transcript is easier to
read. The developer brief should cite which one you used.

## Step 7: Convert the transcript into a developer brief

Create a brief file for each transcript:

```bash
touch work/briefs/checkout-bug-report-2026-05-11.brief.md
```

Use this structure:

```markdown
# Developer Brief: checkout-bug-report-2026-05-11

## Source

- Recording: `work/recordings/checkout-bug-report-2026-05-11.mp4`
- Raw transcript: `work/transcripts/raw/checkout-bug-report-2026-05-11.txt`
- Corrected transcript: `work/transcripts/corrected/checkout-bug-report-2026-05-11.corrected.txt`

## Problem

One or two sentences describing what failed.

## Environment

- App/build:
- Browser/device:
- Branch/commit:
- Relevant account or test fixture:

## Reproduction Steps

1. Open ...
2. Click ...
3. Observe ...

## Expected Behavior

What the speaker expected to happen.

## Actual Behavior

What happened instead, including exact error text if available.

## Evidence

- Timestamp:
- Command:
- Log line:
- Screenshot or recording note:

## Decisions

- Decision:
- Reason:

## Open Questions

- Question:

## Next Actions

- [ ] Owner: Action
```

This step is where the transcript becomes useful to engineers. A transcript can
tell you that someone said, "it failed after I clicked save." A brief should
turn that into a reproducible sequence, a suspected surface area, and the next
action.

## Step 8: Review the brief against the transcript

Before you paste the brief into an issue tracker, run a quick review:

| Check | Why it matters |
| --- | --- |
| Names and product terms are correct | Mistyped names break search and confuse owners. |
| Commands and flags are exact | A single missing flag can make reproduction fail. |
| Expected and actual behavior are separate | Mixing them makes triage slower. |
| Timestamps point to useful moments | Reviewers can jump to evidence quickly. |
| Open questions are explicit | The next person knows what is still unknown. |
| Private details are removed | Transcripts often include secrets, emails, or customer data. |

If you are using the brief as a bug report, include only the relevant excerpt of
the transcript. Store the full transcript where your team keeps internal
artifacts.

## Step 9: Create a repeatable command file

Once the workflow is stable, create a small runner script:

```bash
mkdir -p scripts
cat > scripts/transcribe-recordings.sh <<'SH'
#!/usr/bin/env bash
set -euo pipefail

provider="${1:-openai}"
recordings_dir="${2:-work/recordings}"
raw_dir="${3:-work/transcripts/raw}"

mkdir -p "$raw_dir"

sapat "$recordings_dir" \
  --api "$provider" \
  --language en \
  --quality H \
  --temperature 0 \
  --prompt "Engineering recordings. Preserve commands, file paths, API names, version numbers, log messages, issue IDs, and decisions."

find "$recordings_dir" -maxdepth 1 -name "*.txt" -exec mv {} "$raw_dir"/ \;
SH

chmod +x scripts/transcribe-recordings.sh
```

Run it from the Daytona workspace:

```bash
./scripts/transcribe-recordings.sh openai work/recordings work/transcripts/raw
```

This keeps the workflow teachable. A teammate can open the same Daytona
workspace, add their provider key, drop `.mp4` files into `work/recordings`, and
run the same command.

## Troubleshooting

### `ffmpeg` is not found

Install it inside the workspace:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Then check:

```bash
ffmpeg -version
```

### Sapat cannot find provider credentials

Confirm `.env` is in the Sapat project root and that the variable names match
the provider you selected with `--api`.

```bash
ls -la .env
sapat --help
```

If you use Daytona secrets or environment injection, confirm the variables are
available inside the workspace shell:

```bash
python - <<'PY'
import os
for key in ["OPENAI_API_KEY", "GROQCLOUD_API_KEY", "AZURE_OPENAI_API_KEY"]:
    print(key, "set" if os.getenv(key) else "missing")
PY
```

### Directory mode skips files

Sapat's directory loop processes `.mp4` files. Convert other video formats to
`.mp4` or pass a single file directly.

### The transcript loses technical terms

Rerun with a more specific prompt. Include product names, command names, and the
kind of recording:

```bash
sapat work/recordings/cache-timeout-demo.mp4 \
  --api openai \
  --language en \
  --quality H \
  --temperature 0 \
  --prompt "This is a backend incident follow-up. Preserve Redis, cache key names, HTTP status codes, log messages, function names, and exact commands."
```

### Correction changes meaning

Treat `--correct` as a readability pass, not a source of truth. Keep the raw
transcript and compare the corrected transcript against the recording before
using it in a ticket.

## Where this workflow helps

This pattern works well for:

- QA videos that need to become bug reports.
- Product demos that need to become release notes.
- Incident calls that need to become follow-up tasks.
- User interviews that need to become feature requests.
- Architecture walkthroughs that need to become onboarding notes.

The key is to avoid stopping at "we have a transcript." A transcript is the
input. The developer brief is the artifact that lets another engineer act
without replaying the whole recording.

## Conclusion

Sapat gives you a simple way to turn video into text. Daytona makes that setup
repeatable. Together they are most valuable when you wrap them in a workflow
that respects how engineers actually use recordings: as evidence for decisions,
reproduction steps, support notes, and follow-up work.

By separating recordings, raw transcripts, corrected transcripts, and developer
briefs, you get a clean audit trail and a practical handoff artifact. The next
time a demo or bug report lives only in a recording, you can move it into a
developer-ready format without depending on one person's memory or local setup.
