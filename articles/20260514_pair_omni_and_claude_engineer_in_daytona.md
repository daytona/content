---
title: 'Pair Omni and Claude Engineer in Daytona'
description: 'Run Omni Engineer and Claude Engineer in isolated Daytona workspaces, then use them as complementary agents for one code task.'
date: 2026-05-14
author: 'Robertg761'
tags: ['Daytona', 'Dev Containers', 'AI Engineering']
---

# Pair Omni and Claude Engineer in Daytona

## Introduction

AI engineering tools are most useful when they run in a clean, reproducible
[development environment](/definitions/20240819_definition_development%20environment.md).
Without that baseline, every agent run starts with the same overhead: install
Python packages, configure API keys, confirm the entry point, and hope the local
machine does not leak state from a previous experiment.

Daytona and
[Dev Containers](/definitions/20240910_definition_dev_container_feature.md)
make that setup repeatable. This guide shows how to open two AI engineering
projects in separate Daytona workspaces, run them against the same small
maintenance task, and compare their outputs before choosing one final patch.
The workflow uses
[Omni Engineer](https://github.com/Doriandarko/omni-engineer) for a fast
terminal-first review pass and
[Claude Engineer](https://github.com/Doriandarko/claude-engineer) for a second
CLI or web-assisted pass.

## TL;DR

- Add a secret-free `.devcontainer/devcontainer.json` to each AI engineer repo.
- Pass API keys through workspace environment variables instead of committing
  them to source control.
- Open Omni Engineer and Claude Engineer as separate Daytona workspaces so each
  tool has an isolated filesystem and dependency set.
- Give both tools the same small repository maintenance task, then compare the
  proposed changes before applying the final patch.

## What Was Added Upstream

This workflow depends on two small upstream Dev Container pull requests:

- Omni Engineer: <https://github.com/Doriandarko/omni-engineer/pull/34>
- Claude Engineer: <https://github.com/Doriandarko/claude-engineer/pull/258>

Both PRs are intentionally narrow. They add only `.devcontainer/devcontainer.json`
files and do not change runtime code.

The Omni Engineer container uses the Python Dev Containers base image, installs
the existing `requirements.txt`, and forwards `OPENROUTER_API_KEY` from the
workspace environment:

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

The Claude Engineer container follows the same pattern, installs `uv`, installs
the checked-in Python requirements, and forwards port `5000` for the web UI:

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

## Workspace Layout

Use two workspaces rather than installing both tools into one container. That
keeps package versions, generated files, shell history, and tool-side caches
separate.

![Two isolated Daytona workspaces coordinating on one code task](assets/20260514_pair_omni_and_claude_engineer_in_daytona.svg)

The simplest layout is:

```text
daytona-workspaces/
  omni-engineer/      # terminal-first AI engineering pass
  claude-engineer/    # CLI or web-assisted second pass
  target-project/     # repository being reviewed or patched
```

You can keep the target project as a third Daytona workspace, or clone the same
target repository into each AI engineer workspace. For review work, separate
target clones are safer because each agent can produce notes or patches without
touching the other agent's files.

## Step 1: Store Keys as Environment Variables

Do not write API keys into the Dev Container file or into `.env` files that may
be committed later. Store them in the Daytona environment instead:

```bash
daytona env set OPENROUTER_API_KEY=your-openrouter-key
daytona env set ANTHROPIC_API_KEY=your-anthropic-key
```

The Dev Container files read those values with `${localEnv:...}`. If a key is
not configured, the workspace still builds, but the corresponding tool will
prompt or fail at runtime when it tries to call its model provider.

## Step 2: Create the Omni Engineer Workspace

Create the first workspace from the Omni Engineer repository:

```bash
daytona create https://github.com/Doriandarko/omni-engineer
```

After the workspace opens, confirm that the dependencies installed:

```bash
python -m pip check
python main.py
```

Omni Engineer is useful for the first pass because the project is small and
terminal-oriented. A good first prompt is specific and bounded:

```text
Review the target repository for one low-risk maintenance improvement.
Prefer documentation, validation, or small test improvements.
Do not make broad refactors.
Return the exact files you would edit and the reason for each edit.
```

This asks for a scoped patch instead of a vague rewrite. It also makes the
result easy to compare against the second agent.

## Step 3: Create the Claude Engineer Workspace

Create the second workspace from Claude Engineer:

```bash
daytona create https://github.com/Doriandarko/claude-engineer
```

Run either the CLI or web interface:

```bash
uv run ce3.py
```

or:

```bash
uv run app.py
```

If you run the web interface, open the forwarded Daytona port for `5000`. The
Dev Container marks that port as the Claude Engineer web UI.

Give Claude Engineer the same target repository and the same task, but ask it
to challenge the first result:

```text
Review this repository for the same maintenance task.
Check whether the proposed Omni Engineer patch is necessary, minimal, and safe.
Suggest one final patch only if it improves the repository without widening scope.
```

## Step 4: Compare Outputs Before Editing

Do not blindly apply both outputs. Treat the two agents as reviewers with
different interfaces, not as automatic merge tools.

A practical comparison checklist:

- Does either agent point to a real file and a reproducible behavior?
- Does the suggested patch avoid secrets, credentials, or local-only paths?
- Does the change preserve the existing project style?
- Can the validation command run inside the Daytona workspace?
- Is the final patch smaller than the explanation around it?

If both agents recommend the same edit, apply it once. If they disagree, prefer
the change with the smallest blast radius and the clearest validation path.

## Step 5: Validate the Final Patch

Run the target repository's normal checks from inside the workspace. For a
Python repository, that might be:

```bash
python -m compileall .
python -m pytest
git diff --check
```

For documentation-only changes, use the repo's markdown or link checker if it
has one. When there is no project-specific checker, still run whitespace and
syntax checks for the files you changed.

## Example Maintenance Task

For a small target repo, a good first task is to improve setup reliability. Ask
both agents to check whether the README entry point, dependency file, and actual
Python script names match. This kind of task is useful because it is easy to
verify and unlikely to create product behavior changes.

The final patch might be as small as:

- correcting a stale command in `README.md`;
- adding a missing `.env.example` key name;
- adding a `python -m compileall` verification note;
- tightening setup steps around a known workspace port.

That is exactly the kind of maintenance work that benefits from disposable
workspaces: each run starts from the same repository state, so the review is
about the code rather than the developer's laptop.

## Validation Performed for This Guide

The upstream Dev Container files were checked locally before this article was
submitted:

```bash
jq empty .devcontainer/devcontainer.json
git diff --check
```

Those checks confirm valid JSON and clean whitespace. Full runtime validation
requires real provider API keys, so the containers intentionally pass keys from
the Daytona environment rather than embedding placeholders in the repository.

## Conclusion

Running Omni Engineer and Claude Engineer in Daytona turns a fragile local
experiment into a repeatable workflow. Each tool gets its own clean workspace,
each provider key stays outside the repository, and the target project can be
reviewed from two independent angles before any patch is applied.

The important habit is not "let two agents edit everything." It is "use isolated
workspaces to produce comparable evidence, then merge only the smallest verified
change." Daytona makes that habit easy to repeat.

## References

- <https://github.com/Doriandarko/omni-engineer>
- <https://github.com/Doriandarko/claude-engineer>
- <https://containers.dev/>
- <https://github.com/Doriandarko/omni-engineer/pull/34>
- <https://github.com/Doriandarko/claude-engineer/pull/258>
