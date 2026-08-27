---
title: "Run Omni Engineer and Claude Engineer inside Daytona"
description: "A step-by-step guide to run Omni Engineer and Claude Engineer inside a Daytona workspace"
date: 2026-08-26
author: "Daniel Wusu"
tags: ["ai-coding-assistant", "devcontainers", "daytona", "omni-engineer", "claude-engineer"]
---

# Run Omni Engineer and Claude Engineer inside Daytona

# Introduction

AI-powered coding assistants have become a staple of modern development workflows. Tools like [Omni Engineer](https://github.com/Doriandarko/omni-engineer) and [Claude Engineer](https://github.com/Doriandarko/claude-engineer) go a step further than autocomplete.
They are interactive, console-based [AI coding assistants](../definitions/20260826_definition_ai_coding_assistant.md) that can read, create, and edit files in your repository and run web searches.
They also carry on long, context-aware conversations about your code. Because they run as command-line applications with access to the filesystem, they shine inside a properly provisioned [development container](../definitions/20240819_definition_development container.md).

The trouble is that setting up these tools the traditional way means cloning a repository, creating a virtual environment, installing dependencies, and wiring up API keys on every machine you touch.
That is exactly the kind of repetitive, error-prone work that Daytona removes. Daytona reads a `devcontainer.json` file from your repository and turns it into a fully provisioned, isolated [Daytona workspace](../definitions/20240819_definition_daytona workspace.md) with one command.
Every dependency, extension, and environment variable is declared in code, so the same AI engineer runs identically on your laptop, a team member's machine, or a remote server.

This guide walks you through the whole journey: we will create a `devcontainer.json` for both Omni Engineer and Claude Engineer, contribute those files to the upstream repositories through pull requests, and spin up a Daytona workspace from the Omni Engineer repository.
We then put the AI engineer to work building a real command-line expense tracker.
By the end you will have a reproducible, containerized environment where an AI coding assistant is just a `python main.py` away.

## TL;DR

- Add a `devcontainer.json` to the Omni Engineer and Claude Engineer repositories so Daytona can provision them automatically.
- Contribute the files by forking each repository and opening a pull request.
- Create a Daytona workspace from the Omni Engineer repository and configure the required API key.
- Launch Omni Engineer and use its `/new`, `/edit`, and `/show` commands to build an expense tracker CLI.
- Launch Claude Engineer the same way, using either its CLI or its web interface.

## Prerequisites

To follow this guide, you will need:

- A basic understanding of [Python](../definitions/20240820_defintion_python.md), [development containers](../definitions/20240819_definition_development container.md), and [Daytona workspaces](../definitions/20240819_definition_daytona workspace.md).
- [Docker](https://www.docker.com/) installed and running.
- The latest Daytona CLI, installed from the [official documentation](https://www.daytona.io/docs/installation/installation/).
- A GitHub account for forking repositories and opening pull requests.
- An [OpenRouter](https://openrouter.ai/) API key for Omni Engineer.
- An [Anthropic](https://console.anthropic.com/) API key for Claude Engineer.

## Overview of the two AI engineers

Omni Engineer and Claude Engineer are both console-based AI coding assistants created by [Pietro Schirano](https://github.com/Doriandarko). They share a similar philosophy: you chat with a large language model that has direct access to the files in your working directory.

**Omni Engineer** uses OpenRouter, which means one API key gives you access to many models (Anthropic, OpenAI, Google, and more) and you can switch models mid-session with `/change_model`.
Its core commands include `/add` to pull a file into the conversation context, `/new` to create a file, `/edit` to rewrite a file, and `/show` to display a file.
It also supports web search, image analysis, diff previews, and chat session save/load.

**Claude Engineer** is powered directly by Anthropic's Claude models and is built around a self-improving architecture: during a conversation it can generate its own tools, install packages with `uv`, and expand its own capabilities.
It ships with a rich CLI (`ce3.py`) and a modern web interface (`app.py`) served on port 5000.

Because both tools are pure Python command-line applications, they fit naturally into a Python dev container.

## Step 1: Contribute a devcontainer to the upstream repositories

A `devcontainer.json` is a JSON file, normally stored in a `.devcontainer` folder at the root of a repository, that describes how to build the containerized development environment. Daytona and other Dev Container tools read it automatically when creating a workspace.

To make Omni Engineer and Claude Engineer one-command installs for every developer, we will contribute a `devcontainer.json` to each repository.
The files we create in this guide are also available in the `code/` folder of the guide's [companion repository](https://github.com/daytonaio/content), so you can compare or copy them.

### Step 1.1: Fork the repository

Open the repository you want to contribute to, then click the **Fork** button in the top-right corner of GitHub:

- [Doriandarko/omni-engineer](https://github.com/Doriandarko/omni-engineer)
- [Doriandarko/claude-engineer](https://github.com/Doriandarko/claude-engineer)

Clone your fork locally and create a feature branch:

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/omni-engineer.git
cd omni-engineer
git checkout -b feat/devcontainer
```

### Step 1.2: Create the devcontainer.json file

Create a `.devcontainer` folder in the repository root and add a `devcontainer.json` inside it.

For **Omni Engineer**, the file installs Python 3.11, copies `.env.example` to `.env` so you only need to add your API key, installs the project's `requirements.txt`, and wires up the Python extensions for VS Code:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bullseye",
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
  "postCreateCommand": "cp -n .env.example .env && pip3 install --user -r requirements.txt",
  "remoteUser": "vscode"
}
```

For **Claude Engineer**, the file is nearly identical but also installs `uv`, the package manager the project's tooling relies on:

```json
{
  "name": "Claude Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:3.11-bullseye",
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
  "postCreateCommand": "curl -LsSf https://astral.sh/uv/install.sh | sh && cp -n .env.example .env && pip3 install --user -r requirements.txt",
  "remoteUser": "vscode"
}
```

Let us break down the key fields:

- **name**: A human-readable name for the dev container.
- **image**: The base Docker image, here the official Python 3.11 Dev Container image from Microsoft. Both projects are pure Python, so one shared base image keeps things simple.
- **customizations.vscode.settings**: Default VS Code settings, including the Python interpreter path and hiding `__pycache__` folders from the file explorer.
- **customizations.vscode.extensions**: Extensions installed automatically inside the container, such as the Python language server.
- **postCreateCommand**: Runs once, right after the container is created. For Omni Engineer it creates a `.env` file from the example (the `-n` flag prevents overwriting an existing file) and installs the Python dependencies. For Claude Engineer it also installs `uv` using the official installer.
- **remoteUser**: The non-root user inside the container, `vscode`.

**Note:** The `cp -n .env.example .env` step creates a `.env` file with placeholder values. You must still paste your real API key into it, as described in Step 3.

### Step 1.3: Open a pull request

Commit the new file, push the branch to your fork, and open a pull request against the upstream repository:

```bash
git add .devcontainer/devcontainer.json
git commit -m "Add devcontainer configuration for Daytona workspaces"
git push -u origin feat/devcontainer
```

On GitHub, open a pull request titled `Add devcontainer configuration`, link the relevant issue if there is one, and describe how you tested the container. Both repositories welcome pull requests, and their maintainers list contribution guidance in each project's README.
Follow that guidance (for example, opening an issue first for major changes on Claude Engineer, and keeping the issue tracker focused on bugs on Omni Engineer) so your contribution is accepted.

Once the pull request is merged, `daytona create` will pick up the `devcontainer.json` straight from the official repositories. While the pull request is pending, you can point Daytona at your fork to try it immediately.

## Step 2: Create a Daytona workspace from the repository

Now that the dev container definition exists, we can let Daytona provision it. You should ensure the `daytona` CLI is installed before proceeding.

### Step 2.1: Start the Daytona server

Start the Daytona server with:

```bash
daytona server
```

Choose `yes` when asked to start the server automatically, and you will see the server run in the background.

### Step 2.2: Add a Git provider

Daytona needs access to your Git provider so it can pull repositories and push changes for you. Add GitHub (or GitLab or Bitbucket) with:

```bash
daytona git-provider add
```

Select GitHub and paste a personal access token when prompted. Daytona uses this token to list, clone, and fork repositories on your behalf.

### Step 2.3: Choose your preferred IDE

Pick the editor Daytona should open workspaces in:

```bash
daytona ide
```

Select VS Code (or your preferred option). Daytona will install the Dev Container extension automatically, so opening the workspace inside the container is seamless.

### Step 2.4: Create the workspace

Create a workspace from the Omni Engineer repository:

```bash
daytona create
```

Daytona will list the repositories your Git provider can access. Pick your fork of `omni-engineer` (or the upstream repository once the devcontainer is merged), give the workspace a name, and choose `local` as the target.
Daytona then pulls the repository, builds the container from `devcontainer.json`, installs the dependencies, and opens the project in your IDE. The whole environment is ready without you running a single `pip install` by hand.

![Omni Engineer workspace provisioned by Daytona](assets/20260826_running_omni_and_claude_engineer_inside_daytona_img1.png)

## Step 3: Configure the API key

Omni Engineer reads its API key from a `.env` file in the repository root. The `postCreateCommand` already copied `.env.example` to `.env`, so open that file in your workspace and paste your OpenRouter key:

```bash
OPENROUTER_API_KEY="your_openrouter_api_key"
```

For Claude Engineer, the `.env` file needs your Anthropic key and the optional E2B key used for sandboxed code execution:

```bash
ANTHROPIC_API_KEY=your_anthropic_api_key
E2B_API_KEY=your_e2b_api_key
```

Keep the `.env` file out of version control. Both repositories already list it in `.gitignore`, so your key will not be committed.

## Step 4: Run Omni Engineer inside the workspace

Launch Omni Engineer from the workspace terminal:

```bash
python main.py
```

You will see the assistant's prompt appear. Ask it a general question or use a slash command. The commands you will use most often are:

| Command | Purpose |
| :--- | :--- |
| `/add <filepath>` | Add a file to the AI's context |
| `/new <filepath>` | Create a new file |
| `/edit <filepath>` | Edit an existing file |
| `/show <filepath>` | Display the content of a file |
| `/search` | Perform a web search |
| `/undo <filepath>` | Undo the last edit to a file |
| `/diff` | Toggle the diff display |
| `/model` | Show the current model |
| `/change_model` | Switch to a different OpenRouter model |

The console is an interactive session, so the AI remembers the files you added and the conversation so far. This is what makes it feel like an engineer rather than a chatbot: it has context on your actual code.

## Step 5: Example — build an expense tracker with Omni Engineer

To see the AI engineer in action, we will have it build a small command-line expense tracker. This example exercises the two commands that make Omni Engineer genuinely useful: creating a file and then editing it.

First, create a new file and describe what you want:

```
/new expense_tracker.py
Create a Python CLI expense tracker. It should support the commands
"add <description> <amount>" to add an expense, "list" to show all
expenses, and "summary" to show the total spent. Expenses are stored
in a JSON file called expenses.json.
```

Omni Engineer will generate the file. Verify it with:

```
/show expense_tracker.py
```

The file will look something like this:

```python
import json
import sys
from pathlib import Path

DATA_FILE = Path("expenses.json")


def load_expenses():
    if DATA_FILE.exists():
        return json.loads(DATA_FILE.read_text())
    return []


def save_expenses(expenses):
    DATA_FILE.write_text(json.dumps(expenses, indent=2))


def add_expense(description, amount):
    expenses = load_expenses()
    expenses.append({"description": description, "amount": amount})
    save_expenses(expenses)
    print(f"Added: {description} - ${amount}")


def list_expenses():
    expenses = load_expenses()
    for expense in expenses:
        print(f"{expense['description']}: ${expense['amount']}")


def summary():
    total = sum(expense["amount"] for expense in load_expenses())
    print(f"Total spent: ${total}")


if __name__ == "__main__":
    command = sys.argv[1]
    if command == "add":
        add_expense(sys.argv[2], float(sys.argv[3]))
    elif command == "list":
        list_expenses()
    elif command == "summary":
        summary()
```

Run it from the terminal to confirm it works:

```bash
python expense_tracker.py add "coffee" 4.50
python expense_tracker.py add "bus pass" 80.00
python expense_tracker.py summary
```

Now ask Omni Engineer to improve the tracker, for example to show spending per category:

```
/edit expense_tracker.py
Add a "summary" breakdown that shows the total spent per category.
Each expense should also take an optional category argument,
defaulting to "general".
```

Then look at the diff with `/diff`, review the updated file with `/show expense_tracker.py`, and run the new command:

```bash
python expense_tracker.py add "lunch" 12.00 food
python expense_tracker.py summary
```

Omni Engineer just edited your code, added a category field, and updated the summary command while keeping the rest of the file intact. If a change goes wrong, `/undo expense_tracker.py` rolls it back instantly.

## Step 6: Run Claude Engineer inside the workspace

Claude Engineer works the same way in its own Daytona workspace. Create a workspace from your fork of `claude-engineer` with `daytona create`, add your Anthropic key to `.env` as shown in Step 3, and launch the CLI:

```bash
uv run ce3.py
```

The CLI loads the built-in tools (file creation, editing, web search, linting, and more) and prints each one as it becomes available. Ask it a task, for example:

```
Create a tool called day_of_week that returns the day of the week
for a given date string in YYYY-MM-DD format.
```

Because Claude Engineer can generate its own tools at runtime, it may respond by creating a new tool in the `tools` directory, installing any missing package with `uv`, and then using it. That self-improving loop is the defining feature of the framework.

If you prefer a graphical interface, start the web app instead:

```bash
uv run app.py
```

Then open `http://localhost:5000` in your browser. The web UI offers markdown rendering, image upload, a token usage bar, and real-time tool usage indicators. Daytona exposes the port automatically, so the interface is reachable from your browser without any extra configuration.

## Confirmation

Verify that everything is set up correctly:

- **Dev container**: `cat .devcontainer/devcontainer.json` inside each workspace shows the configuration, and the dependencies were installed automatically (run `pip list | grep rich` to confirm).
- **Omni Engineer**: `python main.py` starts the interactive console and responds to a question, and `python expense_tracker.py summary` prints the totals from Step 5.
- **Claude Engineer**: `uv run ce3.py` starts the CLI and lists the loaded tools, or `uv run app.py` serves the web interface at `http://localhost:5000`.
- **Contribution**: your fork contains the `.devcontainer` folder and a pull request is open against the upstream repository.

If all of the above works, both AI engineers are fully operational inside containerized Daytona workspaces.

## Common Issues and Troubleshooting

**Problem:** `daytona create` does not use the devcontainer and opens a bare environment.

**Solution:** Make sure the `.devcontainer/devcontainer.json` file is committed to the branch of the repository you selected. If you are pointing Daytona at a fork, confirm the branch containing the file is the one you chose when creating the workspace.

**Problem:** Omni Engineer starts but every response fails with an authentication error.

**Solution:** The `OPENROUTER_API_KEY` in `.env` is empty or invalid. Open the file, paste a valid key from [OpenRouter](https://openrouter.ai/keys), and restart `python main.py`.

**Problem:** Claude Engineer raises `No ANTHROPIC_API_KEY found in environment variables`.

**Solution:** The `.env` file is missing or the key is blank. Ensure `.env` exists in the repository root with `ANTHROPIC_API_KEY` set, then restart the process. The `cp -n .env.example .env` command only creates the file once, so you may need to run it manually if you deleted the file.

**Problem:** The container build is slow or fails while installing `pyautogui` and other system-dependent packages on Claude Engineer.

**Solution:** These packages are pure Python wheels on common platforms and install fine. If a native dependency is missing, install it with `sudo apt-get update && sudo apt-get install -y scrot x11-utils`.
The screenshot tool also requires a graphical display, so it is expected to be unavailable in a headless workspace.

**Problem:** The Claude Engineer web interface is not reachable at `http://localhost:5000`.

**Solution:** Confirm the server printed `Running on http://0.0.0.0:5000`. If the port is in use, stop the other process or change the port in `app.py`.
In remote workspaces, use Daytona's port forwarding rather than relying on the container's loopback address.

## Conclusion

You added a `devcontainer.json` to both Omni Engineer and Claude Engineer, contributed the files through pull requests, and let Daytona turn those repositories into fully provisioned workspaces with a single command.
Inside the workspace you configured your API keys, launched Omni Engineer, and watched it create and refine a real expense tracker CLI, then did the same with Claude Engineer's self-improving CLI and web interface.

The pattern you just used scales far beyond these two tools. Any AI coding assistant that runs from a repository can be packaged the same way: declare the image, dependencies, and extensions in `devcontainer.json`.
Every team member then gets an identical, ready-to-use environment the moment they run `daytona create`.

## References

- [Omni Engineer repository](https://github.com/Doriandarko/omni-engineer)
- [Claude Engineer repository](https://github.com/Doriandarko/claude-engineer)
- [OpenRouter](https://openrouter.ai/)
- [Daytona Documentation](https://www.daytona.io/docs/)
- [Dev Containers Specification](https://containers.dev/)
- Related guide: [Setting Up a Python Dev Environment with Dev Containers and Daytona](../guides/20241121_guide_setting_up_a_python_dev_environment_with_devcontainers_and_daytona.md)