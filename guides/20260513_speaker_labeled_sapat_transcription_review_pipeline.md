---
title: "Build a Speaker-Labeled Sapat Transcription Review Pipeline in Daytona"
description: "Use Sapat, Daytona, and a structured review packet to turn raw recordings into speaker-labeled transcripts that are ready for AI workflows."
date: 2026-05-13
author: "Berqia Mouad"
tags: ["Daytona", "Sapat", "AI Transcription", "Speaker Labels", "Python"]
---

# Build a Speaker-Labeled Sapat Transcription Review Pipeline in Daytona

AI transcription is useful only when the output can be trusted by the next
workflow. A raw transcript might be enough for a personal note, but an AI
engineer usually needs more structure: who said what, which terms were
corrected, which sections still need review, and which transcript should be fed
into a summary, support ticket, knowledge base, or retrieval pipeline.

This guide shows how to build that review workflow in a reproducible
[Daytona workspace](/definitions/20240819_definition_daytona%20workspace.md)
with [Sapat](https://github.com/nkkko/sapat), a Python transcription tool that
uses ffmpeg plus OpenAI, Groq, or Azure OpenAI transcription APIs. Sapat handles
the repeatable conversion and transcription step. The pipeline around it adds a
speaker-labeled review packet, quality checks, and final artifacts that are much
easier to reuse in downstream AI systems.

Sapat does not perform diarization or automatic speaker separation today. That
is important. The workflow below treats speaker labels as a review layer that is
added after transcription, not as something the tool magically infers. This
makes the output more honest and easier to audit.

![Speaker-labeled Sapat transcription review pipeline](../assets/20260513_speaker_labeled_sapat_transcription_review_pipeline_img1.png)

## TL;DR

- Create a Daytona workspace from the Sapat repository.
- Configure one transcription provider: OpenAI, Groq, or Azure OpenAI.
- Store raw recordings, transcript drafts, review packets, and final transcripts
  in separate folders.
- Run Sapat on one file first, then process a directory of `.mp4` files.
- Add speaker labels and segment review notes in a Markdown packet.
- Promote only reviewed transcripts into the final folder for downstream AI use.

## Prerequisites

You need the following before starting:

- A Daytona installation and access to create workspaces.
- Python 3.6 or later, which is the minimum declared by Sapat.
- ffmpeg installed in the workspace, because Sapat converts video input to MP3
  before sending audio to a provider.
- API access for at least one supported transcription provider:
  OpenAI, Groq, or Azure OpenAI.
- One or more `.mp4` recordings to transcribe.

Keep API keys in local environment files or workspace secrets. Do not commit
`.env`, transcripts containing private data, or customer recordings to a public
repository.

## Understand What Sapat Does

Before building a review workflow, it helps to understand Sapat's current
behavior.

Sapat accepts either a single input path or a directory. If the path is a file,
it processes that file. If the path is a directory, it processes the `.mp4`
files in that directory.

For each file, Sapat:

- converts the video file to an MP3 file with ffmpeg;
- sends the MP3 to OpenAI, Groq, or Azure OpenAI based on the required `--api`
  option;
- passes optional `--language`, `--prompt`, `--temperature`, and `--quality`
  settings to the transcription step;
- optionally runs a correction pass with `--correct`;
- writes a `.txt` transcript next to the original video file;
- removes the temporary MP3 file after transcription.

That output is useful, but it is still a draft. It has no segment metadata, no
review status, no explicit speaker map, and no record of what changed during
human review. The rest of this guide adds those missing pieces without changing
Sapat itself.

## Create the Daytona Workspace

Start from the Sapat repository so your commands are reproducible.

```bash
daytona create https://github.com/nkkko/sapat --code
```

Inside the workspace terminal, create a virtual environment and install the
project in editable mode:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Check that the command is available:

```bash
sapat --help
```

Then verify ffmpeg:

```bash
ffmpeg -version
```

If ffmpeg is missing, install it through the package manager available in your
workspace image before running the transcription step.

## Configure Provider Credentials

Create a `.env` file in the workspace root. Add only the provider you plan to
use for the first smoke test.

For OpenAI:

```bash
OPENAI_API_KEY=replace_me
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq:

```bash
GROQCLOUD_API_KEY=replace_me
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI:

```bash
AZURE_OPENAI_API_KEY=replace_me
AZURE_OPENAI_ENDPOINT=https://your-deployment.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
```

Sapat uses `python-dotenv`, so the provider classes can read these values from
the local environment file when the command runs.

## Create a Review-Friendly Folder Layout

Put raw recordings and transcript review artifacts in separate folders. This
keeps generated drafts away from final, reviewed content.

```bash
mkdir -p recordings/raw
mkdir -p transcripts/draft
mkdir -p transcripts/review
mkdir -p transcripts/final
mkdir -p transcripts/manifests
```

Use this structure:

```text
recordings/raw/
  customer_interview_001.mp4
  product_demo_001.mp4

transcripts/draft/
  customer_interview_001.raw.txt

transcripts/review/
  customer_interview_001.review.md

transcripts/final/
  customer_interview_001.final.md

transcripts/manifests/
  review_manifest.csv
```

Now create a small manifest. This gives every recording a stable ID and a place
to record speaker assumptions before review starts.

```bash
cat > transcripts/manifests/review_manifest.csv <<'CSV'
recording_id,input_file,provider,language,expected_speakers,review_owner,status
customer_interview_001,recordings/raw/customer_interview_001.mp4,groq,en,"Interviewer; Customer",unassigned,draft
product_demo_001,recordings/raw/product_demo_001.mp4,groq,en,"Engineer; PM",unassigned,draft
CSV
```

The `expected_speakers` column is not used by Sapat directly. It is a review
hint for the person who will label the transcript after the draft is generated.

## Run a Single-File Smoke Test

Always test one recording before running a full directory. This confirms that
ffmpeg, credentials, and provider configuration work.

```bash
sapat recordings/raw/customer_interview_001.mp4 \
  --api groq \
  --quality H \
  --language en \
  --prompt "Product names: Daytona, Sapat. Preserve technical terms." \
  --temperature 0.1
```

Sapat writes `recordings/raw/customer_interview_001.txt`. Move it into the draft
folder and preserve the original recording name.

```bash
mv recordings/raw/customer_interview_001.txt \
  transcripts/draft/customer_interview_001.raw.txt
```

Use `--correct` only after you understand the baseline output. The correction
pass can help with punctuation and product spelling, but it should not replace
review. Keep the raw draft if the transcript will be used for analysis,
compliance, user research, or customer-facing summaries.

## Process a Batch of Recordings

After the smoke test succeeds, process the rest of the `.mp4` files in the raw
recordings directory.

```bash
sapat recordings/raw \
  --api groq \
  --quality M \
  --language en \
  --prompt "Preserve product names and technical terms." \
  --temperature 0.1
```

Move the generated `.txt` files into the draft folder:

```bash
for file in recordings/raw/*.txt; do
  base="$(basename "$file" .txt)"
  mv "$file" "transcripts/draft/${base}.raw.txt"
done
```

Use `--quality H` for recordings with music, room noise, or multiple speakers.
Use `--quality M` for clear meeting recordings where speed and file size matter
more than preserving stereo detail.

## Build a Speaker-Labeled Review Packet

Create one review packet per recording. The packet combines the raw transcript,
a speaker map, a segment table, and acceptance checks.

````bash
cat > transcripts/review/customer_interview_001.review.md <<'MD'
# customer_interview_001 Review Packet

## Source

- Recording: `recordings/raw/customer_interview_001.mp4`
- Draft transcript: `transcripts/draft/customer_interview_001.raw.txt`
- Provider: Groq
- Language: en
- Sapat command:

```bash
sapat recordings/raw/customer_interview_001.mp4 \
  --api groq \
  --quality H \
  --language en \
  --prompt "Product names: Daytona, Sapat. Preserve technical terms." \
  --temperature 0.1
```

## Speaker Map

| Label | Role | Notes |
| --- | --- | --- |
| SPEAKER_1 | Interviewer | Asks workflow and tooling questions |
| SPEAKER_2 | Customer | Describes current transcription process |

## Segment Review

| Time Range | Speaker | Reviewed Transcript | Action |
| --- | --- | --- | --- |
| 00:00-00:45 | SPEAKER_1 |  | Add transcript segment |
| 00:45-02:10 | SPEAKER_2 |  | Add transcript segment |

## Terms to Verify

- Daytona
- Sapat
- ffmpeg
- Groq
- Azure OpenAI

## Acceptance Checklist

- [ ] Speaker labels are consistent from start to finish.
- [ ] Product and company names are spelled correctly.
- [ ] Unclear words are marked with `[inaudible]` instead of guessed.
- [ ] Transcript meaning matches the recording.
- [ ] Final transcript removes private notes that should not leave the workspace.
MD
````

The segment table is intentionally manual. Most AI transcription errors happen
around speaker turns, overlapping speech, names, numbers, and domain-specific
terms. A structured review packet keeps those decisions visible.

## Add Speaker Labels Without Pretending They Are Automatic

Open the raw transcript and the recording side by side. Copy transcript chunks
into the review packet, then add speaker labels based on the audio.

Use neutral labels if you cannot safely identify real names:

```text
SPEAKER_1: Could you walk me through how recordings are handled today?

SPEAKER_2: We upload customer calls, wait for a transcript, then manually clean
up product names before adding summaries to our support workspace.
```

When the recording includes sensitive customer data, avoid adding unnecessary
personal information. Speaker labels such as `INTERVIEWER`, `CUSTOMER`,
`ENGINEER`, or `SUPPORT_AGENT` are often enough for downstream AI workflows.

Mark uncertainty directly:

```text
SPEAKER_2: The export goes into [inaudible] before the support team reviews it.
```

That is better than inventing words. A later reviewer can search for every
`[inaudible]` marker and decide whether another listening pass is needed.

## Promote a Reviewed Transcript

Once the packet passes the checklist, create a final transcript with only the
stable information needed downstream.

```bash
cat > transcripts/final/customer_interview_001.final.md <<'MD'
# customer_interview_001 Final Transcript

## Metadata

- Source: `recordings/raw/customer_interview_001.mp4`
- Provider: Groq
- Reviewed: yes
- Speaker labels: role based

## Transcript

SPEAKER_1: Could you walk me through how recordings are handled today?

SPEAKER_2: We upload customer calls, wait for a transcript, then manually clean
up product names before adding summaries to our support workspace.
MD
```

The final file should be boring: reviewed transcript, useful metadata, and no
draft notes that could confuse the next workflow.

## Choose the Right Provider for Each Review Job

Use one provider first. Add another provider only when you have a reason to
compare output quality, cost, latency, or language support.

| Provider | Sapat option | Good fit | Review note |
| --- | --- | --- | --- |
| OpenAI | `--api openai` | General-purpose transcription and correction workflows | Keep the raw draft before using `--correct` |
| Groq | `--api groq` | Fast iteration on internal recordings | Good for quick batch review loops |
| Azure OpenAI | `--api azure` | Enterprise environments already using Azure deployments | Verify deployment names and API versions first |

Provider selection does not remove the need for review. It changes the cost,
speed, and operational setup of the draft transcript step.

## Quality Checklist for AI-Ready Transcripts

Before sending a final transcript into another AI system, check the output
against this list:

- Every speaker turn has a label.
- Labels are role based unless real names are required and approved.
- Unclear audio is marked explicitly.
- Product names, APIs, commands, and acronyms are verified.
- The transcript does not include API keys, private URLs, or internal secrets.
- The final transcript has a short metadata block.
- Draft files are not treated as reviewed source material.

This matters for retrieval and summarization. If a transcript says the wrong
speaker approved a decision, the error can spread into action items, tickets,
customer notes, and model-generated summaries.

## Use the Final Transcript in an AI Workflow

Once the transcript is reviewed, you can safely feed it into the next stage. For
example, create a compact briefing prompt:

```bash
cat > transcripts/final/customer_interview_001.summary_prompt.md <<'MD'
Summarize this reviewed transcript for an engineering team.

Return:
- customer pain points
- product terms mentioned
- requested follow-ups
- open questions
- quotes worth preserving

Use the speaker labels exactly as written. Do not infer names.
MD
```

Then combine the prompt and transcript in the tool of your choice. The important
part is that downstream AI sees a reviewed transcript, not an unverified draft.

## Troubleshooting

**ffmpeg is missing.**
Run `ffmpeg -version`. If the command fails, install ffmpeg in the Daytona
workspace before running Sapat.

**No files are processed in directory mode.**
Sapat currently scans for `.mp4` files. Confirm your recordings use the `.mp4`
extension or run Sapat on a single file path.

**The provider rejects the request.**
Check that the required environment variables are present for the selected
provider. OpenAI, Groq, and Azure OpenAI use different variable names.

**The transcript has no speaker labels.**
That is expected. Sapat transcribes audio. The speaker-labeled review packet is
the additional workflow layer.

**The correction pass changes meaning.**
Keep the raw draft and compare it with the corrected version. Use `--correct`
for spelling and punctuation cleanup, not as a substitute for human review.

## Conclusion

Sapat gives you a practical transcription command: convert video with ffmpeg,
send audio to a provider, and write a transcript file. Daytona gives you a
repeatable workspace for running that command without rebuilding your setup for
each batch.

The speaker-labeled review layer is what makes the output useful for AI
engineering work. It turns a draft transcript into a traceable artifact with
speaker roles, review notes, uncertainty markers, and final files that can be
trusted by summarizers, support workflows, knowledge bases, and retrieval
pipelines.
