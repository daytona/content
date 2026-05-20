---
title: "Run Amazon Transcribe With Sapat in Daytona"
description:
  "Use Daytona to test an Amazon Transcribe backed Sapat workflow for video to text jobs."
date: 2026-05-20
author: "TROGH X"
tags: ["daytona", "aws", "transcription", "python"]
---

# Run Amazon Transcribe With Sapat in Daytona

## Introduction

Sapat is a small Python command line tool for turning video files into text
transcripts. It already handles the local workflow: accept a file or directory,
convert each video to MP3 with FFmpeg, call the selected transcription provider,
and write a `.txt` file beside the original media. That makes Sapat a practical
place to add more speech to text providers without changing the user workflow.

This guide shows how to run Sapat with Amazon Transcribe inside a Daytona
workspace. Daytona gives you a clean Python environment for testing the provider,
while AWS handles the hosted batch transcription job. The result is a repeatable
setup that an AI engineer can use to validate media conversion, S3 upload,
transcription polling, and transcript extraction from one terminal.

Amazon Transcribe is different from the providers already in Sapat. The Boto3
API docs state that a `StartTranscriptionJob` request needs the media file to be
uploaded to an S3 bucket first, then passed as a `MediaFileUri`. This guide uses
that batch workflow directly instead of pretending that Amazon Transcribe accepts
a local file upload the same way OpenAI compatible APIs do.

The companion Sapat implementation for this guide is available here: [Sapat
AWS Transcribe provider PR][sapat-pr].

## TL;DR

- Use Daytona to open a clean Python workspace for the Sapat project.
- Install Sapat in editable mode and make sure FFmpeg is available.
- Configure AWS region, S3 bucket, prefix, polling, and language settings in
  `.env`.
- Run `sapat <video>.mp4 --api aws` to upload the converted MP3, start an Amazon
  Transcribe job, poll until completion, and save the transcript.
- Run the mocked unit tests before spending AWS resources on a real recording.

## What You Will Build

The workflow has five parts:

![Amazon Transcribe Sapat Daytona workflow](assets/20260520_aws_transcribe_sapat_daytona_workflow.svg)

Daytona owns the reproducible workspace. Sapat converts a source video to MP3
and chooses the AWS provider. The provider uploads the MP3 to S3 because Amazon
Transcribe reads batch media from S3. Amazon Transcribe processes the recording
as a background job. When the job completes, Sapat downloads the JSON transcript
and writes plain text beside the original video.

That extra S3 step is the main design difference. It adds setup, but it also
matches the way Amazon Transcribe is designed to process completed recordings.

## Prerequisites

Before starting, you need:

- A GitHub account that can clone or fork repositories.
- Daytona CLI installed. The Daytona getting started guide documents the current
  install command and CLI entry point.
- Docker or another Daytona compatible target for your sandbox.
- Python 3.9 or newer inside the workspace.
- FFmpeg installed in the workspace.
- AWS credentials available through your normal AWS environment, such as
  `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, SSO, or an attached role.
- An S3 bucket in the same AWS region you plan to use for transcription.
- A short recording that you are allowed to process with a cloud transcription
  service.

This guide uses a [batch transcription job][batch-job-definition]. That means
Sapat submits work and waits for completion instead of expecting an immediate
transcript response.

## Step 1: Open the Sapat Project in Daytona

Clone Sapat in your Daytona workspace:

```bash
git clone https://github.com/nibzard/sapat.git
cd sapat
```

If you are creating the workspace from the Daytona CLI, start with:

```bash
daytona create
```

Choose the Sapat repository when prompted, or open a Python sandbox and clone the
repository manually from the terminal. Once the workspace is ready, confirm the
project shape:

```bash
ls pyproject.toml requirements.txt src/sapat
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

After the AWS provider is applied, the CLI help should include the new provider
choice:

```text
-a, --api [openai|groq|azure|aws]
```

## Step 3: Configure AWS Transcribe Settings

Create a local `.env` file in the project root. Do not commit it.

