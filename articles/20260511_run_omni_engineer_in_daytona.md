---
title: 'Run Omni Engineer in Daytona'
description:
  'Create Daytona-ready devcontainers for Omni Engineer and Claude Engineer,
  then run an AI engineering workflow in a clean workspace.'
date: 2026-05-11
author: 'Jonatas'
tags: ['daytona', 'devcontainers', 'ai-engineering']
---

# Run Omni Engineer in Daytona

# Introduction

AI engineering tools are most useful when they can safely inspect, edit, and run code near the project they are helping with. That is also what makes them risky to set up on a laptop.

API keys, Python packages, generated files, and experimental commands can quickly mix with the rest of a developer's system.

Daytona gives that workflow a cleaner boundary. By putting Omni Engineer and Claude Engineer in a reproducible [development container](/definitions/20240819_definition_development container.md), each project gets a known setup.

That setup includes the same Python runtime, install commands, and environment variable names every time a workspace starts.

This article shows how to add the devcontainer files, contribute them upstream,
create a Daytona workspace from the repositories, and use Omni Engineer on a
concrete code-maintenance task. The workflow is written for an
[AI engineer](/definitions/20260512_definition_ai_engineer.md) who needs to
experiment with agentic coding tools without turning a personal laptop into the
test environment.

## TL;DR

- Add `.devcontainer/devcontainer.json` to the Omni Engineer and Claude Engineer repositories.
- Pass API keys through environment variables instead of committing secrets.
- Open the repository in Daytona and let the devcontainer install Python dependencies.
- Run `python main.py` for Omni Engineer and `uv run app.py` or `python app.py` for Claude Engineer.
- Use the AI engineer on a small, reviewable task, then inspect the diff before committing.

## Why Run AI Engineers in Daytona?

Omni Engineer is a console-based AI developer assistant that can read files, edit files, search the web, process images, and maintain chat sessions. Claude Engineer provides a similar developer-assistant workflow with both a command-line interface and a Flask web interface.

Both projects are useful for exploratory development, but they need careful isolation because they can write files and install dependencies.

Daytona is a good fit because it gives the developer a disposable, reproducible workspace that can be recreated from repository configuration instead of local setup notes.

The workflow looks like this:

```mermaid
flowchart LR
    A[GitHub repository] --> B[.devcontainer/devcontainer.json]
    B --> C[Daytona workspace]
    C --> D[Install Python dependencies]
    D --> E[Run Omni Engineer]
    E --> F[Inspect and commit a small code change]
```

The key is the devcontainer file. It tells Daytona which image to use, which dependencies to install, which editor extensions help inside the workspace, and which environment variables should be available to the tool.

Keep the contribution split into three reviewable pieces:

1. One upstream pull request for Omni Engineer's `.devcontainer/devcontainer.json`.
2. One upstream pull request for Claude Engineer's `.devcontainer/devcontainer.json`.
3. One Daytona article that explains how to use both workspaces and links to
   the upstream pull requests.

That split matters because the Daytona article is only useful if the referenced
devcontainer files are easy for the tool maintainers to review independently.

## Add a Devcontainer for Omni Engineer

Omni Engineer currently uses a Python entrypoint in the repository root and installs its dependencies from `requirements.txt`. It expects an OpenRouter key in `OPENROUTER_API_KEY`.

Create a branch in your fork:

```bash
git clone https://github.com/Doriandarko/omni-engineer.git
cd omni-engineer
git checkout -b add-daytona-devcontainer
mkdir -p .devcontainer
```

