# Project Structure

Version: 0.1

Status: Implementation Guide

Priority: Critical

---

# Purpose

This document defines how the Damascus codebase is organized.

A clear project structure makes it easier to:

* Find code quickly
* Understand where things belong
* Add new features without confusion
* Onboard new contributors

---

# Repository Strategy

Damascus uses a monorepo approach.

All code lives in a single repository.

Why monorepo:

* Easier to make changes across multiple components
* Shared tooling and configuration
* Simpler dependency management
* One place to search for everything

---

# Top-Level Structure

```
damascus/
├── backend/              # Python backend (FastAPI + core logic)
├── cli/                  # CLI and TUI interface
├── damascus-docs/        # Documentation (this site)
├── benchmarks/           # Benchmark suites and datasets
├── scripts/              # Development and deployment scripts
├── docker/               # Docker-related files
├── docker-compose.yml    # Infrastructure services
├── justfile              # Project-level commands
├── README.md             # Project overview
└── LICENSE               # License file
```

---

# Backend Structure

The backend is the core of Damascus. It contains all the intelligence, memory, and evolution logic.

```
backend/
├── damascus/                 # Main Python package
│   ├── __init__.py
│   ├── main.py              # FastAPI application entry point
│   ├── config.py            # Configuration management
│   │
│   ├── core/                # Damascus Core (infrastructure)
│   │   ├── runtime/         # Orchestration Runtime
│   │   │   ├── interface.py     # Runtime interface (abstract)
│   │   │   └── langgraph/       # LangGraph adapter
│   │   ├── state/           # State Manager
│   │   ├── events/          # Event Bus (NATS)
│   │   ├── scheduler/       # Scheduler
│   │   ├── registry/        # Registry Layer
│   │   │   ├── workflows.py
│   │   │   ├── agents.py
│   │   │   ├── tools.py
│   │   │   ├── models.py
│   │   │   └── benchmarks.py
│   │   ├── lifecycle/       # Lifecycle Manager
│   │   └── observability/   # Observability Layer
│   │
│   ├── workspace/           # Workspace System
│   │   ├── models.py
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── agents/              # Agent Layer
│   │   ├── models.py
│   │   ├── profiles/        # Agent profile definitions
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── memory/              # Memory Layer
│   │   ├── working.py       # Working memory (Redis)
│   │   ├── episodic.py      # Episodic memory (PostgreSQL)
│   │   ├── semantic.py      # Semantic memory (Qdrant)
│   │   ├── procedural.py    # Procedural memory
│   │   ├── evolution.py     # Evolution memory
│   │   ├── graph.py         # Knowledge graph (Apache AGE)
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── models/              # Model Abstraction Layer
│   │   ├── interface.py     # Model interface (abstract)
│   │   ├── providers/       # Provider adapters
│   │   │   ├── ollama.py
│   │   │   ├── openai.py
│   │   │   ├── anthropic.py
│   │   │   ├── gemini.py
│   │   │   └── openrouter.py
│   │   ├── router.py        # Model routing logic
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── tools/               # Tool Layer
│   │   ├── interface.py     # Tool interface (abstract)
│   │   ├── mcp/             # MCP integration
│   │   │   ├── client.py
│   │   │   └── gateway.py
│   │   ├── native/          # Native tool implementations
│   │   │   ├── terminal.py
│   │   │   ├── browser.py
│   │   │   ├── git.py
│   │   │   ├── docker.py
│   │   │   └── filesystem.py
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── evolution/           # Evolution Engine
│   │   ├── analyzer.py      # Opportunity Analyzer
│   │   ├── planner.py       # Experiment Planner
│   │   ├── generator.py     # Variant Generator
│   │   ├── arena.py         # Evolution Arena
│   │   ├── benchmark.py     # Benchmark Engine
│   │   ├── evaluation.py    # Evaluation Engine
│   │   ├── promotion.py     # Promotion Engine
│   │   ├── rollback.py      # Rollback Engine
│   │   ├── lineage.py       # Lineage Service
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── research/            # Research Layer
│   │   ├── service.py
│   │   └── api.py
│   │
│   ├── security/            # Security Layer
│   │   ├── identity.py      # Identity Service
│   │   ├── auth.py          # Authentication
│   │   ├── authorization.py # Authorization Service
│   │   ├── permissions.py   # Permission Grant Service
│   │   ├── approval.py      # Approval Service
│   │   ├── sandbox.py       # Sandbox Policy
│   │   ├── audit.py         # Audit Service
│   │   └── api.py
│   │
│   ├── workflows/           # Workflow definitions
│   │   ├── base.py          # Base workflow types
│   │   └── templates/       # Pre-built workflow templates
│   │
│   └── shared/              # Shared utilities
│       ├── database.py      # Database connection
│       ├── cache.py         # Redis connection
│       ├── vector.py        # Qdrant connection
│       ├── messaging.py     # NATS connection
│       ├── storage.py       # MinIO connection
│       └── errors.py        # Common error types
│
├── tests/                   # Test suite
│   ├── unit/                # Unit tests
│   ├── integration/         # Integration tests
│   └── benchmarks/          # Benchmark tests
│
├── migrations/              # Database migrations
├── pyproject.toml           # Python project configuration
└── poetry.lock              # Dependency lock file
```

