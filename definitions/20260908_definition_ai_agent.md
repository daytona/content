---
title: 'AI Agent'
description: 'An autonomous program that plans steps and calls tools to complete tasks.'
date: 2026-09-08
author: 'Saurav Sharma'
---

# AI Agent

## Definition

An AI agent is a software system that uses a large language model to decide
which actions to take next, and then executes them by calling tools such as
file editors, shells, or web search. Instead of returning a single response,
the agent maintains a goal and loops over plan, act, observe until the task is
complete.

## Context and Usage

AI agents appear in developer tooling, experiment runners, and autonomous
workflows. Consoles such as Omni Engineer and Claude Engineer are agents
because they read and write files, call search engines, and extend themselves
with new tools. In an isolated Daytona workspace, an agent can operate on
real project files without risking the host machine.