Add `.devcontainer/devcontainer.json`:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/github-cli:1": {}
  },
  "remoteEnv": {
    "OPENROUTER_API_KEY": "${localEnv:OPENROUTER_API_KEY}",
    "PYTHONUNBUFFERED": "1"
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-python.black-formatter"
      ],
      "settings": {
        "python.defaultInterpreterPath": "/usr/local/bin/python",
        "python.analysis.typeCheckingMode": "basic"
      }
    }
  },
  "postCreateCommand": "python -m pip install --user --upgrade pip && python -m pip install --user -r requirements.txt",
  "postAttachCommand": "printf '\\nOmni Engineer is ready. Run: python main.py\\n'"
}
```

Then commit and open the pull request:

```bash
git add .devcontainer/devcontainer.json
git commit -m "Add Daytona devcontainer"
gh pr create --title "Add Daytona devcontainer"
```

The submitted Omni Engineer PR is available at [Doriandarko/omni-engineer#25](https://github.com/Doriandarko/omni-engineer/pull/25).

## Add a Devcontainer for Claude Engineer

Claude Engineer has a CLI entrypoint, `ce3.py`, and a Flask web interface, `app.py`. The web interface listens on port `5000`, so the devcontainer should forward that port. It also expects `ANTHROPIC_API_KEY`, and the E2B tool can use `E2B_API_KEY` when available.

Create the same branch in your Claude Engineer fork:

```bash
git clone https://github.com/Doriandarko/claude-engineer.git
cd claude-engineer
git checkout -b add-daytona-devcontainer
mkdir -p .devcontainer
```

Add `.devcontainer/devcontainer.json`:

```json
{
  "name": "Claude Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/github-cli:1": {}
  },
  "remoteEnv": {
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY}",
    "E2B_API_KEY": "${localEnv:E2B_API_KEY}",
    "PYTHONUNBUFFERED": "1"
  },
  "forwardPorts": [
    5000
  ],
  "portsAttributes": {
    "5000": {
      "label": "Claude Engineer web UI",
      "onAutoForward": "notify"
    }
  },
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-python.black-formatter"
      ],
      "settings": {
        "python.defaultInterpreterPath": "/usr/local/bin/python",
        "python.analysis.typeCheckingMode": "basic"
      }
    }
  },
  "postCreateCommand": "python -m pip install --user --upgrade pip uv && (~/.local/bin/uv sync || python -m pip install --user -r requirements.txt)",
  "postAttachCommand": "printf '\\nClaude Engineer is ready. Run: ~/.local/bin/uv run app.py, python app.py, or python ce3.py\\n'"
}
```

The submitted Claude Engineer PR is available at [Doriandarko/claude-engineer#249](https://github.com/Doriandarko/claude-engineer/pull/249).

## Create the Daytona Workspace

Before creating the workspace, keep API keys outside the repository. For a local Daytona CLI flow, export them in your shell before the workspace starts:

```bash
export OPENROUTER_API_KEY="your-openrouter-key"
export ANTHROPIC_API_KEY="your-anthropic-key"
export E2B_API_KEY="your-e2b-key-if-used"
```

If your Daytona setup creates workspaces directly from Git repository URLs, point it at the fork branch while the upstream PR is still under review:

```bash
daytona create https://github.com/jooj211/omni-engineer/tree/add-daytona-devcontainer
```

For Daytona installs that use the newer sandbox-first flow, create the sandbox, open a shell, and clone the fork branch inside it:

```bash
daytona create --name omni-engineer
daytona ssh omni-engineer
git clone --branch add-daytona-devcontainer https://github.com/jooj211/omni-engineer.git
cd omni-engineer
```

The devcontainer setup installs the Python packages from `requirements.txt`. After the workspace is ready, check the environment before starting Omni Engineer:

```bash
python --version
python -m pip show openai rich prompt_toolkit
test -n "$OPENROUTER_API_KEY" && echo "OpenRouter key is available"
```

Now start Omni Engineer:

```bash
python main.py
```

The repository README may mention a different script name in older revisions. Use the entrypoint that exists in the checked-out branch; at the time of this setup, that file is `main.py`.

## Use Omni Engineer on a Small Task

AI engineering tools should be given narrow, reviewable tasks. A good first task is to create a contributor checklist from the existing README, because it exercises file reading and file creation without touching runtime code.

Inside the Omni Engineer console, add the README to context:

```text
/add README.md
```

Then ask for a small file:

```text
Create CONTRIBUTING_CHECKLIST.md with the setup commands, required environment variables, and the safest first command a new contributor should run. Keep it under 40 lines.
```

After Omni Engineer writes the file, inspect the diff from the workspace shell:

```bash
git status --short
git diff -- CONTRIBUTING_CHECKLIST.md
```

If the file is useful, commit it on a separate branch. If it is not useful, discard only that generated file and try a narrower prompt. The important habit is to let the AI engineer produce a small change, then review it as normal code.

## Run Claude Engineer Alongside It

Claude Engineer is helpful when you want a web UI or want to compare the output of another AI engineering workflow. Create a second Daytona workspace from the Claude Engineer fork branch:

```bash
daytona create https://github.com/jooj211/claude-engineer/tree/add-daytona-devcontainer
```

Or use the sandbox-first flow:

```bash
daytona create --name claude-engineer
daytona ssh claude-engineer
git clone --branch add-daytona-devcontainer https://github.com/jooj211/claude-engineer.git
cd claude-engineer
```

Start the web interface:

```bash
~/.local/bin/uv run app.py
```

If the `uv` sync path is unavailable in your workspace, use the fallback installed from `requirements.txt`:

```bash
python app.py
```

Then open the forwarded port. In the CLI, Daytona can generate a preview URL for port `5000`:

```bash
daytona preview-url claude-engineer --port 5000
```

Use the same small-task rule. For example, ask Claude Engineer to review the generated `CONTRIBUTING_CHECKLIST.md` and suggest only factual corrections based on the README.

## Validation Checklist

Use this checklist before considering the workspace ready:

| Check | Omni Engineer | Claude Engineer |
| --- | --- | --- |
| Devcontainer exists | `.devcontainer/devcontainer.json` | `.devcontainer/devcontainer.json` |
| Dependency command | `pip install -r requirements.txt` | `uv sync` with `requirements.txt` fallback |
| Required key | `OPENROUTER_API_KEY` | `ANTHROPIC_API_KEY` |
| Optional key | None | `E2B_API_KEY` |
| Start command | `python main.py` | `uv run app.py`, `python app.py`, or `python ce3.py` |
| Port forwarding | Not required | `5000` for the Flask UI |

This gives reviewers a fast way to confirm the contribution: the devcontainer files exist, the setup commands match each repository, secrets are not committed, and each tool has a documented start command.

## Reviewer Verification

The upstream devcontainer pull requests should stay small enough to verify
without running the AI tools themselves. Reviewers can inspect the files and
metadata with the GitHub CLI:

```bash
gh pr view 25 --repo Doriandarko/omni-engineer \
  --json state,mergeable,files,url

