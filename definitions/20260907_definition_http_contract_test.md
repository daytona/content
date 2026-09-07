---
title: 'HTTP Contract Test'
description: 'A test that checks the request and response agreement at an HTTP integration boundary.'
---

# HTTP Contract Test

## Definition

An HTTP contract test checks whether an application constructs the expected
request and correctly interprets responses at an HTTP interface. It can verify
headers, parameters, body encoding, required fields, and error handling.

A controlled server or HTTP-client substitute can make these checks repeatable
without contacting a paid service. Such a test verifies the application's
handling of the modeled interface. It does not establish that a live service is
available, that a credential works, or that a model's output is accurate.

For example, a transcription provider test can check that audio bytes are sent
as a binary body and that a missing transcript raises an error. Assessing the
recognized words still requires an actual recording and a reference transcript.
