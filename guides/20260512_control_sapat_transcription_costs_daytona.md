---
title: "Control Sapat Transcription Costs in Daytona"
description: "Build a budget-aware Sapat workflow in Daytona with duration estimates, provider policy, batch caps, and transcript ledgers."
date: 2026-05-12
author: "Zaixin Cheng"
tags: ["daytona", "sapat", "transcription", "cost-control"]
---

# Control Sapat Transcription Costs in Daytona

## Introduction

[Sapat](https://github.com/nibzard/sapat) is a small Python transcription tool
that converts video files to MP3 with `ffmpeg`, sends the audio to Azure OpenAI,
Groq, or OpenAI, and writes a sidecar `.txt` transcript next to each source
video. That makes it useful for engineering meetings, demo recordings, bug
reports, customer interviews, and research notes.

The risk is that transcription jobs are easy to start before anyone knows how
large the batch is. A directory of long `.mp4` files can turn into many paid API
minutes, and an optional correction pass can add chat-model usage on top of the
audio transcription request. This guide shows how to run Sapat inside a Daytona
workspace with a [transcription budget guardrail](../definitions/20260512_definition_transcription_budget_guardrail.md)
so an AI engineer can estimate duration, choose a provider policy, cap a batch,
and keep a run ledger before sending audio to a paid [API](../definitions/20241212_definition_api.md).

## TL;DR

- Use Daytona to keep the Sapat workspace reproducible and isolated.
- Build a manifest with file paths, duration, provider, quality, and run status
  before calling any paid transcription API.
- Apply a budget gate to the manifest, not to memory or guesswork.
- Run a short pilot clip before a full batch.
- Store API keys in `.env`, keep recordings outside Git, and commit only the
  workflow scripts or sanitized examples.

## Prerequisites

You will need:

- [Daytona](https://www.daytona.io/docs/getting-started) installed
  locally.
- Docker running on your machine.
- Access to one supported Sapat transcription provider: Azure OpenAI, Groq, or
  OpenAI.
- Audio or video files that you are allowed to process.
- Basic Python and shell familiarity.

Do not put real API keys, private recordings, or generated transcripts in a
public repository. Sapat's `.gitignore` already excludes `.env`, `.mp4`, `.mp3`,
`.wav`, and `.txt`, but you should still keep sensitive source media in a local
or private storage location.

## Step 1: Create the Daytona Workspace

Create a Daytona workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

The repository redirects to the current Sapat project. Its dev container installs
Python tooling and `ffmpeg`, which Sapat uses to convert each source video to an
MP3 file before transcription.

Inside the workspace, verify the project files:

```bash
ls
ls src/sapat/transcription
```

You should see provider implementations for Azure, Groq, and OpenAI, plus the
shared base class that performs MP3 conversion and writes transcript files.

![Sapat cost guardrail workflow](assets/20260512_sapat_cost_guardrails.svg)

## Step 2: Install Sapat and Check the CLI

Install dependencies and expose the `sapat` command:

```bash
pip install -r requirements.txt
pip install -e .
sapat --help
```

The CLI accepts either one file or one directory:

```bash
sapat <video_file_or_directory> \
  --quality M \
  --language en \
  --prompt "Product demo with API and deployment terms" \
  --temperature 0.3 \
  --api groq
```

The important options for cost control are:

- `--api`: chooses `azure`, `groq`, or `openai`.
- `--quality`: controls the MP3 conversion profile. `L`, `M`, and `H` change
  sample rate, channel count, and bitrate before the API call.
- `--correct`: runs an extra LLM correction pass after transcription.
- `--language`, `--prompt`, and `--temperature`: reduce cleanup work by making
  the first transcript more accurate.

Sapat currently scans only top-level `.mp4` files when you pass a directory, so
keep each batch in one folder or run the CLI separately for each subfolder.

## Step 3: Configure One Provider First

Create a local `.env` file from the example and fill in only the provider you
want to test first:

```bash
cp .env.example .env
```

For OpenAI:

```bash
OPENAI_API_KEY=replace_with_your_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

For Groq:

```bash
GROQCLOUD_API_KEY=replace_with_your_key
GROQCLOUD_MODEL=whisper-large-v3-turbo
GROQCLOUD_API_ENDPOINT=https://api.groq.com/openai/v1/audio/transcriptions
GROQCLOUD_MODEL_NAME_CHAT=llama3-8b-8192
```

For Azure OpenAI, use your Azure endpoint, Whisper deployment, chat deployment,
and API versions from your own Azure resource.

Use only one provider for the pilot run. Mixing providers before you have a
manifest makes it harder to explain costs later.

## Step 4: Build a Duration Manifest

Create a folder for source recordings:

```bash
mkdir -p recordings
```

Copy a few `.mp4` files into `recordings/`. Then create a small manifest script:

```bash
mkdir -p tools
cat > tools/build_transcription_manifest.py <<'PY'
import csv
import json
import subprocess
from pathlib import Path

provider = "groq"
quality = "M"
root = Path("recordings")
rows = []

for path in sorted(root.glob("*.mp4")):
    result = subprocess.run(
        [
            "ffprobe",
            "-v",
            "error",
            "-show_entries",
            "format=duration",
            "-of",
            "json",
            str(path),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    duration_seconds = float(json.loads(result.stdout)["format"]["duration"])
    rows.append(
        {
            "path": str(path),
            "duration_seconds": round(duration_seconds, 2),
            "duration_minutes": round(duration_seconds / 60, 2),
            "provider": provider,
            "quality": quality,
            "correction": "no",
            "status": "pending",
        }
    )

with open("transcription-manifest.csv", "w", newline="") as file:
    writer = csv.DictWriter(file, fieldnames=rows[0].keys())
    writer.writeheader()
    writer.writerows(rows)

print(f"Wrote {len(rows)} rows to transcription-manifest.csv")
PY
```

Run it:

```bash
python tools/build_transcription_manifest.py
column -s, -t transcription-manifest.csv
```

This creates a reviewable ledger before any transcription request is made. The
file is also a clean place to record provider, quality, whether `--correct` will
run, and which files have completed.

## Step 5: Add a Budget Gate

Create a simple policy file:

```bash
cat > transcription-policy.env <<'EOF'
MAX_AUDIO_MINUTES=30
ALLOW_CORRECTION=no
DEFAULT_PROVIDER=groq
DEFAULT_QUALITY=M
EOF
```

Then add a preflight check:

```bash
cat > tools/check_transcription_budget.py <<'PY'
import csv
from pathlib import Path

policy = {}
for line in Path("transcription-policy.env").read_text().splitlines():
    if not line or line.startswith("#"):
        continue
    key, value = line.split("=", 1)
    policy[key] = value

max_minutes = float(policy["MAX_AUDIO_MINUTES"])
allow_correction = policy.get("ALLOW_CORRECTION", "no") == "yes"

with open("transcription-manifest.csv") as file:
    rows = list(csv.DictReader(file))

total_minutes = sum(float(row["duration_minutes"]) for row in rows)
correction_requested = any(row["correction"] == "yes" for row in rows)

print(f"Files: {len(rows)}")
print(f"Audio minutes: {total_minutes:.2f}")
print(f"Budget cap: {max_minutes:.2f}")

if total_minutes > max_minutes:
    raise SystemExit("Budget gate failed: split the batch before running Sapat.")

if correction_requested and not allow_correction:
    raise SystemExit("Budget gate failed: correction pass is disabled by policy.")

print("Budget gate passed.")
PY
```

Run the gate:

```bash
python tools/check_transcription_budget.py
```

This policy intentionally does not hard-code provider prices. Pricing changes,
so check the current provider pricing page before setting `MAX_AUDIO_MINUTES`.
The manifest should answer the stable engineering question: how many minutes are
we about to send, through which provider, at which quality, and with which retry
rules?

## Step 6: Run a Pilot Clip

Before transcribing the full batch, create a short pilot from one recording:

```bash
mkdir -p pilots
ffmpeg -y -i recordings/demo.mp4 -t 180 -c copy pilots/demo-pilot.mp4
```

Run Sapat on the pilot:

```bash
sapat pilots/demo-pilot.mp4 \
  --quality M \
  --language en \
  --prompt "Technical product demo with API, Daytona, and deployment terms" \
  --temperature 0.2 \
  --api groq
```

Review the generated transcript:

```bash
sed -n '1,80p' pilots/demo-pilot.txt
```

Use this pilot to decide whether the prompt, language, provider, and quality
setting are good enough. If the pilot transcript is poor, fix the policy before
running the batch. Do not solve a bad first pass by blindly retrying every file.

## Step 7: Run the Controlled Batch

If the budget gate and pilot both pass, run Sapat one file at a time so each
transcript can be traced back to the manifest:

```bash
mkdir -p logs

while IFS=, read -r path duration_seconds duration_minutes provider quality correction status
do
  if [ "$path" = "path" ]; then
    continue
  fi

  echo "Transcribing $path with $provider at quality $quality"

  if [ "$correction" = "yes" ]; then
    sapat "$path" --quality "$quality" --language en --temperature 0.2 --api "$provider" --correct \
      2>&1 | tee "logs/$(basename "$path").log"
  else
    sapat "$path" --quality "$quality" --language en --temperature 0.2 --api "$provider" \
      2>&1 | tee "logs/$(basename "$path").log"
  fi
done < transcription-manifest.csv
```

This loop is intentionally plain. It makes each provider choice visible, keeps a
log per source file, and avoids hidden retries.

## Step 8: Reconcile Outputs

After the run, check which transcripts exist:

```bash
find recordings -maxdepth 1 -name "*.txt" -print | sort
```

Then summarize the manifest against generated sidecar files:

```bash
python - <<'PY'
import csv
from pathlib import Path

with open("transcription-manifest.csv") as file:
    rows = list(csv.DictReader(file))

completed = []
missing = []

for row in rows:
    transcript = Path(row["path"]).with_suffix(".txt")
    if transcript.exists() and transcript.stat().st_size > 0:
        completed.append(row)
    else:
        missing.append(row)

print(f"Completed: {len(completed)}")
print(f"Missing: {len(missing)}")

if missing:
    print("Missing transcripts:")
    for row in missing:
        print(f"- {row['path']} ({row['duration_minutes']} minutes)")
PY
```

Only retry missing files after you understand why they failed. Common reasons
include a missing API key, a provider-side file-size limit, an unsupported input
file, or a transient provider error.

## Common Issues and Troubleshooting

**Problem:** `ffmpeg` or `ffprobe` is not found.

**Solution:** Rebuild the Daytona workspace or install `ffmpeg` inside the
container. Sapat depends on `ffmpeg` for MP3 conversion, and the manifest script
uses `ffprobe` for duration estimates.

**Problem:** Sapat says the API key is missing or the provider rejects the
request.

**Solution:** Confirm `.env` is in the project root and that the selected
provider's variables match the `--api` value. For example, `--api groq` uses the
`GROQCLOUD_*` variables.

**Problem:** A directory run skipped some videos.

**Solution:** Sapat currently processes top-level `.mp4` files in the directory
you pass. Move nested files into the batch folder or run a separate manifest per
subfolder.

**Problem:** The transcript is noisy even though the API call succeeded.

**Solution:** Run a shorter pilot with a more specific `--prompt`, set the
correct `--language`, and compare `--quality M` with `--quality H` before
reprocessing the full batch.

**Problem:** The team wants corrected transcripts.

**Solution:** Treat `--correct` as a separate policy decision. It adds a chat
model pass after the audio transcription, so the manifest should mark correction
as `yes` before the budget gate passes.

## Conclusion

Sapat is useful because it gives AI engineers a direct CLI for converting video
recordings into text. Daytona makes that workflow reproducible. The missing
piece is a guardrail before paid API calls happen.

By creating a duration manifest, enforcing a batch cap, running a pilot clip,
and reconciling transcript outputs, you can make Sapat transcription predictable
enough for team use. The result is not just a transcript folder. It is an
auditable workflow that explains what was processed, which provider handled it,
which quality setting was used, and why the batch stayed inside budget.

## References

- [Sapat GitHub repository](https://github.com/nibzard/sapat)
- [Sapat CLI entrypoint](https://github.com/nibzard/sapat/blob/main/src/sapat/script.py)
- [Sapat transcription base class](https://github.com/nibzard/sapat/blob/main/src/sapat/transcription/base.py)
- [Daytona getting started documentation](https://www.daytona.io/docs/getting-started)
- [FFmpeg documentation](https://ffmpeg.org/documentation.html)
- [OpenAI audio guide](https://platform.openai.com/docs/guides/audio)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI Whisper documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/whisper-quickstart)