gh pr view 249 --repo Doriandarko/claude-engineer \
  --json state,mergeable,files,url
```

Each response should show one changed file,
`.devcontainer/devcontainer.json`, and a mergeable pull request. The JSON files
can also be checked locally:

```bash
python -m json.tool .devcontainer/devcontainer.json >/dev/null
```

For the article PR, validate only the new files first so pre-existing
repository lint issues do not hide problems in the contribution:

```bash
npx markdownlint \
  articles/20260511_run_omni_engineer_in_daytona.md \
  authors/jonatas.md \
  definitions/20260512_definition_ai_engineer.md

git diff --check
```

These checks do not require API keys. They prove the contribution shape before
anyone spends time launching workspaces or running model calls.

## Troubleshooting

**The API key is missing inside the workspace.** Confirm that the key exists before the workspace starts, or add it through Daytona's environment variable settings.

The devcontainer uses `${localEnv:OPENROUTER_API_KEY}`, `${localEnv:ANTHROPIC_API_KEY}`, and `${localEnv:E2B_API_KEY}` so secret values stay outside Git.

**The Claude Engineer web UI starts but is not reachable.** Confirm that port `5000` is forwarded. The devcontainer includes `forwardPorts` and `portsAttributes`, but you can also request a Daytona preview URL with `daytona preview-url claude-engineer --port 5000`.

**`uv sync` fails in Claude Engineer.** The devcontainer falls back to `python -m pip install --user -r requirements.txt`. After that fallback, start the app with `python app.py` or the CLI with `python ce3.py`.

**Omni Engineer starts but model calls fail.** Confirm that `OPENROUTER_API_KEY` is set and that the model names configured in `main.py` are available to your OpenRouter account.

## Conclusion

Running Omni Engineer inside Daytona turns an experimental AI coding assistant into a reproducible workspace workflow. The repository carries the Python image, dependency install command, editor defaults, and expected secret names, while Daytona supplies the isolated environment.

The same pattern works for Claude Engineer. Add the devcontainer, pass API keys through environment variables, forward only the ports the tool needs, and keep the first AI-assisted task small enough to review in a normal pull request.

## References

- [Omni Engineer repository](https://github.com/Doriandarko/omni-engineer)
- [Claude Engineer repository](https://github.com/Doriandarko/claude-engineer)
- [Omni Engineer Daytona devcontainer PR](https://github.com/Doriandarko/omni-engineer/pull/25)
- [Claude Engineer Daytona devcontainer PR](https://github.com/Doriandarko/claude-engineer/pull/249)
- [Daytona CLI documentation](https://www.daytona.io/docs/en/tools/cli/)
- [Development Containers specification](https://containers.dev/)
