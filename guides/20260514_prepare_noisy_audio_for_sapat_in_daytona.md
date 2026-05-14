---
title: "Prepare Noisy Audio for Sapat in Daytona"
description: "Clean, normalize, smoke-test, and transcribe noisy recordings with Sapat inside a repeatable Daytona environment."
date: 2026-05-14
author: "Simone Maria Romeo"
tags: ["ai", "transcription", "daytona", "sapat"]
---

# Prepare Noisy Audio for Sapat in Daytona

# Introduction

AI transcription usually fails before the model receives the file. A meeting is
recorded from the wrong microphone, a demo has fan noise, a lecture starts with
ten quiet minutes, or an interview mixes loud speakers with quiet answers. If
you send those recordings straight to a speech-to-text API, a provider comparison
turns into guesswork because every run starts from unstable audio.

This guide shows how to prepare noisy recordings for
[Sapat](https://github.com/nkkko/sapat) in a repeatable Daytona environment.
Sapat is a Python CLI that converts video or audio files to MP3 with `ffmpeg`,
sends the audio to OpenAI, Groq, or Azure OpenAI, and writes a sidecar `.txt`
transcript. We will use Daytona as the clean workspace for the pipeline, then
add a small [audio conditioning](../definitions/20260514_definition_audio_conditioning.md)
loop before Sapat so each transcription starts with a predictable input.

The workflow is designed for AI engineers who need reliable transcripts from
real recordings, not pristine sample files. You will create a Daytona sandbox,
install Sapat and `ffmpeg`, inspect raw media, condition the audio, run short
smoke transcripts, choose a Sapat quality setting, and keep a small quality
control checklist with the output.

## TL;DR

- Run Sapat inside Daytona so `ffmpeg`, Python dependencies, provider keys, and
  working files stay in one reproducible environment.
- Inspect raw recordings with `ffprobe` before transcription; catch missing
  audio, long files, stereo surprises, and duration issues early.
- Use `ffmpeg` to remove low-frequency rumble, reduce steady background noise,
  normalize loudness, and produce a clean intermediate audio file.
- Smoke-test a short noisy segment before running the whole recording through
  OpenAI, Groq, or Azure OpenAI.
- Compare Sapat `--quality` settings on the same sample and keep the smallest
  setting that preserves the words you care about.

## Prerequisites

You need access to a Daytona account, the Daytona CLI, a shell inside a Daytona
sandbox, and API credentials for at least one Sapat provider. The current Sapat
source supports `--api openai`, `--api groq`, and `--api azure`.

Sapat expects `ffmpeg` to be available in `PATH`. It can process one file at a
time, or a directory of `.mp4` files. When you give it a file directly, the input
can be a prepared audio file because Sapat converts that file to a temporary MP3
before calling the provider.

## Step 1: Create a Daytona Sandbox

Daytona provides command-line access for creating and managing sandboxes. Start
with a small sandbox and keep this transcription job isolated from your laptop:

```bash
daytona create --name sapat-audio-qc --class small --disk 8
daytona ssh sapat-audio-qc
```

Clone Sapat inside the sandbox and install it in editable mode:

```bash
git clone https://github.com/nkkko/sapat.git
cd sapat
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Install `ffmpeg` if it is not already present:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
ffmpeg -version
sapat --help
```

The final `sapat --help` check matters. The current CLI requires an input path
and a provider:

```bash
sapat INPUT_PATH --api openai
sapat INPUT_PATH --api groq
sapat INPUT_PATH --api azure
```

Add provider credentials in a local `.env` file inside the sandbox. Keep this
file out of Git. Use only the provider block you need:

```bash
cat > .env.example <<'EOF'
# OpenAI
OPENAI_API_KEY=replace_me
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o

# Groq
GROQCLOUD_API_KEY=replace_me
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192

# Azure OpenAI
AZURE_OPENAI_API_KEY=replace_me
AZURE_OPENAI_ENDPOINT=https://DEPLOYMENTENDPOINTNAME.openai.azure.com
AZURE_OPENAI_DEPLOYMENT_NAME_WHISPER=whisper
AZURE_OPENAI_API_VERSION_WHISPER=2024-06-01
AZURE_OPENAI_DEPLOYMENT_NAME_CHAT=gpt-4o
AZURE_OPENAI_API_VERSION_CHAT=2023-03-15-preview
EOF
cp .env.example .env
```

Edit `.env` with real credentials inside the Daytona sandbox. Do not commit it.

## Step 2: Create a Repeatable Folder Layout

Use a folder layout that separates raw media from prepared audio and transcripts.
This makes it obvious which files can be regenerated:

```bash
mkdir -p raw prepared samples transcripts qc
```

Copy your original recording into `raw/`. Use file names that identify the event
without exposing private data:

```bash
cp ~/uploads/customer-demo-2026-05-14.mp4 raw/customer-demo.mp4
```

Before changing anything, inspect the recording:

```bash
ffprobe -v error \
  -select_streams a:0 \
  -show_entries stream=codec_name,sample_rate,channels:format=duration \
  -of default=noprint_wrappers=1 \
  raw/customer-demo.mp4
```

Look for four things:

- **Duration**: Very long recordings may exceed provider file-size limits after
  conversion.
- **Channels**: Stereo can help when speakers are separated, but it also creates
  larger files.
- **Sample rate**: Sapat will convert again, so record the source rate mainly
  for troubleshooting.
- **Audio stream**: If `ffprobe` returns no stream, Sapat cannot produce a useful
  transcript from that file.

## Step 3: Condition the Audio Before Sapat

Sapat already runs `ffmpeg` internally. Its `--quality` flag controls the MP3 it
creates before transcription:

| Sapat quality | Conversion settings in Sapat | When to try it |
| --- | --- | --- |
| `L` | 22050 Hz, mono, 96 kbps | Clear speech, small files, quick checks |
| `M` | 44100 Hz, mono, 96 kbps | Default choice for most speech recordings |
| `H` | 44100 Hz, stereo, 192 kbps | Stereo source where channel separation helps |

For noisy recordings, do a conditioning pass before Sapat's own conversion. This
keeps noise reduction and loudness normalization explicit:

```bash
ffmpeg -hide_banner -y \
  -i raw/customer-demo.mp4 \
  -vn -map 0:a:0 \
  -af "highpass=f=80,lowpass=f=12000,afftdn=nf=-25,loudnorm=I=-16:TP=-1.5:LRA=11" \
  -ar 44100 -ac 1 \
  prepared/customer-demo-clean.wav
```

This command does five practical things:

- `-vn` removes video because the transcription provider only needs audio.
- `-map 0:a:0` selects the first audio stream instead of letting `ffmpeg` guess.
- `highpass=f=80` reduces low rumble from desks, HVAC, and handling noise.
- `lowpass=f=12000` removes high-frequency hiss that rarely helps speech
  transcription.
- `afftdn` and `loudnorm` reduce steady noise and normalize speech volume.

Do not over-clean. Heavy noise reduction can create metallic artifacts that are
worse for transcription than the original background noise. If the recording has
important music, laughter, or overlapping speakers, create a second prepared
file with only loudness normalization and compare both.

## Step 4: Run a Smoke Transcript First

Run Sapat on a short, representative segment before spending API calls on the
whole file. Choose a part with the actual problem: quiet answers, background
noise, accents, product names, or overlapping speakers.

```bash
ffmpeg -hide_banner -y \
  -ss 00:02:00 -t 90 \
  -i prepared/customer-demo-clean.wav \
  -c:a pcm_s16le \
  samples/customer-demo-smoke.wav
```

Now transcribe the sample:

```bash
sapat samples/customer-demo-smoke.wav \
  --api openai \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, Groq, OpenAI. Preserve technical terms." \
  --temperature 0.2
```

Sapat writes `samples/customer-demo-smoke.txt`. Inspect it before continuing:

```bash
sed -n '1,80p' samples/customer-demo-smoke.txt
```

If the transcript misses product names, improve `--prompt`. If it drops quiet
speakers, try a less aggressive conditioning pass or `--quality H`. If the text
is mostly correct but punctuation and capitalization are rough, add `--correct`
with OpenAI or Groq:

```bash
sapat samples/customer-demo-smoke.wav \
  --api groq \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, Groq, OpenAI. Preserve technical terms." \
  --temperature 0.2 \
  --correct
```

**Note:** In the current Sapat source, OpenAI and Groq implement the correction
pass in the expected order. If Azure correction fails in your installed version,
rerun without `--correct` or use OpenAI or Groq for the correction pass.

## Step 5: Compare Quality Settings on the Same Sample

Do not guess which quality setting is best. Run the same sample through the
settings you are considering and keep the outputs:

```bash
for q in L M H; do
  sapat samples/customer-demo-smoke.wav \
    --api openai \
    --quality "$q" \
    --language en \
    --prompt "Product names: Daytona, Sapat, Groq, OpenAI. Preserve technical terms." \
    --temperature 0.2

  mv samples/customer-demo-smoke.txt "qc/customer-demo-smoke-${q}.txt"
done
```

Read the three files side by side and score them with a simple checklist:

| Check | Pass condition |
| --- | --- |
| Names | Product, company, and speaker names are spelled correctly |
| Numbers | Dates, prices, issue numbers, and versions are preserved |
| Completeness | Quiet answers are not skipped |
| Noise | Background speech does not dominate the transcript |
| Cost control | The chosen setting keeps files below provider limits |

For many meeting and support recordings, `M` is the best default because Sapat
keeps mono speech at 44.1 kHz while avoiding the larger stereo MP3 created by
`H`. Use `H` only when stereo separation clearly improves the transcript or when
the low-volume channel is important.

## Step 6: Transcribe the Full Prepared Recording

Once the smoke sample passes, run Sapat on the full prepared file:

```bash
sapat prepared/customer-demo-clean.wav \
  --api openai \
  --quality M \
  --language en \
  --prompt "Product names: Daytona, Sapat, Groq, OpenAI. Preserve technical terms." \
  --temperature 0.2 \
  --correct
```

Move the result to the transcript folder:

```bash
mv prepared/customer-demo-clean.txt transcripts/customer-demo.txt
```

When you have multiple prepared `.wav` files, run file-by-file instead of giving
Sapat the `prepared/` directory. Sapat directory mode currently looks for `.mp4`
files:

```bash
for file in prepared/*.wav; do
  base="$(basename "$file" .wav)"
  sapat "$file" \
    --api openai \
    --quality M \
    --language en \
    --prompt "Product names: Daytona, Sapat, Groq, OpenAI. Preserve technical terms." \
    --temperature 0.2
  mv "prepared/${base}.txt" "transcripts/${base}.txt"
done
```

## Step 7: Save a QC Note With Each Transcript

Do not leave future readers guessing how a transcript was produced. Save a small
run note next to the output:

```bash
cat > qc/customer-demo.md <<'EOF'
# customer-demo transcript QC

- Raw file: raw/customer-demo.mp4
- Prepared file: prepared/customer-demo-clean.wav
- Provider: OpenAI
- Sapat quality: M
- Language: en
- Prompt terms: Daytona, Sapat, Groq, OpenAI
- Smoke sample checked: yes
- Known issues: speaker names reviewed manually
- Transcript: transcripts/customer-demo.txt
EOF
```

The QC note is valuable when a transcript becomes input for a summary, support
ticket, release note, legal review, or retrieval pipeline. It records enough
context to reproduce the run without storing API keys or editing history.

## Workflow Diagram

```mermaid
flowchart TD
  Raw["Raw meeting, demo, or interview recording"] --> Inspect["Inspect audio stream with ffprobe"]
  Inspect --> Condition["Condition audio with ffmpeg filters"]
  Condition --> Smoke["Create 90-second smoke sample"]
  Smoke --> Compare["Compare Sapat quality settings"]
  Compare --> Full["Run full Sapat transcription"]
  Full --> QC["Save transcript and QC note"]
```

## Common Issues and Troubleshooting

**Problem:** Sapat says the provider rejected the file size.

**Solution:** Split the prepared file into smaller chunks or use `--quality L`
or `--quality M`. The OpenAI and Groq implementations in Sapat validate a 25 MB
maximum before sending the converted file.

**Problem:** Changing `--quality` does not seem to change the result.

**Solution:** Sapat skips conversion if a sibling `.mp3` already exists. It
normally deletes that temporary MP3 after a successful run, but failed runs can
leave files behind. Remove the stale `.mp3` and retry.

**Problem:** Directory mode ignores prepared `.wav` files.

**Solution:** Give Sapat each `.wav` file directly, or wrap the command in a
shell loop. Directory mode currently processes `.mp4` files.

**Problem:** The transcript is readable but technical names are wrong.

**Solution:** Add a short, specific prompt with product names, acronyms, speaker
names, and domain terms. Keep it factual; a long prompt can distract the model
from the audio.

**Problem:** Noise reduction makes the transcript worse.

**Solution:** Use a lighter conditioning chain. Try loudness normalization only:

```bash
ffmpeg -hide_banner -y \
  -i raw/customer-demo.mp4 \
  -vn -map 0:a:0 \
  -af "loudnorm=I=-16:TP=-1.5:LRA=11" \
  -ar 44100 -ac 1 \
  prepared/customer-demo-level.wav
```

## Conclusion

Sapat is most useful when the transcription run is boring: the environment is
repeatable, provider credentials are local to the sandbox, `ffmpeg` is present,
the input audio has been inspected, and the quality setting is chosen from a
smoke test instead of a guess. Daytona gives AI engineers a clean place to keep
that workflow together, while Sapat handles the provider-specific transcription
calls and sidecar `.txt` outputs.

The key habit is to treat audio preparation as part of the AI system, not as a
manual cleanup step. A short conditioning pass and a 90-second smoke transcript
can prevent expensive full-file reruns, make provider comparisons fair, and
produce transcripts that downstream summarizers, support agents, and knowledge
pipelines can trust.

## References

- [Sapat GitHub repository](https://github.com/nkkko/sapat)
- [Daytona CLI documentation](https://www.daytona.io/docs/tools/cli/)
- [FFmpeg filter documentation](https://ffmpeg.org/ffmpeg-filters.html)
