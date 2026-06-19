---
title: 'signed api request'
description:
  'A signed API request includes a cryptographic signature that proves who sent
  the request and whether the request body was changed in transit.'
---

# signed api request

## Definition

A signed API request is an HTTP request that carries a cryptographic signature
derived from the request method, path, headers, body, timestamp, and a secret
key. The receiving service recalculates the signature and accepts the request
only when both signatures match.

Signed requests are common in cloud APIs because they avoid sending the secret
key directly over the network. They also make replay and tampering harder: if a
timestamp, header, or request body changes, the computed signature no longer
matches.

For AI engineering workflows, signed requests matter when a provider does not
use a simple bearer token. A transcription pipeline might call a speech API that
requires provider-specific signing, so the code needs deterministic request
construction, stable JSON serialization, clear environment variables, and mock
tests that validate the signature headers without exposing real credentials.
