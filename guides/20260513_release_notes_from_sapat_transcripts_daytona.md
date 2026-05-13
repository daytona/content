---
title: 'Release Notes from Sapat Transcripts'
description:
  'Use Sapat and Daytona to turn product-demo recordings into release-note
  packets with transcript evidence and review gates.'
date: 2026-05-13
author: 'Alex Roesler'
tags: ['daytona', 'sapat', 'transcription', 'release-notes', 'ai']
---

# Release Notes from Sapat Transcripts

# Introduction

Release notes are often written from memory after a sprint demo is already
over. That is risky. The product manager remembers the headline, the engineer
remembers the edge case, support remembers the customer wording, and the final
changelog can end up with claims that nobody checked against the actual demo.

Sapat gives you a simple path from `.mp4` recordings to `.txt` transcripts.
Daytona gives you a reproducible workspace where the same commands, prompts,
review scripts, and output folders can live together. In this guide, you will
use both tools to build a [release note packet](../definitions/20260513_definition_release_note_packet.md):
a small bundle of transcript evidence, reviewer notes, and changelog-ready copy
that a team can approve before anything is published.

The workflow is designed for AI engineers, developer advocates, product
engineers, and technical writers who already have product-demo or sprint-review
recordings. You do not need to build a new transcription app. You will use
Sapat as the transcription layer and add a lightweight release-note process
around it.

## TL;DR

- Start a Daytona workspace from the Sapat repository so every reviewer can
  reproduce the same transcription workflow.
- Use explicit Sapat options for provider, audio quality, language, prompt, and
  temperature instead of relying on defaults.
- Store release-focused prompts next to the recordings so product names,
  ticket IDs, and customer terms are stable.
- Convert each transcript into a release note packet with feature markers,
  reviewer questions, risks, and draft changelog copy.
- Keep raw transcripts out of the public changelog. Publish only reviewed,
  customer-safe claims.

![Sapat release note packet workflow](assets/20260513_release_notes_sapat_daytona.svg)

## What Sapat Handles

Sapat is a Python command line tool for transcribing video files. Its current
source keeps the workflow intentionally direct:

- The CLI accepts one file or a directory.
- Directory processing picks up `.mp4` files.
- `ffmpeg` converts video input to MP3 before transcription.
- The supported transcription providers are OpenAI, Groq, and Azure OpenAI.
- The output is a `.txt` file next to the source video.
- The `--correct` flag can run an LLM cleanup pass after transcription.

Those details matter because release notes need repeatability. If one reviewer
uses Groq with a low-quality MP3 and another uses OpenAI with a domain prompt,
you are no longer reviewing the same evidence. The packet should record the
settings that produced the transcript.

## Create a Daytona Workspace

Create the workspace from the Sapat repository:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Inside the workspace, install the system and Python dependencies:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

Confirm that the CLI and `ffmpeg` are available:

```bash
sapat --help
ffmpeg -version
```

Then create a `.env` file from the example in the Sapat repository. Keep only
the provider you intend to use. For OpenAI, the minimum release-note workspace
configuration looks like this:

```bash
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

Use Daytona secrets or your team's normal secret process for shared workspaces.
Do not commit `.env` files, customer recordings, generated MP3 files, or raw
transcripts that contain private details.

## Organize Recordings for Release Work

Create a folder layout that separates source material from generated output:

```bash
mkdir -p release-notes/recordings
mkdir -p release-notes/transcripts
mkdir -p release-notes/prompts
mkdir -p release-notes/packets
mkdir -p release-notes/review
mkdir -p scripts
```

Put demo or sprint-review recordings in `release-notes/recordings`:

```text
release-notes/recordings/
  sprint-42-dashboard-filters.mp4
  sprint-42-invoice-export.mp4
  sprint-42-mobile-polish.mp4