```env
AWS_TRANSCRIBE_REGION=us-east-1
AWS_TRANSCRIBE_S3_BUCKET=your-sapat-media-bucket
AWS_TRANSCRIBE_S3_PREFIX=sapat-transcribe
AWS_TRANSCRIBE_OUTPUT_BUCKET=
AWS_TRANSCRIBE_OUTPUT_PREFIX=sapat-transcripts
AWS_TRANSCRIBE_LANGUAGE_CODE=en-US
AWS_TRANSCRIBE_IDENTIFY_LANGUAGE=false
AWS_TRANSCRIBE_POLL_SECONDS=5
AWS_TRANSCRIBE_MAX_WAIT_SECONDS=900
AWS_TRANSCRIBE_DELETE_UPLOADED_MEDIA=false
AWS_TRANSCRIBE_MAX_FILE_SIZE_MB=100
```

The required setting is `AWS_TRANSCRIBE_S3_BUCKET`. Amazon Transcribe needs an S3
URI for batch media, so the provider uploads Sapat's converted MP3 into that
bucket before starting the job.

Use `AWS_TRANSCRIBE_REGION` to keep the S3 bucket and Transcribe client aligned.
Use `AWS_TRANSCRIBE_OUTPUT_BUCKET` only if you want transcripts written to your
own S3 bucket. If you leave it blank, the provider reads the temporary transcript
URI returned by Amazon Transcribe after the job completes.

## Step 4: Understand the Provider Flow

The AWS provider follows this sequence:

1. Validate that `AWS_TRANSCRIBE_S3_BUCKET` is configured.
2. Validate that Sapat's converted media file exists and has a supported media
   extension.
3. Build a unique Amazon Transcribe job name.
4. Upload the converted MP3 to the configured S3 prefix.
5. Start a Transcribe batch job with `MediaFileUri` set to that S3 object.
6. Send either `LanguageCode` or `IdentifyLanguage` based on your settings.
7. Poll `GetTranscriptionJob` until the job is `COMPLETED` or `FAILED`.
8. Download the transcript JSON from the returned `TranscriptFileUri`.
9. Extract `results.transcripts[0].transcript` and return plain text to Sapat.

The provider returns plain text because Sapat's base class writes string results
directly to the output `.txt` file. Keeping the provider responsible for parsing
AWS JSON avoids leaking provider-specific response shape into the rest of the
CLI.

## Step 5: Validate Before Using AWS Resources

