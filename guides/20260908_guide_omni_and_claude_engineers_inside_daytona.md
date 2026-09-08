---
title: 'Run Omni and Claude Engineers Inside Daytona'
description:
  'Set up dev containers for Omni Engineer and Claude Engineer, then run each
  AI console inside an isolated Daytona workspace.'
date: 2026-09-08
author: 'Saurav Sharma'
tags: ['ai', 'devcontainers', 'python', 'daytona']
---

# Run Omni and Claude Engineers Inside Daytona

# Introduction

AI coding consoles such as
[Omni Engineer](https://github.com/Doriandarko/omni-engineer) and
[Claude Engineer](https://github.com/Doriandarko/claude-engineer) turn a plain
terminal into a pair-programming session. Omni Engineer streams answers from
any model on OpenRouter, adds, edits, and creates files, and can search the
web for current information. Claude Engineer goes further: it watches the
conversation, designs new tools, and implements them on the fly. Both tools
work best when they can touch real files, which raises a practical question:
where do you let an
[AI agent](../definitions/20260908_definition_ai_agent.md) loose?

Daytona answers that question with isolated, reproducible
[workspaces](../definitions/20240819_definition_daytona%20workspace.md) that
are built from a standard `.devcontainer/devcontainer.json`. This guide adds a
working dev container configuration to both upstream repositories, shows how
to contribute it back with a pull request, and then runs each tool inside a
Daytona workspace on one concrete example. By the end, you will have a clean
setup for trying AI consoles without touching your local machine.

## TL;DR

- **Fork and containerize**: Fork both repos and add a working
  `.devcontainer/devcontainer.json` on a feature branch.
- **Contribute upstream**: Open a PR with the new configuration so every
  consumer of the repo gets instant workspaces.
- **Create the workspace**: Run `daytona create <repo-url>` and let Daytona
  build the environment automatically.
- **Run the engineer**: Launch Omni Engineer with `python main.py` or Claude
  Engineer with `uv run ce3.py`, and let it build a small utility end to end.

## The Tools at a Glance

- **Omni Engineer**: A console-based assistant that hits OpenRouter, so you
  can switch between models at runtime. It streams responses, manages a set of
  files as context, and searches the web with DuckDuckGo.
- **Claude Engineer**: An Anthropic-based assistant that creates its own
  tools during conversations. It ships both a terminal interface and a web UI.

| Capability | Omni Engineer | Claude Engineer |
| --- | --- | --- |
| Model source | OpenRouter | Anthropic |
| Entry point | `python main.py` | `uv run ce3.py` |
| Interface | Terminal | Terminal or web UI |
| Dependency setup | `requirements.txt` | `uv.lock` |

## Why Run Consoles Inside a Workspace

An AI agent that edits files needs a file system it is allowed to touch, and
the worst place for that is your everyday machine. A Daytona workspace puts
the agent inside a disposable container where stray edits, broken installs,
or malicious prompt injections cannot damage anything permanent. When the
experiment ends, you delete the workspace and keep only the diff you want.
Because the container builds from a checked-in configuration, a second
engineer reproduces the identical environment with one command, which makes
the demo repeatable for reviewers and future readers.

## Prerequisites

- [Docker](https://www.docker.com/) installed and running.
- [Daytona CLI](https://www.daytona.io/docs/installation/installation/)
  installed.
- An IDE such as [VS Code](https://code.visualstudio.com/) for SSH-remote
  access.
- An [OpenRouter](https://openrouter.ai/) API key for Omni Engineer, or an
  [Anthropic](https://www.anthropic.com/) API key for Claude Engineer.

## Step 1: Fork the Repositories

Create your own copies of both repositories so you can add the dev container
configuration and later open a pull request.

With the GitHub CLI, run the following commands.

```bash
gh repo fork Doriandarko/omni-engineer --clone
gh repo fork Doriandarko/claude-engineer --clone
```

Without the GitHub CLI, fork both repositories on GitHub, then clone them.

```bash
git clone https://github.com/<you>/omni-engineer
git clone https://github.com/<you>/claude-engineer
```

## Step 2: Add a Devcontainer to Omni Engineer

Create a `.devcontainer/devcontainer.json` in the Omni Engineer fork with a
Python image and the pip install step.

```json
{
    "name": "omni-engineer",
    "image": "mcr.microsoft.com/devcontainers/python:3.12",
    "postCreateCommand": "pip install -r requirements.txt",
    "customizations": {
        "vscode": {
            "extensions": ["ms-python.python"]
        }
    }
}
```

The image ships Python and Git while `postCreateCommand` installs the
OpenRouter client, DuckDuckGo search, Pillow, and the Rich console that Omni
Engineer uses for formatting. The VS Code extension makes it pleasant to edit
the AI-generated files.

## Step 3: Add a Devcontainer to Claude Engineer

Claude Engineer manages dependencies with `uv`, so the container bootstraps it
and syncs from the `uv.lock` file.

```json
{
    "name": "claude-engineer",
    "image": "mcr.microsoft.com/devcontainers/python:3.12",
    "postCreateCommand": "curl -LsSf https://astral.sh/uv/install.sh | sh && ~/.local/bin/uv sync",
    "customizations": {
        "vscode": {
            "extensions": ["ms-python.python"]
        }
    }
}
```

`uv sync` reproduces the locked dependency set, so the workspace matches the
author's tested environment exactly.

## Step 4: Contribute the Configuration Upstream

Commit the new configuration on a branch and open a pull request against the
original repository, following its normal contribution rules.

```bash
cd omni-engineer
git switch -c add-devcontainer
git add .devcontainer/devcontainer.json
git commit -m "Add devcontainer for reproducible environments"
git push origin add-devcontainer
gh pr create \
  --repo Doriandarko/omni-engineer \
  --title "Add devcontainer" \
  --body "Lets contributors open the project in a preconfigured dev container."
```

Once upstream merges it, anyone running `daytona create` on the repository URL
gets a ready-to-run environment. Until then, point Daytona at your fork.

**Note:** Only `.devcontainer/devcontainer.json` belongs in the PR. Keep the
change that small so maintainers can accept it quickly.

![Workflow from fork to isolated Daytona workspace](assets/20260908_guide_omni_and_claude_engineers_inside_daytona_img_1.png)

## Step 5: Create a Daytona Workspace

Start the Daytona server, then create a workspace from the repository URL.

```bash
daytona server
daytona create https://github.com/<you>/omni-engineer
```

Daytona reads `.devcontainer/devcontainer.json`, builds the image, installs
the dependencies, and registers a new workspace. Open the workspace in your
IDE with `daytona code`, or SSH directly with `daytona ssh`. Run `daytona ide`
first if you want to change the default IDE. From now on, every command in the
guide executes inside the workspace, not on your host.

## Step 6: Run Omni Engineer on a Real Task

Inside the Omni Engineer workspace, provide the OpenRouter key and launch the
console.

```bash
cp .env.example .env
# Edit .env and set OPENROUTER_API_KEY="your-key"
python main.py
```

The console starts with a prompt and a full command set. Use `/help` to see
the commands, `/model` to inspect the active model, and `/change_model` to
switch. Now run a real task, for example building a word-frequency utility:

1. `/new freq.py` — the model creates the file in context.
2. "Write a CLI that counts the top five words in a text file." — the model
   generates the implementation inline.
3. `/add freq.py` — pull the file back into context for refinement.
4. `/edit freq.py` — request a tweak, and `/diff` flips on a diff view.
5. `/undo freq.py` — revert the change if the output regressed.
6. `/save` — persist the conversation so the session survives restarts.

A handful of interactions builds the whole utility. Review the resulting file
outside the console, then run it on `requirements.txt` to validate the work.

## Step 7: Run Claude Engineer on the Same Task

Inside the Claude Engineer workspace, export the Anthropic key and start the
CLI.

```bash
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY="your-key"
uv run ce3.py
```

Ask for the same word-frequency utility. Watch Claude propose a new tool for
counting words, implement it, and register it automatically. Every new tool
lands in the `tools` directory, so the framework accumulates capabilities
across sessions rather than forgetting them. If you prefer a visual interface,
run `uv run app.py` instead and open the printed URL; the web UI shows token
usage and tool calls alongside the conversation.

## Step 8: Confirmation

You completed the guide correctly when all of the following hold:

- `daytona list` shows a healthy workspace for the repository.
- `.devcontainer/devcontainer.json` exists in the repository and the
  `postCreateCommand` succeeded during the build.
- Inside the workspace, `python main.py` (Omni) or `uv run ce3.py` (Claude)
  reaches the interactive prompt.
- The generated `freq.py` runs without errors and prints the top five words
  of a sample file.

## Common Issues and Troubleshooting

**Problem:** `daytona create` cannot build the workspace.

**Solution:** Verify Docker is running, then check that `.devcontainer/devcontainer.json`
is valid JSON. A missing comma or an image name typo breaks the build.

**Problem:** Omni Engineer crashes immediately with a credential error.

**Solution:** The `.env` file must contain a valid `OPENROUTER_API_KEY`. Regenerate the
key on OpenRouter and rerun `python main.py`.

**Problem:** `uv sync` cannot resolve the dependencies.

**Solution:** Check the Python image tag in the devcontainer is still available, and
compare with `uv.lock` for pins. Regenerate with `uv lock` locally if the lock
file is outdated.

**Problem:** Claude Engineer requests API credits for tool creation.

**Solution:** Tool creation consumes tokens, so raise the token limit only if
needed, or prebuild common tools manually in the `tools` directory.

## Conclusion

You now have reproducible dev container configurations for both AI engineer
repositories, contributed upstream with clean pull requests, and a Daytona
workflow that spins each project up in a few minutes. The concrete example
also shows why this matters: prompt-driven utilities can move from idea to
working code entirely inside an isolated workspace, with your host untouched.

Extending the setup means either adding more tooling to the dev container or
swapping the workspace provider. Try installing a formatter, a linter, or a
second Python version, and then rebuild the workspace to verify the change
survives a fresh clone.

## References

- [Omni Engineer repository](https://github.com/Doriandarko/omni-engineer)
- [Claude Engineer repository](https://github.com/Doriandarko/claude-engineer)
- [Daytona Documentation](https://www.daytona.io/docs/)
- [Dev containers specification](https://containers.dev/)
- [OpenRouter models](https://openrouter.ai/models)
