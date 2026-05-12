---
title: "Build a Searchable Transcript Archive with Sapat"
description: "Use Daytona and Sapat to transcribe recordings, organize outputs, add metadata, and search transcripts from one reproducible workspace."
date: 2026-05-12
author: "Tsai Green"
tags: ["daytona", "sapat", "transcription", "search"]
---

# Build a Searchable Transcript Archive with Sapat

# Introduction

Product teams, developer relations teams, support engineers, and founders collect useful information in recordings every week. Demo calls, user interviews, product reviews, bug walkthroughs, and planning sessions often contain decisions and customer language that never make it into tickets or docs.

The result is a folder of video files that people rarely reopen because the content is hard to scan.

This guide shows how to use [Daytona](https://www.daytona.io/) and [Sapat](https://github.com/nkkko/sapat) to turn those recordings into a small, repeatable [transcript archive](../definitions/20260512_definition_transcript_archive.md).

You will create a Daytona workspace from the Sapat repository, configure one transcription provider, generate transcript sidecar files, move the results into a searchable archive, and add metadata that makes future retrieval easier.

The workflow is intentionally lightweight. It uses Sapat for transcription, standard folders for organization, `ripgrep` for fast search, and a CSV manifest for metadata. You can later connect the same archive to SQLite, embeddings, a documentation site, or an internal knowledge base.

## TL;DR

- Create a Daytona workspace from the Sapat repository so the transcription workflow is reproducible.
- Configure OpenAI, Groq, or Azure OpenAI credentials in a local `.env` file.
- Run Sapat against a single `.mp4` file or a directory of `.mp4` files.
- Store transcript text, source metadata, and review notes in a predictable archive layout.
- Use `ripgrep` searches and a simple manifest to find customer quotes, technical decisions, bugs, and follow-up tasks.

## Prerequisites

You need the following before starting:

- Daytona installed and connected to a target environment.
- Git access to create a workspace from a public repository.
- Python 3.6 or newer inside the workspace.
- `ffmpeg` available in the workspace path.
- One supported transcription provider: OpenAI, Groq, or Azure OpenAI.
- A small set of `.mp4` recordings for testing.

Sapat converts video to MP3 before transcription, then writes a `.txt` transcript beside the input video. When you pass a directory, the current CLI processes `.mp4` files in that directory.

![Workflow diagram for a searchable Sapat transcript archive](assets/20260512_searchable_transcript_archive_workflow.svg)

## Step 1: Create a Daytona Workspace for Sapat

Start by creating a Daytona workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Open the workspace in your preferred IDE. The command above gives you a repeatable environment that can be recreated later by another teammate. That matters for transcription workflows because provider keys, Python dependencies, and command history can otherwise drift across machines.

Inside the workspace, verify that the source tree is available:

```bash
pwd
ls
```

You should see files such as `pyproject.toml`, `README.md`, and the `src` directory.

Install Sapat in editable mode so the `sapat` CLI is available:

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

Then confirm the CLI is registered:

```bash
sapat --help
```

You should see options for `--language`, `--prompt`, `--temperature`, `--quality`, `--correct`, and the required `--api` provider flag.

## Step 2: Check FFmpeg

Sapat relies on `ffmpeg` to convert input videos into temporary MP3 files. Check it before running a transcription job:

```bash
ffmpeg -version
```

If the command is unavailable, install `ffmpeg` in the workspace image or target environment before continuing. On a Debian-based workspace, this is usually enough:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Run the version command again after installation. A missing `ffmpeg` binary is one of the fastest ways for a transcription run to fail before it reaches the provider API.

## Step 3: Configure a Provider

Create a `.env` file in the Sapat workspace root. Choose one provider for the first run so the workflow stays easy to debug.

For OpenAI:

```bash
cat > .env <<'EOF'
OPENAI_API_KEY=replace_with_your_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
EOF
```

For Groq:

```bash
cat > .env <<'EOF'
GROQCLOUD_API_KEY=replace_with_your_key
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
EOF
```

For Azure OpenAI, set the Azure endpoint, API version, and deployment names documented in the Sapat README.

Keep `.env` out of Git. It contains credentials and should stay local to the workspace. If you need to share setup instructions, create a `.env.example` with placeholder values.

## Step 4: Create an Archive Layout

Now create a small folder structure for recordings and transcript outputs:

```bash
mkdir -p transcript_archive/incoming
mkdir -p transcript_archive/transcripts
mkdir -p transcript_archive/metadata
mkdir -p transcript_archive/notes
```

Use `incoming` for source `.mp4` files, `transcripts` for reviewed text, `metadata` for CSV or JSON indexes, and `notes` for summaries or handoff documents.

Copy a few short recordings into `incoming`:

```bash
cp ~/Downloads/customer_interview_001.mp4 transcript_archive/incoming/
cp ~/Downloads/product_demo_002.mp4 transcript_archive/incoming/
```

Use descriptive filenames before transcription. A filename such as `customer_interview_001.mp4` is much easier to search and audit than `zoom_0.mp4`. Include a date when the archive will contain many similar recordings:

```text
2026-05-12_customer_interview_onboarding.mp4
2026-05-12_demo_search_filters.mp4
2026-05-12_bug_report_import_failure.mp4
```

## Step 5: Run Sapat on One File

Start with one file before processing a full directory. This makes provider configuration problems easier to isolate:

```bash
sapat transcript_archive/incoming/2026-05-12_customer_interview_onboarding.mp4 \
  --api openai \
  --quality M \
  --language en \
  --prompt "Product names include Daytona and Sapat. The recording is a customer interview about developer workspaces." \
  --temperature 0.3
```

Sapat will:

1. Convert the `.mp4` to a temporary `.mp3` file.
2. Send the audio to the selected transcription API.
3. Save the transcript as a `.txt` file beside the source video.
4. Remove the temporary `.mp3` file after the transcript is written.

After the command finishes, list the directory:

```bash
ls transcript_archive/incoming
```

You should now see a matching `.txt` file, for example:

```text
2026-05-12_customer_interview_onboarding.mp4
2026-05-12_customer_interview_onboarding.txt
```

Open the transcript and scan the first few paragraphs:

```bash
sed -n '1,80p' transcript_archive/incoming/2026-05-12_customer_interview_onboarding.txt
```

If product names or speaker names are frequently misspelled, update the transcription prompt and rerun the test before processing more files.

## Step 6: Run a Directory Job

Once one file works, run Sapat against the full `incoming` directory:

```bash
sapat transcript_archive/incoming \
  --api openai \
  --quality M \
  --language en \
  --prompt "These recordings discuss developer environments, Daytona workspaces, and AI transcription workflows." \
  --temperature 0.3
```

The CLI processes `.mp4` files in that directory. For other video formats, convert them to `.mp4` first or run them one by one after checking the current Sapat behavior.

If you want Sapat to apply a correction pass after transcription, add `--correct`:

```bash
sapat transcript_archive/incoming \
  --api openai \
  --quality M \
  --language en \
  --prompt "Use consistent spelling for Daytona, Sapat, Groq, and OpenAI." \
  --temperature 0.3 \
  --correct
```

Use the correction flag when transcripts need punctuation and spelling cleanup. Review the output afterward, especially if the recording contains code snippets, acronyms, customer names, or compliance-sensitive language.

## Step 7: Move Reviewed Text into the Archive

After the transcripts are generated, copy the text files into the reviewed transcript folder:

```bash
cp transcript_archive/incoming/*.txt transcript_archive/transcripts/
```

Then create a manifest:

```bash
cat > transcript_archive/metadata/manifest.csv <<'EOF'
recording_id,source_file,transcript_file,provider,language,quality,review_status,notes
customer_interview_001,2026-05-12_customer_interview_onboarding.mp4,2026-05-12_customer_interview_onboarding.txt,openai,en,M,needs_review,"Check names and onboarding quote"
product_demo_002,2026-05-12_demo_search_filters.mp4,2026-05-12_demo_search_filters.txt,openai,en,M,needs_review,"Extract search UX feedback"
bug_report_003,2026-05-12_bug_report_import_failure.mp4,2026-05-12_bug_report_import_failure.txt,openai,en,M,needs_review,"Turn steps into issue"
EOF
```

The manifest gives you a place to track provider settings, review state, and downstream use. It also keeps the archive useful when transcripts are copied into another system later.

If multiple people review transcripts, add columns such as `reviewer`, `reviewed_at`, `sensitive_content`, and `publishable_quote`.

## Step 8: Search the Archive

Install `ripgrep` if it is missing:

```bash
rg --version
```

Search for phrases across the reviewed transcript folder:

```bash
rg -n -i "onboarding|setup|workspace" transcript_archive/transcripts
```

Search for potential quotes about pain points:

```bash
rg -n -i "confusing|slow|blocked|manual|hard to" transcript_archive/transcripts
```

Search for action items:

```bash
rg -n -i "follow up|todo|we should|next step|bug" transcript_archive/transcripts
```

The `-n` flag prints line numbers, which makes it easier to copy a quote into a ticket or note. The `-i` flag makes the search case-insensitive.

You can also search the manifest to filter by review state:

```bash
rg -n "needs_review" transcript_archive/metadata/manifest.csv
```

This gives you a practical archive before introducing a database. When the folder grows, import `manifest.csv` into SQLite and keep `ripgrep` for quick text scans.

## Step 9: Add Review Notes

Create one short note per transcript after review:

```bash
cat > transcript_archive/notes/customer_interview_001.md <<'EOF'
# Customer Interview 001

## Useful Quotes

- "The first workspace setup is where I lose the most time."

## Decisions

- Add onboarding examples for common provider configuration.

## Follow-up

- Confirm whether the customer uses GitHub or GitLab as the default provider.
EOF
```

Keep notes separate from raw transcripts. Raw transcripts preserve the source. Notes capture interpretation, follow-up tasks, and the parts your team can act on.

## Step 10: Confirm the Archive Works

Run these checks before sharing the archive:

```bash
find transcript_archive/incoming -name "*.mp4" | wc -l
find transcript_archive/transcripts -name "*.txt" | wc -l
rg -n -i "daytona|sapat|workspace" transcript_archive/transcripts
head -n 5 transcript_archive/metadata/manifest.csv
```

The count of reviewed transcripts should match the recordings you intended to process. The search command should return lines from real transcript files. The manifest should have one row per recording.

Do a manual spot check as well. Pick one transcript, compare two or three passages against the original recording, and mark the `review_status` column only after the text is accurate enough for the archive purpose.

## Common Issues and Troubleshooting

**Problem:** `sapat: command not found`

**Solution:** Run `python -m pip install -e .` from the Sapat repository root, then try `sapat --help` again.

**Problem:** `ffmpeg` fails or is missing.

**Solution:** Install `ffmpeg` in the workspace and confirm `ffmpeg -version` works before running Sapat. Sapat needs it to create the temporary MP3 file.

**Problem:** The provider returns an authentication error.

**Solution:** Check `.env` variable names, confirm the key is valid, and verify the selected `--api` value matches the provider settings you added.

**Problem:** Directory mode does not pick up a recording.

**Solution:** Confirm the file uses the `.mp4` extension. For a mixed folder, convert other formats first or process them individually after checking Sapat support.

**Problem:** Names and technical terms are misspelled.

**Solution:** Add the expected product names, speaker names, acronyms, and domain terms to the transcription `--prompt`. For cleaner punctuation, test `--correct` on a short sample and review the result.

**Problem:** The archive has transcripts, but search results are noisy.

**Solution:** Use consistent filenames, add metadata columns, and write short review notes. Search works best when the raw text, manifest, and notes are kept together.

## Conclusion

You now have a reproducible Sapat transcription workflow inside Daytona and a simple transcript archive that can be searched from the command line. The workflow starts with raw `.mp4` recordings, creates Sapat `.txt` sidecars, and moves reviewed transcripts into a stable folder.

It also adds metadata for future reuse.

This structure is intentionally small enough to run in a single workspace. It also leaves room to grow. You can add SQLite indexing, embeddings, speaker labels, approval workflows, or an internal documentation site when the archive becomes a regular part of your team process.

## References

- [Daytona Documentation](https://www.daytona.io/docs/)
- [Sapat GitHub Repository](https://github.com/nkkko/sapat)
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [ripgrep GitHub Repository](https://github.com/BurntSushi/ripgrep)
