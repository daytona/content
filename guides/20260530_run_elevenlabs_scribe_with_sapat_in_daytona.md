---
title: 'Run ElevenLabs Scribe With Sapat in Daytona'
description:
  'Build a reproducible Daytona workspace for Sapat transcription with the
  ElevenLabs Scribe speech-to-text API.'
date: 2026-05-30
author: 'Lucas Chinook'
tags: ['AI', 'transcription', 'python', 'daytona']
---

# Run ElevenLabs Scribe With Sapat in Daytona

Product teams often have recordings that should become searchable notes,
support summaries, captions, or implementation briefs. The hard part is not
only sending audio to a speech-to-text API. The hard part is making the workflow
repeatable, keeping credentials out of Git, and giving reviewers enough context
to trust the transcript.

This guide shows how to run Sapat with ElevenLabs Scribe inside a Daytona
workspace. Sapat handles media conversion and provider routing, while
ElevenLabs Scribe turns the audio into text. Daytona keeps the setup portable so
another engineer can open the same repository, install the same dependencies,
and reproduce the run without rebuilding a laptop environment from memory.

The workflow uses [speech-to-text quality controls](../definitions/20260530_definition_speech_to_text_quality_controls.md)
such as explicit language selection, model choice, local validation, and a
review pass before the transcript is used downstream.

![Sapat ElevenLabs workflow](./assets/20260530_run_elevenlabs_scribe_with_sapat_in_daytona_workflow.svg)

## TL;DR

- Use Daytona to create a clean Python workspace for Sapat.
- Install Sapat from the current provider-registry branch or upstream after the
  ElevenLabs provider is available there.
- Store `ELEVENLABS_API_KEY` in a local `.env` file that never gets committed.
- Run Sapat with `--provider elevenlabs` and the `scribe_v2` model.
- Review the transcript locally before sending it into documentation, search,
  support, or product analytics workflows.

## Prerequisites

You need:

- A Daytona account and workspace access.
- Python 3.11 or newer in the workspace.
- `ffmpeg`, because Sapat converts video and audio before transcription.
- A Sapat checkout that includes the `elevenlabs` provider.
- An ElevenLabs API key stored outside the repository.

ElevenLabs documents Scribe v2 as its current speech-to-text model and exposes
speech-to-text through a multipart `POST` request to the
`/v1/speech-to-text` endpoint. The Sapat provider follows that direct upload
flow and maps the returned text into Sapat's shared transcript result.

## Step 1: Create a Daytona Workspace

Create a small repository for the transcription workflow. Keep it separate from
the repository that stores finished transcripts so raw recordings, review
notes, and API credentials do not drift into the wrong place.

```bash
mkdir sapat-elevenlabs-daytona
cd sapat-elevenlabs-daytona
git init
```

Add a `.gitignore` that blocks local secrets and media files:

```bash
cat > .gitignore <<'EOF'
.env
.venv/
input/
output/
*.mp3
*.mp4
*.wav
*.m4a
*.txt
EOF
```

Create a Daytona workspace from the repository. After the workspace opens, run
the rest of the guide in the Daytona terminal.

## Step 2: Install Sapat and FFmpeg

Start with system packages, then create a Python virtual environment:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg

python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
```

Install Sapat from the branch or release that contains the `elevenlabs`
provider:

```bash
python -m pip install "git+https://github.com/nibzard/sapat.git"
```

If you are validating a pull request branch before it is merged, install that
branch instead:

```bash
python -m pip install "git+https://github.com/nibzard/sapat.git@main"
```

Confirm that the CLI is available:

```bash
sapat --help
```

The provider list is dynamic. The `elevenlabs` option is available when the
provider exists in the installed Sapat package and the required environment
variable is present.

## Step 3: Configure ElevenLabs Without Leaking Secrets

Create a local `.env` file in the workspace:

```bash
cat > .env <<'EOF'
ELEVENLABS_API_KEY=replace-with-your-key
EOF
```

Load the variable into the current shell:

```bash
set -a
. ./.env
set +a
```

Do not paste a real API key into documentation, GitHub comments, screenshots,
or support tickets. Keep the `.env` file local to the Daytona workspace or use
your team's secret manager if the workflow becomes shared infrastructure.

## Step 4: Add a Test Recording

Create an input folder and copy in a short recording:

```bash
mkdir -p input output
```

For a first run, use a short product demo or meeting sample. A one-minute file
is easier to inspect than a two-hour workshop. The file can be video or audio;
Sapat uses FFmpeg to convert it before the provider call.

```bash
ls -lh input/
```

Use filenames that describe the content without exposing private customer
information. For example, `product-demo-2026-05.mp4` is safer than a filename
that contains a client name or contract identifier.

## Step 5: Run Sapat With ElevenLabs Scribe

Run Sapat against one recording:

```bash
sapat input/product-demo-2026-05.mp4 \
  --provider elevenlabs \
  --model scribe_v2 \
  --language en \
  --quality high
