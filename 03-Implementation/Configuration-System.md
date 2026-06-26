# Configuration System

Version: 0.1

Status: Implementation Guide

Priority: High

---

# Purpose

This document explains how Damascus manages configuration.

Configuration controls how the platform behaves. It includes things like database connection strings, model provider keys, feature toggles, and workspace-level settings.

Good configuration management means:

* Easy to change behavior without modifying code
* Different settings for development, testing, and production
* Secure handling of secrets (API keys, passwords)
* Clear documentation of every setting

---

# Configuration Hierarchy

Damascus uses a layered configuration system. Settings at higher layers override settings at lower layers.

```
Layer 1: Defaults (built into the code)
↓ overridden by
Layer 2: Configuration File (damascus.toml)
↓ overridden by
Layer 3: Environment Variables
↓ overridden by
Layer 4: Workspace Settings (stored in database)
↓ overridden by
Layer 5: Command Line Arguments
```

This means:

* Code has sensible defaults for everything
* Config files customize the deployment
* Environment variables override for specific environments
* Workspace settings let users customize their experience
* Command line arguments override everything (useful for debugging)

---

# Configuration File

Damascus uses a TOML configuration file.

Default location: `~/.damascus/config.toml`

Example:

```toml
[server]
host = "0.0.0.0"
port = 8000
workers = 4
debug = false

[database]
url = "postgresql://damascus:password@localhost:5432/damascus"
pool_size = 20
max_overflow = 10

[redis]
url = "redis://localhost:6379"

[qdrant]
url = "http://localhost:6333"

[nats]
url = "nats://localhost:4222"

[storage]
type = "minio"
endpoint = "localhost:9000"
access_key = "damascus"
# secret_key should be set via environment variable

[models.ollama]
enabled = true
endpoint = "http://localhost:11434"
default_model = "llama3.1"

[models.openai]
enabled = false
# api_key should be set via environment variable

[models.anthropic]
enabled = false
# api_key should be set via environment variable

[evolution]
enabled = true
max_concurrent_experiments = 3
auto_promote = false  # Require human approval for promotions

[security]
require_approval_for_tools = true
sandbox_enabled = true
audit_enabled = true

[observability]
tracing_enabled = true
metrics_enabled = true
log_level = "info"
```

---

# Environment Variables

Every configuration setting can be set through environment variables.

The naming convention is:

```
DAMASCUS_{SECTION}_{SETTING}
```

Examples:

```env
# Server
DAMASCUS_SERVER_HOST=0.0.0.0
DAMASCUS_SERVER_PORT=8000
DAMASCUS_SERVER_DEBUG=true

# Database
DAMASCUS_DATABASE_URL=postgresql://damascus:password@localhost:5432/damascus

# Redis
DAMASCUS_REDIS_URL=redis://localhost:6379

# Qdrant
DAMASCUS_QDRANT_URL=http://localhost:6333

# NATS
DAMASCUS_NATS_URL=nats://localhost:4222

# Model Providers (secrets)
DAMASCUS_MODELS_OPENAI_API_KEY=sk-...
DAMASCUS_MODELS_ANTHROPIC_API_KEY=sk-ant-...
DAMASCUS_MODELS_GEMINI_API_KEY=...
DAMASCUS_MODELS_OPENROUTER_API_KEY=...

# Storage
DAMASCUS_STORAGE_SECRET_KEY=your-minio-secret

# Evolution
DAMASCUS_EVOLUTION_ENABLED=true
DAMASCUS_EVOLUTION_AUTO_PROMOTE=false

# Security
DAMASCUS_SECURITY_AUDIT_ENABLED=true

# Observability
DAMASCUS_OBSERVABILITY_LOG_LEVEL=debug
```

Environment variables always override config file values.

---

# Secrets Management

Secrets are sensitive values like API keys, passwords, and tokens.

## Rule 1: Never Put Secrets In Config Files

Config files may be committed to version control.

