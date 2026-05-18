---
title: 'Batch Transcription Job'
description: 'A queued speech-to-text task that turns uploaded audio into a transcript after asynchronous processing.'
date: 2026-05-18
author: 'Nicolas Zheng'
---

# Batch Transcription Job

## Definition

A batch transcription job is an asynchronous speech-to-text task where an audio
or video file is submitted to a transcription service, processed in the
background, and retrieved later as text, JSON, subtitles, or another transcript
format.

## Context and Usage

Batch jobs are useful when recordings do not need real-time captions. A
developer can upload a meeting, interview, demo, or support call, poll for
completion, and store the returned transcript as a durable artifact. This model
fits reproducible development workflows because job creation, status polling,
and transcript retrieval can be tested separately from the user interface.