---

# Key Design Decisions

## Each Subsystem Has The Same Shape

Every major subsystem follows a consistent pattern:

```
subsystem/
├── models.py      # Data models (what the data looks like)
├── service.py     # Business logic (what it does)
├── api.py         # API endpoints (how users access it)
└── ...            # Subsystem-specific files
```

This consistency makes it easy to find things.

If you want to know how memory works, look in `memory/service.py`.

If you want to see the memory API, look in `memory/api.py`.

---

## Interfaces Before Implementations

Critical systems use abstract interfaces.

Example:

```python
# models/interface.py (abstract)
class ModelProvider:
    async def generate(self, prompt, options): ...

# models/providers/ollama.py (implementation)
class OllamaProvider(ModelProvider):
    async def generate(self, prompt, options): ...
```

This means you can swap implementations without changing the rest of the code.

Swap Ollama for OpenAI? Change one line of configuration.

---

## Core Is Separate From Capabilities

The `core/` directory contains infrastructure (runtime, state, events).

Capability directories (`agents/`, `memory/`, `tools/`, etc.) provide intelligence features.

Core does not depend on capabilities.

Capabilities depend on core.

This prevents circular dependencies and keeps the architecture clean.

---

# CLI And TUI Structure

The CLI and TUI provide the primary user interface for Damascus.

```
cli/
├── damascus_cli/             # Main CLI package
│   ├── __init__.py
│   ├── main.py              # CLI entry point
│   ├── commands/            # CLI commands
│   │   ├── workspace.py     # damascus workspace ...
│   │   ├── workflow.py      # damascus workflow ...
│   │   ├── memory.py        # damascus memory ...
│   │   ├── agent.py         # damascus agent ...
│   │   ├── model.py         # damascus model ...
│   │   ├── benchmark.py     # damascus benchmark ...
│   │   ├── evolution.py     # damascus evolution ...
│   │   └── config.py        # damascus config ...
│   │
│   ├── tui/                 # Terminal User Interface
│   │   ├── app.py           # Textual application
│   │   ├── screens/         # TUI screens
│   │   │   ├── dashboard.py     # Main dashboard
│   │   │   ├── workflow.py      # Workflow execution view
│   │   │   ├── memory.py        # Memory browser
│   │   │   ├── evolution.py     # Evolution progress
│   │   │   └── chat.py          # Agent conversation
│   │   ├── widgets/         # Custom TUI widgets
│   │   │   ├── progress.py      # Progress indicators
│   │   │   ├── table.py         # Data tables
│   │   │   └── chart.py         # Terminal charts
│   │   └── styles/          # TUI styling (CSS for Textual)
│   │       └── theme.tcss
│   │
│   ├── output/              # Output formatting
│   │   ├── rich.py          # Rich console output
│   │   ├── json.py          # JSON output (for piping)
│   │   └── table.py         # Table formatting
│   │
│   └── client.py            # API client (talks to backend)
│
├── pyproject.toml
└── poetry.lock
```

---

# Naming Conventions

## Python (Backend + CLI)

* Files: `snake_case.py`
* Classes: `PascalCase`
* Functions: `snake_case`
* Constants: `UPPER_SNAKE_CASE`
* Private: `_leading_underscore`
* CLI commands: `kebab-case` (e.g., `damascus workspace create`)

## Directories

* Always `lowercase` or `kebab-case`
* Never use spaces

---

# Dependency Rules

These rules prevent the codebase from becoming tangled.

## Rule 1: Core Never Imports From Capabilities

```
core/ → does NOT import from agents/, memory/, tools/, etc.
```

---

## Rule 2: Capabilities May Import From Core

```
memory/ → CAN import from core/
agents/ → CAN import from core/
```

---

## Rule 3: Capabilities Should Not Import From Each Other Directly

```
memory/ → does NOT import from agents/
agents/ → does NOT import from memory/
```

Instead, they communicate through:

* The Event Bus
* Service interfaces
* Dependency injection

---

## Rule 4: Shared Utilities Are Truly Shared

```
shared/ → contains only infrastructure code (database, cache, etc.)
shared/ → does NOT contain business logic
```

---

# Key Insight

A well-organized project structure is not just about tidiness.

It enforces architectural boundaries.

When the code structure mirrors the architecture, developers naturally build things in the right place.

When the code structure is messy, developers add code wherever is convenient, and the architecture slowly breaks down.

Damascus organizes code by architectural subsystem.

Each subsystem is self-contained.

Each subsystem communicates through defined interfaces.

This makes the codebase maintainable as it grows.
