---
title: 'Run Omni Engineer and Claude Engineer in Daytona'
description:
  'A step-by-step guide to setting up and running Omni Engineer and Claude
  Engineer inside reproducible Daytona workspaces.'
date: 2026-06-02
author: 'Bisge Ario'
tags: ['AI', 'developer tools', 'daytona', 'devcontainer']
---

# Run Omni Engineer and Claude Engineer in Daytona

# Introduction

AI coding assistants are changing how developers write, review, and ship code. Two
tools leading that shift are [Omni Engineer](https://github.com/Doriandarko/omni-engineer)
and [Claude Engineer](https://github.com/Doriandarko/claude-engineer) — lightweight,
open-source AI agents that plug directly into your development workflow. Omni Engineer
is a console-based assistant that connects to any model available through OpenRouter,
while Claude Engineer v3 is a self-improving framework powered by Anthropic's Claude
that can also spin up its own tools on the fly.

The catch with running these tools is that each one requires its own Python environment,
API keys, and runtime dependencies. Getting that environment right once is easy; getting
it right every time, on every machine, is another story. That is where
[Daytona](https://www.daytona.io/docs/about/what-is-daytona/) comes in. Daytona spins
up a fully configured [Dev Container](../definitions/20240819_definition_development%20container.md)
workspace from a repository URL in a single command. Add a `devcontainer.json` file to
either engineer's repository, and anyone on your team — or you on a fresh machine — gets
the exact same environment instantly.

This guide walks through contributing `devcontainer.json` files to both repositories and
using those workspaces in Daytona to tackle a real coding task.

## TL;DR

- Add a `devcontainer.json` to Omni Engineer and Claude Engineer so Daytona can build
  their environments automatically.
- Create Daytona workspaces from your forks of each repository with `daytona create`.
- Pass API keys through Daytona's environment variable system — never commit them.
- Run a concrete coding session inside each workspace to verify the setup works.

## Prerequisites

Before you start, make sure you have the following:

- **Daytona** installed — follow the [installation guide](https://www.daytona.io/docs/installation/installation/)
- **Docker** running on your machine — download from [docker.com](https://www.docker.com/)
- **VS Code** with the Dev Containers extension installed
- A **GitHub account** with access to fork repositories
- An **OpenRouter API key** for Omni Engineer — sign up at [openrouter.ai](https://openrouter.ai/)
- An **Anthropic API key** for Claude Engineer — sign up at [console.anthropic.com](https://console.anthropic.com/)

## Setting Up the Dev Container for Omni Engineer

Omni Engineer's repository does not ship with a `devcontainer.json`. You will fork the
repository, add one, and open a pull request upstream so the community benefits too.

### Step 1: Fork and Clone Omni Engineer

Fork [Doriandarko/omni-engineer](https://github.com/Doriandarko/omni-engineer) on
GitHub. Then clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/omni-engineer.git
cd omni-engineer
```

### Step 2: Create the Dev Container Configuration

Create a `.devcontainer` directory at the root of the repository and add a
`devcontainer.json` file inside it:

```bash
mkdir .devcontainer
```

`.devcontainer/devcontainer.json`:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bullseye",
  "postCreateCommand": "pip install -r requirements.txt && cp .env.example .env",
  "customizations": {
    "vscode": {
      "settings": {
        "python.defaultInterpreterPath": "/usr/local/bin/python",
        "files.exclude": {
          "__pycache__": true
        }
      },
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance"
      ]
    }
  },
  "remoteUser": "vscode"
}
```

This configuration uses an official Python 3.11 image, installs all dependencies from
`requirements.txt` after the container is created, and copies the example environment
file so you have a ready-to-edit `.env` right away.

### Step 3: Commit and Push

```bash
git add .devcontainer/devcontainer.json
git commit -m "feat: add devcontainer configuration"
git push origin main
```

Open a pull request from your fork to `Doriandarko/omni-engineer` so others can use it.

## Setting Up the Dev Container for Claude Engineer

Claude Engineer v3 also does not include a `devcontainer.json`. The process mirrors what
you did for Omni Engineer.

### Fork and Clone Claude Engineer

Fork [Doriandarko/claude-engineer](https://github.com/Doriandarko/claude-engineer) and
clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/claude-engineer.git
cd claude-engineer
```

### Create the Dev Container Configuration for Claude Engineer

```bash
mkdir .devcontainer
```

`.devcontainer/devcontainer.json`:

```json
{
  "name": "Claude Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bullseye",
  "postCreateCommand": "pip install -r requirements.txt && cp .env.example .env",
  "customizations": {
    "vscode": {
      "settings": {
        "python.defaultInterpreterPath": "/usr/local/bin/python",
        "files.exclude": {
          "__pycache__": true
        }
      },
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance"
      ]
    }
  },
  "forwardPorts": [5000],
  "remoteUser": "vscode"
}
```

The `forwardPorts` field tells Daytona to expose port 5000, which is where Claude
Engineer's Flask web interface listens.

### Commit and Push the Claude Engineer Config

```bash
git add .devcontainer/devcontainer.json
git commit -m "feat: add devcontainer configuration"
git push origin main
```

Open a pull request to `Doriandarko/claude-engineer`.

## Adding API Keys Through Daytona

Neither tool should have API keys baked into the image. Daytona's `env` command stores
variables server-side and injects them into every workspace you create.

Start the Daytona server if it is not already running:

```bash
daytona server
```

Set your API keys:

```bash
daytona env set OPENROUTER_API_KEY=<your-openrouter-key>
daytona env set ANTHROPIC_API_KEY=<your-anthropic-key>
```

You can confirm they are stored:

```bash
daytona env list
```

![Daytona env list output showing the two API keys](assets/20260602_guide_run_omni_and_claude_engineers_in_daytona_img1.png)

When a workspace starts, Daytona writes these values into the container's environment.
The `postCreateCommand` copies `.env.example` to `.env`, and each tool loads `.env` with
`python-dotenv` at startup — so the keys are available without any manual editing.

## Creating a Workspace for Omni Engineer

With the dev container in place and the API key stored, create a Daytona
[workspace](../definitions/20240819_definition_daytona%20workspace.md) from your fork:

```bash
daytona create https://github.com/YOUR_USERNAME/omni-engineer.git
```

Daytona pulls the repository, reads `.devcontainer/devcontainer.json`, builds the
container, runs the `postCreateCommand`, and opens the project in VS Code.

![VS Code opening inside the Omni Engineer Daytona workspace](assets/20260602_guide_run_omni_and_claude_engineers_in_daytona_img2.png)

Open the integrated terminal in VS Code and start Omni Engineer:

```bash
python main.py
```

You should see the Omni Engineer console prompt:

```
You: 
```

## Creating a Workspace for Claude Engineer

Create a workspace for Claude Engineer the same way:

```bash
daytona create https://github.com/YOUR_USERNAME/claude-engineer.git
```

Once VS Code opens, start the CLI:

```bash
python ce3.py
```

Or start the Flask web interface:

```bash
python app.py
```

With port 5000 forwarded, VS Code will prompt you to open the browser. The web UI
includes a real-time token usage bar, image upload, and Markdown rendering.

![Claude Engineer v3 web interface running inside a Daytona workspace](assets/20260602_guide_run_omni_and_claude_engineers_in_daytona_img3.png)

## Working Through a Concrete Task

To see both tools in action, walk through adding a simple feature to a Python project.
The example task: write a utility function that counts the frequency of words in a text
file and returns the top N most common words.

### Using Omni Engineer

With the Omni Engineer console open, add the target file to its context and give it a
task:

```
You: /new word_counter.py
You: Create a function count_top_words(filepath, n=10) that reads a text file,
     counts word frequency ignoring punctuation and case, and returns the n most
     common words as a list of (word, count) tuples.
```

Omni Engineer streams the generated code directly to `word_counter.py`. Review the diff
it shows before accepting:

```
You: /diff
You: /show word_counter.py
```

If the output looks right, save the session so you can pick it up later:

```
You: /save
```

### Using Claude Engineer

Switch to the Claude Engineer workspace. In the CLI, paste the contents of
`word_counter.py` and ask Claude Engineer to review it and write unit tests:

```
You: Here is a word counter function. Review it for edge cases and write pytest
     unit tests covering: empty files, files with only punctuation, and a normal
     case with known output.
     
     [paste word_counter.py content here]
```

Claude Engineer reasons through the code and generates a `test_word_counter.py` file.
If it needs a tool that does not exist yet, it creates one automatically — that is the
self-improving behaviour at the core of Claude Engineer v3.

Run the tests inside the workspace terminal to confirm everything passes:

```bash
pip install pytest
pytest test_word_counter.py -v
```

![pytest output showing all tests passing](assets/20260602_guide_run_omni_and_claude_engineers_in_daytona_img4.png)

## Common Issues and Troubleshooting

**API key not found at startup**

If either tool reports a missing API key, run `daytona env list` to confirm the
variable is set, then stop and recreate the workspace with `daytona create` so the key
is injected again.

**Port 5000 not accessible in browser**

Make sure the `forwardPorts` entry is present in Claude Engineer's `devcontainer.json`.
In VS Code, check the **Ports** panel (Terminal → Ports) to confirm port 5000 is listed
and forwarded.

**`pip install` fails inside the container**

The base image ships with pip already installed. If you see permission errors, run:

```bash
pip install --user -r requirements.txt
```

or change `postCreateCommand` to use `pip install --user`.

## Conclusion

Running Omni Engineer and Claude Engineer inside Daytona gives you reproducible, share-
able AI-assisted development environments that work the same on any machine. By adding
a `devcontainer.json` to each repository and using `daytona env` for API keys, you
avoid the manual setup that typically slows down AI-assisted workflows. The two tools
complement each other well: Omni Engineer's multi-model flexibility makes it useful for
drafting and iterating on code, while Claude Engineer's self-improving tool generation
and web interface make it a strong choice for review, testing, and longer conversations.

## References

- [Omni Engineer Repository](https://github.com/Doriandarko/omni-engineer)
- [Claude Engineer Repository](https://github.com/Doriandarko/claude-engineer)
- [Daytona Documentation](https://www.daytona.io/docs/)
- [Dev Container Specification](https://containers.dev/)
- [OpenRouter](https://openrouter.ai/)
- [Anthropic Console](https://console.anthropic.com/)