Run the local checks before starting a real Transcribe job:

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
PYTHONPATH=src python -m compileall -q src tests
PYTHONPATH=src python -m sapat.script --help
```

The unit tests mock Boto3 and HTTP calls, so they do not upload files, create AWS
jobs, or spend money. They verify the important pieces of the integration:

- Missing `AWS_TRANSCRIBE_S3_BUCKET` fails with a clear message.
- The provider creates S3 and Transcribe clients in the configured region.
- The converted media file is uploaded to the configured bucket and prefix.
- `StartTranscriptionJob` gets an S3 media URI and normalized language code.
- Completed jobs return transcript text from the JSON result.
- Failed jobs surface the AWS failure reason.

This gives you confidence in the code path before using cloud credentials.

## Step 6: Run One Real Transcription

Copy a short sample video into the workspace:

```bash
mkdir -p samples
cp ~/Downloads/product-demo.mp4 samples/product-demo.mp4
```

Run Sapat with Amazon Transcribe:

```bash
sapat samples/product-demo.mp4 --quality M --language en --api aws
```

Sapat will convert the video to MP3, upload the converted file to S3, start an
Amazon Transcribe job, poll until completion, download the transcript result, and
write:

```text
samples/product-demo.txt
```

Review the output:

```bash
sed -n '1,80p' samples/product-demo.txt
```

Start with one short clip. After you trust the flow, you can pass a directory:

```bash
sapat samples --quality M --language en --api aws
```

Sapat currently scans `.mp4` files when you pass a directory. If your source
recordings are `.wav`, `.flac`, or `.m4a`, run them one by one or extend the
directory loop in a separate patch.

## Step 7: Tune Language and Cleanup Settings

If you know the language, set `AWS_TRANSCRIBE_LANGUAGE_CODE` explicitly:

```env
AWS_TRANSCRIBE_LANGUAGE_CODE=en-US
AWS_TRANSCRIBE_IDENTIFY_LANGUAGE=false
```

If you want AWS to identify the language, switch identification on and remove the
language code:

```env
AWS_TRANSCRIBE_LANGUAGE_CODE=
AWS_TRANSCRIBE_IDENTIFY_LANGUAGE=true
```

For local experiments, keep uploaded media so you can inspect failures:

```env
AWS_TRANSCRIBE_DELETE_UPLOADED_MEDIA=false
```

For repeated workflows, switch cleanup on after you are confident the job works:

```env
AWS_TRANSCRIBE_DELETE_UPLOADED_MEDIA=true
```

The transcript output can also be moved to your own bucket:

```env
AWS_TRANSCRIBE_OUTPUT_BUCKET=your-sapat-media-bucket
AWS_TRANSCRIBE_OUTPUT_PREFIX=sapat-transcripts
```

That makes outputs easier to audit, but it also means you should add lifecycle
rules or manual cleanup for transcript JSON files.

## Common Issues and Troubleshooting

**Problem:** `AWS_TRANSCRIBE_S3_BUCKET is required` appears immediately.

**Solution:** Add the bucket name to `.env` and confirm the file is in the Sapat
project root. The provider cannot start because Amazon Transcribe needs media in
S3.

**Problem:** AWS credentials are not found.

**Solution:** Confirm that the Daytona workspace has the AWS credentials or role
you expect. Run `aws sts get-caller-identity` if the AWS CLI is installed, or
check the environment variables used by Boto3.

**Problem:** The job fails with a media or format error.

**Solution:** Start with MP3, WAV, FLAC, or MP4. Amazon's input documentation
recommends lossless formats such as FLAC or WAV for best results, but Sapat's
existing conversion path creates MP3, which is fine for quick provider testing.

**Problem:** Polling times out.

**Solution:** Increase `AWS_TRANSCRIBE_MAX_WAIT_SECONDS` for longer recordings.
For large files, confirm that the job appears in the Amazon Transcribe console
before raising the timeout.

**Problem:** The transcript JSON is in your S3 bucket but Sapat cannot read it.

**Solution:** Check the bucket policy and credentials. The same AWS identity that
starts the job should be able to read the output object when you configure
`AWS_TRANSCRIBE_OUTPUT_BUCKET`.

## Security and Cost Notes

Treat recordings as sensitive data. Daytona makes the development environment
repeatable, but the provider still uploads audio to S3 and sends it through
Amazon Transcribe. Only process recordings that you are allowed to store and
transcribe in that AWS account.

Also watch cost. The local tests are free because they mock the cloud clients,
but real transcription jobs and S3 storage can produce AWS charges. Validate the
workflow with one short clip before processing a folder.

## Conclusion

You now have a Daytona workflow for testing Sapat with Amazon Transcribe. The
setup respects Amazon Transcribe's S3 based batch model, keeps provider settings
in environment variables, validates the request shape with mocked tests, and
returns plain text to Sapat's existing output path.

From here, you can compare Amazon Transcribe with Sapat's other providers, add
speaker labels or custom vocabulary settings, or turn the workflow into a small
batch pipeline for product demos, interviews, podcasts, and support recordings.

## References

- [Daytona getting started][daytona-getting-started]
- [Daytona CLI reference][daytona-cli]
- [Boto3 StartTranscriptionJob reference][aws-start-job]
- [Amazon Transcribe SDK examples for Python][aws-python-examples]
- [Amazon Transcribe data input and output][aws-input]
- [Sapat AWS Transcribe provider PR][sapat-pr]

[aws-input]: https://docs.aws.amazon.com/transcribe/latest/dg/how-input.html
[aws-python-examples]: https://docs.aws.amazon.com/en_us/code-library/latest/ug/python_3_transcribe_code_examples.html
[aws-start-job]: https://docs.aws.amazon.com/boto3/latest/reference/services/transcribe/client/start_transcription_job.html
[batch-job-definition]: ../definitions/20260520_definition_batch_transcription_job.md
[daytona-cli]: https://www.daytona.io/docs/tools/cli/
[daytona-getting-started]: https://www.daytona.io/docs/en/getting-started/
[sapat-pr]: https://github.com/nibzard/sapat/pull/33
