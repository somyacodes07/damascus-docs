# Data Models

Version: 0.1

Status: Implementation Foundation

Priority: Critical

---

# Purpose

This document defines the core data models used throughout Damascus.

Data models describe the shape of information that flows through the system. They define what data is stored, what fields exist, and how different pieces of data relate to each other.

Every subsystem in Damascus works with these shared models.

---

# Naming Conventions

All data models follow these rules:

* Field names use `snake_case`
* IDs use prefixed format: `ws_abc123`, `wf_def456`, `ag_ghi789`
* Timestamps use ISO 8601 format: `2026-06-15T10:30:00Z`
* Enums use `UPPER_SNAKE_CASE`

---

# Workspace Domain

## Workspace

A workspace is the top-level organizational boundary in Damascus.

Everything belongs to a workspace.

```
Workspace
  id                  # ws_abc123
  name                # "My AI Project"
  description         # "Research project for NLP"
  owner_id            # Principal who owns this workspace
  settings            # Workspace-level settings (JSON)
  created_at          # When it was created
  updated_at          # When it was last modified
  status              # ACTIVE, ARCHIVED, DELETED
```

---

## Project

A project lives inside a workspace and groups related work together.

```
Project
  id                  # proj_abc123
  workspace_id        # Which workspace this belongs to
  name                # "API Backend"
  description         # "FastAPI backend for user service"
  tags                # ["python", "fastapi", "backend"]
  created_at
  updated_at
  status              # ACTIVE, COMPLETED, ARCHIVED
```

---

# Workflow Domain

## Workflow Definition

A workflow definition is the blueprint for execution. It describes what should happen, in what order.

```
WorkflowDefinition
  id                  # wf_abc123
  workspace_id        # Which workspace this belongs to
  name                # "Research and Code"
  description         # "Research a topic then implement code"
  version             # 3 (increments with each change)
  nodes               # List of nodes (steps) in the workflow
  edges               # Connections between nodes
  input_schema        # What inputs the workflow expects
  output_schema       # What outputs the workflow produces
  created_by          # Who created this workflow
  created_at
  updated_at
  status              # DRAFT, ACTIVE, DEPRECATED, ARCHIVED
```

---

## Workflow Execution

A workflow execution is a running instance of a workflow definition.

```
WorkflowExecution
  id                  # exec_abc123
  workflow_id         # Which workflow definition is running
  workspace_id        # Which workspace
  inputs              # Input data provided by the user
  outputs             # Results produced by the workflow
  state               # Current shared state
  status              # PENDING, RUNNING, PAUSED, WAITING_APPROVAL,
                      # COMPLETED, FAILED, CANCELLED
  started_at
  completed_at
  duration_ms         # How long execution took
  cost                # Estimated cost (tokens, API calls)
  initiated_by        # Who or what started this execution
  checkpoint_id       # Latest checkpoint for recovery
  error               # Error details if failed
```

---

## Workflow Node

A single step within a workflow.

```
WorkflowNode
  id                  # node_abc123
  workflow_id         # Which workflow this belongs to
  name                # "Research"
  type                # AGENT, TOOL, HUMAN_APPROVAL, MODEL,
                      # BENCHMARK, CONDITIONAL, PARALLEL
  agent_profile_id    # If type is AGENT, which agent to use
  tool_id             # If type is TOOL, which tool to use
  config              # Node-specific configuration
  position            # Order in the workflow
```

---

# Agent Domain

## Agent Profile

An agent profile defines a specialized agent's capabilities and behavior.

```
AgentProfile
  id                  # ag_abc123
  workspace_id        # Which workspace this belongs to
  name                # "Research Agent"
  description         # "Performs web research and summarizes findings"
  system_prompt       # Instructions for the agent
  capabilities        # ["web_search", "summarization", "analysis"]
  model_preference    # Preferred model (or routing rule)
  tools               # List of tools this agent can use
  max_iterations      # Maximum number of reasoning steps
  temperature         # Model temperature setting
  created_at
  updated_at
  status              # ACTIVE, DISABLED, DEPRECATED
```

---

## Agent Performance

Tracks how well an agent performs over time.

