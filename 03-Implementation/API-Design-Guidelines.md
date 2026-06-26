# API Design Guidelines

Version: 0.1

Status: Implementation Standard

Priority: High

---

# Purpose

This document defines how Damascus APIs should be designed.

Consistent APIs make the platform easier to use, easier to maintain, and easier to extend.

Every API endpoint in Damascus should follow these guidelines.

---

# API Style

Damascus uses REST APIs built with FastAPI.

Why REST:

* Widely understood
* Simple to use
* Great tooling support
* FastAPI generates documentation automatically

---

# Base URL

All API endpoints are served under a versioned base URL:

```
http://localhost:8000/api/v1/
```

---

# URL Structure

URLs should be simple, predictable, and consistent.

## Rules

### Use Nouns, Not Verbs

Good:

```
GET /api/v1/workspaces
POST /api/v1/workflows
```

Bad:

```
GET /api/v1/getWorkspaces
POST /api/v1/createWorkflow
```

The HTTP method (GET, POST, PUT, DELETE) already tells you the action.

---

### Use Plural Nouns For Collections

Good:

```
GET /api/v1/workspaces
GET /api/v1/workflows
GET /api/v1/agents
```

Bad:

```
GET /api/v1/workspace
GET /api/v1/workflow
```

---

### Use IDs For Specific Resources

```
GET /api/v1/workspaces/{workspace_id}
GET /api/v1/workflows/{workflow_id}
```

---

### Nest Resources For Relationships

```
GET /api/v1/workspaces/{workspace_id}/workflows
GET /api/v1/workflows/{workflow_id}/executions
```

But do not nest more than two levels deep.

Bad:

```
GET /api/v1/workspaces/{id}/workflows/{id}/executions/{id}/traces
```

Better:

```
GET /api/v1/executions/{execution_id}/traces
```

---

### Use Kebab-Case For Multi-Word URLs

Good:

```
GET /api/v1/benchmark-results
GET /api/v1/evolution-experiments
```

Bad:

```
GET /api/v1/benchmarkResults
GET /api/v1/evolution_experiments
```

---

# HTTP Methods

Use the correct HTTP method for each operation.

| Method | Purpose | Example |
|--------|---------|---------|
| GET | Read data | Get a list of workflows |
| POST | Create new data | Create a new workspace |
| PUT | Replace existing data | Update an entire workflow |
| PATCH | Partially update data | Change a workflow's name |
| DELETE | Remove data | Delete a workspace |

---

# Request And Response Format

## Always Use JSON

All requests and responses use JSON.

```
Content-Type: application/json
```

---

## Use Snake Case For Field Names

Good:

```json
{
  "workspace_id": "ws_abc123",
  "created_at": "2026-06-15T10:30:00Z",
  "display_name": "My Project"
}
```

Bad:

```json
{
  "workspaceId": "ws_abc123",
  "createdAt": "2026-06-15T10:30:00Z"
}
```

---

## Standard Response Envelope

All successful responses follow this structure:

### Single Resource

```json
{
  "data": {
    "id": "ws_abc123",
    "name": "My Workspace",
    "created_at": "2026-06-15T10:30:00Z"
  }
}
```

### Collection

```json
{
  "data": [
    { "id": "ws_abc123", "name": "Workspace A" },
    { "id": "ws_def456", "name": "Workspace B" }
  ],
  "pagination": {
    "total": 42,
    "page": 1,
    "per_page": 20,
    "total_pages": 3
  }
}
```

---

# Pagination

All list endpoints must support pagination.

## Parameters

```
GET /api/v1/workspaces?page=1&per_page=20
```

* `page` — Page number (default: 1)
* `per_page` — Items per page (default: 20, max: 100)

---

## Response

```json
{
  "data": [...],
  "pagination": {
    "total": 42,
    "page": 1,
    "per_page": 20,
    "total_pages": 3
  }
}
```

---

# Filtering And Sorting

## Filtering

Use query parameters for simple filters:

```
GET /api/v1/workflows?status=running
GET /api/v1/agents?capability=research
```

---

## Sorting

Use `sort` parameter with optional `-` prefix for descending:

```
GET /api/v1/workflows?sort=created_at      # Ascending
GET /api/v1/workflows?sort=-created_at     # Descending
```

---

# Error Handling

## Standard Error Response

All errors follow this structure:

