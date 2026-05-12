---
title: 'Asynchronous Transcription Job'
description: 'A speech-to-text workflow that submits audio, waits for processing, and retrieves the transcript later.'
date: 2026-05-12
author: '137985990'
---

# Asynchronous Transcription Job

## Definition

An asynchronous transcription job is a speech-to-text workflow where a client
uploads or points to an audio file, receives a job identifier, waits while the
provider processes the audio, and retrieves the transcript after the job is
complete.

## Context and Usage

Asynchronous jobs are common for longer audio, larger files, or providers that
separate upload, processing, and transcript retrieval. They require code to
handle job submission, status polling, timeout behavior, failure states, and
the final transcript download.