```
AgentPerformance
  id                  # perf_abc123
  agent_profile_id    # Which agent
  execution_id        # Which execution this data comes from
  task_type           # What kind of task was performed
  success             # true or false
  quality_score       # 0.0 to 1.0
  latency_ms          # How long the agent took
  token_usage         # How many tokens were consumed
  recorded_at
```

---

# Memory Domain

## Memory Record

A single piece of stored memory.

```
MemoryRecord
  id                  # mem_abc123
  workspace_id        # Which workspace
  type                # EPISODIC, SEMANTIC, PROCEDURAL, EVOLUTION
  content             # The actual memory content
  summary             # Short summary of the memory
  source_type         # WORKFLOW, USER, RESEARCH, EVOLUTION
  source_id           # ID of the source (workflow, etc.)
  tags                # Descriptive tags
  importance          # 0.0 to 1.0 (how important is this memory)
  confidence          # 0.0 to 1.0 (how reliable is this memory)
  embedding_id        # Reference to vector embedding in Qdrant
  created_at
  updated_at
  accessed_at         # Last time this memory was retrieved
  access_count        # How many times this memory was used
  status              # ACTIVE, ARCHIVED, DEPRECATED
```

---

## Memory Link

Connects two memories together (used in knowledge graph).

```
MemoryLink
  id                  # link_abc123
  source_memory_id    # Starting memory
  target_memory_id    # Connected memory
  relationship        # "DERIVED_FROM", "RELATED_TO", "IMPROVED_BY",
                      # "CONTRADICTS", "SUPPORTS"
  strength            # 0.0 to 1.0 (how strong is the connection)
  created_at
```

---

# Model Domain

## Model Provider

Represents an available AI model provider.

```
ModelProvider
  id                  # mp_abc123
  name                # "Ollama Local"
  type                # OLLAMA, OPENAI, ANTHROPIC, GEMINI, OPENROUTER
  endpoint            # API endpoint URL
  api_key_ref         # Reference to stored API key (not the key itself)
  models              # List of available models
  is_local            # true if running locally
  status              # ACTIVE, DISABLED, ERROR
  created_at
  updated_at
```

---

## Model Profile

A specific model configuration used for routing.

```
ModelProfile
  id                  # model_abc123
  provider_id         # Which provider
  model_name          # "llama3.1:70b" or "gpt-4o"
  capabilities        # ["reasoning", "coding", "research"]
  context_window      # Maximum context size in tokens
  cost_per_token      # Estimated cost (0 for local models)
  latency_class       # FAST, MEDIUM, SLOW
  quality_class       # BASIC, GOOD, EXCELLENT
  is_local            # true if running locally
  status              # ACTIVE, DISABLED
```

---

# Tool Domain

## Tool Registration

Represents a tool that agents can use.

```
ToolRegistration
  id                  # tool_abc123
  name                # "Terminal"
  description         # "Execute shell commands"
  type                # NATIVE, MCP
  mcp_server_url      # MCP server URL (if type is MCP)
  capabilities        # ["execute_command", "read_output"]
  risk_level          # LOW, MEDIUM, HIGH, CRITICAL
  requires_approval   # true if human approval is needed
  requires_sandbox    # true if sandbox execution is required
  status              # ACTIVE, DISABLED
  created_at
```

---

# Benchmark Domain

## Benchmark Definition

Describes a benchmark that can measure workflow performance.

```
BenchmarkDefinition
  id                  # bm_abc123
  workspace_id        # Which workspace
  name                # "Code Quality Benchmark"
  description         # "Measures code correctness and style"
  target_types        # What this benchmark measures ["WORKFLOW", "AGENT"]
  metrics             # List of metrics to collect
  dataset_reference   # Where the test data lives
  scoring_rules       # How to calculate scores
  created_at
  updated_at
  status              # ACTIVE, DEPRECATED
```

---

## Benchmark Run

A single execution of a benchmark.

```
BenchmarkRun
  id                  # br_abc123
  benchmark_id        # Which benchmark was run
  experiment_id       # Which experiment (if part of evolution)
  target_id           # What was being tested
  target_version      # Version of the thing being tested
  metrics             # Measured results
  overall_score       # Combined score (0.0 to 1.0)
  started_at
  completed_at
  duration_ms
  status              # PENDING, RUNNING, COMPLETED, FAILED
```

---

# Evolution Domain

## Experiment

