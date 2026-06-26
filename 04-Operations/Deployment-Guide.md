# Deployment Guide

Version: 0.1

Status: Operations Guide

Priority: High

---

# Purpose

This document explains how to deploy Damascus in different environments.

Damascus is designed to be local-first, meaning it should run well on a single developer machine. But it can also be deployed on servers for team use.

---

# Deployment Options

Damascus supports three deployment modes:

1. Local Development (single machine)
2. Single-Server Deployment (one server, all services)
3. Future: Multi-Server Deployment (distributed, scalable)

V1 focuses on options 1 and 2.

---

# Option 1: Local Development

This is the simplest deployment. Everything runs on your machine.

## What You Need

* A modern computer with at least 16GB RAM
* Docker Desktop installed
* Python 3.12+, Node.js 20+, Rust

## Steps

Follow the Development-Environment.md guide.

Summary:

```bash
# Start infrastructure
docker compose up -d

# Start backend
cd backend && uvicorn damascus.main:app --reload --port 8000

# Start frontend
cd frontend && npm run dev
```

## Resource Requirements

| Component | RAM | Disk |
|-----------|-----|------|
| PostgreSQL | 512MB | 1GB+ |
| Redis | 256MB | 100MB |
| Qdrant | 512MB | 1GB+ |
| NATS | 128MB | 100MB |
| MinIO | 256MB | Variable |
| Backend | 512MB | - |
| Frontend | 256MB | - |
| Ollama (local AI) | 4-8GB | 4-40GB per model |
| **Total** | **6-10GB** | **7-45GB** |

If you are running local AI models with Ollama, 32GB RAM is recommended.

---

# Option 2: Single-Server Deployment

Deploy all Damascus services on one server. Good for small teams (2-10 people).

## Server Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 4 cores | 8 cores |
| RAM | 16GB | 32GB |
| Storage | 50GB SSD | 200GB SSD |
| OS | Ubuntu 22.04+ | Ubuntu 24.04 |

---

## Step 1: Prepare The Server

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# Install Docker Compose
sudo apt install docker-compose-plugin
```

---

## Step 2: Clone The Repository

```bash
git clone https://github.com/your-org/damascus.git
cd damascus
```

---

## Step 3: Configure Environment

Create a production environment file:

```bash
cp .env.example .env.production
```

Edit `.env.production`:

```env
# Environment
DAMASCUS_ENV=production
DAMASCUS_SERVER_HOST=0.0.0.0
DAMASCUS_SERVER_PORT=8000

# Database (use strong passwords in production!)
DAMASCUS_DATABASE_URL=postgresql://damascus:STRONG_PASSWORD_HERE@postgres:5432/damascus

# Redis
DAMASCUS_REDIS_URL=redis://redis:6379

# Qdrant
DAMASCUS_QDRANT_URL=http://qdrant:6333

# NATS
DAMASCUS_NATS_URL=nats://nats:4222

# Storage
DAMASCUS_STORAGE_ENDPOINT=minio:9000
DAMASCUS_STORAGE_ACCESS_KEY=damascus
DAMASCUS_STORAGE_SECRET_KEY=STRONG_PASSWORD_HERE

# Security
DAMASCUS_SECURITY_AUDIT_ENABLED=true

# Model Providers (add the ones you use)
DAMASCUS_MODELS_OPENAI_API_KEY=sk-...
DAMASCUS_MODELS_ANTHROPIC_API_KEY=sk-ant-...
```

Important: Use strong, unique passwords for production.

---

## Step 4: Deploy With Docker Compose

```bash
docker compose -f docker-compose.production.yml --env-file .env.production up -d
```

The production Docker Compose file includes:

* All infrastructure services
* Backend application
* Frontend application (built for production)
* Nginx reverse proxy
* Automatic HTTPS (with Let's Encrypt)

---

## Step 5: Verify Deployment

```bash
# Check all services are running
docker compose -f docker-compose.production.yml ps

# Check backend health
curl http://localhost:8000/api/v1/health

