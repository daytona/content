---
title: "Oracle Cloud AI Speech"
description: "Oracle Cloud AI Speech is a managed service for converting audio and video speech into text through asynchronous transcription jobs."
date: 2026-05-25
author: "Sebastien Andersson"
---

# Oracle Cloud AI Speech

## Definition

Oracle Cloud AI Speech is a managed speech-to-text service in Oracle Cloud Infrastructure. It accepts audio or video input from Object Storage, creates an asynchronous transcription job, and writes the transcription output back to Object Storage as a JSON result.

## Context and Usage

AI engineers use Oracle Cloud AI Speech when they need transcription in an OCI-based environment, want cloud-hosted batch processing, or already keep media files in Object Storage.

In an application pipeline, the usual flow is to upload an audio object, create a speech transcription job with a compartment OCID and output location, poll the job task until it succeeds, then read the generated transcript JSON from the configured bucket.

The model configuration controls whether the job uses Oracle's standard speech model or a Whisper model variant exposed by OCI. For the standard Oracle model, use explicit locale codes such as `en-US`, `es-ES`, or `pt-BR` rather than short language codes.
