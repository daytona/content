---
title: "Batch Transcription Job"
description:
  "A background speech to text task that processes a completed media file and stores the transcript result."
date: 2026-05-20
author: "TROGH X"
---

# Batch Transcription Job

## Definition

A batch transcription job is a background task that converts an existing audio
or video recording into a text transcript. The job usually reads a completed
media file from storage, processes it asynchronously, and writes a transcript
result when processing finishes.

## Context and Usage

Developers use batch transcription jobs for recordings that do not need real-time streaming, such as interviews, demos, podcasts, product reviews, support
calls, and meeting archives. In a Daytona workspace, a batch job can be tested
from a reproducible project environment while cloud credentials stay in local
environment variables.
