# Monitoring And Alerting

Version: 0.1

Status: Operations Guide

Priority: High

---

# Purpose

This document explains how to monitor a running Damascus instance.

Monitoring answers three questions:

1. Is Damascus working right now?
2. Is Damascus working well?
3. Is Damascus getting better over time?

The first two are standard operational monitoring.

The third is unique to Damascus — because evolution and improvement are core features.

---

# Observability Stack

Damascus uses four tools for observability:

| Tool | Purpose | What It Does |
|------|---------|--------------|
| Prometheus | Metrics | Collects numbers (latency, error rates, counts) |
| Grafana | Dashboards | Visualizes metrics as charts and graphs |
| Loki | Logs | Stores and searches log messages |
| OpenTelemetry | Tracing | Tracks requests as they flow through the system |

Together, they provide complete visibility into what Damascus is doing.

---

# Metrics (Prometheus)

Metrics are numbers that describe system behavior over time.

## System Metrics

These tell you if the infrastructure is healthy.

| Metric | What It Means | Healthy Range |
|--------|---------------|---------------|
| `damascus_cpu_usage` | CPU utilization | Below 80% |
| `damascus_memory_usage` | RAM utilization | Below 85% |
| `damascus_disk_usage` | Disk utilization | Below 90% |
| `damascus_db_connections` | Active database connections | Below pool max |
| `damascus_redis_memory` | Redis memory usage | Below max memory |

---

## Application Metrics

These tell you if Damascus is working correctly.

### API Metrics

| Metric | What It Means |
|--------|---------------|
| `damascus_api_requests_total` | Total API requests (by endpoint, method, status) |
| `damascus_api_latency_seconds` | How long API requests take |
| `damascus_api_errors_total` | Number of API errors |

---

### Workflow Metrics

| Metric | What It Means |
|--------|---------------|
| `damascus_workflows_active` | Currently running workflows |
| `damascus_workflows_completed_total` | Total completed workflows |
| `damascus_workflows_failed_total` | Total failed workflows |
| `damascus_workflow_duration_seconds` | How long workflows take |
| `damascus_workflow_cost_tokens` | Tokens used by workflows |

---

### Memory Metrics

| Metric | What It Means |
|--------|---------------|
| `damascus_memories_total` | Total stored memories |
| `damascus_memory_retrievals_total` | How often memories are retrieved |
| `damascus_memory_retrieval_latency` | How fast memory retrieval is |
| `damascus_memory_relevance_score` | Average relevance of retrieved memories |

---

### Model Metrics

| Metric | What It Means |
|--------|---------------|
| `damascus_model_requests_total` | Total model API calls |
| `damascus_model_latency_seconds` | How long model calls take |
| `damascus_model_errors_total` | Model call failures |
| `damascus_model_tokens_used` | Tokens consumed (by provider) |
| `damascus_model_cost_usd` | Estimated cost (by provider) |

---

### Evolution Metrics

These are unique to Damascus.

| Metric | What It Means |
|--------|---------------|
| `damascus_experiments_active` | Currently running experiments |
| `damascus_experiments_completed` | Total completed experiments |
| `damascus_promotions_total` | Total successful promotions |
| `damascus_rollbacks_total` | Total rollbacks |
| `damascus_benchmark_score` | Current benchmark scores |
| `damascus_improvement_rate` | How fast Damascus is improving |

These metrics answer the most important Damascus question:

"Is the system getting better?"

---

### Security Metrics

| Metric | What It Means |
|--------|---------------|
| `damascus_auth_failures_total` | Failed authentication attempts |
| `damascus_permission_denials_total` | Permission check failures |
| `damascus_approval_requests_total` | Human approval requests |
| `damascus_audit_events_total` | Security audit events |

---

# Dashboards (Grafana)

Grafana dashboards visualize metrics as charts and graphs.

Damascus includes pre-built dashboards.

## Dashboard 1: System Overview

Shows:

* Service health (up/down)
* CPU, RAM, disk usage
* API request rate and latency
* Active workflows
* Error rate

Use this dashboard for daily operational monitoring.

---

## Dashboard 2: Workflow Performance

Shows:

* Workflows by status (running, completed, failed)
* Average workflow duration
* Most used workflows
* Failure reasons
* Token and cost usage

Use this dashboard to understand how workflows are performing.

---

## Dashboard 3: Model Usage

Shows:

* Requests per model provider
* Latency per provider
* Cost per provider
* Error rates per provider
* Token consumption over time

Use this dashboard to manage model costs and performance.

---

## Dashboard 4: Memory Health

Shows:

* Total memories by type
* Memory growth over time
* Retrieval frequency
* Retrieval relevance scores
* Memory storage size

Use this dashboard to understand the memory system.

---

## Dashboard 5: Evolution Progress

Shows:

* Active experiments
* Benchmark scores over time
* Promotion history
* Rollback history
* Improvement rate trend

