---
title: 'Run AI Test Reviews in Daytona'
description: 'Use Daytona Dev Containers to run Omni Engineer and Claude Engineer as a repeatable AI test-review loop for Python changes.'
date: 2026-05-30
author: 'Manmohan Builds Products'
tags: ['Daytona', 'Dev Containers', 'AI Coding Assistants']
---

# Run AI Test Reviews in Daytona

## Introduction

AI coding assistants are most useful when they can inspect the same files, dependencies, terminal output, and environment variables that a developer uses.

If the assistant runs in a different local setup, every answer carries setup risk: the package version might differ, a secret might be missing, or the test command might never have been run in the actual project environment.

Daytona helps remove that risk by creating a reproducible workspace from a repository and its [Dev Container Feature](/definitions/20240910_definition_dev_container_feature.md) configuration.

In this tutorial, you will use Daytona to run Omni Engineer and Claude Engineer as an [AI test-review loop](/definitions/20260530_definition_ai_test_review_loop.md).

Omni Engineer performs the first pass over the change, Claude Engineer performs a second regression review, and the developer runs the final checks in the same workspace before opening a pull request.

![AI test-review loop in Daytona](./assets/20260530_ai_test_review_loop_daytona.svg)

## TL;DR

- Add Dev Container configurations to the Omni Engineer and Claude Engineer repositories so Daytona can build consistent workspaces.
- Store AI provider keys as Daytona environment variables instead of committing secrets to Git.
- Use Omni Engineer for first-pass file mapping and test planning.
- Use Claude Engineer for a second pass focused on edge cases, regressions, and missing verification.
- Keep the final patch, test output, and pull request evidence inside the same Daytona workspace.

## Prerequisites

Before starting, make sure you have:

- A working [Daytona](https://www.daytona.io/docs/) installation.
- Docker running on the machine or remote target Daytona uses.
- A GitHub account with access to the repositories you want to review.
- An OpenRouter API key for Omni Engineer.
- An Anthropic API key for Claude Engineer.
- Optional: an E2B API key if you want Claude Engineer's E2B-backed code execution features.

This tutorial uses Python examples because both Omni Engineer and Claude Engineer are Python projects, but the workflow works for any repository with tests that can run inside a Daytona workspace.

## Step 1: Add Dev Container support to both AI engineer tools

Daytona can create a workspace from a repository more reliably when the repository includes a `.devcontainer/devcontainer.json` file. For this walkthrough, I opened companion pull requests that add Dev Container support to both AI engineer tools:

- [Omni Engineer Dev Container pull request](https://github.com/Doriandarko/omni-engineer/pull/41)
- [Claude Engineer Dev Container pull request](https://github.com/Doriandarko/claude-engineer/pull/265)

The Omni Engineer configuration uses the official Python Dev Container image, installs the repository requirements, copies `.env.example` into `.env` when needed, and passes the OpenRouter key from the surrounding environment:

```json
{
  "name": "Omni Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bullseye",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "postCreateCommand": "pip install --user -r requirements.txt && (cp -n .env.example .env || true)",
  "remoteEnv": {
    "OPENROUTER_API_KEY": "${localEnv:OPENROUTER_API_KEY}"
  }
}
```

The Claude Engineer configuration follows the same pattern, forwards port `5000` for the web interface, and passes the Anthropic and E2B keys from the local environment:

```json
{
  "name": "Claude Engineer",
  "image": "mcr.microsoft.com/devcontainers/python:1-3.11-bullseye",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "postCreateCommand": "pip install --user -r requirements.txt && (cp -n .env.example .env || true)",
  "remoteEnv": {
    "ANTHROPIC_API_KEY": "${localEnv:ANTHROPIC_API_KEY}",
    "E2B_API_KEY": "${localEnv:E2B_API_KEY}"
  },
  "forwardPorts": [
    5000
  ]
}
```

These files do not store secrets. They only tell the workspace how to receive keys that already exist in the developer environment.

## Step 2: Store provider keys in Daytona

Set the keys once through Daytona so future workspaces can use them without adding private values to a repository:

```bash
daytona env set OPENROUTER_API_KEY=your_openrouter_key
daytona env set ANTHROPIC_API_KEY=your_anthropic_key
daytona env set E2B_API_KEY=your_optional_e2b_key
```

Check that Daytona has the variables registered:

```bash
daytona env list
```

When you create a workspace from a repository that includes the Dev Container files above, Daytona can pass those variables into the container at runtime. If you rotate a key later, update the Daytona environment variable and rebuild the workspace.

## Step 3: Create a Daytona workspace for Omni Engineer

Create a workspace from the Omni Engineer repository or from your fork while the Dev Container pull request is under review:

```bash
daytona create https://github.com/ManmohanBuildsProducts/omni-engineer/tree/daytona-devcontainer
```

After the workspace opens, run the validation commands from the pull request:

```bash
jq empty .devcontainer/devcontainer.json
python3 -m compileall main.py
```

Then start Omni Engineer:

```bash
python main.py
```

Use Omni Engineer for a first-pass review of the target change. A useful prompt is:

```text
I am reviewing a Python change before opening a pull request.
Map the files that should be inspected, identify the tests that should run,
and list the regression risks I should check manually.
Do not edit files yet.
```

The goal of this pass is not to let the assistant ship code without review. The goal is to make sure the developer starts with a grounded file map, a test plan, and a list of assumptions.

## Step 4: Create a Daytona workspace for Claude Engineer

Create a second workspace from Claude Engineer or from the branch that includes its Dev Container file:

```bash
daytona create https://github.com/ManmohanBuildsProducts/claude-engineer/tree/daytona-devcontainer
```

Validate the container configuration and Python files:

```bash
jq empty .devcontainer/devcontainer.json
python3 -m compileall app.py ce3.py config.py prompts tools
```

Run either the CLI or the web interface:

```bash
python ce3.py
```

Or:

```bash
python app.py
```

If you use the web interface, open the forwarded Daytona port for `5000`. Then give Claude Engineer the output from the Omni Engineer planning pass and ask for a second review:

```text
Here is the first-pass test plan from Omni Engineer.
Challenge it. What edge cases are missing, which tests are too shallow,
and what evidence should be included in the pull request description?
Keep the answer focused on verification, not broad refactoring.
```

This creates a useful division of labor. Omni Engineer helps create the first map of the change. Claude Engineer checks whether the map is complete enough to trust.

## Step 5: Use the loop on a specific example

Assume you are changing a small Python API endpoint that validates an incoming `quantity` field. The bug report says that negative values are accepted and later create incorrect inventory movement records.

A practical AI test-review loop would look like this:

1. In the target repository's Daytona workspace, reproduce the bug with a failing test:

   ```bash
   pytest tests/test_inventory_api.py -k quantity
   ```

2. Ask Omni Engineer to inspect the endpoint, schema, and existing tests:

   ```text
   Review the quantity validation path for the inventory movement endpoint.
   Which files define request parsing, validation, persistence, and tests?
   Propose the smallest test set needed before I patch the code.
   ```

3. Apply the code change yourself or ask the assistant for an edit plan, then inspect the diff:

   ```bash
   git diff
   ```

4. Ask Claude Engineer to review the diff and test plan:

   ```text
   Review this diff and the proposed tests.
   Focus on regression risk: zero quantity, missing quantity, string input,
   existing clients, and database constraints.
   What would block this pull request?
   ```

5. Run the final verification commands in the same workspace:

   ```bash
   pytest tests/test_inventory_api.py -k quantity
   pytest
   ```

6. Put the evidence into the pull request:

   ```text
   Verification:
   - pytest tests/test_inventory_api.py -k quantity
   - pytest

   AI review loop:
   - Omni Engineer mapped validation files and proposed the focused test plan.
   - Claude Engineer reviewed the diff for edge cases and regression risk.
   ```

The important point is that all commands run against the same repository state. Daytona keeps the environment consistent while the two AI tools provide separate review passes.

## Step 6: Keep the loop disciplined

AI assistants can make a review faster, but they should not replace evidence. Use these rules to keep the workflow reliable:

- Ask for file maps before asking for edits.
- Ask for missing tests before asking for implementation.
- Keep secrets in Daytona environment variables.
- Run the tests yourself in the Daytona workspace.
- Include the final command output in the pull request description.
- Treat broad refactor suggestions as backlog unless they are required for the bug.

This keeps the assistant focused on the engineering decision: whether the change is safe enough to ship.

## Troubleshooting

If Omni Engineer cannot authenticate, confirm that `OPENROUTER_API_KEY` is available in the workspace:

```bash
printenv OPENROUTER_API_KEY
```

If Claude Engineer cannot call Anthropic, confirm that `ANTHROPIC_API_KEY` is available:

```bash
printenv ANTHROPIC_API_KEY
```

If the Claude Engineer web interface does not open, make sure the workspace forwards port `5000` and that the app is running:

```bash
python app.py
```

If dependencies fail to install, rebuild the Daytona workspace so the Dev Container `postCreateCommand` runs again after any dependency or lockfile changes.

## Conclusion

Daytona makes AI-assisted engineering more practical because the review loop happens inside a reproducible workspace.

Omni Engineer can create the first map of files, tests, and assumptions. Claude Engineer can challenge that map for edge cases and regressions. The developer still owns the final patch and the test evidence.

That combination is stronger than a single chat-based coding session: the tools help with speed, while Daytona keeps the work grounded in the same environment that produces the final pull request.

## References

- [Daytona documentation](https://www.daytona.io/docs/)
- [Dev Container specification](https://containers.dev/)
- [Omni Engineer repository](https://github.com/Doriandarko/omni-engineer)
- [Claude Engineer repository](https://github.com/Doriandarko/claude-engineer)
- [Omni Engineer Dev Container pull request](https://github.com/Doriandarko/omni-engineer/pull/41)
- [Claude Engineer Dev Container pull request](https://github.com/Doriandarko/claude-engineer/pull/265)
