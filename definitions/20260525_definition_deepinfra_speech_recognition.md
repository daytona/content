---
title: 'DeepInfra Speech Recognition'
description: 'DeepInfra Speech Recognition runs Whisper-style audio transcription through hosted inference endpoints.'
date: 2026-05-25
author: 'Justus August'
---

# DeepInfra Speech Recognition

## Definition

DeepInfra Speech Recognition is the use of DeepInfra-hosted automatic speech
recognition models, including Whisper variants, to transcribe uploaded audio
files into text through an API endpoint.

## Context and Usage

Developers use DeepInfra Speech Recognition when they want hosted transcription
without operating speech models or GPU infrastructure themselves. In a Daytona
workspace, it can be combined with command-line tools such as Sapat so media
preparation, API calls, validation, and transcript review happen in a repeatable
development environment.
