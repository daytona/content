---
title: "How to Run Omni and Claude Engineers Inside Daytona"
description: "A step-by-step guide to running powerful AI coding assistants like Omni Engineer and Claude Engineer inside Daytona workspaces using devcontainers."
author: "Manus AI"
date: "2026-05-20"
tags: ["AI", "DevEnvironment", "Tutorial", "Python"]
---

# How to Run Omni and Claude Engineers Inside Daytona

AI coding assistants have evolved from simple autocomplete tools into autonomous agents capable of managing files, running commands, and executing complex workflows. Two of the most powerful open-source agents available today are **Omni Engineer** and **Claude Engineer**, both created by Doriandarko.

However, running autonomous AI agents on your local machine can be risky. They execute code, modify files, and install dependencies. This is where **Daytona** shines. By running these AI engineers inside a Daytona workspace, you get a secure, isolated, and perfectly configured environment instantly.

In this guide, we will show you step-by-step how to run both Omni Engineer and Claude Engineer inside Daytona using `devcontainer.json`.

---

## Why Run AI Engineers in Daytona?

1. **Security & Isolation**: AI agents can make mistakes. Running them in a Daytona sandbox ensures that if an agent accidentally deletes a directory or runs a malicious package, your local machine remains completely safe.
2. **Zero Setup**: With the `devcontainer.json` configuration, Daytona automatically installs Python, sets up the virtual environment, and installs all required dependencies (`requirements.txt`) before you even open the terminal.
3. **Consistent Environments**: No more "it works on my machine" issues. The AI gets the exact same environment every time.

---

## Step 1: The Devcontainer Configuration

To make these repositories instantly runnable in Daytona, we need a `devcontainer.json` file. We have contributed these configurations to both the [Omni Engineer](https://github.com/Doriandarko/omni-engineer) and [Claude Engineer](https://github.com/Doriandarko/claude-engineer) repositories.

Here is the configuration used for Omni Engineer:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bullseye",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "customizations": {
    "vscode": {
      "settings": {
        "python.defaultInterpreterPath": "/usr/local/bin/python"
      },
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance"
      ]
    }
  },
  "postCreateCommand": "pip install -r requirements.txt",
  "remoteEnv": {
    "OPENAI_API_KEY": "${localEnv:OPENAI_API_KEY}",
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY}",
    "TAVILY_API_KEY": "${localEnv:TAVILY_API_KEY}"
  }
}
```

### What this does:
- Uses a stable Python 3.11 image.
- Automatically installs all dependencies via `postCreateCommand`.
- Passes your local API keys securely into the Daytona workspace via `remoteEnv`.

---

## Step 2: Running Omni Engineer in Daytona

Omni Engineer is the newer, more versatile tool that supports OpenAI's O1 models alongside Anthropic's Claude.

### 1. Create the Workspace
Run the following command in your terminal to create a new Daytona workspace from the repository:

```bash
daytona create https://github.com/Doriandarko/omni-engineer
```

### 2. Set Your API Keys
Omni Engineer requires API keys to function. You can set these securely in Daytona so they are automatically injected into your workspace:

```bash
daytona env set OPENAI_API_KEY="your-openai-key"
daytona env set ANTHROPIC_API_KEY="your-anthropic-key"
daytona env set TAVILY_API_KEY="your-tavily-key"
```

### 3. Start the Engineer
Open the workspace in your preferred IDE (e.g., VS Code) using Daytona:

```bash
daytona code
```

Once inside the terminal, simply run:

```bash
python main.py
```

You will be greeted by the Omni Engineer console. You can now ask it to create a new React application, analyze a Python script, or debug an error—all safely contained within your Daytona workspace.

---

## Step 3: Running Claude Engineer in Daytona

Claude Engineer is specifically optimized for Anthropic's Claude 3.5 Sonnet and Haiku models, featuring a beautiful terminal UI and specialized tools.

### 1. Create the Workspace
```bash
daytona create https://github.com/Doriandarko/claude-engineer
```

### 2. Set Your API Keys
```bash
daytona env set ANTHROPIC_API_KEY="your-anthropic-key"
daytona env set TAVILY_API_KEY="your-tavily-key"
```

### 3. Start the Engineer
Open the workspace:
```bash
daytona code
```

Run the application:
```bash
python main.py
```

### Example Use Case: Building a Web Scraper
Once Claude Engineer is running inside Daytona, try giving it this prompt:

> *"Create a Python script that scrapes the front page of Hacker News and saves the top 10 article titles and links to a CSV file. Run the script to test it."*

Because it is running in Daytona, Claude Engineer can safely create the file, install `requests` and `beautifulsoup4`, execute the script, and save the CSV—without you ever leaving the chat interface.

---

## Conclusion

By combining the autonomous coding power of Omni and Claude Engineers with the secure, reproducible environments of Daytona, you get the ultimate AI development workflow. You can let the AI agents run wild, knowing your host machine is safe and your environment is perfectly configured.

Try it out today by running `daytona create https://github.com/Doriandarko/omni-engineer`!
