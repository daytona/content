---
title: 'Synchronous Speech Recognition'
description: 'A speech recognition request pattern where one API call sends audio and waits for the transcript response.'
date: 2026-05-20
author: 'Ness'
---

# Synchronous Speech Recognition

## Definition

Synchronous speech recognition is a speech-to-text request pattern where a
client sends audio to a recognition service and waits for the completed
transcript response before the request finishes.

## Context and Usage

Synchronous speech recognition is commonly used for short recordings, smoke
tests, batch scripts, and simple command line tools. It is easier to integrate
than live streaming or asynchronous job polling, but it is best suited to audio
that can be processed within the provider's request limits.