```json
{
  "error": {
    "code": "WORKSPACE_NOT_FOUND",
    "message": "The workspace with ID 'ws_abc123' was not found.",
    "details": null
  }
}
```

---

## HTTP Status Codes

Use the correct status code for each situation.

| Code | Meaning | When To Use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST (new resource created) |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input data |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Valid auth, but not enough permissions |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Resource already exists or version conflict |
| 422 | Unprocessable Entity | Valid JSON but fails validation |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Something went wrong on the server |

---

## Error Codes

Use machine-readable error codes alongside human-readable messages.

Examples:

* `WORKSPACE_NOT_FOUND`
* `WORKFLOW_ALREADY_EXISTS`
* `PERMISSION_DENIED`
* `MODEL_PROVIDER_UNAVAILABLE`
* `BENCHMARK_IN_PROGRESS`
* `EVOLUTION_SAFETY_VIOLATION`

---

# Authentication

## V1: API Keys

For V1, Damascus uses API keys for authentication.

```
Authorization: Bearer dms_sk_abc123def456
```

API keys are scoped to workspaces.

---

## Future: OAuth 2.0

Future versions will support OAuth 2.0 for:

* Third-party integrations
* Multi-user deployments
* Enterprise SSO

---

# Versioning

## URL-Based Versioning

```
/api/v1/workspaces
/api/v2/workspaces
```

Why URL-based:

* Simple
* Visible
* Easy to understand

---

## Versioning Rules

* Breaking changes require a new version
* Adding new optional fields is not a breaking change
* Removing fields is a breaking change
* Changing field types is a breaking change

---

# Rate Limiting

## Headers

Rate limit information is included in response headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1719500000
```

---

## Response When Limited

```
HTTP 429 Too Many Requests

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Try again in 30 seconds.",
    "details": {
      "retry_after": 30
    }
  }
}
```

---

# API Endpoint Reference

## Workspaces

```
GET    /api/v1/workspaces              # List workspaces
POST   /api/v1/workspaces              # Create workspace
GET    /api/v1/workspaces/{id}         # Get workspace
PUT    /api/v1/workspaces/{id}         # Update workspace
DELETE /api/v1/workspaces/{id}         # Delete workspace
```

## Workflows

```
GET    /api/v1/workflows               # List workflows
POST   /api/v1/workflows               # Create workflow
GET    /api/v1/workflows/{id}          # Get workflow
PUT    /api/v1/workflows/{id}          # Update workflow
DELETE /api/v1/workflows/{id}          # Delete workflow
POST   /api/v1/workflows/{id}/execute  # Execute workflow
POST   /api/v1/workflows/{id}/pause    # Pause workflow
POST   /api/v1/workflows/{id}/resume   # Resume workflow
```

## Memory

```
GET    /api/v1/memories                # Search memories
POST   /api/v1/memories                # Store memory
GET    /api/v1/memories/{id}           # Get memory
DELETE /api/v1/memories/{id}           # Delete memory
```

## Agents

```
GET    /api/v1/agents                  # List agents
POST   /api/v1/agents                  # Register agent
GET    /api/v1/agents/{id}             # Get agent
PUT    /api/v1/agents/{id}             # Update agent
DELETE /api/v1/agents/{id}             # Delete agent
```

## Models

```
GET    /api/v1/models                  # List available models
GET    /api/v1/models/{id}             # Get model details
POST   /api/v1/models/generate         # Generate completion
```

## Benchmarks

```
GET    /api/v1/benchmarks              # List benchmarks
POST   /api/v1/benchmarks              # Create benchmark
GET    /api/v1/benchmarks/{id}         # Get benchmark
POST   /api/v1/benchmarks/{id}/run     # Run benchmark
GET    /api/v1/benchmark-results       # List results
```

## Evolution

```
GET    /api/v1/experiments             # List experiments
POST   /api/v1/experiments             # Create experiment
GET    /api/v1/experiments/{id}        # Get experiment
POST   /api/v1/promotions             # Create promotion
GET    /api/v1/promotions/{id}        # Get promotion
POST   /api/v1/rollbacks              # Initiate rollback
```

---

# Key Insight

Good API design makes a platform feel intuitive.

If a developer can guess the URL for an operation, the API is well designed.

Damascus APIs follow one simple rule:

Be predictable.

The same patterns appear everywhere. The same conventions apply everywhere. No surprises.

This consistency makes Damascus easier to build on, easier to extend, and easier to maintain.
