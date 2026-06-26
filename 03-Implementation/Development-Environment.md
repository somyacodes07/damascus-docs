# Development Environment

Version: 0.1

Status: Implementation Guide

Priority: Critical

---

# Purpose

This document explains how to set up a complete Damascus development environment on your local machine.

After following this guide, you will have all the services Damascus needs running locally and be ready to start developing.

---

# Prerequisites

Before you begin, make sure you have these tools installed.

## Required Software

### Python 3.12+

Damascus backend is written in Python.

Install: https://www.python.org/downloads/

Verify:

```bash
python --version
```

---

### Docker and Docker Compose

Damascus uses Docker to run infrastructure services.

Install: https://docs.docker.com/get-docker/

Verify:

```bash
docker --version
docker compose version
```

---

### Git

For version control.

Install: https://git-scm.com/

Verify:

```bash
git --version
```

---

## Recommended Tools

### Poetry (Python Package Manager)

Better dependency management than pip.

Install:

```bash
pip install poetry
```

---

### Just (Command Runner)

A simpler alternative to Make for running project commands.

Install:

```bash
brew install just       # macOS
cargo install just      # Any platform
```

---

### IDE

Recommended: VS Code with these extensions:

* Python
* Pylance
* Ruff (linting)
* Docker

---

# Getting Started

## Step 1: Clone The Repository

```bash
git clone https://github.com/your-org/damascus.git
cd damascus
```

---

## Step 2: Start Infrastructure Services

Damascus depends on several infrastructure services. Docker Compose starts them all:

```bash
docker compose up -d
```

This starts:

* PostgreSQL (port 5432) — structured data storage
* Redis (port 6379) — working memory and caching
* Qdrant (port 6333) — semantic vector memory
* NATS (port 4222) — event messaging
* MinIO (port 9000) — object storage
* Prometheus (port 9090) — metrics
* Grafana (port 3000) — dashboards

Verify everything is running:

```bash
docker compose ps
```

All services should show "running" status.

---

## Step 3: Set Up The Backend

```bash
cd backend

# Create virtual environment
poetry install

# Activate environment
poetry shell

# Run database migrations
python manage.py migrate

# Start the development server
uvicorn damascus.main:app --reload --port 8000
```

The backend API should now be available at http://localhost:8000

API documentation is automatically available at http://localhost:8000/docs

---

## Step 4: Set Up The CLI

```bash
cd cli

# Install CLI package
poetry install

# Verify CLI works
damascus --help

# Launch the TUI (interactive interface)
damascus tui
```

The CLI is now available as the `damascus` command.

The TUI provides an interactive terminal dashboard for workflows, memory, and evolution.

---

## Step 5: Configure Model Providers

Damascus needs at least one AI model provider to function.

### Option A: Local Models with Ollama (Recommended for Development)

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a model
ollama pull llama3.1

# Ollama runs automatically on port 11434
```

### Option B: Cloud Providers

Create a `.env` file in the backend directory:

```env
# OpenAI
OPENAI_API_KEY=your-key-here

# Anthropic
ANTHROPIC_API_KEY=your-key-here

# Google Gemini
GOOGLE_API_KEY=your-key-here

# OpenRouter (access to many models)
OPENROUTER_API_KEY=your-key-here
```

You only need one provider to get started.

Ollama (local) is recommended for development because it is free and private.

---

## Step 6: Verify The Setup

Run the verification script:

```bash
python scripts/verify_setup.py
```

This checks:

* All infrastructure services are reachable
* Database migrations are applied
* At least one model provider is configured
* Backend API is responding
* CLI can reach the backend

---

# Docker Compose Reference

The full Docker Compose file is located at `docker-compose.yml` in the project root.

## Service Details

### PostgreSQL

```yaml
ports: 5432
credentials:
  user: damascus
  password: damascus_dev
  database: damascus
```

Contains:

* Workspace data
* Workflow definitions
* Agent registries
* Benchmark results
* Episodic memory
* Apache AGE (graph extension)

---

### Redis

```yaml
ports: 6379
```

Contains:

* Working memory (active execution state)
* Task queues
* Caching
* Rate limiting state

---

### Qdrant

```yaml
ports:
  http: 6333
  grpc: 6334
```

Contains:

* Semantic memory (vector embeddings)
* Document embeddings
* Research embeddings

---

### NATS

```yaml
ports:
  client: 4222
  monitoring: 8222
```

Handles:

* Event bus messages
* Subsystem communication
* Background job coordination

NATS monitoring dashboard: http://localhost:8222

---

### MinIO

```yaml
ports:
  api: 9000
  console: 9001
```

Contains:

* Large file storage
* Research artifacts
* Benchmark datasets
* Exported memories

MinIO console: http://localhost:9001

Default credentials:
* User: damascus
* Password: damascus_dev

---

# Environment Variables

All configuration is done through environment variables.

See Configuration-System.md for the complete reference.

Key variables for development:

```env
# Application
DAMASCUS_ENV=development
DAMASCUS_DEBUG=true
DAMASCUS_LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://damascus:damascus_dev@localhost:5432/damascus

# Redis
REDIS_URL=redis://localhost:6379

# Qdrant
QDRANT_URL=http://localhost:6333

# NATS
NATS_URL=nats://localhost:4222

# MinIO
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=damascus
MINIO_SECRET_KEY=damascus_dev
```

---

# Common Development Tasks

## Running Tests

```bash
# All tests
pytest

# Specific module
pytest tests/test_memory/

# With coverage
pytest --cov=damascus
```

---

## Running Linters

```bash
# Python linting
ruff check .

# Python formatting
ruff format .
```

---

## Database Operations

```bash
# Create a new migration
python manage.py makemigrations

# Apply migrations
python manage.py migrate

# Reset database (WARNING: deletes all data)
python manage.py reset_db
```

---

## Viewing Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f postgres

# Backend logs
# (Visible in the terminal where you ran uvicorn)
```

---

## Stopping Everything

```bash
# Stop infrastructure
docker compose down

# Stop and remove all data
docker compose down -v
```

---

# Troubleshooting

## Port Conflicts

If a port is already in use:

```bash
# Find what is using the port
lsof -i :5432

# Kill the process or change the port in docker-compose.yml
```

---

## Docker Issues

```bash
# Restart Docker
docker compose restart

# Rebuild containers
docker compose build --no-cache

# Full reset
docker compose down -v
docker compose up -d
```

---

## Python Issues

```bash
# Recreate virtual environment
poetry env remove python
poetry install
```

---

## Database Connection Issues

Make sure PostgreSQL is running:

```bash
docker compose ps postgres
```

Test the connection:

```bash
psql postgresql://damascus:damascus_dev@localhost:5432/damascus
```

---

# Key Insight

The Damascus development environment is designed to be simple.

One `docker compose up -d` command starts all infrastructure.

A few more commands start the backend and CLI.

Complexity lives in the platform, not in the setup process.

If setup takes more than 15 minutes on a fresh machine, something is wrong.
