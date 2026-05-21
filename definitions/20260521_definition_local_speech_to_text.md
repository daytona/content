---
title: 'Local Speech-to-Text'
description: 'Speech recognition that runs on local compute instead of sending audio to a hosted transcription API.'
date: 2026-05-21
author: 'Landis Code'
---

# Local Speech-to-Text

## Definition

Local speech-to-text is the process of converting audio into text on local compute, such as a developer workstation, container, or workspace, instead of sending the audio to a hosted transcription API.

## Context and Usage

Local speech-to-text is useful when recordings contain sensitive customer, product, or incident information that should not leave a controlled environment.
It can also reduce API dependencies during development because the transcription engine, model file, and command-line options are part of the local workflow.

The tradeoff is operational ownership.
Teams must install the transcription binary, choose and store model files, allocate enough CPU or GPU resources, and validate the output quality themselves.
