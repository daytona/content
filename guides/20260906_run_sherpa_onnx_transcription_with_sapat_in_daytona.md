---
title: 'Run Offline sherpa-onnx ASR with Sapat'
description:
  'Build a reproducible Daytona workspace for local multilingual transcription with Sapat, sherpa-onnx, and an explicit ONNX model bundle.'
date: 2026-09-06
author: 'Noah Winkelman'
tags: ['daytona', 'sherpa-onnx', 'speech-to-text']
---

# Run Offline sherpa-onnx ASR with Sapat

A speech-to-text demo is easy to start and surprisingly hard to reproduce. A
package update changes the runtime. A model download changes without being
recorded. One engineer tests on a GPU while another uses a laptop CPU. The
result may still be called “local transcription,” even when the first run
quietly fetches hundreds of megabytes from the network.

This guide removes those ambiguities. You will run Sapat's new `sherpa_onnx`
provider inside a Daytona workspace, select a model family explicitly, keep the
model files in a visible directory, and record the artifacts used for a run.
The example uses the quantized SenseVoice model published by the sherpa-onnx
project. It recognizes English, Mandarin Chinese, Cantonese, Japanese, and
Korean without sending source audio to a hosted transcription API.

The workflow is local after setup, but not magically air-gapped. Package and
model downloads require network access, and the privacy of a Daytona workspace
still depends on its storage, access, and retention controls. The useful claim
is narrower: once the environment and model bundle are present, the provider
performs ASR inference in the workspace and requires no API key.

## TL;DR

