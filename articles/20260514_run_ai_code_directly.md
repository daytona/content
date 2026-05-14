---
title: "Run AI Code Directly: Skip the JSON Dance"
description: "How Daytona eliminates the friction of JSON-based API interactions and lets AI agents execute code directly in secure sandboxes — faster, simpler, and more reliable."
---

# Run AI Code Directly: Skip the JSON Dance

**TL;DR:** Most AI agent workflows involve a tedious loop: generate code, serialize it, call an API, parse JSON responses, extract results, handle errors, repeat. Daytona's SDK lets agents execute code directly in isolated sandboxes — no JSON serialization gymnastics, no parsing fragile responses, just code running in a secure environment.

---

## The JSON Dance We All Know Too Well

Here's a typical interaction between an AI agent and a code execution service:

```
Agent: "I need to run this Python code"
→ Serialize code as JSON string
→ POST to /execute endpoint
→ Wait for response
→ Parse JSON response
→ Extract stdout from nested JSON structure
→ Handle errors (also nested in JSON)
→ Repeat for the next piece of code
```

This pattern — let's call it the "JSON dance" — adds latency, complexity, and failure points to every code execution. The agent isn't just writing code anymore; it's also managing serialization, error handling, and response parsing for every single interaction.

Here's what this looks like in practice:

```python
# The typical JSON dance pattern
import json
import requests

code = """
import pandas as pd
df = pd.read_csv('data.csv')
print(df.describe())
"""

# Serialize the code as a JSON payload
payload = {
    "code": code,
    "language": "python",
    "timeout": 30,
    "files": [{"name": "data.csv", "content": base64_encode(csv_data)}]
}

# Call the API
response = requests.post(
    "https://api.execution-service.com/v1/run",
    json=payload,
    headers={"Authorization": f"Bearer {api_key}"}
)

# Parse the nested JSON response
result = response.json()
if result.get("status") == "success":
    stdout = result.get("output", {}).get("stdout", "")
    stderr = result.get("output", {}).get("stderr", "")
    exit_code = result.get("output", {}).get("exit_code", 0)
else:
    error = result.get("error", {}).get("message", "Unknown error")
    # Handle error...
```

Three API calls deep, two layers of JSON nesting, and you haven't even done anything useful yet. This is the tax every JSON-based execution service imposes.

## The Daytona Approach: Direct Execution

Daytona flips this model. Instead of wrapping everything in JSON and sending it over HTTP for each execution, you create a persistent sandbox and execute code directly against it:

```python
from daytona import Daytona

daytona = Daytona()
sandbox = daytona.create()

# Just... run the code. No JSON serialization. No parsing.
response = sandbox.process.code_run("""
import pandas as pd
df = pd.read_csv('data.csv')
print(df.describe())
""")

# The result is right there
print(response.result)      # stdout output
print(response.exit_code)   # 0 for success

# Run more code in the same sandbox — all state persists
response = sandbox.process.code_run("""
import pandas as pd
df = pd.read_csv('data.csv')
correlation = df.corr()
print(correlation)
""")

sandbox.delete()
```

Notice what's different:

1. **No JSON serialization of code** — the code goes directly to the sandbox
2. **No response parsing** — `response.result` gives you stdout directly
3. **State persists** — the second code block uses data from the first without any file passing
4. **Fewer API calls** — one sandbox creation, multiple direct executions

![JSON Dance vs Direct Execution](../assets/json-dance-vs-direct.png)
*Figure 1: Comparison of the JSON-based API pattern vs Daytona's direct execution model*

## Why Direct Execution Matters for AI Agents

### 1. Lower Latency Per Interaction

With JSON-based services, every code execution requires a full HTTP round-trip with serialization overhead. With Daytona, the sandbox is already running — you're just sending code to it:

```python
# Before: Each execution is a full HTTP request cycle
# POST /execute → serialize → network → deserialize → parse → extract

# After: The sandbox is warm, execution is nearly instant
response = sandbox.process.code_run("result = 2 + 2; print(result)")
print(response.result)  # "4\n" — that's it
```

### 2. Natural Multi-Step Workflows

AI agents rarely run a single piece of code. They iterate — write code, test it, fix it, test again. Direct execution makes this natural:

```python
from daytona import Daytona

daytona = Daytona()
sandbox = daytona.create()

# Step 1: Set up the environment
sandbox.process.exec("pip install fastapi uvicorn")

# Step 2: Write a file
sandbox.process.code_run("""
code = '''
from fastapi import FastAPI
app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello from Daytona"}
'''
with open("/home/daytona/app.py", "w") as f:
    f.write(code)
print("File written")
""")

# Step 3: Run the server
sandbox.process.exec("cd /home/daytona && uvicorn app:app --host 0.0.0.0 --port 8080 &")

# Step 4: Test it
response = sandbox.process.exec("curl -s http://localhost:8080/")
print(response.result)  # {"message": "Hello from Daytona"}

# All steps share the same environment — no state passing needed
```

