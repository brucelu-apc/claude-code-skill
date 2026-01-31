---
name: claude-code
description: Official Claude Code CLI for autonomous coding. Build features, fix bugs, and navigate codebases using Claude 3.7 Sonnet.
homepage: https://code.claude.com/
metadata: {"openclaw":{"emoji":"🤖","requires":{"bins":["claude"]},"install":[{"id":"npm","kind":"npm","package":"@anthropic-ai/claude-code","bins":["claude"],"label":"Install Claude Code (npm)"}]}}
---

# Claude Code

Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster.

## Usage

### Single Command Mode
Run a specific task without entering interactive mode:

```bash
claude -p "Create a simple Express.js server in src/server.js"
```

### Pipe Input
Pipe logs or file content to Claude for analysis:

```bash
cat build.log | claude -p "Analyze this build failure and suggest a fix"
```

## Authentication

On first run, `claude` will prompt for authentication.
If running in a headless environment, ensure you have authenticated locally or mounted the necessary configuration files.

## Features

- **Edit Files**: Claude can directly create and edit files.
- **Run Commands**: Executes shell commands to build, test, and verify.
- **Git Integration**: Can stage changes and create commits.
- **Reasoning**: Uses Claude 3.7 Sonnet's hybrid reasoning to solve complex problems.
