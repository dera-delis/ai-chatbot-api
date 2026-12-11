# 🚀 **AI Chatbot API**

[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-05998b?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-316192?logo=postgresql&logoColor=white)](https://neon.tech/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-red?logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel&logoColor=white)](https://ai-chatbot-api-taupe.vercel.app)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-blue?logo=githubactions&logoColor=white)](./.github/workflows/ci.yml)

Production FastAPI backend for the AI Chatbot application with JWT authentication, conversation persistence on **Neon PostgreSQL**, automated **GitHub Actions CI**, and continuous deployment on **Vercel**.

> ✅ **Tests on every push** · ▲ **Vercel Serverless FastAPI** · 🐘 **Neon PostgreSQL** · 🔐 **JWT Auth** · 📊 **Health checks**

**Live API Docs:**  
[![Open Docs](https://img.shields.io/badge/Open%20Docs-Live%20API-05998b?style=for-the-badge&logo=fastapi&logoColor=white)](https://ai-chatbot-api-taupe.vercel.app/docs)

---

## 📌 **Table of Contents**
- [🏗️ Architecture](#️-architecture)
- [🔎 Observability](#-observability)
- [🧪 CI Pipeline](#-ci-pipeline)
- [🚀 CD Pipeline (Vercel)](#-cd-pipeline-vercel)
- [🔐 Environment Variables](#-environment-variables)
- [🗄️ Database Migrations](#️-database-migrations)
- [📦 Docker (Local)](#-docker-local)
- [🧪 Local Testing](#-local-testing)
- [↩️ Rollback Strategy](#️-rollback-strategy)

---

## 🏗️ **Architecture**
Flow: **GitHub → GitHub Actions (CI) & Vercel (CD) → Neon PostgreSQL**

- **Pull Requests** → GitHub Actions runs `pytest` + Vercel creates an isolated **Preview** deployment
- **Push to `main`** → GitHub Actions runs `pytest` + Vercel deploys to **Production** (`https://ai-chatbot-api-taupe.vercel.app`)

```mermaid
graph TD
  Dev[Developer Push]
  GH[GitHub Repo]
  CI[GitHub Actions CI - pytest]
  VPR[Vercel Preview]
  VPROD[Vercel Production]
  DB[(Neon PostgreSQL)]

  Dev --> GH
  GH --> CI
  GH -->|PR| VPR
  GH -->|main| VPROD
  VPR --> DB
  VPROD --> DB
```

Key components:
- FastAPI backend under `app/`
- SQLAlchemy 2.0 + Alembic migrations under `alembic/`
- GitHub Actions CI workflow in `.github/workflows/ci.yml`
- Native FastAPI deployment on Vercel

---

## 🔎 **Observability**
- **Health check:** `GET /health` → `{"status": "ok"}`
- **API Docs:** `GET /docs` (Swagger UI)
- Structured stdout logging captured by Vercel runtime logs

---

## 🧪 **CI Pipeline**
Workflow: `.github/workflows/ci.yml`
- Runs on every push and pull request
- Sets up Python 3.11 and installs dependencies from `requirements.txt`
- Executes `pytest`
- Fails fast on any error

---

## 🚀 **CD Pipeline (Vercel)**
Vercel is connected directly to `dera-delis/ai-chatbot-api`:
- **Preview:** Automatic deployment for every pull request / branch push
- **Production:** Automatic deployment on push to `main` → [https://ai-chatbot-api-taupe.vercel.app](https://ai-chatbot-api-taupe.vercel.app)

---

## 🔐 **Environment Variables**
Configured in Vercel Project Settings (`production` and `preview`):
- `DATABASE_URL` — Neon PostgreSQL connection string (`postgresql+psycopg2://...`)
- `JWT_SECRET_KEY` — Secret key for signing JWT access tokens
- `JWT_ALGORITHM` — `HS256`
- `JWT_EXPIRE_MINUTES` — `30`
- `OPENAI_API_KEY` — OpenAI API key for chat completions
- `CORS_ORIGINS` *(optional)* — Comma-separated allowed origins

---

## 🗄️ **Database Migrations**
Run Alembic migrations against the configured `DATABASE_URL`:
```bash
alembic upgrade head
```

---

## 📦 **Docker (Local)**
A `Dockerfile` and `docker-compose.yml` are included for running the API and a local PostgreSQL instance with Docker:
```bash
docker compose up --build
```

---

## 🧪 **Local Testing**
```bash
pip install -r requirements.txt
pytest
```

---

## ↩️ **Rollback Strategy**
Vercel retains immutable deployments for every commit. Roll back instantly from the Vercel dashboard or via CLI (`vercel rollback`) to any prior production deployment.