### 3. File Operations Without Base64

With JSON APIs, working with files means base64 encoding, multipart uploads, or embedding file contents in JSON payloads. Daytona gives you direct filesystem access:

```python
# Write files directly
sandbox.process.exec("echo 'data,values\n1,100\n2,200' > /home/daytona/data.csv")

# Read files directly
content = sandbox.process.exec("cat /home/daytona/data.csv")
print(content.result)

# Or use the File System API for more control
# Upload, download, list, delete — all without JSON gymnastics
```

### 4. Process Execution Beyond Python

JSON-based execution services typically support one thing: running a single code snippet in one language. Daytona's `process.exec` runs *any command*:

```python
# Run shell commands
sandbox.process.exec("git clone https://github.com/example/repo.git")
sandbox.process.exec("cd repo && ls -la")

# Run any language
sandbox.process.exec("node -e \"console.log('Hello from Node')\"")
sandbox.process.exec("go run main.go")
sandbox.process.exec("java -version")

# Chain commands
sandbox.process.exec("cd repo && npm install && npm test")
```

### 5. Real Error Handling

JSON APIs wrap errors in response objects with varying structures. Daytona gives you straightforward error information:

```python
response = sandbox.process.code_run("""
# This will fail
import nonexistent_module
""")

if response.exit_code != 0:
    print(f"Error: {response.result}")
    # Clean, simple error message — no JSON parsing required
```

## Building an AI Agent with Direct Execution

Here's a realistic example — an AI code review agent that uses Daytona to actually run the code it's reviewing:

```python
from daytona import Daytona, CreateSandboxFromSnapshotParams

daytona = Daytona()

def review_and_test(code: str, test_code: str) -> dict:
    """AI agent function: review code, run it, execute tests."""
    sandbox = daytona.create()

    try:
        # Write the code to a file
        sandbox.process.exec(f"cat > /home/daytona/solution.py << 'EOF'\n{code}\nEOF")

        # Run basic syntax check
        check = sandbox.process.exec("python -m py_compile /home/daytona/solution.py")
        if check.exit_code != 0:
            return {"status": "syntax_error", "error": check.result}

        # Run the code
        run = sandbox.process.exec("cd /home/daytona && python solution.py", timeout=30)
        if run.exit_code != 0:
            return {"status": "runtime_error", "error": run.result}

        # Run the tests
        sandbox.process.exec(f"cat > /home/daytona/test_solution.py << 'EOF'\n{test_code}\nEOF")
        test_result = sandbox.process.exec(
            "cd /home/daytona && python -m pytest test_solution.py -v",
            timeout=60
        )

        return {
            "status": "passed" if test_result.exit_code == 0 else "test_failure",
            "output": test_result.result
        }
    finally:
        sandbox.delete()

# AI agent generates code and tests
result = review_and_test(
    code="def add(a, b): return a + b",
    test_code="""
import solution
def test_add():
    assert solution.add(1, 2) == 3
    assert solution.add(-1, 1) == 0
"""
)
print(result)  # {"status": "passed", "output": "..."}
```

No JSON serialization. No nested response parsing. Just code running in a sandbox.

## The Performance Difference

Let's quantify the overhead difference:

| Operation | JSON API | Daytona Direct |
|-----------|----------|----------------|
| Single execution | ~500ms (HTTP + serialization) | ~50ms (direct to sandbox) |
| File passing | Base64 encode → JSON → decode | Write directly to filesystem |
| Multi-step workflow | N × HTTP round-trips | 1 create + N direct executions |
| Error extraction | Parse nested JSON | Check `exit_code`, read `result` |
| Environment reuse | Impossible (ephemeral) | Built-in (persistent sandbox) |

For a 10-step agent workflow, that's the difference between 5 seconds of overhead and 0.5 seconds.

## Key Takeaways

- **The JSON dance** — serializing code, parsing responses, handling nested error structures — adds unnecessary complexity and latency to AI agent workflows
- **Daytona's direct execution model** lets agents run code in persistent sandboxes without serialization overhead
- **State persistence between executions** eliminates the need to pass data through JSON payloads
- **Direct filesystem access** replaces base64 encoding and multipart uploads
- **Any command, any language** — not limited to single-language code snippets
- **Simpler error handling** with `exit_code` and `result` instead of nested JSON error objects

---

*Stop dancing with JSON. Start executing code directly at [daytona.io](https://www.daytona.io/).*
