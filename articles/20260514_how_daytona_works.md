---
title: "How Daytona Works: Architecture Deep Dive"
description: "A comprehensive look at Daytona's three-plane architecture, core concepts, and how it delivers sub-90ms sandbox creation for AI-generated code."
---

# How Daytona Works: Architecture Deep Dive

**TL;DR:** Daytona is a secure, elastic infrastructure platform that provides isolated sandbox environments for running AI-generated code. Its architecture is organized into three planes — Interface, Control, and Compute — that work together to deliver sub-90ms sandbox creation, full process execution, and stateful environments backed by OCI/Docker-compatible snapshots.

---

## Why Architecture Matters for AI Infrastructure

If you're building AI agents that write and execute code, you need infrastructure you can reason about. Not just "it runs somewhere in the cloud" — you need to understand *where* your code runs, *how* it's isolated, and *what* happens when things go wrong.

Daytona was designed from the ground up as infrastructure specifically for AI-generated code. That's a different problem than hosting web apps or running CI pipelines. AI agents produce unpredictable code, need to iterate rapidly, and require environments that can be created, destroyed, and recreated in milliseconds.

Let's break down how it actually works.

## The Three-Plane Architecture

Daytona organizes its platform into three distinct planes, each with clear responsibilities:

![Daytona Three-Plane Architecture](../assets/daytona-three-plane-architecture.png)
*Figure 1: Overview of Daytona's Interface, Control, and Compute planes*

### Interface Plane — How You Talk to Daytona

The interface plane is the layer you interact with directly. It provides multiple entry points:

- **SDKs** — First-class client libraries for Python, TypeScript, Ruby, Go, and Java. This is the primary way AI agents interact with Daytona.
- **CLI** — A command-line interface for direct sandbox operations. Useful for debugging and manual testing.
- **Dashboard** — A web UI at `app.daytona.io` for visual sandbox management and monitoring.
- **MCP (Model Context Protocol)** — Enables AI tool integrations, letting agents discover and use Daytona capabilities dynamically.
- **SSH** — Direct shell access to running sandboxes when you need it.

The Python SDK, for example, makes it trivial to create and interact with sandboxes:

```python
from daytona import Daytona, DaytonaConfig

# Initialize the client
config = DaytonaConfig(api_key="YOUR_API_KEY")
daytona = Daytona(config)

# Create a sandbox — takes under 90ms
sandbox = daytona.create()

# Execute code inside it
response = sandbox.process.code_run('print("Hello from Daytona!")')
print(response.result)

# Clean up
sandbox.delete()
```

The key insight: every interface ultimately talks to the same API, so you get consistent behavior whether you're using the SDK, CLI, or dashboard.

### Control Plane — The Brain

The control plane is where all the orchestration happens. It consists of four main components:

**1. API Server (NestJS-based)**

The primary entry point for all platform operations. It handles:
- Authentication and authorization (via Auth0/OIDC)
- Sandbox lifecycle management
- Snapshot management
- Resource allocation
- Organization-level multi-tenancy

Behind the scenes, it relies on:
- **PostgreSQL** for persistent metadata and configuration
- **Redis** for caching, session management, and distributed locking
- **SMTP** for notifications and invitations

**2. Proxy**

A dedicated HTTP proxy that routes external traffic to the correct sandbox. Each sandbox gets a unique URL pattern: `{port}-{sandboxId}.{proxy-domain}`. The proxy resolves which runner hosts a given sandbox, injects auth headers, and forwards the request. It supports both HTTP and WebSocket protocols.

This is what enables you to expose a web server running inside a sandbox to the outside world:

```python
# Run a web server inside the sandbox
sandbox.process.exec("python -m http.server 8080 &", cwd="/home/daytona")

# The server is now accessible at the proxy URL
# e.g., 8080-abc123.your-proxy-domain.daytona.io
```

**3. Snapshot Builder**

Manages the creation of sandbox templates from Dockerfiles or pre-built container images. It coordinates with runners to build or pull images, then pushes them to an internal OCI-compliant registry. This is how Daytona achieves environment reproducibility.

**4. Sandbox Manager**

The scheduler and reconciler. It:
- Assigns sandboxes to runners
- Continuously reconciles actual vs. desired state
- Enforces lifecycle policies (auto-stop, auto-delete, etc.)

### Compute Plane — Where Code Actually Runs

The compute plane is where sandbox instances execute. The key component is the **Runner** — a compute node that hosts multiple sandboxes. Each sandbox on a runner gets:

- A dedicated kernel
- Its own filesystem
- An isolated network stack
- Allocated vCPU, RAM, and disk (default: 1 vCPU, 1GB RAM, 3GiB disk)

Runners communicate with the control plane to report state, receive scheduling instructions, and manage sandbox lifecycles.

