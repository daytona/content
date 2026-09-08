---
title: 'Speech-to-text API'
description: 'A service interface that accepts recorded speech and returns recognized text.'
date: 2026-09-08
author: 'GoodGuyPeci Design'
---

# Speech-to-text API

## Definition

A speech-to-text API is a programmatic service that receives audio containing
spoken language and returns a text transcription. Applications usually send an
audio file or stream together with settings such as the spoken language and the
desired response format.

## Context and Usage

Speech-to-text APIs are used for meeting notes, subtitles, searchable media,
voice interfaces, and call analysis. A client must prepare audio in a format the
provider accepts, authenticate the request, handle size or duration limits, and
store the returned transcript. Tools such as Sapat hide much of that provider
specific work behind one command-line interface.
