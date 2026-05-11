---
title: 'Transcription Provider'
description: 'A service adapter that turns audio into text through a specific speech recognition API.'
date: 2026-05-11
author: 'imyago9'
---

# Transcription Provider

## Definition

A transcription provider is the service-specific adapter that sends audio to a
speech recognition API and converts the response into text that an application
can save, search, summarize, or pass to another model.

## Context and Usage

Provider adapters let a transcription workflow switch between vendors without
rewriting the rest of the pipeline. In a tool like Sapat, the shared workflow is
the same for OpenAI, Groq, Azure OpenAI, or AssemblyAI: convert a video file to
audio, submit that audio to a provider, normalize the result, and write a text
file next to the source media.
