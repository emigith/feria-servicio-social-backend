# Social Service Fair Platform — Backend

A university team project supporting the administration of student social-service opportunities and fair registration workflows at Tecnológico de Monterrey.

## Overview

The backend is organised as a Python REST API using FastAPI. The project explores student authentication and the separation of API routes, business logic and data access. The current entry point registers health and student-authentication routers under `/api/v1`.

## Technology stack

- Python, FastAPI and Uvicorn
- Pydantic for data validation
- Passlib, bcrypt and python-jose for authentication-related functionality
- python-dotenv for environment configuration

## Repository structure

```text
app/
  main.py        # FastAPI application entry point
  api/           # API router and endpoints
  core/          # Shared application configuration and utilities
  repositories/  # Data-access layer
  schemas/       # Data schemas
  services/      # Application services
docs/            # Project documentation
requirements.txt # Python dependencies
```

## Local development

From the repository root, create and activate a Python virtual environment, then install the listed dependencies:

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

If the application starts successfully, interactive API documentation is available at `http://127.0.0.1:8000/docs`.

These commands are a suggested starting point, not a verified end-to-end deployment. The environment example is currently empty; additional configuration may be required for authentication and data access. Do not commit credentials or real student records.

## Project context

This repository represents academic team development rather than a production-ready service. It demonstrates API design, modular backend organisation and authentication-related development. See the repository history for individual contributions.