Secrets should only exist in:

* Environment variables
* OS keychain
* Secret management tools

---

## Rule 2: Never Log Secrets

Damascus must never write secret values to logs, traces, or audit records.

---

## Rule 3: Encrypt Secrets At Rest

Secrets stored in the database (like workspace-level API keys) must be encrypted.

---

## V1: Secrets Management

For V1, Damascus supports:

### Environment Variables

The simplest approach. Good for development and single-user deployments.

```env
DAMASCUS_MODELS_OPENAI_API_KEY=sk-...
```

### OS Keychain Integration

For desktop deployments, Damascus can store secrets in the operating system's keychain.

* macOS: Keychain Access
* Windows: Credential Manager
* Linux: libsecret / GNOME Keyring

### Encrypted Local Storage

For API keys configured through the UI, Damascus encrypts them before storing in PostgreSQL.

---

## Future: External Secret Providers

Future versions will support:

* HashiCorp Vault
* AWS Secrets Manager
* Azure Key Vault
* Google Secret Manager

---

# Workspace Settings

Users can customize settings at the workspace level through the UI.

Workspace settings are stored in the database, not in config files.

## Examples

```json
{
  "default_model": "ollama/llama3.1",
  "preferred_coding_model": "anthropic/claude-sonnet",
  "preferred_research_model": "google/gemini-pro",
  "auto_save_memories": true,
  "memory_importance_threshold": 0.5,
  "evolution_enabled": true,
  "require_approval_for_promotions": true,
  "max_concurrent_workflows": 5,
  "theme": "dark"
}
```

These settings apply to everything within that workspace.

Different workspaces can have different settings.

---

# Feature Flags

Feature flags let you enable or disable features without changing code.

## Format

```toml
[features]
dynamic_team_generation = false
active_research = false
knowledge_graph = true
evolution_arena = true
mcp_gateway = false
```

Or via environment variables:

```env
DAMASCUS_FEATURES_DYNAMIC_TEAM_GENERATION=false
DAMASCUS_FEATURES_ACTIVE_RESEARCH=false
```

## Rules

* New experimental features start with flag = false
* Features move to flag = true when they are stable
* Fully stable features eventually have their flags removed
* Feature flags should be simple booleans

---

# Environment Profiles

Damascus recognizes three standard environments:

## Development

```env
DAMASCUS_ENV=development
```

Characteristics:

* Debug mode enabled
* Verbose logging
* Hot reload enabled
* All features available for testing
* Relaxed security (no approval required)
* Local model providers preferred

---

## Testing

```env
DAMASCUS_ENV=testing
```

Characteristics:

* Separate test database
* Mocked external services
* Deterministic behavior where possible
* Full logging for debugging test failures

---

## Production

```env
DAMASCUS_ENV=production
```

Characteristics:

* Debug mode disabled
* Structured JSON logging
* Performance optimized
* Full security enforcement
* Audit logging enabled
* Error reporting active

---

# Configuration Validation

When Damascus starts, it validates all configuration.

## Checks

* All required settings have values
* Database URL is valid and reachable
* Redis is reachable
* At least one model provider is configured
* Secret values are not empty
* Port numbers are valid
* File paths exist

## Behavior On Failure

If a critical setting is missing or invalid:

* Damascus logs a clear error message explaining what is wrong
* Damascus refuses to start
* The error message tells you exactly how to fix the problem

Example:

```
ERROR: DAMASCUS_DATABASE_URL is not set.
Please set the DATABASE_URL environment variable or add [database] url to config.toml.
Example: DAMASCUS_DATABASE_URL=postgresql://user:pass@localhost:5432/damascus
```

---

# Key Insight

Configuration should be boring.

It should work the way developers expect it to work.

Environment variables override config files. Secrets never go in version control. Validation happens at startup, not at runtime.

Damascus follows well-established patterns. No surprises. No clever tricks.

The goal is to make configuration something you set up once and rarely think about again.
