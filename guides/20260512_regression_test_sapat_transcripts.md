---
title: 'Regression Test Sapat Transcripts in Daytona'
description:
  'Build a repeatable Sapat transcript regression workflow with golden clips,
  normalized diffs, and review gates in Daytona.'
date: 2026-05-12
author: 'Jannik Heuser'
tags: ['daytona', 'sapat', 'transcription', 'testing', 'ai']
---

# Regression Test Sapat Transcripts in Daytona

# Introduction

Transcription tools are easy to demo and surprisingly easy to break. A new
provider can be faster but miss product names. A better prompt can improve one
recording and quietly damage another. A correction pass can add punctuation and
also rewrite terms that should have stayed literal.

That is why Sapat is a good fit for a small
[transcript regression test](../definitions/20260512_definition_transcript_regression_test.md)
inside a Daytona workspace. Sapat already gives AI engineers a compact command
line path from `.mp4` files to `.txt` transcripts using OpenAI, Groq, or Azure
OpenAI. Daytona gives the team a reproducible place to keep the clips, prompts,
environment setup, scoring scripts, and reviewer notes together.

This guide shows how to turn Sapat into a repeatable quality gate. You will
create a workspace, prepare a small set of golden clips, run Sapat with stable
settings, normalize the output, compare it with a baseline, and decide whether a
prompt or provider change is safe enough to keep.

## TL;DR

- Use Daytona to keep Sapat, `ffmpeg`, prompts, test clips, and evaluation
  scripts in one reproducible workspace.
- Keep a small golden set of clips that represent the speech, vocabulary, and
  noise your real workflow sees.
- Run Sapat with explicit `--api`, `--quality`, `--language`, `--prompt`,
  `--temperature`, and optional `--correct` settings.
- Compare transcripts against a reviewed baseline with normalized diffs and a
  word error rate style score.
- Treat transcript quality as a release gate before transcripts feed summaries,
  search indexes, support workflows, or customer-facing artifacts.

![Sapat transcript regression workflow](assets/20260512_regression_test_sapat_transcripts.svg)

## What Sapat Gives You

Sapat is a Python command line tool for transcribing video files. The current
project flow is intentionally small:

- It converts video input to MP3 with `ffmpeg`.
- It supports OpenAI, Groq, and Azure OpenAI transcription APIs.
- It can process one `.mp4` file or every `.mp4` file in a directory.
- It writes a `.txt` transcript next to the source video.
- It includes a `--correct` option for running a second LLM cleanup pass after
  transcription.

The important part for regression testing is that Sapat exposes the settings
that usually change transcript quality:

| Setting | Why it matters |
| --- | --- |
| `--api` | Selects the provider: `openai`, `groq`, or `azure`. |
| `--quality` | Controls the MP3 conversion profile: `L`, `M`, or `H`. |
| `--language` | Hints the spoken language to the transcription service. |
| `--prompt` | Supplies domain terms, names, acronyms, or expected context. |
| `--temperature` | Controls sampling temperature where the provider supports it. |
| `--correct` | Runs a second cleanup pass when that provider path is configured. |

That makes Sapat useful for more than one-off transcription. You can treat each
combination of provider, prompt, and correction mode as a candidate workflow and
measure it before rolling it into production.

## Create the Daytona Workspace

Start from the Sapat repository so the workspace matches the source you are
testing:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Inside the workspace, install the system and Python dependencies:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

Confirm that the Sapat command and `ffmpeg` are available:

```bash
sapat --help
ffmpeg -version
```

Then create a `.env` file from the example in the Sapat repository. Keep only
the provider credentials you are actually testing. For example, an OpenAI-only
workspace can start with:

```bash
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=whisper-1
OPENAI_API_ENDPOINT=https://api.openai.com/v1/audio/transcriptions
OPENAI_MODEL_NAME_CHAT=gpt-4o
```

Use Daytona secrets or your team's normal secret manager for shared workspaces.
Do not commit `.env` files, generated MP3 files, or customer recordings.

## Prepare a Golden Clip Set

A regression suite should be small enough to run often and varied enough to
catch real failure modes. Start with five to eight clips. Each clip should be
short, reviewed, and legally safe to use for testing.

Create this layout in the workspace:

```bash
mkdir -p regression/golden
mkdir -p regression/expected
mkdir -p regression/runs
mkdir -p regression/prompts
mkdir -p regression/notes
mkdir -p scripts
```

