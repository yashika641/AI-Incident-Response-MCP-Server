# AI Incident Response MCP Server

An AI-powered incident investigation system that uses the **Model Context Protocol (MCP)** to connect LLM agents with GitHub, deployment platforms, and application logs.

The system allows an AI agent to investigate production incidents, correlate deployment failures with code changes, identify potential root causes, and safely recommend remediation actions.

## Architecture

```text
User
  ↓
LLM Agent
  ↓
MCP Client
  ↓
MCP Server
  ├── GitHub
  ├── Deployment Platform
  └── Application Logs
  ↓
Incident Analysis
  ↓
Root Cause / Recommended Action
```

## MCP Tools

The server exposes tools such as:

- `get_recent_deployments()` — Retrieve recent deployments
- `get_deployment_status()` — Inspect deployment status
- `get_error_logs()` — Retrieve service errors
- `get_recent_commits()` — Inspect recent code changes
- `get_commit_diff()` — Analyze changes associated with an incident

Write operations such as rollback or restart can be protected behind explicit approval.

## Example

**User:**

> Investigate why the latest production deployment failed.

**Agent:**

1. Checks the latest deployment
2. Retrieves deployment errors
3. Searches recent commits
4. Inspects relevant diffs
5. Correlates the failure with a code change
6. Produces a probable root cause
7. Requests approval before performing destructive actions

## Production-Focused Design

The project focuses on practical MCP integration rather than simply exposing API endpoints.

Key considerations include:

- 🔐 Authentication and authorization
- 🛡️ Tool-level permissions
- 👤 Human approval for destructive actions
- ⏱️ Timeouts and error handling
- 📝 Structured logging
- 📊 Observability
- 🧪 Automated testing
- 🐳 Dockerized deployment
- ⚙️ Environment-based configuration

## Tech Stack

- **Python**
- **FastMCP / MCP**
- **FastAPI**
- **Pydantic**
- **LLM APIs**
- **GitHub API**
- **Deployment & Logging APIs**
- **Docker**
- **PostgreSQL** for incident history

## Project Goal

The goal is to demonstrate how **MCP can be used as a production integration layer between AI agents and real-world engineering systems**, with an emphasis on security, permissions, reliability, and human-in-the-loop operations.

## Status

🚧 **Currently in development**

Planned additions include deployment rollback, incident history, authentication, observability, evaluation, and cloud deployment.
