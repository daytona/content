---
title: 'Run Groq Whisper With Sapat in Daytona'
description:
  'Build a reproducible Daytona workspace for fast Sapat transcription with
  Groq Whisper speech-to-text models.'
date: 2026-05-30
author: 'Lucas Chinook'
tags: ['AI', 'transcription', 'python', 'daytona']
---

# Run Groq Whisper With Sapat in Daytona

Fast transcription is most useful when the rest of the workflow is also
repeatable. A product demo, customer interview, podcast draft, or research call
can move quickly from recording to transcript, but only if the environment,
model, API key handling, and review process are clear enough for another
engineer to reproduce.

This guide shows how to run Sapat with Groq Whisper inside a Daytona workspace.
Sapat handles local media conversion and provider routing. Groq provides an
OpenAI-compatible speech-to-text endpoint for Whisper models. Daytona keeps the
setup isolated so the same commands can be rerun in a clean cloud development
environment instead of depending on one laptop.

The workflow is a practical example of
[low-latency transcription](../definitions/20260530_definition_low_latency_transcription.md):
you optimize for fast transcript turnaround while still keeping secrets out of
Git and requiring a local review pass before the output is shared.

![Sapat Groq workflow](./assets/20260530_run_groq_whisper_with_sapat_in_daytona_workflow.svg)

## TL;DR

- Create a Daytona workspace for a small Sapat transcription project.
- Install Sapat and `ffmpeg`.
- Store `GROQ_API_KEY` in `.env`, not in Git.
- Run Sapat with `--provider groq` and `--model whisper-large-v3`.
- Review names, acronyms, and sensitive details before using the transcript.

## Prerequisites

You need:

- A Daytona account and workspace access.
- Python 3.11 or newer.
- `ffmpeg`, because Sapat converts source media before provider upload.
- A Sapat version that includes the `groq` provider.
- A Groq API key stored outside source control.

Groq documents two speech-to-text endpoints: transcriptions for converting
audio to text, and translations for translating audio to English. The Sapat
Groq provider uses the transcription endpoint at
`https://api.groq.com/openai/v1/audio/transcriptions`, sends the audio file as
multipart form data, and returns the `text` field from Groq's JSON response.

## Step 1: Create the Project Repository

Create a small repository for the transcription workflow:

```bash
mkdir sapat-groq-daytona
cd sapat-groq-daytona
git init
```

Add a `.gitignore` before copying in any recordings:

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

Push the repository and open it in Daytona. Keeping the workflow in its own
repository makes it easier to share the setup without accidentally committing
raw recordings, transcripts, or provider credentials.

## Step 2: Install Sapat in Daytona

In the Daytona terminal, install system and Python dependencies:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg

python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "git+https://github.com/nibzard/sapat.git"
```

Confirm that Sapat is available:

```bash
sapat --help
```

Sapat discovers providers dynamically. The `groq` provider appears when the
installed package contains `sapat.providers.groq` and `GROQ_API_KEY` is loaded
in the current shell.

## Step 3: Load the Groq API Key Safely

Create a local `.env` file:

```bash
cat > .env <<'EOF'
GROQ_API_KEY=replace-with-your-key
EOF
```

Load the key into the terminal session:

```bash
set -a
. ./.env
set +a
```

Never paste a real API key into a pull request, screenshot, transcript, demo
video, or shared issue comment. If you need to debug authentication, print only
whether the variable is present:

```bash
test -n "$GROQ_API_KEY" && echo "Groq key loaded"
```

## Step 4: Prepare a Short Smoke-Test Recording

Start with a short recording before you process a full folder:

```bash
mkdir -p input output
ls -lh input/
```

Use a file that is safe to send to a third-party transcription provider. A
one-minute product demo, internal training clip, or synthetic test recording is
better than a private customer call for the first run.

If your source is a video file, Sapat will use FFmpeg to convert it to the
provider's preferred audio format before upload. The Groq provider prefers MP3,
which keeps upload size predictable for quick transcription checks.

## Step 5: Run Groq Whisper Through Sapat

Run Sapat with Groq:

```bash
sapat input/product-demo.mp4 \
  --provider groq \
  --model whisper-large-v3 \
  --language en \
  --transcription-prompt "Product names: Daytona, Sapat, Groq" \
  --quality high
```

The provider sends:

- `model`, such as `whisper-large-v3` or `whisper-large-v3-turbo`
- `response_format=json`
- `language`, such as `en`
- an optional prompt to guide spelling and style
- the converted audio file

Use `whisper-large-v3` when accuracy matters most. Try
`whisper-large-v3-turbo` when speed is more important and the audio is easy to
understand. Keep the first test small so you can compare the transcript to the
audio directly.

## Step 6: Review the Transcript

Fast output still needs review. Create a short checklist next to the run:

```markdown
# Groq Transcript Review

- Product names and acronyms are spelled correctly.
- Speaker names are removed or approved for sharing.
- Private customer details are redacted.
- Low-confidence sections are marked for manual follow-up.
- Final transcript is copied only to the approved destination.
```

The prompt can help with product terms, but it should not contain private
meeting notes. Put review decisions in your local project documentation instead
of sending sensitive context to the provider.

## Step 7: Process a Small Batch

After the smoke test passes, process a small folder:

```bash
for file in input/*.mp4; do
  sapat "$file" \
    --provider groq \
    --model whisper-large-v3 \
    --language en \
    --quality high
done
```

Start with two or three files. Record the source filename, model, reviewer, and
final output path in a local run log. If the workflow becomes part of a regular
process, move the loop into a script and add retry handling around individual
files rather than restarting the whole batch.

## Step 8: Validate the Provider Path

Use a combination of local tests and one real smoke test:

```bash
python -m pytest tests/test_registry.py -k groq -q
python -m compileall sapat/providers/groq.py
```

The registry test confirms that Sapat can discover the provider when the
required environment variable exists. The compile check catches syntax issues
before a reviewer spends time on the guide. A short real recording then proves
that the Daytona workspace, `ffmpeg`, Sapat, the Groq API key, and the provider
request path work together.

## Common Issues and Troubleshooting

**Problem:** Sapat says the `groq` provider is unavailable.

**Solution:** Confirm that `GROQ_API_KEY` is loaded in the same shell where you
run Sapat. Then confirm that your installed Sapat version includes
`sapat.providers.groq`.

**Problem:** The request fails with a file size or format error.

**Solution:** Start with a shorter recording and let Sapat convert to MP3. Groq
supports common audio formats, but smaller smoke-test files are easier to
debug.

**Problem:** Technical terms are transcribed incorrectly.

**Solution:** Use `--transcription-prompt` for short spelling hints, then keep a
manual review checklist for product names and acronyms.

**Problem:** You need timestamps or richer metadata.

**Solution:** Groq supports different response formats at the API level. Keep
the first Sapat workflow focused on plain JSON text, then extend the provider
or post-processing step only after the simple transcript path is stable.

## Conclusion

You now have a reproducible Daytona workflow that runs Sapat with Groq Whisper,
loads credentials from a local environment file, converts media with FFmpeg,
and produces a transcript ready for review. That gives teams a fast path from
recording to usable text without mixing provider secrets, raw media, and final
documentation in the same place.

The key habit is to treat speed and review as a pair. Groq can return text
quickly, Sapat keeps provider routing consistent, and Daytona gives every
reviewer the same starting environment.

## References

- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Groq Whisper Large v3 model documentation](https://console.groq.com/docs/model/whisper-large-v3)
- [Groq API reference](https://console.groq.com/docs/api-reference)
- [Sapat repository](https://github.com/nibzard/sapat)
