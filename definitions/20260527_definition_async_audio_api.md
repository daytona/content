---
title: "Async audio API"
description:
  "An async audio API accepts recorded audio, processes it as a background job,
  and returns transcript data after the job completes."
date: 2026-05-27
author: "jtc268"
tags: ["audio", "transcription", "api"]
---

# Async audio API

An async audio API processes recorded audio outside the original request and
returns a job or conversation identifier that clients can poll or receive
through a webhook. This pattern is useful when audio files are too large or too
slow to transcribe during a single HTTP request.

In a transcription workflow, the client uploads or links to an audio file, stores
the returned job ID, waits until processing completes, and then fetches the
transcript or conversation messages from a follow-up endpoint.
