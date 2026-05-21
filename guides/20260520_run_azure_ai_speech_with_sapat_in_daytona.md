---
title: "Run Azure AI Speech With Sapat in Daytona"
description:
  "Use Daytona to test an Azure AI Speech backed Sapat workflow for video to text jobs."
date: 2026-05-20
author: "TROGH X"
tags: ["daytona", "azure", "transcription", "python"]
---

# Run Azure AI Speech With Sapat in Daytona

## Introduction

Sapat is a small Python command line tool for turning video files into text
transcripts. It accepts a file or directory, converts each video to MP3 with
FFmpeg, sends the audio to the selected transcription provider, and saves a
`.txt` file beside the original media.

This guide shows how to run Sapat with Azure AI Speech inside a Daytona
workspace. Daytona gives you a clean Python environment for the CLI and Azure AI
Speech handles the hosted speech to text request. The goal is a repeatable flow
for testing video to text from one terminal without installing project
dependencies directly on your laptop.

Azure AI Speech is different from the Azure OpenAI Whisper provider that Sapat
already had. Azure OpenAI uses an OpenAI compatible audio endpoint. Azure AI
Speech uses the Speech to text REST API and a [fast transcription][fast-transcription-definition]
request with a `definition` payload that includes the target locale.

The companion Sapat implementation for this guide is available here: [Sapat
Azure AI Speech provider PR][sapat-pr].

## TL;DR

- Use Daytona to open a clean Python workspace for the Sapat project.
- Install Sapat in editable mode and make sure FFmpeg is available.
- Configure an Azure AI Speech key plus either a region or resource endpoint in
  `.env`.
- Run `sapat <video>.mp4 --api azurespeech` to convert the video, submit the
  MP3 to Azure AI Speech, and save the transcript.
- Run the unit tests before using a real Azure resource.

## What You Will Build

The workflow has four parts:

![Azure AI Speech Sapat Daytona workflow](assets/20260520_azure_speech_sapat_daytona_workflow.svg)

Daytona owns the reproducible workspace. Sapat converts the source video to MP3
and chooses the Azure AI Speech provider. The provider sends the converted audio
file to the Speech to text fast transcription endpoint. Azure returns the
transcript data and Sapat writes plain text beside the original video.

This direct upload flow is the main reason Azure AI Speech is a good fit for a
simple Sapat provider. There is no S3 bucket or long background polling loop to
manage for the basic case.

## Prerequisites

Before starting, you need:

- A GitHub account that can clone or fork repositories.
- Daytona CLI installed. The Daytona installation guide documents the current
  install command and CLI entry point.
- Docker or another Daytona compatible target for your sandbox.
- Python 3.9 or newer inside the workspace.
- FFmpeg installed in the workspace.
- An Azure AI Speech resource with an API key.
- Either the Azure region for that resource or the full resource endpoint.
- A short recording that you are allowed to process with a cloud transcription
  service.

## Step 1: Open the Sapat Project in Daytona

Create a Daytona workspace from the Sapat repository:

```bash
daytona create https://github.com/nibzard/sapat --code
```

If you prefer to start with a generic Python workspace, clone Sapat manually:

```bash
git clone https://github.com/nibzard/sapat.git
cd sapat
```

If the Azure AI Speech provider has not been merged yet, fetch the companion
branch from the pull request fork:

```bash
git remote add troghx https://github.com/troghx/sapat.git
git fetch troghx elliot-azure-ai-speech-provider
git switch -c azure-ai-speech FETCH_HEAD
```

Confirm the project shape:

```bash
ls pyproject.toml requirements.txt src/sapat
ls src/sapat/transcription
```

The package code should be under `src/sapat`, with transcription providers under
`src/sapat/transcription`.

## Step 2: Install Sapat and FFmpeg

Install the package in editable mode:

```bash
python -m pip install -e .
```

Editable mode matters because provider code changes become available immediately
when you run the CLI again.

Install FFmpeg if your workspace does not already include it:

```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

Then check both entry points:

```bash
python -m sapat.script --help
ffmpeg -version | head -n 1
```

After the Azure AI Speech provider is applied, the CLI help should include the
new provider choice:

```text
-a, --api [openai|groq|azure|azurespeech]
```

## Step 3: Configure Azure AI Speech Settings

Create a local `.env` file in the project root. Do not commit it.

```env
AZURE_SPEECH_API_KEY=your_azure_speech_key_here
AZURE_SPEECH_REGION=eastus
AZURE_SPEECH_ENDPOINT=
AZURE_SPEECH_API_VERSION=2025-10-15
AZURE_SPEECH_MAX_FILE_SIZE_MB=250
```

The required value is `AZURE_SPEECH_API_KEY`. The provider also accepts
`AZURE_SPEECH_KEY` for people who already use that shorter name in local scripts.

Use one of these endpoint options:

- Set `AZURE_SPEECH_REGION`, such as `eastus`, and let Sapat build the regional
  endpoint.
- Set `AZURE_SPEECH_ENDPOINT` to the full resource endpoint, such as
  `https://your-resource.cognitiveservices.azure.com`.

