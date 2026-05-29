---
title: 'Async Speech Transcription'
description: 'A speech-to-text workflow that submits audio as a job, polls for completion, and then fetches the transcript.'
date: 2026-05-30
author: 'Lucas Chinook'
---

# Async Speech Transcription

## Definition

Async speech transcription is a speech-to-text pattern where an application uploads audio, creates a transcription job, waits for the service to process that job, and fetches the transcript after completion.

## Context and Usage

Async transcription is useful when audio may be large, processing may take longer than a single HTTP request, or the speech provider offers extra analysis features such as speaker labels, formatting, summaries, or entity extraction.

For command-line tools, the async pattern usually has four parts: upload the media file, submit a job that references the uploaded audio, poll the job status, and write the finished transcript to local output.

That shape keeps the local workflow predictable while still letting the provider run longer processing in the background.
