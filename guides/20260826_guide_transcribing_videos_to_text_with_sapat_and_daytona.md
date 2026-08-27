---
title: 'Transcribe Videos to Text with sapat and Daytona'
description:
  'A step-by-step guide to building a speech-to-text pipeline with sapat and running it inside a Daytona workspace.'
date: 2026-08-26
author: 'Daniel Wusu'
tags: ['speech-to-text', 'whisper', 'daytona']
---

# Transcribe Videos to Text with sapat and Daytona

# Introduction

Every AI engineer eventually faces the same problem: a pile of video files that
need to become searchable, quotable, or dataset-ready text. Meeting recordings,
lecture videos, webinars, podcasts, and customer calls all contain valuable
information locked inside audio, and pulling it out by hand does not scale.
Modern [speech-to-text](../definitions/20260826_definition_speech_to_text.md)
models such as OpenAI's Whisper make the task tractable, but wiring a video
file to a transcription API still requires a surprising amount of glue: extract
the audio track, convert it to a format the API accepts, respect per-request
file-size limits, handle long recordings, and write the result somewhere
useful.

That is exactly the problem [sapat](https://github.com/nkkko/sapat) was built
to solve. sapat ("Speech Audio Processing And Transcription") is an open-source
Python command-line tool that automates the entire transcription pipeline.
Point it at a video file or a directory of videos and it converts the video to
a compact audio format with `ffmpeg`, splits files that are too large for a
single API request, sends the audio to one of 28 speech-to-text providers
(Azure OpenAI, Groq, DeepInfra, and even fully local engines like `whisper.cpp`
and Vosk), optionally polishes the raw transcript with an LLM, and saves a
`.txt` file next to your video.

In this guide you will run sapat inside a [Daytona
workspace](https://www.daytona.io/docs/), so the entire environment — Python
version, `ffmpeg`, and Python dependencies — is reproducible and disposable.
By the end you will have transcribed a real video, switched between cloud and
local transcription providers, and learned how to tune the pipeline for
accuracy, quality, and long recordings.

## TL;DR

- sapat converts video to audio with `ffmpeg`, splits oversized files, sends
  the audio to a transcription provider, and writes a `.txt` transcript.
- It ships with a pluggable provider registry that auto-discovers 28 backends:
  Whisper API hosts (Azure OpenAI, Groq, DeepInfra, Lemonfox, Together, Venice,
  xAI, Cloudflare), commercial speech-to-text services, and fully local engines
  (`whisper.cpp`, Vosk, Moonshine, WhisperX).
- Provider availability is detected automatically from API keys set in a `.env`
  file; no code changes are needed to add or remove providers.
- The repository includes a dev container, so creating a Daytona workspace from
  it gives you a ready-to-use transcription environment in seconds.
- Recordings larger than 25 MB are split into chunks automatically before they
  are transcribed, so long videos work without manual preparation.

## Prerequisites

To follow this guide you will need:

- The Daytona CLI installed on your machine. If you have not installed it yet,
  follow the [installation
  instructions](https://www.daytona.io/docs/installation/installation/).
- A GitHub account so you can authenticate your git provider with Daytona.
- A video file (`.mp4`) that you want to transcribe.
- An API key from at least one supported provider. [Groq](https://groq.com)
  offers a generous free tier and is the fastest way to get started; Azure
  OpenAI and DeepInfra also work well.
- Basic comfort with a terminal.

No GPU is required — every transcription in this guide happens through a hosted
API or a small local engine, and the workspace runs entirely in the cloud
(unless you choose a local provider).

## What is speech-to-text and how does Whisper work?

Speech-to-text (also called automatic speech recognition, or ASR) is the task
of converting spoken audio into written text. Classical ASR systems relied on
acoustic and language models tuned per language, but modern systems are end to
end: a neural network takes raw audio in and produces text directly.

[Whisper](https://github.com/openai/whisper) is OpenAI's open-source speech
recognition model, and it is the engine behind most of sapat's cloud
providers. It uses a transformer encoder–decoder architecture and was trained
on roughly 680,000 hours of multilingual and multitask audio collected from the
web. That training data gives it several properties that matter in practice:

- **Multilingual support.** Whisper transcribes about 99 languages and can also
  translate non-English audio into English.
- **Robustness.** It holds up well against background noise, accents, and
  varying recording quality, which is common in real-world videos.
- **Rich output.** Depending on the variant, it can return word-level
  timestamps, detect the spoken language, and even handle speaker segments when
  paired with diarization tools.

A Whisper transcription request is conceptually simple: you send an audio file
along with optional hints such as the spoken `language`, a `prompt` that biases
the model toward domain vocabulary, and a `temperature` that controls
determinism. The API returns the transcribed text. The details of *where* the
model runs vary by provider:

- **OpenAI** hosts Whisper as `whisper-1` on its API.
- **Groq** runs `whisper-large-v3` (and the distilled, English-only
  `distil-whisper-large-v3-en`) on its fast inference hardware.
- **DeepInfra, Together, Venice, and xAI** expose the same Whisper models
  through OpenAI-compatible endpoints.
- **Cloudflare** offers Whisper via Workers AI as `@cf/openai/whisper`.
- **Locally**, you can run quantized `ggml` Whisper models with
  [`whisper.cpp`](https://github.com/ggerganov/whisper.cpp), or use
  independent local engines like Vosk, Moonshine, and WhisperX.

The takeaway for an AI engineer: the model is the same family, but each provider
differs in latency, cost, rate limits, and file-size ceilings. sapat abstracts
those differences behind a single CLI.

## How sapat works: a five-stage pipeline

Under the hood, sapat runs every file through the same pipeline:

1. **Convert** — `ffmpeg` extracts the audio track and re-encodes it into the
   format preferred by the chosen provider.
2. **Split** — if the resulting audio exceeds the provider's upload limit
   (25 MB by default), `ffmpeg` slices it into chunks.
3. **Transcribe** — each chunk (or the whole file) is sent to the provider's
   speech-to-text endpoint.
4. **Correct** *(optional)* — with `--correct`, an LLM fixes spelling and
   punctuation in the raw transcript.
5. **Write and clean up** — the transcript is saved as `<name>.txt`, and the
   temporary audio files are deleted.

![The sapat transcription pipeline](assets/20260826_guide_transcribing_videos_to_text_with_sapat_and_daytona_img1.png)

The pipeline is implemented as a set of small Python modules. `convert.py`
handles audio conversion, `audio_splitter.py` handles chunking, `process.py`
orchestrates the stages, and the `providers/` directory holds one module per
backend. Providers are registered through a tiny plugin system: each module
declares a class that extends the `TranscriptionProvider` base class, sets a
`name`, and lists the environment variables and optional packages it needs.
When you run sapat, it walks the `providers/` directory and only registers
providers whose prerequisites are met — so the list of "available" providers
changes automatically based on the keys in your `.env` file.

### Audio formats and quality presets

Different providers prefer different audio formats. sapat's `convert.py`
supports four of them, and each provider declares its own `preferred_format`:

| Format | Encoding | Typical use |
| ------ | -------- | ----------- |
| MP3 | `L` (22.05 kHz mono 96k), `M` (44.1 kHz mono 96k), `H` (44.1 kHz stereo 160k) | Default for most cloud providers |
| WAV | 16 kHz mono, 16-bit signed (`s16`) | Standard for speech recognition; used by local engines |
| FLAC | 16 kHz mono, lossless | Lossless, smaller than WAV |
| OGG | Opus, 64 kbps 16 kHz mono | Used by Yandex SpeechKit |

For MP3 you control the trade-off between file size and fidelity with the
`--quality` flag (`L`, `M`, or `H`). Since upload limits are about bytes, not
minutes, a lower quality preset lets a longer recording fit into a single API
request. That is why `--quality` exists even though it feels like an odd flag
for a transcription tool.

### The provider registry

Here are the providers sapat currently ships with, the environment variable
that activates each one, and its default model:

| Provider | Environment variables | Default model | Audio format |
| -------- | --------------------- | ------------- | ------------ |
| Azure OpenAI | `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_STT_API_VERSION` | `whisper` | MP3 |
| Groq | `GROQ_API_KEY` | `whisper-large-v3` | MP3 |
| DeepInfra | `DEEPINFRA_API_KEY` | `openai/whisper-large-v3` | MP3 |
| Lemonfox | `LEMONFOX_API_KEY` | `whisper-1` | MP3 |
| Together | `TOGETHER_API_KEY` | `openai/whisper-large-v3` | MP3 |
| Venice | `VENICE_API_KEY` | `whisper-large-v3` | MP3 |
| xAI | `XAI_API_KEY` | `whisper-large-v3` | MP3 |
| Mistral | `MISTRAL_API_KEY` | `voxtral-mini-latest` | MP3 |
| Google Gemini | `GOOGLE_API_KEY` | `gemini-2.0-flash` | MP3 |
| Cloudflare Workers AI | `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN` | `@cf/openai/whisper` | MP3 |
| ElevenLabs | `ELEVENLABS_API_KEY` | `scribe_v2` | MP3 |
| fal.ai | `FAL_KEY` | `fal-ai/whisper` | MP3 |
| Gladia | `GLADIA_API_KEY` | `default` | MP3 |
| Replicate | `REPLICATE_API_TOKEN` | `openai/whisper` | MP3 |
| Sarvam | `SARVAM_API_KEY` | `saaras:v3` | MP3 |
| Soniox | `SONIOX_API_KEY` | `stt-async-v4` | MP3 |
| Speechmatics | `SPEECHMATICS_API_KEY` | `default` | MP3 |
| Symbl.ai | `SYMBL_ACCESS_TOKEN` (or app credentials) | `default` | MP3 |
| Yandex SpeechKit | `YANDEX_API_KEY` (or IAM token) | `general` | OGG |
| Oracle Cloud AI Speech | `ORACLE_COMPARTMENT_ID` + `~/.oci/config` | `default` | MP3 |
| NVIDIA NIM | `NVIDIA_API_KEY` | `nvidia/parakeet-ctc-0.6b-asr` | MP3 |
| Baidu | `BAIDU_API_KEY`, `BAIDU_SECRET_KEY` | `short_form` | WAV |
| Picovoice Leopard | `PICOVOICE_ACCESS_KEY` | `leopard` | WAV |
| LocalAI (self-hosted) | `LOCALAI_BASE_URL`, `LOCALAI_API_KEY` | `whisper-1` | MP3 |
| whisper.cpp | `WHISPER_CPP_BINARY`, `WHISPER_CPP_MODEL_PATH` | `base` | WAV |
| WhisperX | `WHISPERX_BINARY` (default `whisperx`) | `small` | WAV |
| Vosk | `VOSK_MODEL_PATH` | `vosk-model-small-en-us-0.15` | WAV |
| Moonshine | *(none — installed on device)* | `moonshine/base` | WAV |

A few things worth noting from the table. Azure is treated as the default
provider when its keys are present. The OpenAI-compatible providers (DeepInfra,
Lemonfox, Together, Venice, xAI) share a single base implementation because
they all speak the same `/audio/transcriptions` protocol. And the local engines
(`whisper.cpp`, WhisperX, Vosk, Moonshine) need no API key at all, which makes
them great for private or offline transcription — but they require extra Python
packages (`sapat[vosk]`, `sapat[moonshine]`, and so on) and local model files.

## Step 1: Set up a Daytona workspace for sapat

Daytona turns any GitHub repository into a cloud development environment. The
sapat repository ships a [dev
container](https://github.com/nkkko/sapat/tree/main/.devcontainer) based on
Python 3.12 whose `postCreateCommand` installs both `ffmpeg` and the Python
requirements automatically. That means creating a workspace is the whole
installation story.

Start the Daytona server if it is not already running:

```bash
daytona serve
```

Then create a workspace directly from the sapat repository. The `--code` flag
tells Daytona to open the workspace in your IDE once it is ready:

```bash
daytona create https://github.com/nkkko/sapat --code
```

Daytona will clone the repository, build the container, and run the setup
commands. When it finishes you are dropped into a fresh shell inside the
workspace with Python, `ffmpeg`, and all Python dependencies already available.
You can verify the environment with:

```bash
python3 --version
ffmpeg -version | head -n 1
```

Both should print version information, confirming that the dev container did
its job. If you prefer to build this environment yourself instead of using the
provided dev container, you can create an empty Daytona workspace and run the
equivalent setup commands manually:

```bash
sudo apt-get update && sudo apt-get install -y ffmpeg
pip install -r requirements.txt
```

## Step 2: Install sapat in the workspace

The dev container installs the project's dependencies but not the `sapat`
package itself. To get the `sapat` command on your PATH, install the project in
editable mode:

```bash
pip install -e .
```

Now confirm the CLI works:

```bash
sapat --version
sapat --help
```

The `--help` output shows the full command surface. The most important flags
are:

| Flag | Short | Purpose |
| ---- | ----- | ------- |
| `INPUT_PATH` | — | Video file, or directory of `.mp4` files |
| `--provider` | `-p` | Which STT backend to use (defaults to `azure`, then the first available) |
| `--model` | `-m` | Provider-specific model name (or a short alias such as `w` for Whisper) |
| `--language` | `-l` | Spoken language of the audio (default `en`) |
| `--transcription-prompt` | `-t` | Optional text that biases the model toward domain vocabulary |
| `--temperature` | `-temp` | Sampling temperature, 0 to 1 (default 0) |
| `--quality` | `-q` | MP3 quality: `L`, `M`, or `H` (default `L`) |
| `--correct` | — | Run an LLM pass over the transcript to fix spelling and punctuation |

## Step 3: Configure your transcription providers

Provider availability is driven entirely by environment variables. The
repository ships a `.env.example` file that documents every key; copy it and
fill in only the providers you want to use:

```bash
cp .env.example .env
```

Open `.env` in your IDE and set the key for at least one provider. For
Groq, which is the fastest to get going:

```bash
GROQ_API_KEY=your_groq_api_key_here
```

For Azure OpenAI (the default provider), you need the endpoint, an API key,
and the API version:

```bash
AZURE_OPENAI_API_KEY=your_azure_api_key_here
AZURE_OPENAI_ENDPOINT=https://DEPLOYMENTENDPOINTNAME.openai.azure.com
AZURE_OPENAI_STT_MODEL_NAME=whisper
AZURE_OPENAI_STT_API_VERSION=2024-06-01
```

For any OpenAI-compatible provider such as DeepInfra, Lemonfox, Together,
Venice, or xAI, you only need the corresponding API key:

```bash
DEEPINFRA_API_KEY=your_deepinfra_api_key_here
```

The `.env` file is in the repository's `.gitignore`, so your keys stay inside
the workspace and never get committed. sapat loads the file automatically at
startup, and the provider registry only registers backends whose keys are
present. If you set `GROQ_API_KEY` but nothing else, `groq` is the only cloud
provider available — and if you set no keys at all, sapat falls back to the
local engines whose binaries and model files you have installed.

You can see which providers sapat detected by passing an obviously wrong
provider name; the error message lists every currently available backend:

```bash
sapat example.mp4 --provider nope
```

## Step 4: Transcribe your first video

Now it is time to transcribe something real. First, place a `.mp4` file into
the workspace — drag it into your IDE, or download one inside the terminal. For
this example we will transcribe a file called `keynote.mp4` with Groq:

```bash
sapat keynote.mp4 --provider groq
```

sapat prints a short banner showing the provider and model it resolved, then
works through the pipeline with progress spinners:

1. **Converting to MP3...** — `ffmpeg` extracts and re-encodes the audio.
2. **Transcribing audio...** — the audio is uploaded to Groq's
   `whisper-large-v3` endpoint.
3. **Transcription saved to: keynote.txt** — the transcript is written next to
   the source file.
4. **Temporary audio file removed** — the intermediate MP3 is deleted.

Read the result:

```bash
cat keynote.txt
```

You should see the spoken content of the video as plain text. If the recording
contains jargon or product names that Whisper mangles, retry with a prompt that
supplies the vocabulary:

```bash
sapat keynote.mp4 --provider groq --transcription-prompt "SAPAT, Daytona, Groq, Whisper"
```

The prompt is passed to the model as context and improves the spelling of
domain terms without changing the transcript wholesale.

## Step 5: Process a whole directory and tune the output

Pointing sapat at a directory instead of a file transcribes every `.mp4` inside
it:

```bash
sapat ./recordings/ --provider azure
```

sapat walks the directory, picks up all `.mp4` files, and shows a progress bar
as each one is converted and transcribed. The transcripts are written alongside
their videos, which makes batch processing of course recordings or a meeting
archive a one-command operation.

### Language and temperature

If your audio is not English, set the language explicitly — this improves both
accuracy and speed because Whisper does not have to detect the language first:

```bash
sapat entrevista.mp4 --provider deepinfra --language es
```

The `--temperature` flag controls how deterministic the model is. The default
of `0` is greedy decoding and is appropriate for transcription. If you are
experimenting and want the model to consider alternative hypotheses, you can
raise it, but for speech-to-text you will rarely want to.

### Model selection and aliases

Each provider has a default model, but you can override it with `--model`.
Providers that expose Whisper accept short aliases: for example, `-m w` maps to
Whisper, and on Groq `-m dw` maps to the distilled English-only
`distil-whisper-large-v3-en`, which is several times faster at a small accuracy
cost:

```bash
sapat keynote.mp4 --provider groq --model dw
```

### LLM correction

Raw Whisper output is usually clean, but names and punctuation can drift. The
`--correct` flag runs a second LLM pass over the transcript that fixes spelling
discrepancies and adds punctuation and capitalization. Only providers that
support correction accept it — currently Azure OpenAI and Mistral — and sapat
warns you if you ask for correction on a provider that does not:

```bash
sapat keynote.mp4 --provider azure --correct
```

For an AI engineer building a search or summarization pipeline, this correction
pass is a cheap way to make transcripts dramatically more useful downstream.

## Handling long videos: automatic chunking

Most hosted transcription APIs cap uploads at around 25 MB per request. A
one-hour talk at high quality will easily exceed that, which is normally where
transcription tooling gets annoying. sapat handles it for you.

After conversion, `process.py` checks the audio file's size against the
provider's `max_file_size_mb` limit. If it exceeds the limit, `audio_splitter.py`
takes over:

- `ffprobe` reads the audio's duration and bitrate.
- The bitrate is used to compute a segment length that keeps each chunk under
  the limit (with a 30-second floor so you do not end up with hundreds of
  tiny files).
- `ffmpeg` slices the audio with stream copy — no re-encoding — so chunking is
  fast.
- Each chunk is transcribed in sequence, the texts are joined, and the chunk
  files plus their temporary directory are cleaned up in a `finally` block.

You can see this in action with any long file:

```bash
sapat long_seminar.mp4 --provider groq
```

sapat prints something like `File is large (>25MB), splitting into chunks...`
and then a progress bar as it processes each chunk. If a chunk fails, it is
logged as a warning and the remaining chunks still get transcribed, so a single
bad segment does not lose the whole recording.

Because the local engines have no upload ceiling, their `max_file_size_mb` is
effectively infinite and chunking is skipped entirely for them.

## Confirmation

By the end of the guide you should be able to confirm the setup is working in
three quick checks:

```bash
# The CLI is installed and reports a version
sapat --version

# A transcript exists for each input video
ls *.txt

# Temporary audio files were cleaned up
ls *.mp3  # should print nothing (or only files you created yourself)
```

Open one of the `.txt` files and skim it: the text should track the speech in
the video, including names and terms you biased for with
`--transcription-prompt`. If you used `--correct`, punctuation and
capitalization should read like prose rather than a raw ASR dump.

## Common Issues and Troubleshooting

**Problem:** sapat exits with `No providers available. Set API keys in .env or
install optional dependencies.`

**Solution:** You have not configured any provider. Copy `.env.example` to
`.env`, set the API key for the provider you want to use (or install and
configure a local engine like `whisper.cpp` or Vosk), and run sapat again.

**Problem:** sapat says `Provider 'X' is not available. Available: ...`

**Solution:** The provider's environment variables are missing, or its optional
Python package is not installed. Set the right keys in `.env`, and for local
engines install the extra, e.g. `pip install 'sapat[vosk]'` for Vosk or
`pip install 'sapat[moonshine]'` for Moonshine.

**Problem:** `ffmpeg` or `ffprobe` is not found and conversion fails.

**Solution:** `ffmpeg` is required for both conversion and chunking. In the
Daytona dev container it is pre-installed; on a bare environment run
`sudo apt-get install -y ffmpeg` (Debian/Ubuntu) or the equivalent for your
platform.

**Problem:** The provider returns `401 Unauthorized`.

**Solution:** The API key in `.env` is wrong, expired, or the provider name
does not match the key you set. Double-check the variable name in the provider
table above.

**Problem:** Azure fails with a `4xx` error even though the key is correct.

**Solution:** Azure deployments are addressed by name and API version. Confirm
`AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_STT_MODEL_NAME` (the Whisper deployment
name), and `AZURE_OPENAI_STT_API_VERSION` match a deployment that actually
exists in your Azure OpenAI resource.

**Problem:** Transcription is slow or hits rate limits on long videos.

**Solution:** The audio is already chunked, so consider raising `--quality` to
`H` only if accuracy demands it — lower quality presets produce smaller uploads
and fewer rate-limit hits. Alternatively switch to a faster model such as
Groq's `distil-whisper-large-v3-en` (`--model dw`), or run the file through a
local engine for unlimited throughput.

**Problem:** The transcript is empty or full of garbage.

**Solution:** Confirm the audio actually contains speech and that `--language`
matches the spoken language. Add a `--transcription-prompt` with domain terms,
and try a second provider — Whisper variants disagree on noisy audio, and a
different backend often fixes the worst cases.

## Conclusion

You now have a reproducible, multi-provider transcription pipeline running in a
Daytona workspace. You created the workspace straight from the sapat repository
with its dev container, installed the CLI, configured providers through `.env`,
transcribed both a single file and a whole directory, and saw how long
recordings are chunked automatically. You also learned what makes Whisper tick
and why the choice of provider — cloud versus local, fast versus accurate —
matters for real workloads.

From here, the natural next steps are to add a provider you care about (the
plugin system is just one small Python class), wire the `.txt` output into a
document search or summarization stack, or move sensitive recordings onto a
local engine so the audio never leaves your machine. Because everything lives
in a Daytona workspace, you can throw the environment away and recreate it in
seconds whenever you need it again.

## References

- [sapat GitHub repository](https://github.com/nkkko/sapat)
- [sapat README](https://github.com/nkkko/sapat#readme)
- [Daytona Documentation](https://www.daytona.io/docs/)
- [OpenAI Whisper](https://github.com/openai/whisper)
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp)
- [Groq Audio API](https://console.groq.com/docs/speech-text)