---
title: 'Speech-to-Text (STT)'
description: 'The process of automatically converting spoken audio into written text using machine learning models.'
date: 2026-08-26
author: 'Daniel Wusu'
---

# Speech-to-Text (STT)

## Definition

Speech-to-Text (STT), also called automatic speech recognition (ASR), is the
process of converting spoken language from audio recordings into written text.
Modern STT systems use neural networks trained on large volumes of transcribed
audio to recognize speech, and the output can be plain text, time-stamped
segments, or language identification. A widely used example is OpenAI's
Whisper, an open-source model family that transcribes roughly 99 languages and
can translate non-English audio into English.

## Context and Usage

STT is used wherever audio must become searchable, quotable, or machine
processable. Common applications include transcribing meetings and lectures,
generating captions and subtitles, powering voice assistants, and building
datasets for further AI processing. In practice, STT systems are consumed
either as hosted APIs (such as Azure OpenAI, Groq, DeepInfra, and Google
Cloud), where audio is uploaded and text is returned, or as locally run
engines (such as whisper.cpp, Vosk, Moonshine, and WhisperX), which keep the
audio on the machine in exchange for setup and model-file management. A
pipeline built around STT typically converts video to an audio format accepted
by the recognizer, splits recordings that exceed request size limits, runs the
recognition step, and optionally passes the raw text through a language model
to fix spelling and punctuation.