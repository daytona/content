---
title: 'Run an AI Bug Reproduction Sprint in Daytona'
description: 'Use Omni Engineer and Claude Engineer in Daytona to reproduce a bug, write a regression test, and ship one verified patch.'
date: 2026-05-20
author: 'MrFroggy07'
tags: ['Daytona', 'Dev Containers', 'AI Engineering']
---

# Run an AI Bug Reproduction Sprint in Daytona

## Introduction

Bug fixing is easier when the failing behavior can be replayed from a clean
[development environment](/definitions/20240819_definition_development%20environment.md).
That is also where AI engineering agents become more useful. A fresh workspace
forces every step to be explicit: dependencies, environment variables, commands,
fixtures, and validation.

This guide shows a practical workflow for running
[Omni Engineer](https://github.com/Doriandarko/omni-engineer) and
[Claude Engineer](https://github.com/Doriandarko/claude-engineer) inside
[Daytona workspaces](/definitions/20240819_definition_daytona%20workspace.md).
The goal is not to let two agents rewrite a project. The goal is to make one
small bug reproducible, turn it into a regression test, and submit one verified
patch.

## TL;DR

- Add a `.devcontainer/devcontainer.json` file to both AI engineer projects.
- Pass API keys through Daytona environment variables, not committed files.
- Use Omni Engineer for the first reproduction pass.
- Use Claude Engineer for a regression-test and patch-review pass.
- Merge only the smallest change that passes the target repository checks.

## What Was Added Upstream

This workflow uses two companion Dev Container pull requests:

- Omni Engineer: <https://github.com/Doriandarko/omni-engineer/pull/35>
- Claude Engineer: <https://github.com/Doriandarko/claude-engineer/pull/259>

Both changes are intentionally small. They add reproducible container setup for
each project and leave application code unchanged.

The Omni Engineer container installs the checked-in Python requirements and
passes through `OPENROUTER_API_KEY` from the workspace environment:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bookworm",
  "postCreateCommand": "python -m pip install --upgrade pip && python -m pip install -r requirements.txt",
  "containerEnv": {
    "OPENROUTER_API_KEY": "${localEnv:OPENROUTER_API_KEY}"
  }
}
```

The Claude Engineer container installs `uv`, installs the project
requirements, and forwards port `5000` for the web interface:

```json
{
  "name": "Claude Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bookworm",
  "postCreateCommand": "python -m pip install --upgrade pip uv && uv pip install --system -r requirements.txt",
  "containerEnv": {
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY}"
  },
  "forwardPorts": [5000]
}
```

## Sprint Workflow

![AI bug reproduction sprint in Daytona](assets/20260520_run_ai_bug_reproduction_sprint_in_daytona.svg)

Use three workspaces for the cleanest run:

```text
daytona-workspaces/
  omni-engineer/      # reproduction and trace notes
  claude-engineer/    # regression test and patch review
  target-project/     # repository where the bug will be fixed
```

Keeping the target project separate prevents either AI tool from quietly mixing
its generated notes with the repository under repair. When the patch is ready,
you can copy only the final diff into the target project workspace.

## Step 1: Store API Keys in Daytona

Do not commit secrets into `.env`, `.devcontainer/devcontainer.json`, or an
article example. Store provider keys in the Daytona environment:

```bash
daytona env set OPENROUTER_API_KEY=your-openrouter-key
daytona env set ANTHROPIC_API_KEY=your-anthropic-key
daytona env set E2B_API_KEY=your-e2b-key
```

`E2B_API_KEY` is optional for this sprint, but Claude Engineer includes tooling
that can use it. The workspace should still build when optional keys are absent.

## Step 2: Open Omni Engineer

Create a workspace from the Omni Engineer repository:

```bash
daytona create https://github.com/Doriandarko/omni-engineer
```

After Daytona opens the workspace, check the Python environment:

```bash
python -m pip check
python main.py
```

Use Omni Engineer to write the first reproduction note. A useful prompt is:

```text
I am fixing one bug in the target repository.
Find the smallest command or test that reproduces the reported failure.
Do not edit files yet.
Return the exact failing command, expected output, actual output, and the
smallest file set that appears related.
```

This keeps the first pass factual. The output should be a trail of evidence,
not a patch.

## Step 3: Open Claude Engineer

Create the second workspace from Claude Engineer:

```bash
daytona create https://github.com/Doriandarko/claude-engineer
```

Run the CLI:

```bash
uv run ce3.py
```

or run the web interface:

```bash
uv run app.py
```

If you use the web interface, open Daytona's forwarded `5000` port. Then ask
Claude Engineer to turn the reproduction into a regression test:

```text
Use the reproduction note from Omni Engineer.
Write the smallest regression test that fails before the fix.
Then suggest the smallest implementation patch.
Do not broaden the feature or refactor unrelated files.
```

The strongest result is a failing test plus a short patch. If the agent suggests
new architecture, ask it to shrink the change until it only covers the reported
bug.

## Step 4: Apply One Patch in the Target Workspace

Move to the target project workspace and apply only the final diff. Keep the
trace and agent discussion out of the repository unless the project asks for
design notes.

Run the normal project checks. For a Python project, a compact validation set
often looks like this:

```bash
python -m compileall .
python -m pytest
git diff --check
```

For a JavaScript or TypeScript project, use the package scripts:

```bash
npm test
npm run lint
npm run build
git diff --check
```

The exact commands should come from the target repository. The important part is
that the validation runs from a clean Daytona workspace, not from a long-lived
local machine with hidden state.

## Example Bug Sprint

Suppose a Python CLI crashes when a config file is missing. A good sprint plan
would be:

1. Ask Omni Engineer to reproduce the crash with a temporary home directory.
2. Capture the exact command, traceback, and missing path.
3. Ask Claude Engineer to write a regression test using `tmp_path` or
   `monkeypatch`.
4. Implement the smallest fix: create a default config file or return a clear
   message.
5. Run the test suite and `git diff --check` in the target workspace.

That shape works well because each artifact is reviewable. The maintainer can
see the failing behavior, the test that protects it, and the small fix that
removes it.

## Review Checklist

Before opening a pull request, check the result manually:

- The patch includes a reproduction or regression test when the project has a
  test framework.
- Secrets are not present in the diff.
- Generated agent logs are not committed.
- The PR body lists the exact validation commands.
- The implementation changes fewer files than the investigation notes.

This keeps the contribution useful to the maintainer instead of noisy.

## Validation Performed for This Guide

The Dev Container files were validated locally with:

```bash
jq empty .devcontainer/devcontainer.json
git diff --check
```

The content files were checked with:

```bash
npx markdownlint articles/20260520_run_ai_bug_reproduction_sprint_in_daytona.md authors/mrfroggy07.md
```

Runtime validation still requires real provider keys. The container files are
designed so those keys come from the Daytona environment.

## Conclusion

Daytona gives AI engineering work a clean boundary. Omni Engineer can focus on
reproduction, Claude Engineer can focus on a regression and patch review, and
the final repository receives only one verified change.

That separation is the habit worth keeping. Use agents to gather evidence, use
Daytona to make the environment repeatable, and ship the smallest patch that
turns a real bug into a passing test.

## References

- <https://github.com/Doriandarko/omni-engineer>
- <https://github.com/Doriandarko/claude-engineer>
- <https://containers.dev/>
- <https://www.daytona.io/>
