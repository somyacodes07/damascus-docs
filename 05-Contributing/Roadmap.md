# Roadmap

Version: 0.1

Status: Strategic Document

Priority: High

---

# Purpose

This document defines the phased development roadmap for Damascus.

Building an intelligence operating system is a large undertaking. Trying to build everything at once would result in nothing being finished well.

Instead, Damascus follows a phased approach:

Build the foundation first. Add intelligence second. Evolve third.

---

# Philosophy

## Ship Early, Improve Always

Each phase delivers working software.

Not prototypes. Not demos. Working software that people can use.

Each subsequent phase builds on the previous one.

---

## Boring First, Clever Later

V1 uses proven, stable technology.

Innovation happens in the capabilities built on top of that technology.

---

## Depth Over Breadth

It is better to have three excellent capabilities than ten mediocre ones.

---

# Phase Overview

```
Phase 1: Foundation (V1)
├── Core Infrastructure
├── Basic Workflow Execution
├── Memory Layer (V1)
├── CLI + TUI Interface
└── Single Model Provider Support

Phase 2: Intelligence (V2)
├── Multi-Agent Teams
├── Evolution Engine (V1)
├── Benchmark System
├── Research Layer
├── Multi-Model Routing
└── MCP Tool Integration

Phase 3: Operating Layer (V3)
├── Dynamic Team Generation
├── Active Research Pipelines
├── Advanced Evolution (Arena)
├── Knowledge Graphs
├── Cross-Workflow Learning
└── Desktop Application (Tauri)
```

---

# Phase 1: Foundation (V1)

Goal: Build a stable platform that can execute workflows with memory.

Timeline: 3-4 months

## Milestone 1.1: Core Infrastructure

Build the base systems that everything else depends on.

Deliverables:

* FastAPI backend with health checks
* PostgreSQL database with migrations
* Redis for working memory and caching
* NATS event bus (basic publish/subscribe)
* Docker Compose for all infrastructure
* Configuration system
* Basic logging and error handling

Success criteria:

* All services start with one command
* Health check endpoint returns healthy
* Events can be published and received

---

## Milestone 1.2: Workspace And Workflow

Build the workspace system and basic workflow execution.

Deliverables:

* Workspace CRUD operations
* Workflow definition format
* LangGraph runtime adapter
* Basic sequential workflow execution
* Workflow state management (start, pause, resume, cancel)
* Checkpoint and recovery

Success criteria:

* A user can create a workspace
* A user can define a workflow
* A workflow can execute sequentially through multiple nodes
* A crashed workflow can be recovered from checkpoint

---

## Milestone 1.3: Memory Layer V1

Build the first version of the memory system.

Deliverables:

* Working memory (Redis) for active execution state
* Episodic memory (PostgreSQL) for completed workflow records
* Semantic memory (Qdrant) for vector similarity search
* Basic memory storage and retrieval API
* Memory scoping by workspace

Success criteria:

* Workflows can store memories
* Memories can be retrieved by semantic similarity
* Memories are isolated between workspaces

---

## Milestone 1.4: Single Agent Execution

Build basic single-agent workflow execution.

Deliverables:

* Agent profile definitions
* Single model provider integration (Ollama)
* Basic tool integration (terminal, file system)
* Agent node execution within workflows
* Conversation history within workflow context

Success criteria:

* An agent can research a topic and produce a summary
* An agent can write code to a file
* An agent can execute terminal commands

---

## Milestone 1.5: CLI And TUI

Build the primary user interface.

Deliverables:

* CLI with workspace, workflow, memory, and config commands
* TUI dashboard showing active workflows
* TUI workflow execution view (live progress)
* TUI memory browser
* JSON output mode for scripting
* `damascus` command installable via pip

Success criteria:

* A user can manage workspaces from the command line
* A user can launch and monitor workflows from the TUI
* A user can browse memories from the TUI
* CLI output can be piped to other tools

---

## V1 Release Criteria

* All Phase 1 milestones completed
* Test coverage above 80%
* Documentation complete for all features
* Docker deployment works on macOS and Linux
* At least 3 example workflows included
* No critical bugs

---

# Phase 2: Intelligence (V2)

Goal: Add multi-agent teams, evolution, and research capabilities.

Timeline: 4-6 months after V1

## Milestone 2.1: Multi-Agent Teams

Build support for multiple agents collaborating within workflows.

Deliverables:

* Multi-agent workflow nodes
* Agent role definitions (researcher, architect, coder, reviewer)
* Team composition configuration
* Inter-agent communication through shared state
* Agent performance tracking

Success criteria:

* A workflow can use multiple specialized agents
* Agents can build on each other's work
* Agent performance is measurable

---

## Milestone 2.2: Multi-Model Routing

Build support for multiple AI model providers with intelligent routing.

Deliverables:

* OpenAI, Anthropic, Gemini, OpenRouter provider adapters
* Model capability profiles
* Basic routing logic (select model by capability)
* Cost tracking per provider
* Fallback on provider failure

Success criteria:

* Users can configure multiple providers
* The system selects appropriate models for tasks
* Provider failures do not crash workflows

---

## Milestone 2.3: MCP Tool Integration

Integrate the Model Context Protocol for extensible tool support.

Deliverables:

* MCP client implementation
* Tool registration through MCP servers
* Tool permission system
* Tool execution logging
* At least 5 MCP server integrations

