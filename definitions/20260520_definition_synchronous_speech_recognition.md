---
title: 'Synchronous Speech Recognition'
description: 'A speech-to-text request pattern where one audio file is uploaded and one completed transcript response is returned.'
date: 2026-05-20
author: 'Kat Lark'
---

# Synchronous Speech Recognition

## Definition

Synchronous speech recognition is a speech-to-text request pattern where an
application uploads a prerecorded audio file and waits for the service to return
the completed transcript in the same request-response cycle.

## Context and Usage

Synchronous recognition is useful for short recordings, smoke tests, demos, and
batch workflows where each file can be processed independently. It is simpler
than streaming or asynchronous job APIs because the client does not need to keep
a socket open, poll a job endpoint, or store intermediate job IDs.

For longer media, real-time captions, or high-volume pipelines, asynchronous or
streaming recognition is often a better fit. A tool like Sapat can still use a
synchronous API effectively when it converts one local file, submits it to a
speech provider, and writes the returned transcript beside the original media.
