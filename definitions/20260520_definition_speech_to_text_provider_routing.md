---
title: 'Speech-To-Text Provider Routing'
description: 'A rule for selecting which transcription provider and model should process a recording.'
date: 2026-05-20
author: 'Kat Lark'
---

# Speech-To-Text Provider Routing

## Definition

Speech-to-text provider routing is the practice of choosing a transcription
provider, model, and request settings for a recording based on the recording's
language, audio quality, privacy needs, latency expectations, and review goals.

## Context and Usage

Provider routing is useful when a tool supports several speech-to-text services.
A team might route clean product demos to one low-cost model, multilingual
interviews to a model with stronger language support, and regulated recordings
to an approved provider in a specific cloud environment.

Routing rules do not need to be complex. Even a short manifest that records the
provider, model, language, prompt, and audio quality can make transcript reviews
more reproducible and easier to audit.
