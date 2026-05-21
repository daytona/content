---
title: "Fast Transcription"
description:
  "A speech to text workflow that returns a transcript directly from an uploaded audio file."
date: 2026-05-20
author: "TROGH X"
---

# Fast Transcription

## Definition

Fast transcription is a speech to text workflow where a completed audio file is
sent directly to a transcription API and the transcript is returned in the same
request. It is useful when you want a simple file upload flow and do not need to
manage a separate background job or storage location.

## Context and Usage

Developers use fast transcription for short recordings, product demos, support
clips, meeting notes, and other media that should become text quickly from a
command line or application workflow. In a Daytona workspace, fast transcription
is easy to test because credentials can stay in local environment variables
while the project dependencies and CLI stay reproducible.