If you use both, `AZURE_SPEECH_ENDPOINT` wins. Keep `.env` out of Git because it
contains cloud credentials.

## Step 4: Understand the Provider Flow

The Azure AI Speech provider follows this sequence:

1. Validate that a Speech API key is available.
2. Validate that either a region or endpoint is configured.
3. Validate the converted audio file and its size.
4. Map a short language value like `en` or `es` to a locale like `en-US` or
   `es-ES`.
5. Build a fast transcription `definition` payload with the locale.
6. Upload the audio file to the Speech to text REST endpoint.
7. Read the `combinedPhrases` text from the JSON response.
8. Return plain text to Sapat so the base CLI can write the `.txt` file.

The provider returns plain text because Sapat's base class writes string results
directly to the output file. Keeping the provider responsible for parsing Azure
JSON avoids leaking provider specific response shape into the rest of the CLI.

## Step 5: Validate Before Using Azure Resources

Run the local checks before starting a real transcription:

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
PYTHONPATH=src python -m compileall -q src tests
PYTHONPATH=src python -m sapat.script --help
```

The tests mock HTTP calls, so they do not upload audio or spend Azure credits.
They verify the important pieces of the integration:

- Missing Azure Speech settings fail with a clear message.
- Regional endpoints and full endpoint overrides are both supported.
- The request uses the `Ocp-Apim-Subscription-Key` header.
- The request sends a `definition` payload with the expected locale.
- The provider extracts transcript text from `combinedPhrases`.
- The CLI help lists `azurespeech` as a supported provider.

## Step 6: Run One Real Transcription

Copy a short sample video into the workspace:

```bash
mkdir -p samples
cp ~/Downloads/product-demo.mp4 samples/product-demo.mp4
```

Run Sapat with Azure AI Speech:

```bash
sapat samples/product-demo.mp4 --quality M --language en --api azurespeech
```

Sapat will create `samples/product-demo.mp3`, submit it to Azure AI Speech, save
the transcript as `samples/product-demo.txt`, and remove the temporary MP3 when
the run finishes.

Check the output:

```bash
cat samples/product-demo.txt
```

If the transcript looks empty or incomplete, rerun with a clearer recording and
confirm that the language option matches the media language. You can pass a full
locale when needed:

```bash
sapat samples/spanish-demo.mp4 --quality M --language es-ES --api azurespeech
```

## Common Issues and Troubleshooting

**Problem:** The command says Azure Speech configuration is missing.

**Solution:** Confirm `.env` exists in the Sapat project root and includes
`AZURE_SPEECH_API_KEY` plus either `AZURE_SPEECH_REGION` or
`AZURE_SPEECH_ENDPOINT`.

**Problem:** Azure returns an authorization error.

**Solution:** Check that the key belongs to the same Speech resource as your
region or endpoint. If you copied the key from another resource, rotate back to
the correct one and try again.

**Problem:** The file format is rejected before the request is sent.

**Solution:** Start with an `.mp4` source and let Sapat convert it to MP3. If you
call the provider directly, use a supported audio extension such as `.mp3`,
`.wav`, `.flac`, `.ogg`, `.opus`, `.wma`, `.aac`, `.amr`, or `.webm`.

**Problem:** The transcript is in the wrong language.

**Solution:** Pass a full Azure locale with `--language`, for example `en-US`,
`es-ES`, or `pt-BR`. Short values are mapped for common languages, but an exact
locale is safer when the recording has a known region.

## Conclusion

You now have a reproducible Daytona workspace that can run Sapat with Azure AI
Speech. The workflow keeps your local machine clean, keeps secrets in `.env`,
and gives you a simple command for turning a video into a transcript with
`--api azurespeech`.

From here, you can extend the provider with more Azure Speech options, add sample
fixtures for team onboarding, or wire the transcript output into downstream
summaries, search indexes, or documentation workflows.

## References

- [Sapat Azure AI Speech provider PR][sapat-pr]
- [Azure Speech to text REST API: transcribe][azure-transcribe-api]
- [Azure AI Speech fast transcription guide][azure-fast-transcription]
- [Daytona documentation][daytona-docs]

[sapat-pr]: https://github.com/nibzard/sapat/pull/38
[azure-transcribe-api]: https://learn.microsoft.com/en-us/rest/api/speechtotext/transcriptions/transcribe?view=rest-speechtotext-2025-10-15
[azure-fast-transcription]: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/fast-transcription-create
[daytona-docs]: https://www.daytona.io/docs/
[fast-transcription-definition]: /definitions/20260520_definition_fast_transcription.md
