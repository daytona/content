---
title: 'Asynchronous Transcription Job'
description:
  'An asynchronous transcription job submits audio for background processing,
  then polls or waits for a callback before retrieving the finished transcript.'
date: 2026-05-30
author: 'Attaboy11'
---

# Asynchronous Transcription Job

## Definition

An asynchronous transcription job is a speech-to-text workflow where an audio or
video file is submitted to a provider for background processing. Instead of
returning the complete transcript in the first response, the provider returns a
job identifier. The client later checks that job identifier, or receives a
webhook callback, and downloads the transcript after processing finishes.

## Context and Usage

Asynchronous jobs are common for pre-recorded media because transcription can
take longer than a normal HTTP request timeout. They also make retries and batch
workflows easier: a tool can submit media, store the job ID, poll status, and
fetch the transcript only when the job is marked complete.

In Sapat, an asynchronous provider can fit into a repeatable local workflow:
convert a video to the provider's preferred audio format, submit it to the
provider, poll for completion, and write the transcript next to the source file.
That pattern is useful in Daytona workspaces because the setup can be repeated
from a clean development environment without relying on machine-specific tools.