```

Use descriptive names. A filename such as `demo-final-v3.mp4` will not help a
reviewer decide whether a transcript belongs in billing, analytics, mobile, or
admin release notes.

Now create a release prompt with product names and terms that should survive
transcription:

```bash
cat > release-notes/prompts/release_terms.txt <<'EOF'
Keep product names, API names, issue IDs, and customer-facing feature names
literal. Important terms: Daytona, Sapat, release note packet, changelog,
workspace, transcript, reviewer, admin console, invoice export, dashboard
filters, mobile navigation, feature flag.
EOF
```

This is not a writing prompt for the release note. It is a transcription prompt
that helps the speech-to-text provider preserve the vocabulary you expect to
review later.

## Generate the Transcripts

Run Sapat once per recording with explicit settings. The command below uses
OpenAI, high audio quality, English language hinting, zero temperature, and the
release terms file:

```bash
for file in release-notes/recordings/*.mp4; do
  sapat "$file" \
    --api openai \
    --quality H \
    --language en \
    --temperature 0 \
    --prompt "$(cat release-notes/prompts/release_terms.txt)"

  name="$(basename "$file" .mp4)"
  mv "release-notes/recordings/$name.txt" \
    "release-notes/transcripts/$name.txt"
done
```

If you want Sapat to run its correction step, add `--correct`. Use that
carefully for release notes. A correction pass can improve punctuation, but it
can also smooth over a hesitation or uncertainty that a reviewer should see.

For release communication, I prefer this rule:

```text
Use raw transcripts for evidence.
Use corrected transcripts for readability.
Never publish either without review.
```

Save the settings that produced the transcripts:

```bash
cat > release-notes/review/transcription_run.md <<'EOF'
# Transcription Run

- Tool: Sapat
- Provider: OpenAI
- Quality: H
- Language: en
- Temperature: 0
- Correction pass: disabled
- Prompt file: release-notes/prompts/release_terms.txt
- Recording folder: release-notes/recordings
- Transcript folder: release-notes/transcripts
EOF
```

That one file is useful later when a reviewer asks why a product name appeared
one way in a transcript and another way in the final release note.

## Mark the Transcript for Release Signals

Raw transcripts are too noisy to become release notes directly. Add a simple
marker pass that asks reviewers to identify the release-relevant parts.

Create one marker file per transcript:

```bash
for transcript in release-notes/transcripts/*.txt; do
  name="$(basename "$transcript" .txt)"
  cat > "release-notes/review/$name.markers.md" <<EOF
# Release Markers: $name

## Feature claims

- [ ] Claim:
  - Evidence quote:
  - Owner:
  - Public wording:

## Fixes and reliability notes

- [ ] Fix:
  - Evidence quote:
  - Before:
  - After:
  - Customer impact:

## Risks and exclusions

- [ ] Do not publish yet:
  - Reason:
  - Follow-up owner:

## Reviewer signoff

- Product:
- Engineering:
- Support or customer success:
EOF
done
```

The goal is to make the release note review smaller than the transcript. A
reviewer should be able to open a marker file and see what is being claimed,
where that claim came from, and who needs to approve it.

## Build a Draft Release Packet

Now add a small deterministic script that creates a packet from the transcript
and marker file. It does not use an LLM. It gives you a consistent structure
that humans can edit.

Create `scripts/build_release_packet.py`:

```python
import argparse
from pathlib import Path


def read_text(path: Path) -> str:
    return path.read_text(encoding="utf-8").strip()


def excerpt(text: str, limit: int = 1200) -> str:
    if len(text) <= limit:
        return text
    return text[:limit].rstrip() + "\n\n[Transcript excerpt truncated]"


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--transcript", required=True)
    parser.add_argument("--markers", required=True)
    parser.add_argument("--out", required=True)
    args = parser.parse_args()

    transcript_path = Path(args.transcript)
    marker_path = Path(args.markers)
    out_path = Path(args.out)

    title = transcript_path.stem.replace("-", " ").title()
    transcript = read_text(transcript_path)
    markers = read_text(marker_path)

    packet = f"""# Release Note Packet: {title}

## Source

- Transcript: `{transcript_path}`
- Review markers: `{marker_path}`

## Reviewer Summary

Use this section for the final reviewer-approved summary.

## Draft Changelog Entry

Write the customer-facing release note here after the claims below are approved.

## Release Markers

{markers}

## Transcript Evidence Excerpt

```text
{excerpt(transcript)}
```

## Final Checks

- [ ] Every public claim has transcript evidence.
- [ ] Product names and UI labels match the current product.
- [ ] Known limitations are excluded or described clearly.
- [ ] Internal-only details, customer names, and secrets are removed.
- [ ] Product, engineering, and support reviewers have signed off.
"""

    out_path.parent.mkdir(parents=True, exist_ok=True)
    out_path.write_text(packet, encoding="utf-8")

if __name__ == "__main__":
    main()
```

Generate packets for every transcript:

```bash
for transcript in release-notes/transcripts/*.txt; do
  name="$(basename "$transcript" .txt)"
  python3 scripts/build_release_packet.py \
    --transcript "$transcript" \
    --markers "release-notes/review/$name.markers.md" \
    --out "release-notes/packets/$name.release-packet.md"
done
```

Each packet now contains the source references, the release markers, a transcript
excerpt, and a final checklist. That is the artifact you review before drafting
customer-facing copy.

## Add Optional AI Assistance Carefully

You can ask an LLM to draft release notes from the packet, but keep it behind a
review gate. The model should not invent scope, promise timelines, or turn an
internal limitation into public messaging.

Use a prompt like this in your preferred assistant:

```text
You are helping draft release notes from a reviewed release note packet.

Rules:
- Use only claims that have evidence in the packet.
- Do not add roadmap promises.
- Do not mention internal customer names, internal ticket IDs, or secrets.
- Keep the final release note under 120 words.
- Include a "Not included" note only if the packet says a limitation is public.
```

Paste only the packet sections that have been cleared for review. Keep raw
customer details out of general-purpose AI tools unless your team's data policy
allows that use.

## Review the Packet Before Publishing

A release note packet is useful because it makes review concrete. Ask reviewers
to sign off on claims, not vibes.

Use this review flow:

| Reviewer | What they check |
| --- | --- |
| Product | The release note describes the right user outcome. |
| Engineering | The note does not overstate shipped behavior. |
| Support | The wording answers likely customer questions. |
| Security or legal | Private, regulated, or contractual details are removed. |

Store reviewer comments in `release-notes/review`. If a claim is not ready, move
it to the "Risks and exclusions" section instead of forcing it into the public
changelog.

## Publish the Changelog Entry

Once the packet is approved, copy only the final customer-facing section into
your changelog system. Keep the packet in the workspace or your internal docs so
future reviewers can trace the release note back to the demo that produced it.

A finished release note might look like this:

```markdown
### Dashboard filters are now easier to reuse

Teams can save commonly used dashboard filter combinations and apply them again
without rebuilding the view from scratch. This helps support and operations
teams move between recurring reports faster while keeping the underlying chart
configuration unchanged.
```

That paragraph is much smaller than the transcript. That is the point. The
packet preserves the evidence; the release note communicates the outcome.

## Troubleshooting

__Problem:__ `sapat` is not found after installation.

__Solution:__ Activate the virtual environment and install the package in
editable mode:

```bash
source .venv/bin/activate
pip install -e .
```

__Problem:__ Sapat cannot convert the recording.

__Solution:__ Confirm that `ffmpeg` is installed in the Daytona workspace and
that the input file is a valid video:

```bash
ffmpeg -version
ffmpeg -i release-notes/recordings/sprint-42-dashboard-filters.mp4
```

__Problem:__ Directory mode does not pick up a recording.

__Solution:__ Sapat's current directory flow looks for `.mp4` files. Convert or
rename other formats before running directory transcription.

__Problem:__ Product names are misspelled.

__Solution:__ Add those names to `release-notes/prompts/release_terms.txt` and
rerun the transcript. Keep the old transcript if reviewers already used it, so
you can see what changed.

__Problem:__ The release note sounds too broad.

__Solution:__ Move the draft back into the packet and ask engineering to mark
which claims are shipped, partially shipped, or excluded. Release notes should
describe delivered user outcomes, not aspirational scope.

## Conclusion

Sapat gives you the transcript. Daytona gives you a workspace where the same
recordings, prompts, settings, scripts, and review notes can be reproduced by
the next person. The release note packet adds the missing layer between raw AI
transcription and public communication.

Use this workflow whenever a demo recording contains more detail than a
changelog can safely carry. Keep the evidence, mark the claims, review the
packet, and publish only the part that users should actually read.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona repository](https://github.com/daytonaio/daytona)
- [OpenAI audio transcription API](https://platform.openai.com/docs/guides/speech-to-text)
- [Groq speech-to-text documentation](https://console.groq.com/docs/speech-to-text)
- [Azure OpenAI audio documentation](https://learn.microsoft.com/azure/ai-services/openai/whisper-quickstart)
