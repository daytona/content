---
title: "Service Instance Transcription"
description: "Service instance transcription sends prepared audio to a cloud speech-to-text endpoint that is scoped to one provider account or deployment."
date: 2026-05-30
author: "Lucas Chinook"
---

# Service Instance Transcription

## Definition

Service instance transcription is a speech-to-text workflow where audio is sent
to a cloud service URL that belongs to a specific provider instance, region, or
deployment. Instead of calling a single global endpoint, the client combines an
account-specific service URL with an API key or access token, then requests a
transcript for a prepared audio file.

## Context and Usage

This pattern is common for enterprise speech platforms because credentials,
region, data handling rules, and available models are often tied to a service
instance. IBM Watson Speech to Text is one example: a project stores an API key
and a service URL, then calls the instance's `/v1/recognize` endpoint with a
content type such as `audio/wav`.

Inside a reproducible development environment, service instance transcription
is easier to operate safely. The workspace can keep secrets in `.env`, convert
audio into a provider-supported format, run the same transcription command
across test clips, and document which model was used. This makes transcripts
more auditable than a one-off upload from a developer laptop.