This is the most important Damascus-specific dashboard.

It shows whether Damascus is actually improving over time.

---

## Dashboard 6: Security

Shows:

* Authentication events
* Permission denials
* Approval requests and responses
* Audit event volume
* Suspicious activity patterns

Use this dashboard for security monitoring.

---

# Logs (Loki)

Logs provide detailed information about what happened.

## Log Levels

| Level | When To Use | Example |
|-------|-------------|---------|
| DEBUG | Detailed development info | "Checking memory for relevant context" |
| INFO | Normal operations | "Workflow wf_abc123 started" |
| WARNING | Something unusual but not broken | "Model provider latency above threshold" |
| ERROR | Something broke | "Failed to connect to PostgreSQL" |
| CRITICAL | System-level failure | "Out of memory, shutting down" |

---

## Log Format

Damascus uses structured JSON logging in production:

```json
{
  "timestamp": "2026-06-15T10:30:00Z",
  "level": "INFO",
  "message": "Workflow completed",
  "workflow_id": "wf_abc123",
  "workspace_id": "ws_def456",
  "duration_ms": 15230,
  "status": "completed",
  "trace_id": "abc123def456"
}
```

Structured logs are easier to search, filter, and analyze.

---

## Useful Log Queries

### Find All Errors In The Last Hour

```
{service="damascus-backend"} |= "ERROR" | json
```

### Find Logs For A Specific Workflow

```
{service="damascus-backend"} | json | workflow_id = "wf_abc123"
```

### Find Slow API Requests

```
{service="damascus-backend"} | json | duration_ms > 5000
```

---

# Tracing (OpenTelemetry)

Tracing follows a request as it moves through the system.

Example trace for a workflow execution:

```
[User Request] → API (5ms)
  └── [Workflow Start] → Runtime (2ms)
      ├── [Research Node] → Agent (3200ms)
      │   ├── [Model Call] → Ollama (2800ms)
      │   └── [Tool Call] → Web Search (350ms)
      ├── [Architecture Node] → Agent (2100ms)
      │   └── [Model Call] → Ollama (1900ms)
      └── [Code Node] → Agent (5400ms)
          ├── [Model Call] → Ollama (4200ms)
          └── [Tool Call] → File Write (50ms)
```

Traces help you understand:

* Where time is being spent
* Which components are slow
* Where failures occur
* How different components interact

---

# Alerting

Alerts notify you when something needs attention.

## Critical Alerts (Page Immediately)

| Alert | Condition | Meaning |
|-------|-----------|---------|
| Service Down | Health check fails for 2 minutes | A core service has crashed |
| Database Unreachable | PostgreSQL connection fails | All operations will fail |
| Disk Full | Disk usage > 95% | System will crash soon |
| High Error Rate | Error rate > 10% for 5 minutes | Something is broken |

---

## Warning Alerts (Check Soon)

| Alert | Condition | Meaning |
|-------|-----------|---------|
| High Latency | API p95 latency > 5 seconds | Users are experiencing slowness |
| High Memory Usage | RAM > 85% for 10 minutes | May need more resources |
| Model Provider Down | Provider errors > 50% | Switch to alternative provider |
| Disk Warning | Disk usage > 80% | Plan for more storage |
| High Token Usage | Daily token cost > budget | Costs are higher than expected |

---

## Information Alerts (FYI)

| Alert | Condition | Meaning |
|-------|-----------|---------|
| Evolution Promotion | Variant promoted | Damascus improved a workflow |
| Evolution Rollback | Promotion rolled back | An improvement did not work |
| Benchmark Regression | Score dropped > 10% | Performance declined |

---

## Alert Channels

Damascus can send alerts to:

* Email
* Slack / Discord
* PagerDuty
* Webhooks

Configure in Grafana alerting settings.

---

# Operational Procedures

## Daily Checks

1. Look at the System Overview dashboard
2. Check for any active alerts
3. Review error logs from the last 24 hours
4. Verify backups completed successfully

Time needed: 5 minutes

---

## Weekly Checks

1. Review the Evolution Progress dashboard
2. Check disk usage trends
3. Review model costs
4. Check memory growth
5. Review security dashboard for unusual patterns

Time needed: 15 minutes

---

## Monthly Checks

1. Review overall system performance trends
2. Plan capacity for the next month
3. Review and clean up old logs
4. Update alerting thresholds if needed
5. Review evolution history

Time needed: 30 minutes

---

# Key Insight

Monitoring is not just about catching problems.

For Damascus, monitoring is also about measuring improvement.

The Evolution Progress dashboard is the most important view in the system.

It answers the fundamental Damascus question:

"Is this system getting better over time?"

If benchmark scores are increasing, if promotions are succeeding, if rollbacks are rare — Damascus is working as intended.

Monitoring turns Damascus's philosophical promise into measurable reality.
