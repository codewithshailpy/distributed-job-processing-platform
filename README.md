# Distributed Job Processing Platform

A scalable distributed job execution platform built with FastAPI, Redis, PostgreSQL, and async Python.

## Features

### User APIs
- Create Job
- Get Job Status
- Cancel Job
- Retry Failed Job
- Job History
- Priority Queues

### Worker Engine
- Queue Polling
- Retry with Exponential Backoff
- Timeout Handling
- Dead Letter Queue
- Heartbeats

### Admin APIs
- Queue Depth
- Failed Jobs
- Worker Metrics
- Live Dashboard APIs

## Tech Stack

- FastAPI
- PostgreSQL
- Redis
- SQLAlchemy
- AsyncIO
- Docker
- Alembic

## Architecture

API Server → Redis Queue → Workers → PostgreSQL

## Run Project

```bash
docker-compose up --build
```

## Future Scope

- Kubernetes Deployment
- Rate Limiting
- Multi Region Workers
- Grafana Monitoring