Add the clips to `regression/golden`. Use descriptive names:

```text
regression/golden/
  product-demo-clear.mp4
  support-call-noisy.mp4
  multilingual-intro.mp4
  acronyms-and-names.mp4
  fast-speaker-demo.mp4
```

Then create a prompt file that contains the domain words the model should keep
stable:

```text
Sapat, Daytona, OpenAI, Groq, Azure OpenAI, dev container, transcript regression,
workspace, API key, ffmpeg, support ticket, acceptance criteria
```

Save that as `regression/prompts/domain_terms.txt`.

The baseline transcript should be human-reviewed. Run Sapat once with the
current approved settings, then edit the generated `.txt` until it reflects what
you consider correct.

```bash
sapat regression/golden/product-demo-clear.mp4 \
  --api openai \
  --quality H \
  --language en \
  --temperature 0 \
  --prompt "$(cat regression/prompts/domain_terms.txt)"

cp regression/golden/product-demo-clear.txt \
  regression/expected/product-demo-clear.openai.txt
```

Repeat this for each clip. The `expected` folder becomes your trusted reference
set. Treat edits there like test fixture changes in a codebase: they should be
reviewed, intentional, and rare.

## Run a Candidate Workflow

Now test the workflow you want to evaluate. This could be a new prompt, a
different provider, a lower MP3 quality setting, or a decision to turn on
`--correct`.

Use a named run directory:

```bash
RUN_ID="$(date +%Y%m%d-%H%M)-groq-corrected"
mkdir -p "regression/runs/$RUN_ID"
```

Run Sapat against the same clip set:

```bash
for file in regression/golden/*.mp4; do
  sapat "$file" \
    --api groq \
    --quality H \
    --language en \
    --temperature 0 \
    --prompt "$(cat regression/prompts/domain_terms.txt)" \
    --correct

  name="$(basename "$file" .mp4)"
  cp "regression/golden/$name.txt" "regression/runs/$RUN_ID/$name.txt"
done
```

This produces a stable folder of candidate transcripts that you can compare
against the reviewed baseline.

## Add a Normalized Diff and Score

Raw transcript diffs are noisy. Capitalization, repeated spaces, and punctuation
can make a candidate look worse than it is. Normalize the text before scoring,
then keep a readable diff for reviewers.

Create `scripts/transcript_gate.py`:

```python
import argparse
import difflib
import re
from pathlib import Path


def normalize(text: str) -> list[str]:
    text = text.lower()
    text = re.sub(r"[^a-z0-9\s']", " ", text)
    text = re.sub(r"\s+", " ", text).strip()
    return text.split()


def word_error_rate(reference: list[str], candidate: list[str]) -> float:
    rows = len(reference) + 1
    cols = len(candidate) + 1
    dp = [[0] * cols for _ in range(rows)]

    for row in range(rows):
        dp[row][0] = row
    for col in range(cols):
        dp[0][col] = col

    for row in range(1, rows):
        for col in range(1, cols):
            cost = 0 if reference[row - 1] == candidate[col - 1] else 1
            dp[row][col] = min(
                dp[row - 1][col] + 1,
                dp[row][col - 1] + 1,
                dp[row - 1][col - 1] + cost,
            )

    return dp[-1][-1] / max(1, len(reference))


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("expected")
    parser.add_argument("candidate")
    parser.add_argument("--max-wer", type=float, default=0.08)
    args = parser.parse_args()

    expected_text = Path(args.expected).read_text(encoding="utf-8")
    candidate_text = Path(args.candidate).read_text(encoding="utf-8")
    expected_words = normalize(expected_text)
    candidate_words = normalize(candidate_text)
    score = word_error_rate(expected_words, candidate_words)

    print(f"WER: {score:.3f} for {args.candidate}")

    if score > args.max_wer:
        diff = difflib.unified_diff(
            expected_text.splitlines(),
            candidate_text.splitlines(),
            fromfile=args.expected,
            tofile=args.candidate,
            lineterm="",
        )
        print("\n".join(diff))
        return 1

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run it for one transcript:

```bash
python scripts/transcript_gate.py \
  regression/expected/product-demo-clear.openai.txt \
  "regression/runs/$RUN_ID/product-demo-clear.txt" \
  --max-wer 0.08