## Core Concepts

Understanding Daytona means understanding four fundamental concepts:

### Sandboxes

Sandboxes are the core abstraction. They're isolated runtime environments that provide a full composable computer — not just a container, but a complete environment with kernel isolation, filesystem, and network stack. Agents can install packages, run servers, compile code, and manage processes.

A sandbox transitions through several states:

```
Creating → Started → (Running) → Stopping → Stopped → Deleting → Deleted
                ↕                    ↕
            Archiving            Error
                ↕
            Archived
```

```python
from daytona import Daytona, CreateSandboxParams

daytona = Daytona()

# Create with custom resources
params = CreateSandboxParams(
    language="python",
)
sandbox = daytona.create(params)

# Check state
print(sandbox.state)  # "Started"

# Execute commands
response = sandbox.process.exec("pip install numpy", timeout=30)
print(response.result)

response = sandbox.process.code_run("""
import numpy as np
arr = np.random.rand(3, 3)
print(arr)
""")
print(response.result)
```

### Snapshots

Snapshots are sandbox templates created from Docker or OCI-compatible images. They capture a fully configured environment — base OS, installed packages, dependencies, and configuration — so new sandboxes start from a known state instead of from scratch.

```python
from daytona import Daytona, CreateSnapshotParams

daytona = Daytona()

# Create a custom snapshot with specific tools
snapshot = daytona.snapshot.create(CreateSnapshotParams(
    name="my-ml-env",
    image="python:3.11-slim",
))
```

### Volumes

Volumes provide persistent storage that outlives individual sandbox instances. They enable data to persist across sandbox recreations, which is critical for stateful AI workflows.

### Regions

Daytona supports multi-region deployment, allowing you to create sandboxes close to your users or data sources for minimal latency.

## The Relationship with Docker

Daytona isn't "Docker with extra steps" — it's a different abstraction built on OCI-compatible foundations:

| Aspect | Docker | Daytona |
|--------|--------|---------|
| Purpose | Container runtime | AI code execution infrastructure |
| Isolation | Process-level (shared kernel) | Kernel-level + filesystem + network |
| Creation Speed | Seconds | Sub-90ms |
| State | Ephemeral by default | Stateful with snapshots |
| Access Model | Docker CLI / API | SDK, CLI, SSH, MCP, Dashboard |
| Target User | DevOps / Platform Engineers | AI Agents & Developers |

Daytona uses OCI/Docker images as the foundation for snapshots, but adds layers of orchestration, isolation, security, and lifecycle management on top. You can bring any Docker image as a starting point:

```python
# Use any Docker image as your sandbox base
snapshot = daytona.snapshot.create(CreateSnapshotParams(
    name="node-env",
    image="node:20-slim",
))

sandbox = daytona.create(CreateSandboxFromSnapshotParams(
    snapshot=snapshot,
))
```

## How a Request Flows Through the System

Let's trace what happens when an AI agent executes code:

1. **Agent calls SDK** — `sandbox.process.code_run('print("hi")')`
2. **SDK sends request** to the API (Interface Plane → Control Plane)
3. **API authenticates** the request and validates the sandbox exists
4. **API routes** the execution request to the correct Runner (via Sandbox Manager)
5. **Runner executes** the code inside the sandbox's isolated environment
6. **Result streams back** through the Runner → API → SDK → Agent

Total latency for sandbox creation: under 90ms. For code execution on an existing sandbox: typically single-digit milliseconds for the overhead.

## Why This Architecture Works for AI

The three-plane separation isn't accidental. It solves specific problems that AI code execution creates:

- **Massive parallelism** — The compute plane can scale runners independently of the control plane. Run hundreds of sandboxes simultaneously.
- **Stateful operations** — Snapshots and volumes let AI agents maintain context across interactions. An agent can install a package, snapshot the state, and continue later.
- **Security isolation** — Each sandbox has its own kernel and network. Malicious code in one sandbox can't affect others or the host infrastructure.
- **Fast iteration** — Sub-90ms creation means agents can create, test, and destroy environments rapidly during development loops.

## Key Takeaways

- **Three-plane architecture** (Interface, Control, Compute) provides clean separation of concerns and independent scalability
- **Sandboxes** are the core unit — full isolated computers with dedicated kernel, filesystem, and network, not just containers
- **OCI/Docker compatibility** means you can bring existing images, but Daytona adds orchestration, security, and AI-specific features on top
- **Sub-90ms creation** is achieved through intelligent scheduling, snapshot-based provisioning, and a stateless control plane
- **SDK-first design** means every feature is programmatically accessible, making it ideal for AI agent integration

---

*Ready to see it in action? Sign up at [app.daytona.io](https://app.daytona.io/) and create your first sandbox in under a minute.*