# Check logs
docker compose -f docker-compose.production.yml logs -f backend
```

---

## Step 6: Run Database Migrations

```bash
docker compose -f docker-compose.production.yml exec backend python manage.py migrate
```

---

# HTTPS Setup

For production deployments, HTTPS is mandatory.

## Using Nginx With Let's Encrypt

The production Docker Compose file includes Nginx and automatic certificate management.

Configure your domain in `docker/nginx/nginx.conf`:

```nginx
server {
    listen 443 ssl;
    server_name your-domain.com;

    # SSL certificates managed by Certbot
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    location / {
        proxy_pass http://frontend:3000;
    }

    location /api/ {
        proxy_pass http://backend:8000;
    }
}
```

---

# Data Backup

## What To Back Up

| Data | Location | How Often |
|------|----------|-----------|
| PostgreSQL database | Docker volume | Daily |
| Qdrant vectors | Docker volume | Daily |
| MinIO objects | Docker volume | Daily |
| Configuration files | .env files | On change |

## Backup Script

```bash
#!/bin/bash
# backup.sh — Run daily via cron

BACKUP_DIR="/backups/damascus/$(date +%Y-%m-%d)"
mkdir -p "$BACKUP_DIR"

# PostgreSQL
docker compose exec -T postgres pg_dump -U damascus damascus \
  > "$BACKUP_DIR/postgres.sql"

# Qdrant snapshots
curl -X POST "http://localhost:6333/snapshots"

# MinIO
docker compose exec -T minio mc mirror /data "$BACKUP_DIR/minio/"

echo "Backup completed: $BACKUP_DIR"
```

Add to cron for daily backups:

```bash
crontab -e
# Add: 0 2 * * * /opt/damascus/backup.sh
```

---

## Restore From Backup

```bash
# Restore PostgreSQL
cat backup/postgres.sql | docker compose exec -T postgres psql -U damascus damascus

# Restore MinIO
docker compose exec -T minio mc mirror backup/minio/ /data/
```

---

# Upgrading Damascus

## Step 1: Read Release Notes

Always read the release notes before upgrading.

Check for:

* Breaking changes
* New required environment variables
* Database migration requirements

---

## Step 2: Back Up

Always back up before upgrading.

```bash
./backup.sh
```

---

## Step 3: Pull Latest Code

```bash
git pull origin main
```

---

## Step 4: Rebuild And Restart

```bash
docker compose -f docker-compose.production.yml build
docker compose -f docker-compose.production.yml up -d
```

---

## Step 5: Run Migrations

```bash
docker compose -f docker-compose.production.yml exec backend python manage.py migrate
```

---

## Step 6: Verify

```bash
curl http://localhost:8000/api/v1/health
```

---

# Health Checks

Damascus includes health check endpoints for monitoring.

## Backend Health

```
GET /api/v1/health
```

Response:

```json
{
  "status": "healthy",
  "services": {
    "database": "connected",
    "redis": "connected",
    "qdrant": "connected",
    "nats": "connected",
    "minio": "connected"
  },
  "version": "0.1.0",
  "uptime_seconds": 86400
}
```

---

## Docker Health Checks

All services in the Docker Compose file include health checks:

```yaml
healthcheck:
  test: ["CMD", "pg_isready", "-U", "damascus"]
  interval: 30s
  timeout: 10s
  retries: 3
```

---

# Troubleshooting

## Service Will Not Start

```bash
# Check logs
docker compose logs service-name

# Common fixes
docker compose restart service-name
docker compose down && docker compose up -d
```

---

## Database Connection Issues

```bash
# Check if PostgreSQL is running
docker compose ps postgres

# Check connection
docker compose exec postgres pg_isready -U damascus
```

---

## Out Of Memory

If services crash due to memory:

* Reduce number of workers: `DAMASCUS_SERVER_WORKERS=2`
* Use smaller local models
* Increase server RAM

---

## Disk Full

```bash
# Check disk usage
df -h

# Clean Docker
docker system prune -a
```

---

# Key Insight

Damascus deployment should be simple.

For most users, a single `docker compose up` command should be enough.

Complexity should live in the platform, not in the deployment process.

If deployment takes more than 30 minutes, something needs to be simplified.