```

Then run it across the entire set:

```bash
for expected in regression/expected/*.txt; do
  name="$(basename "$expected" .openai.txt)"
  python scripts/transcript_gate.py \
    "$expected" \
    "regression/runs/$RUN_ID/$name.txt" \
    --max-wer 0.08
done
```

A passing score does not prove the transcript is perfect. It proves the new
workflow did not drift too far from your reviewed baseline. That is enough to
catch many prompt and provider mistakes before they reach downstream systems.

## Review the Errors That Matter

Do not accept or reject a workflow on a single number. Create a short review
note for every run:

```markdown
# Transcript regression review

Run: 20260512-1042-groq-corrected
Reviewer: Jannik Heuser

## Decision

Rejected for support-call-noisy.mp4. The correction pass changed two product
names and removed the customer's quoted error message.

## Keep

- Better punctuation in product-demo-clear.mp4
- Faster runtime than the OpenAI baseline

## Fix Before Retest

- Add the support product names to regression/prompts/domain_terms.txt
- Retest with --correct disabled for support calls
```

Store it in `regression/notes/$RUN_ID.md`.

This habit matters because transcription failures are often contextual. A word
error rate can catch drift, but reviewers still need to decide which mistakes
break the downstream product. A wrong comma might not matter. A wrong SKU,
patient name, legal term, or error message can be a release blocker.

## Decide Which Setting Owns Each Workflow

Once the regression suite exists, each transcription workflow can have an owner
and a purpose:

| Workflow | Recommended settings | Gate |
| --- | --- | --- |
| Product demos | `--api openai --quality H --temperature 0` | Low WER, product names preserved |
| Support calls | `--api groq --quality H --prompt domain_terms.txt` | Error messages preserved |
| Public captions | `--api openai --quality H --correct` | Human review after correction |
| Internal research | `--api groq --quality M` | Fast enough, acceptable summary input |

The exact provider is less important than making the decision explicit. The
workspace should show why a workflow uses a provider and what would cause the
team to change it.

## Common Issues and Troubleshooting

**Problem:** Sapat says the input is not a valid file or directory.

**Solution:** Check that the path exists inside the Daytona workspace and that
directory runs contain `.mp4` files. Sapat's directory mode only processes files
matching that extension.

**Problem:** `ffmpeg` fails before transcription starts.

**Solution:** Run `ffmpeg -version` inside the workspace. If it is missing,
install it with `sudo apt-get install -y ffmpeg`. If conversion fails for one
file, test that file directly with `ffmpeg -i input.mp4 -vn output.mp3`.

**Problem:** The OpenAI or Groq request fails with an authentication error.

**Solution:** Confirm the `.env` values match the provider selected with
`--api`. Sapat loads `.env` from the project root, so run the command from the
workspace root unless you have exported the variables in the shell.

**Problem:** A corrected transcript is fluent but less faithful.

**Solution:** Keep raw transcription and correction as separate regression
runs. A correction pass can improve readability while changing names, numbers,
or quoted messages. Use `--correct` only where readability matters more than
verbatim fidelity.

**Problem:** The gate fails on harmless punctuation differences.

**Solution:** Adjust normalization, not the baseline. The sample script ignores
punctuation and case before scoring. Add domain-specific normalization only when
the downstream workflow also treats those differences as harmless.

## Production Handoff Checklist

Before a Sapat workflow feeds another AI system, confirm the following:

- The workspace can be recreated from the Sapat repository and documented setup
  commands.
- Every provider key is stored outside Git.
- Golden clips are short, approved for testing, and representative of real
  audio.
- Baseline transcripts were reviewed by a human.
- Prompt files are versioned.
- Candidate transcripts are saved under a unique run ID.
- The regression gate has a clear threshold.
- Reviewer notes explain why a workflow was accepted or rejected.
- Downstream consumers know whether they receive raw or corrected transcripts.

## Conclusion

Sapat already handles the practical transcription loop: convert video, call a
provider, and save text. The missing production habit is measurement. By adding
a small regression suite in Daytona, you can change prompts, providers, quality
settings, and correction behavior without guessing whether transcript quality
survived.

The result is not a heavyweight evaluation platform. It is a simple engineering
ritual: keep representative clips, preserve reviewed baselines, run the same
commands, compare the output, and write down the decision. That is enough to
make transcription safer before it becomes the input to summaries, search,
support tickets, subtitles, or research notes.

## References

- [Sapat repository](https://github.com/nkkko/sapat)
- [Daytona repository](https://github.com/daytonaio/daytona)
- [Daytona installation documentation](https://www.daytona.io/docs/installation/installation/)
