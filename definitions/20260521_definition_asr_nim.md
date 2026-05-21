---
title: "ASR NIM"
description: "An ASR NIM is a packaged speech recognition inference service that exposes transcription APIs for turning recorded or streaming audio into text."
date: 2026-05-21
author: "absalonCRC"
---

# ASR NIM

## Definition

An ASR NIM is a packaged automatic speech recognition inference service. It
serves speech-to-text models behind an API so applications can send audio and
receive transcripts without embedding the full model runtime in the application
itself.

## Context and Usage

NVIDIA ASR NIM microservices package speech recognition models, optimized
inference components, and serving APIs into deployable services. In development
workflows, an ASR NIM can sit behind a transcription tool such as Sapat: the tool
prepares the audio file, sends it to the NIM endpoint, and stores the returned
transcript beside the source media.

This pattern is useful when a team wants reproducible local tooling and a
consistent speech model endpoint. Developers can keep API keys and endpoint
configuration in the workspace environment while the application code stays
portable across hosted and self-managed NIM deployments.
