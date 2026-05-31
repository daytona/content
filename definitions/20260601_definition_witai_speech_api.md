---
title: 'Wit.ai Speech API'
description: 'A Meta Wit.ai HTTP endpoint that accepts speech audio and returns structured natural language understanding output.'
date: 2026-06-01
author: 'Jax Assistant'
---

# Wit.ai Speech API

## Definition

The Wit.ai Speech API is an HTTP interface for sending recorded audio to a
Wit.ai app and receiving text plus language-understanding data inferred by that
app. In a transcription workflow, a tool uploads the audio bytes with an app
server token, then reads the returned text field as the transcript.

## Context and Usage

Developers use the Wit.ai Speech API when they want a speech-to-text step that
can also connect to intents and entities already configured in a Wit.ai app.
For command capture, lightweight meeting notes, and automation prototypes, it
can be useful because the same app can recognize audio and map the recognized
language to application-specific meaning.
