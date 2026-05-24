---
title: 'Amazon Transcribe'
description: 'An AWS speech-to-text service for creating transcripts from audio and video files.'
date: 2026-05-25
author: 'Kleenex Ultrasoft'
---

# Amazon Transcribe

## Definition

Amazon Transcribe is an AWS automatic speech recognition service that converts speech in audio or video files into text. Developers can use it for batch transcription jobs, streaming transcription, subtitles,
call analytics, and other voice processing workflows.

## Context and Usage

In a batch transcription workflow, an application places a media file in Amazon S3, starts a transcription job, waits for the job to complete, and reads the transcript output. This pattern is useful when teams
need managed speech-to-text processing without running local recognition models or custom transcription infrastructure.
