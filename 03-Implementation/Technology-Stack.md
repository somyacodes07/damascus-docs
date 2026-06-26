# Technology-Stack.md

Version: 0.1

Status: Implementation Foundation

Priority: Critical

---

# Purpose

This document defines the technology stack for Damascus V1.

The purpose is not to select fashionable technologies.

The purpose is to choose technologies that maximize:

- Local-first operation
- Privacy
- Extensibility
- Reliability
- Developer productivity
- Evolution capability
- Long-term maintainability

Every technology selected must support the core Damascus philosophy:

Current AI systems execute tasks.

Damascus improves how tasks are executed.

The stack must therefore support execution, memory, benchmarking, observability, and evolution as first-class concerns.

---

# Executive Summary

Damascus V1 will prioritize:

- Open-source technologies
- Self-hostable infrastructure
- Replaceable components
- Low operational complexity
- Rapid development

The architecture intentionally avoids vendor lock-in.

Every major subsystem is accessed through abstraction layers.

This allows individual technologies to be replaced without redesigning the platform.

---

# Technology Selection Philosophy

## Open Source First

Preference should always be given to open-source software.

Benefits:

- transparency
- auditability
- community support
- long-term independence

---

## Local First

Damascus must function on a developer workstation.

Cloud infrastructure should be optional.

The architecture must not assume internet connectivity.

---

## Replaceable Components

No technology should become a permanent dependency.

All major systems should be hidden behind interfaces.

Examples:

Model Interface
↓
OpenAI

Model Interface
↓
Ollama

Model Interface
↓
Future Provider

---

## Operational Simplicity

A simpler stack is preferred over a theoretically superior stack that dramatically increases operational burden.

---

## Evolution Friendly

The stack must support:

- benchmarking
- experimentation
- observability
- workflow evolution

without requiring architectural changes.

---

# Core Programming Language

## Candidates

### Python

Advantages:

- strongest AI ecosystem
- LangGraph
- PyTorch
- Transformers
- MCP ecosystem
- rapid prototyping

Disadvantages:

- slower execution
- GIL limitations

---

### Go

Advantages:

- performance
- concurrency
- deployment simplicity

Disadvantages:

- weaker AI ecosystem

---

### Rust

Advantages:

- performance
- memory safety

Disadvantages:

- development speed

---

### TypeScript

Advantages:

- frontend ecosystem
- full-stack capability

Disadvantages:

- weaker AI tooling

---

# Decision

Primary Language:

Python

Reasoning:

Damascus is an intelligence platform.

Most innovation will occur inside:

- agents
- memory
- benchmarking
- evolution

Python dominates these ecosystems.

---

# Secondary Language

Rust

Used for:

- performance-critical services
- desktop integrations
- runtime optimization
- future local execution acceleration

---

# Backend Framework

## Candidates

### FastAPI

Advantages:

- async support
- type hints
- OpenAPI generation
- performance

### Django

Advantages:

- batteries included

Disadvantages:

- heavier architecture

### Flask

Advantages:

- lightweight

Disadvantages:

- less structured

---

# Decision

FastAPI

FastAPI aligns closely with Damascus architecture.

It provides:

- asynchronous execution
- service-oriented design
- strong typing
- API-first development

---

# Workflow Runtime

## Candidates

### LangGraph

Advantages:

- stateful execution
- graph architecture
- checkpointing

Disadvantages:

- architectural constraints

### CrewAI

Advantages:

- agent simplicity

Disadvantages:

- weaker workflow model

### AutoGen

Advantages:

- conversational agents

Disadvantages:

- execution limitations

### Custom Runtime

Advantages:

- complete control

Disadvantages:

- massive complexity

---

# Decision

Runtime Abstraction Layer

↓

LangGraph Adapter (V1)

This allows Damascus to benefit from LangGraph while preserving long-term independence.

---

# User Interface Stack

Damascus is a local-first intelligence operating system.

It is not a web application.

The primary interface should feel native to developers and power users.

---

## Primary Interface: CLI + TUI

Damascus uses a CLI (Command Line Interface) for scripting and automation, and a TUI (Terminal User Interface) for interactive use.

This matches the local-first, developer-focused identity of the project.

Competitors like Claude Code and Hermes use terminal interfaces for the same reason.

---

## CLI Framework

Tyro (or Click)

Purpose:

- Execute commands from scripts
- Pipe output to other tools
- Automate workflows
- Manage workspaces and configuration

