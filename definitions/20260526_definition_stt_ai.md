---
title: 'STT.ai'
description: 'A speech-to-text API for transcribing audio and video files with REST endpoints, diarization, and multiple output formats.'
date: 2026-05-26
author: 'abridegan-bit'
---

# STT.ai

## Definition

STT.ai is a speech-to-text service that exposes REST and WebSocket APIs for
transcribing audio and video files. Its REST API accepts multipart file uploads
and can return transcript text, JSON segments, subtitles, speaker labels, and
word-level timing information depending on the request options.

## Context and Usage

Developers can use STT.ai when they need a transcription API that works with
common media formats and can be called from standard HTTP clients. In a Daytona
workspace, it can be wired into command-line tools such as Sapat so audio
processing, API configuration, and transcript validation happen in a repeatable
development environment.