Success criteria:

* Users can add tools through MCP
* Tool execution is logged and auditable
* Tool permissions are enforced

---

## Milestone 2.4: Benchmark System

Build the benchmark infrastructure for measuring workflow performance.

Deliverables:

* Benchmark definition format
* Benchmark execution engine
* Benchmark result storage
* Benchmark comparison (before/after)
* At least 3 built-in benchmark suites

Success criteria:

* A workflow's performance can be measured objectively
* Two workflow versions can be compared
* Results are stored and queryable

---

## Milestone 2.5: Evolution Engine V1

Build the first version of the Evolution Engine.

Deliverables:

* Opportunity analysis (identify improvement candidates)
* Simple variant generation (parameter changes, node reordering)
* Experiment definitions
* Benchmark comparison between baseline and variants
* Promotion proposals
* Manual promotion with human approval
* Rollback capability

Success criteria:

* The system can identify a workflow that might be improved
* The system can generate a variant
* The system can benchmark the variant against the baseline
* A human can approve or reject the promotion
* A failed promotion can be rolled back

This is the most important milestone in the project.

---

## Milestone 2.6: Research Layer

Build basic research capabilities.

Deliverables:

* Web search integration
* Document analysis
* Research memory storage
* Research workflow templates
* Finding extraction and storage

Success criteria:

* Damascus can research a topic autonomously
* Research findings are stored in memory
* Future workflows can access past research

---

## V2 Release Criteria

* All Phase 2 milestones completed
* Evolution Engine can demonstrably improve at least one workflow
* Multi-agent workflows work reliably
* Multiple model providers supported
* Benchmark system produces meaningful measurements

---

# Phase 3: Operating Layer (V3)

Goal: Transform Damascus from a tool into an intelligence operating layer.

Timeline: 6-12 months after V2

## Milestone 3.1: Dynamic Team Generation

Instead of manually configuring teams, Damascus generates optimal teams based on task requirements.

Deliverables:

* Task analysis for agent selection
* Dynamic team composition
* Team performance benchmarking
* Team evolution (evolve team structures)

---

## Milestone 3.2: Advanced Evolution (Arena)

Build the full Evolution Arena for controlled experimentation.

Deliverables:

* Replay Arena (replay historical tasks)
* Shadow Arena (test against production inputs)
* Simulation Arena (simulated environments)
* Multi-metric evaluation
* Regression detection
* Automated promotion for low-risk improvements

---

## Milestone 3.3: Active Research Pipelines

Instead of research on demand, Damascus continuously discovers improvements.

Deliverables:

* Paper monitoring (arxiv, etc.)
* Repository monitoring (GitHub, etc.)
* Technique extraction
* Automated experiment generation from research findings
* Research-driven evolution

---

## Milestone 3.4: Knowledge Graphs

Build the knowledge graph layer for relational memory.

Deliverables:

* Apache AGE integration
* Entity and relationship extraction
* Temporal knowledge (facts change over time)
* Multi-hop reasoning
* Graph + vector hybrid retrieval

---

## Milestone 3.5: Cross-Workflow Learning

Enable learning that transfers across workflows.

Deliverables:

* Procedural memory (learned strategies)
* Cross-workflow pattern detection
* Strategy recommendations
* Organizational learning metrics

---

## Milestone 3.6: Desktop Application

Build the Tauri desktop application for visual interaction.

Deliverables:

* System tray agent
* Visual workflow builder
* Memory visualization
* Evolution dashboard
* Background daemon

---

## V3 Vision

At V3, Damascus should be able to:

* Execute complex tasks using dynamically generated teams
* Continuously improve its own performance through evolution
* Proactively research new techniques
* Maintain deep organizational knowledge through knowledge graphs
* Learn from every workflow execution
* Operate as a background intelligence layer on the user's machine

---

# Success Metrics By Phase

| Metric | V1 | V2 | V3 |
|--------|-----|-----|-----|
| Workflow completion rate | >90% | >95% | >98% |
| Memory retrieval relevance | >70% | >85% | >90% |
| Evolution improvement rate | N/A | >20% improvements succeed | >50% improvements succeed |
| Benchmark score trend | N/A | Stable or improving | Consistently improving |
| Time to execute common tasks | Baseline | 20% faster than V1 | 40% faster than V1 |
| Model cost per workflow | Baseline | 15% lower than V1 | 30% lower than V1 |

---

# Technical Debt Budget

Each phase allocates 20% of development time to:

* Refactoring
* Performance optimization
* Test improvements
* Documentation updates
* Dependency upgrades

Technical debt must not accumulate across phases.

---

# Key Insight

The most important milestone in the entire roadmap is Milestone 2.5: Evolution Engine V1.

Everything before it is infrastructure that enables evolution.

Everything after it is evolution becoming more sophisticated.

If Damascus can demonstrably improve a workflow through benchmark-driven evolution, the project has validated its core thesis.

If it cannot, no amount of additional features matters.

The roadmap is structured to reach that validation point as quickly as possible while building on a stable foundation.

---

# Open Questions

1. What is the minimum viable Evolution Engine that proves the thesis?
2. How should community contributions be prioritized across phases?
3. Should V1 ship without evolution to get early users, or wait?
4. How should the roadmap adapt based on user feedback?
5. What is the resource allocation between phases?

These questions will influence future strategic decisions.