- Install the exact Sapat implementation behind
  [PR #78](https://github.com/nibzard/sapat/pull/78), including its
  `sherpa_onnx` optional dependency.
- Download an official sherpa-onnx model bundle into a deliberate, persistent
  directory; the provider never downloads models implicitly.
- Point `SHERPA_ONNX_MODEL_PATH` and `SHERPA_ONNX_TOKENS_PATH` at the two files
  required by SenseVoice.
- Run `sapat ... --provider sherpa_onnx --model sense_voice` against an MP3 or
  MP4 file. Sapat prepares mono 16-bit WAV audio before local inference.
- Preserve package versions, input and output checksums, model checksums, and
  the command used. “It ran locally” is not the same as a reproducible result.

![Sapat and sherpa-onnx workflow](assets/20260906_run_sherpa_onnx_transcription_with_sapat_in_daytona_workflow.svg)

## What the provider adds

Sapat already normalizes the outer workflow: select a provider, prepare audio,
transcribe it, and write a same-stem text file. The `sherpa_onnx` provider adds
an offline inference path while keeping model ownership explicit. It supports
three sherpa-onnx model families:

| Model family | Required files | Typical use |
| --- | --- | --- |
| `sense_voice` | model and tokens | Multilingual, compact example used here |
| `whisper` | encoder, decoder, and tokens | Whisper models exported for sherpa-onnx |
| `transducer` | encoder, decoder, joiner, and tokens | Zipformer and compatible transducers |

This is an [offline inference artifact bundle](../definitions/20260906_definition_offline_inference_artifact_bundle.md):
the model graph and its companion vocabulary are treated as one versioned
unit. The provider checks every declared file before creating a recognizer. It
does not guess missing paths, fetch a default model, or fall back to a hosted
service.

The provider also exposes `SHERPA_ONNX_NUM_THREADS` and
`SHERPA_ONNX_EXECUTION_PROVIDER`. Start with two CPU threads. Move to CUDA or
Core ML only after the installed sherpa-onnx package and Daytona workspace
actually expose a compatible runtime.

## Prerequisites

Use an active Daytona workspace with a Linux terminal and enough persistent
disk for Python packages, the compressed model archive, its extracted files,
and your source media. The quantized SenseVoice model file is roughly 228 MB;
allow additional space for the archive, tokens, and environment.

You also need:

- Python 3.8 or newer;
- Git, `curl`, `tar`, and `ffmpeg`;
- an MP3 or MP4 recording you are authorized to process; and
- network access during setup.

Create or open the workspace using the current
[Daytona documentation](https://www.daytona.io/docs/). This guide starts in its
terminal because Daytona's workspace interfaces can evolve independently of
the transcription pipeline.

## Prepare a repeatable workspace

Create separate directories for source media, model artifacts, and run
evidence. Keeping them separate prevents a cleanup step from being mistaken for
data loss and makes it obvious which files must persist between sessions.

```bash
mkdir -p ~/sherpa-sapat-demo/{inputs,models,evidence}
cd ~/sherpa-sapat-demo

sudo apt-get update
sudo apt-get install -y ffmpeg git curl bzip2 python3-venv

python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
```

Record the foundation before adding Sapat:

```bash
python --version | tee evidence/python-version.txt
ffmpeg -version | head -n 1 | tee evidence/ffmpeg-version.txt
uname -a | tee evidence/workspace-kernel.txt
```

These files do not prove identical hardware or a bit-for-bit image. They do
make silent environment differences easier to spot when two runs disagree.

## Install the exact Sapat provider revision

The provider is in the companion
[Sapat implementation PR](https://github.com/nibzard/sapat/pull/78). Install
its pinned commit, which includes provider packaging and source-preservation
fixes, rather than a moving branch:

```bash
python -m pip install \
  "sapat[sherpa_onnx] @ git+https://github.com/nwinkelman2/sapat.git@7c33d9022ce4f00d7d47c0b9ebf774b6159bd529"

python -m pip show sapat sherpa-onnx numpy
python -m pip freeze > evidence/python-packages.txt
sapat --version
```

Confirm that dynamic provider discovery can see the optional package:

```bash
python - <<'PY'
from sapat.providers import get_available_providers

providers = get_available_providers()
assert "sherpa_onnx" in providers, sorted(providers)
print("sherpa_onnx provider is available")
PY
```

If this fails, make sure the virtual environment is active and inspect
`python -m pip show sherpa-onnx`. Sapat registers an optional provider only when
its dependency imports successfully.

## Download and inventory SenseVoice

Download the official quantized SenseVoice archive from the sherpa-onnx release
area. The archive includes `model.int8.onnx`, `tokens.txt`, and small test WAVs
for its supported languages.

```bash
cd ~/sherpa-sapat-demo/models

MODEL_ARCHIVE=sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17.tar.bz2
MODEL_URL="https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/${MODEL_ARCHIVE}"

curl --fail --location --remote-name "$MODEL_URL"
sha256sum "$MODEL_ARCHIVE" | tee ../evidence/model-archive.sha256
tar -xjf "$MODEL_ARCHIVE"

MODEL_DIR="$PWD/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17"
test -s "$MODEL_DIR/model.int8.onnx"
test -s "$MODEL_DIR/tokens.txt"
sha256sum "$MODEL_DIR/model.int8.onnx" "$MODEL_DIR/tokens.txt" \
  | tee ../evidence/model-files.sha256
```

The recorded hashes identify the bytes you used; they do not independently
establish the publisher's authenticity. In a controlled organization, compare
them with an approved artifact manifest or internal registry before inference.
Keep the model's included license and README with the bundle instead of copying
only the ONNX file.

## Configure Sapat without credentials

Return to the project directory and create `.env` with absolute paths. Quoting
the here-document marker prevents the shell from expanding `$MODEL_DIR` too
early, so replace the placeholder with the actual directory printed above.

```bash
cd ~/sherpa-sapat-demo
cat > .env <<'ENV'
SHERPA_ONNX_MODEL_TYPE=sense_voice
SHERPA_ONNX_MODEL_PATH=/home/daytona/sherpa-sapat-demo/models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17/model.int8.onnx
SHERPA_ONNX_TOKENS_PATH=/home/daytona/sherpa-sapat-demo/models/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17/tokens.txt
SHERPA_ONNX_NUM_THREADS=2
SHERPA_ONNX_EXECUTION_PROVIDER=cpu
SHERPA_ONNX_USE_ITN=true
ENV
```

Daytona usernames and home paths may differ, so run `pwd` and correct both
artifact paths. `SHERPA_ONNX_USE_ITN=true` enables SenseVoice's inverse text
normalization, which can improve punctuation and number rendering. If exact raw
token output matters to your evaluation, set it to `false` and record that
choice.

No secret belongs in these settings. They are local paths and runtime choices.
You may still exclude `.env` from version control because absolute workspace
paths are machine-specific.

## Transcribe a controlled sample

Copy an authorized MP3 to `inputs/sample-en.mp3`, then capture its identity and
basic media facts without printing its content:

```bash
sha256sum inputs/sample-en.mp3 | tee evidence/input.sha256
ffprobe -v error -show_entries stream=codec_name,channels,sample_rate \
  -show_entries format=duration \
  -of default=noprint_wrappers=1 inputs/sample-en.mp3 \
  | tee evidence/input-media.txt
```

Run the provider explicitly:

```bash
sapat inputs/sample-en.mp3 \
  --provider sherpa_onnx \
  --model sense_voice \
  --language en \
  --quality L
```

Sapat converts the MP3 to mono 16-bit PCM WAV at 16 kHz, the provider loads the
declared ONNX model and token vocabulary, sherpa-onnx decodes the waveform in
the workspace, and Sapat writes `inputs/sample-en.txt`. Conversion uses a private
temporary directory that is removed after processing, including when conversion,
transcription, correction, or output writing fails.

The pinned revision preserves the source recording and any existing same-stem
WAV file. It also converts direct WAV input to the required channel count and
sample format, so a stereo WAV can follow the same workflow. Older revisions
used the same-stem WAV path as temporary storage; use the pinned revision above
to avoid that source-file deletion bug.

Confirm that the source still matches the checksum recorded before the run:

```bash
sha256sum --check evidence/input.sha256
```

## Validate the transcript and the offline boundary

Check that the output exists and is not empty before reading it:

```bash
test -s inputs/sample-en.txt
wc -w inputs/sample-en.txt | tee evidence/transcript-word-count.txt
sha256sum inputs/sample-en.txt | tee evidence/transcript.sha256
```

Review the text against the recording. A successful function call proves only
that a transcript was produced. For accuracy work, create a human-reviewed
reference transcript and calculate word error rate with a documented
normalization policy. Punctuation, case folding, and number formatting can
otherwise make comparisons misleading.

To test the offline claim, finish all package and model downloads first. Then
run a second authorized sample in a workspace session with outbound networking
disabled by your Daytona policy. A successful second run demonstrates that the
transcription path no longer needs a hosted API. It does not prove that every
workspace service, log, backup, or mounted volume is private.

Repeat the same input with the same package freeze, model hashes, thread count,
execution provider, and command. Matching transcript hashes are evidence of
repeat output under those conditions. Different hashes are a signal to inspect
runtime or configuration drift, not automatically a model defect.

## Use another sherpa-onnx model family

The same provider can load Whisper and transducer exports. For Whisper, set
`SHERPA_ONNX_MODEL_TYPE=whisper` and provide:

```dotenv
SHERPA_ONNX_ENCODER_PATH=/models/whisper/encoder.int8.onnx
SHERPA_ONNX_DECODER_PATH=/models/whisper/decoder.int8.onnx
SHERPA_ONNX_TOKENS_PATH=/models/whisper/tokens.txt
```

Then pass `--model whisper`. For a transducer, use `--model transducer` and add
`SHERPA_ONNX_JOINER_PATH`. Files from different exports are not interchangeable.
Treat each family as a complete bundle and follow the matching sherpa-onnx model
documentation.

## Troubleshooting

**`Provider 'sherpa_onnx' is not available`:** Activate `.venv`, check
`python -m pip show sherpa-onnx`, and reinstall the pinned Sapat extra. Provider
discovery intentionally skips optional integrations whose packages cannot be
imported.

**A model path is missing:** Run `pwd`, `ls -lh` each path in `.env`, and remove
quotes accidentally copied into the value. The provider fails before inference
when any required model member is empty or absent.

**The WAV is rejected:** Use the pinned Sapat CLI so its conversion step prepares
mono, 16-bit PCM WAV input. If calling the provider directly, convert the audio
first. A `.wav` extension does not guarantee that channel count, sample width,
or container contents are correct.

**CUDA fails or is unexpectedly slow:** Restore
`SHERPA_ONNX_EXECUTION_PROVIDER=cpu` and establish a baseline. A provider name
does not install GPU drivers, expose an accelerator to the workspace, or select
a CUDA-enabled sherpa-onnx wheel.

**The transcript language is wrong:** Pass one of SenseVoice's supported
language codes (`en`, `zh`, `yue`, `ja`, or `ko`) or use the model's automatic
language mode intentionally. The `--language` flag cannot add a language the
chosen model was not trained to recognize.

**The process is killed while loading:** Inspect workspace memory and disk
limits. The compressed download size is not the model's peak runtime memory.
Start with the quantized model, CPU execution, and a short sample before scaling
to long recordings.

## Conclusion

You now have a Daytona-hosted transcription workflow whose runtime, model
files, input, output, and execution settings are inspectable. Sapat supplies the
consistent CLI and audio preparation; sherpa-onnx performs local inference; the
artifact and environment records make the result reviewable instead of merely
repeatable by luck.

The important design choice is explicitness. The provider does not hide a model
download or swap in a cloud API when local configuration is incomplete. That
fail-closed behavior makes initial setup more deliberate, but it also makes the
offline and reproducibility claims meaningful.

## References

- [Sapat sherpa-onnx provider PR](https://github.com/nibzard/sapat/pull/78)
- [sherpa-onnx Python OfflineRecognizer API](https://github.com/k2-fsa/sherpa-onnx/blob/master/sherpa-onnx/python/sherpa_onnx/offline_recognizer.py)
- [SenseVoice model instructions](https://k2-fsa.github.io/sherpa/onnx/sense-voice/pretrained.html)
- [sherpa-onnx repository](https://github.com/k2-fsa/sherpa-onnx)
- [Sapat repository](https://github.com/nibzard/sapat)
- [Daytona documentation](https://www.daytona.io/docs/)
