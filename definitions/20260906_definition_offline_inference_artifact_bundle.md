---
title: 'Offline Inference Artifact Bundle'
description: 'A versioned set of model graphs, vocabularies, and metadata required to run inference without fetching additional model assets.'
date: 2026-09-06
author: 'Noah Winkelman'
---

# Offline Inference Artifact Bundle

## Definition

An offline inference artifact bundle is the complete, versioned collection of
model graphs, token vocabularies, configuration, and applicable license or
metadata files required to run a machine-learning inference task without
fetching additional model assets during execution.

The bundle boundary matters because an ONNX graph alone is often insufficient.
Speech recognition models may also require token files, separate encoder,
decoder, and joiner graphs, language settings, or text-normalization resources.
Recording only one file can make a deployment appear reproducible while leaving
the remaining dependencies mutable or unidentified.

## Context and Usage

A useful bundle manifest records source, version, checksums, model family,
runtime compatibility, and the purpose of each member. The inference adapter
should validate required members before loading the model and fail clearly when
the bundle is incomplete. It should not silently download a replacement or
route private input to a hosted service.

Offline describes the inference data path after setup. Package installation,
artifact acquisition, workspace control planes, storage, logs, and backups may
still involve networks or third parties. Teams should test the final runtime
without outbound access and apply their normal provenance, licensing, access,
retention, and disaster-recovery controls to the model bundle.

The guide to
[running sherpa-onnx with Sapat in Daytona](../guides/20260906_run_sherpa_onnx_transcription_with_sapat_in_daytona.md)
shows a practical bundle made from a SenseVoice ONNX model and its token file.