Examples:

```
damascus workspace create "My Project"
damascus workflow run research-and-code --input "Build a REST API"
damascus memory search "authentication patterns"
damascus benchmark run code-quality
damascus evolution status
```

---

## TUI Framework

Textual (Python)

Rich (Python)

Purpose:

- Interactive workflow execution
- Live progress display
- Memory browsing
- Evolution dashboard
- Agent conversation view
- Benchmark results display

Reasons:

- Native Python (same language as backend)
- Beautiful terminal interfaces
- Mouse support
- Responsive layouts
- No browser needed
- Lightweight

---

## Observability Dashboard

Grafana (already in the observability stack)

Purpose:

- System metrics and charts
- Evolution progress over time
- Model usage and costs
- Memory growth

Grafana provides a web dashboard where needed, without requiring a custom frontend.

---

## Future: Desktop Application

Tauri (Rust)

Not required for V1.

A future desktop application may provide:

- System tray agent
- Background intelligence layer
- Native OS integration
- Visual workflow builder

This is a V2+ consideration.

---

# Structured Data Storage

## Candidates

PostgreSQL

MySQL

SQLite

---

# Decision

PostgreSQL

---

# Reasons

Supports:

- relational data
- JSONB
- extensions
- transactions

Many Damascus systems naturally fit PostgreSQL.

---

# Working Memory

## Decision

Redis

---

# Responsibilities

- runtime state
- queues
- caching
- coordination

---

# Semantic Memory

## Decision

Qdrant

---

# Reasons

- open source
- self-hosted
- strong vector search
- active development

---

# Knowledge Graph

## Candidates

Neo4j

Memgraph

Apache AGE

---

# Preferred Choice

Apache AGE

---

# Reasons

Runs inside PostgreSQL.

Reduces operational complexity.

Allows graph and relational data to coexist.

---

# Event Infrastructure

## Candidates

Kafka

RabbitMQ

NATS

---

# Decision

NATS

---

# Reasons

Damascus does not initially need Kafka-scale infrastructure.

NATS provides:

- simplicity
- performance
- easy local deployment

---

# Object Storage

## Development

MinIO

---

## Future

Any S3-compatible provider

Examples:

- AWS S3
- Cloudflare R2
- Backblaze B2

---

# Observability Stack

## Metrics

Prometheus

---

## Dashboards

Grafana

---

## Tracing

OpenTelemetry

---

## Log Storage

Loki

---

# Containerization

Docker

Docker Compose

---

# Why Not Kubernetes Initially

Kubernetes introduces operational complexity.

Damascus V1 should optimize for:

- development velocity
- experimentation
- local deployment

Kubernetes can be introduced later.

---

# Model Providers

Supported Through Model Abstraction Layer

Providers:

- Ollama
- OpenAI
- Anthropic
- Gemini
- OpenRouter

Future providers require only adapters.

---

# Authentication

## V1

Local Accounts

Encrypted Credentials

Workspace Ownership

---

## Future

OAuth

Enterprise SSO

Multi-user collaboration

---

# Testing Stack

Unit Testing:

Pytest

---

Integration Testing:

Pytest

---

Frontend Testing:

Playwright

---

Benchmark Testing:

Custom Damascus Benchmark Framework

---

# CI/CD

GitHub Actions

---

Responsibilities

- testing
- linting
- validation
- releases

---

# Secrets Management

## V1

Encrypted local secrets

OS keychain integration

---

## Future

Vault integration

Enterprise secret providers

---

# Final Damascus V1 Stack

Backend

- Python
- FastAPI
- LangGraph Adapter

User Interface

- CLI (Tyro/Click)
- TUI (Textual/Rich)
- Grafana (observability dashboard)

Databases

- PostgreSQL
- Redis
- Qdrant
- Apache AGE

Messaging

- NATS

Observability

- Prometheus
- Grafana
- OpenTelemetry
- Loki

Storage

- MinIO

Containers

- Docker
- Docker Compose

CI/CD

- GitHub Actions

Models

- Ollama
- OpenAI
- Anthropic
- Gemini
- OpenRouter

---

# Key Insight

The Damascus technology stack is intentionally conservative.

The innovation of Damascus does not come from unusual technologies.

It comes from how execution, memory, benchmarking, observability, and evolution are combined into a single intelligence platform.

Technology should support that vision, not define it.
