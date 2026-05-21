---
title: "Run an AI Spec Regression Sprint in Daytona"
description:
  "Use Daytona, Omni Engineer, and Claude Engineer to turn one bug report into
  a tested patch without leaking credentials."
date: 2026-05-21
author: "Landis Code"
tags: ["daytona", "ai-engineering", "devcontainer", "testing"]
---

# Run an AI Spec Regression Sprint in Daytona

## Introduction

AI engineering agents are useful when they can see enough of a project to make
grounded suggestions. They are risky when they run in a long-lived local
checkout full of old branches, stale dependencies, and untracked secrets. A
Daytona workspace gives the agent a clean place to work, and a
`devcontainer.json` gives that workspace the same runtime every time it opens.

This article shows a spec-to-regression workflow with
[Omni Engineer](https://github.com/Doriandarko/omni-engineer) and
[Claude Engineer](https://github.com/Doriandarko/claude-engineer). The example
bug is small on purpose: a Markdown heading slug helper handles the first
duplicate heading, but fails when the same heading appears three times. Omni
Engineer scouts the code and produces the plan. Claude Engineer pressure-tests
the plan, writes the [regression test](../definitions/20260521_definition_regression_test.md),
and reviews the patch before the developer lands it.

The companion Dev Container pull requests are:

- [Doriandarko/omni-engineer#37](https://github.com/Doriandarko/omni-engineer/pull/37)
- [Doriandarko/claude-engineer#261](https://github.com/Doriandarko/claude-engineer/pull/261)

Both configurations keep credentials out of source control. They expect API
keys to come from the Daytona workspace environment or from a local `.env` file
inside the workspace.

## TL;DR

- Use Daytona to create clean AI-engineering workspaces instead of running
  agents in a personal checkout.
- Add a `.devcontainer/devcontainer.json` to each agent repo so Python,
  dependencies, ports, and editor extensions are reproducible.
- Pass `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, and optional provider keys as
  environment variables, never as committed files.
- Give Omni Engineer the scouting prompt and give Claude Engineer the
  regression-test prompt.
- Only ship the patch after a human runs the tests and reviews the diff.

![Spec regression sprint workflow](assets/20260521_ai_spec_regression_sprint_daytona.svg)

## What You Will Build

You will run two separate Daytona workspaces:

| Workspace | Agent | Role in the sprint | Required key |
| --- | --- | --- | --- |
| Scout | Omni Engineer | Reads the bug, maps the files, proposes a minimal fix | `OPENROUTER_API_KEY` |
| Reviewer | Claude Engineer | Writes the regression test and reviews the patch | `ANTHROPIC_API_KEY` |

The target project can be any repository. For a safe first run, use the tiny
Python example below. It lets you practice the loop without exposing product
code, customer data, or private issue text.

## Prerequisites

Install the Daytona CLI and sign in. The
[Daytona documentation](https://www.daytona.io/docs/) covers installation and
account setup.

You also need:

- A GitHub account with access to the repositories you want to test.
- An OpenRouter key for Omni Engineer.
- An Anthropic key for Claude Engineer.
- Optional: an E2B key if you want Claude Engineer's E2B tool to run sandboxed
  code.
- A bug report that can be shared with the agents without secrets.

Before you start, rewrite any private issue into a clean spec. Include the
observed behavior, expected behavior, and the exact command that should pass
when the fix is done.

## Add Dev Containers to the Agent Repos

A Dev Container tells Daytona and VS Code how to open the project. The Omni
Engineer configuration uses Python 3.11, installs `requirements.txt`, and passes
`OPENROUTER_API_KEY` from the workspace environment:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "postCreateCommand": "python -m pip install --upgrade pip && python -m pip install -r requirements.txt",
  "remoteEnv": {
    "OPENROUTER_API_KEY": "${localEnv:OPENROUTER_API_KEY}"
  }
}
```

The Claude Engineer configuration does the same basic setup, installs `uv`,
forwards the Flask web UI port, and passes Anthropic-related keys at runtime:

```json
{
  "name": "Claude Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bookworm",
  "postCreateCommand": "python -m pip install --upgrade pip && python -m pip install --user uv -r requirements.txt",
  "forwardPorts": [5000],
  "remoteEnv": {
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY}",
    "E2B_API_KEY": "${localEnv:E2B_API_KEY}"
  }
}
```

Those examples are intentionally small. The runtime is declared once, dependency
installation is automatic, and no API key appears in the repository.

## Create the Daytona Workspaces

While the companion PRs are under review, create workspaces from the fork
branches. After the PRs merge, use the upstream repositories instead.

For Omni Engineer, create a Daytona workspace from:

```text
https://github.com/landiscode/omni-engineer
```

Select the `add-daytona-devcontainer` branch when creating the workspace. Set
`OPENROUTER_API_KEY` in the workspace environment before the Dev Container is
built.

For Claude Engineer, create a second Daytona workspace from:

```text
https://github.com/landiscode/claude-engineer
```

Select the same branch name, `add-daytona-devcontainer`, and set
`ANTHROPIC_API_KEY`. If you plan to use E2B, also set `E2B_API_KEY`.

Keeping the agents in separate workspaces makes the review cleaner. Each agent
has its own command history and generated files, so it is easier to see which
tool suggested which change.

## Prepare a Small Regression Target

Inside either workspace, create a scratch target project:

```bash
mkdir spec-regression-demo
cd spec-regression-demo
python -m venv .venv
. .venv/bin/activate
python -m pip install pytest
```

Add the buggy helper:

```bash
cat > slugger.py <<'PY'
import re


def slugify_headings(headings):
    seen = set()
    slugs = []

    for heading in headings:
        slug = re.sub(r"[^a-z0-9]+", "-", heading.lower()).strip("-")
        if slug in seen:
            slug = f"{slug}-1"
        seen.add(slug)
        slugs.append(slug)

    return slugs
PY
```

Add the failing test:

```bash
cat > test_slugger.py <<'PY'
from slugger import slugify_headings


def test_repeated_headings_get_incrementing_suffixes():
    assert slugify_headings(["Intro", "Intro", "Intro"]) == [
        "intro",
        "intro-1",
        "intro-2",
    ]
PY
```

Run the test once:

```bash
pytest -q
```

The failure is the sprint input. The second duplicate gets `intro-1`, but the
third duplicate also tries to use `intro-1`.

## Use Omni Engineer to Scout the Fix

Open the Omni Engineer workspace terminal and run:

```bash
python main.py
```

Then give it the target files:

```text
/add spec-regression-demo/slugger.py
/add spec-regression-demo/test_slugger.py
```

Use a scouting prompt instead of asking for a patch immediately:

```text
We have a failing pytest case for duplicate Markdown heading slugs. Inspect the
two files I added. Explain the root cause, identify the smallest safe change,
and list the tests that should pass before I commit. Do not edit files yet.
```

The useful output is not the code itself. It is the map: which function is
wrong, what invariant should hold, and which test proves the fix. Save that
summary in your issue or pull request notes.

## Use Claude Engineer to Write and Review the Patch

Open the Claude Engineer workspace terminal and run the CLI:

```bash
uv run ce3.py
```

If you prefer the browser UI, run:

```bash
uv run app.py
```

Daytona should forward port `5000` from the Dev Container, so the web interface
can be opened from the workspace.

Now give Claude Engineer a constrained prompt:

```text
You are reviewing a small Python regression. The expected invariant is that
duplicate headings get incrementing suffixes: intro, intro-1, intro-2, and so
on. Write the minimal patch for slugger.py, keep the existing test, and explain
why the loop terminates. Do not touch unrelated files.
```

The minimal fix is to count until a free slug is found:

```python
def slugify_headings(headings):
    seen = set()
    slugs = []

    for heading in headings:
        base_slug = re.sub(r"[^a-z0-9]+", "-", heading.lower()).strip("-")
        slug = base_slug
        index = 1
        while slug in seen:
            slug = f"{base_slug}-{index}"
            index += 1
        seen.add(slug)
        slugs.append(slug)

    return slugs
```

Run the test again:

```bash
pytest -q
git diff --check
```

If both commands pass, read the diff yourself. The agent can propose the patch,
but the developer still owns the final change.

## Guardrails for Real Repositories

A spec regression sprint works best when the agents are boxed into a narrow
task. Use these guardrails before pointing them at production code:

- Remove private customer names, credentials, tokens, and internal URLs from the
  prompt.
- Add only the files the agent needs with `/add`; do not hand over the whole
  repository by default.
- Ask one agent for diagnosis and the other for test pressure. Avoid accepting
  two independent patches without review.
- Run the same test command locally in Daytona before opening a pull request.
- Keep generated scratch files out of the final commit unless they are part of
  the fix.

The point is not to let the agents roam. The point is to make one failing
behavior reproducible, turn it into a test, and then keep the patch small.

## Troubleshooting

If Omni Engineer starts but returns authentication errors, check that
`OPENROUTER_API_KEY` is set in the workspace environment or in a local `.env`
file. Do not paste the key into the prompt.

If Claude Engineer fails at startup, check `ANTHROPIC_API_KEY`. The app loads
environment variables through `python-dotenv`, so a local `.env` file also works
for experiments. Keep `.env` untracked.

If the Claude Engineer web UI does not open, confirm that `uv run app.py` is
running and that Daytona forwarded port `5000`.

If dependency installation fails during Dev Container creation, rebuild the
workspace after confirming the branch contains `.devcontainer/devcontainer.json`
and `requirements.txt`.

## Conclusion

Daytona makes AI engineering agents easier to trust because the workspace is
reproducible and disposable. The Dev Container files give Omni Engineer and
Claude Engineer a predictable Python runtime. The spec-to-regression loop keeps
the task small enough to review: write the expected behavior, make the failure
visible, ask one agent to scout, ask the other to pressure-test, and only merge
after the tests pass.

That is a practical way to use AI agents in everyday development. They help
compress the investigation, but the final commit still belongs to the engineer.

## References

- [Daytona documentation](https://www.daytona.io/docs/)
- [VS Code Dev Containers documentation](https://code.visualstudio.com/docs/devcontainers/create-dev-container)
- [Omni Engineer](https://github.com/Doriandarko/omni-engineer)
- [Claude Engineer](https://github.com/Doriandarko/claude-engineer)