An evolution experiment that tests whether a change improves performance.

```
Experiment
  id                  # exp_abc123
  workspace_id        # Which workspace
  name                # "Add Critic Step to Research Workflow"
  hypothesis          # "Adding a critic agent will improve quality"
  target_type         # WORKFLOW, TEAM, TOOL_SELECTION, MODEL_ROUTING
  baseline_id         # The current production version
  variants            # List of variant IDs to test
  benchmark_suite     # Which benchmarks to run
  metrics             # Which metrics to compare
  resource_budget     # Maximum resources to spend
  safety_constraints  # What must not be violated
  status              # PLANNED, RUNNING, EVALUATING, COMPLETED,
                      # PROMOTED, REJECTED, ROLLED_BACK
  created_by
  created_at
  completed_at
```

---

## Variant

A candidate alternative being tested in an experiment.

```
Variant
  id                  # var_abc123
  experiment_id       # Which experiment
  name                # "Research + Critic + Code"
  description         # "Adds a critic step between research and coding"
  baseline_version_id # What it was based on
  change_set          # What was changed (structured diff)
  hypothesis          # Why this might be better
  benchmark_results   # Results from benchmark runs
  status              # CREATED, TESTING, EVALUATED, PROMOTED, REJECTED
  created_at
```

---

## Promotion Record

Records when a variant is promoted to production.

```
PromotionRecord
  id                  # promo_abc123
  experiment_id       # Which experiment
  variant_id          # Which variant was promoted
  baseline_id         # What it replaced
  evidence            # Links to benchmark results
  expected_benefits   # What improvement was expected
  actual_benefits     # What improvement was observed
  approved_by         # Who approved the promotion
  promoted_at
  monitoring_plan     # How to monitor after promotion
  rollback_plan       # How to roll back if needed
  status              # ACTIVE, MONITORING, STABLE, ROLLED_BACK
```

---

# Security Domain

## Principal

A user or service identity in Damascus.

```
Principal
  id                  # prin_abc123
  type                # HUMAN, SERVICE, WORKFLOW, AGENT
  display_name        # "John Doe" or "Evolution Service"
  auth_method         # LOCAL, OAUTH, API_KEY
  created_at
  status              # ACTIVE, DISABLED, SUSPENDED
```

---

## Permission Grant

A specific permission given to a principal.

```
PermissionGrant
  id                  # grant_abc123
  principal_id        # Who has this permission
  workspace_id        # Which workspace
  resource_type       # WORKSPACE, WORKFLOW, MEMORY, TOOL, etc.
  resource_id         # Specific resource (or "*" for all)
  action              # READ, WRITE, EXECUTE, DELETE, ADMIN
  expires_at          # When this permission expires (optional)
  granted_by          # Who gave this permission
  granted_at
  status              # ACTIVE, REVOKED, EXPIRED
```

---

## Audit Record

A record of a security-relevant action.

```
AuditRecord
  id                  # audit_abc123
  principal_id        # Who did this
  workspace_id        # Where it happened
  action              # What was done
  resource_type       # What type of resource was affected
  resource_id         # Which specific resource
  outcome             # ALLOWED, DENIED, APPROVED, FAILED
  approval_id         # Linked approval (if applicable)
  timestamp
  details             # Additional context
```

---

# Relationships Between Models

The following shows how the main models connect to each other:

```
Workspace
├── Projects
├── Workflows
│   ├── Workflow Executions
│   └── Workflow Nodes
│       └── Agent Profiles
├── Memories
│   └── Memory Links
├── Benchmarks
│   └── Benchmark Runs
├── Experiments
│   ├── Variants
│   └── Promotion Records
├── Tool Registrations
├── Model Providers
│   └── Model Profiles
├── Principals
│   └── Permission Grants
└── Audit Records
```

Everything flows through the workspace.

This keeps data organized and supports workspace-level security.

---

# Key Insight

Data models are the shared language of Damascus.

When every subsystem uses the same models, communication between them becomes natural.

When the Memory Layer stores a MemoryRecord, the Evolution Engine knows exactly what that looks like. When the Agent Layer reports AgentPerformance, the Benchmark System knows how to read it.

Consistent data models prevent confusion and reduce bugs.

They are the invisible foundation that makes everything else work.