```

Sapat converts the source media, sends the converted audio to the ElevenLabs
speech-to-text endpoint, and writes a transcript next to the processed file.
The ElevenLabs provider sends the selected model as `model_id`, so the model
flag should use `scribe_v2` unless you have a reason to test a different Scribe
model.

If you process recordings with domain-specific terms, keep a reviewer checklist
next to the run:

```markdown
# Transcript Review Checklist

- Product and feature names are spelled correctly.
- Speaker turns are readable enough for the intended use.
- Private customer details have been removed before sharing.
- Low-confidence sections are marked for manual review.
- Final transcript is stored in the approved destination.
```

This checklist is intentionally outside the API request. It keeps the first
workflow simple and makes human review visible.

## Step 6: Batch a Small Folder

After the first transcript looks good, test a small batch:

```bash
for file in input/*.mp4; do
  sapat "$file" \
    --provider elevenlabs \
    --model scribe_v2 \
    --language en \
    --quality high
done
```

Start with two or three recordings. That makes it easy to notice if a bad
filename, unsupported codec, or missing environment variable affects the batch.
Once the pattern is stable, move the loop into a script and add logging for
file name, duration, output path, and review status.

## Step 7: Validate the Provider Path

The safest way to validate a transcription provider is to combine local tests
with one small real run.

For local validation, run the Sapat provider tests that cover ElevenLabs:

```bash
python -m pytest tests/providers/test_group_a.py -k elevenlabs -q
```

Those tests should verify that Sapat sends the expected API key header, posts to
the ElevenLabs speech-to-text endpoint, includes the uploaded file, maps
`scribe_v2` to `model_id`, and raises a useful error when the API call fails.

For a real smoke test, use a short non-sensitive recording. Read the transcript
and compare it to the audio. The goal is not to prove every possible accent or
recording condition. The goal is to prove that your Daytona workspace, Sapat
installation, secret loading, media conversion, and ElevenLabs request path all
work together.

## Common Issues and Troubleshooting

**Problem:** `elevenlabs` does not show up as a provider.

**Solution:** Confirm that the installed Sapat version includes
`sapat.providers.elevenlabs` and that `ELEVENLABS_API_KEY` is loaded in the
same shell where you run Sapat.

**Problem:** The provider returns an authentication error.

**Solution:** Regenerate the key in ElevenLabs, update `.env`, reload it with
`set -a; . ./.env; set +a`, and run the command again. Do not print the key in
logs while debugging.

**Problem:** The transcript misses product names or acronyms.

**Solution:** Add a human review step and keep a shared glossary near the
workflow. Use a short pilot recording to check terminology before processing a
large folder.

**Problem:** Long files are slow to process.

**Solution:** Test shorter clips first. If your team needs large-scale
transcription, split long recordings by session or chapter so failures are
smaller and easier to retry.

## Conclusion

You now have a Daytona workflow that installs Sapat, loads the ElevenLabs API
key safely, runs the Scribe speech-to-text model, and keeps transcript review in
the same reproducible environment. That setup is useful for product demos,
support calls, training recordings, and research interviews where the transcript
needs to be reviewed before it becomes part of a larger system.

The main habit is simple: treat transcription as a repeatable development
workflow, not a one-off upload. Daytona gives the team the same workspace,
Sapat keeps provider routing consistent, and ElevenLabs Scribe handles the
speech-to-text conversion.

## References

- [ElevenLabs speech-to-text documentation](https://elevenlabs.io/docs/capabilities/speech-to-text)
- [ElevenLabs create transcript API reference](https://elevenlabs.io/docs/api-reference/speech-to-text/convert)
- [ElevenLabs models documentation](https://elevenlabs.io/docs/models/)
- [Sapat repository](https://github.com/nibzard/sapat)
