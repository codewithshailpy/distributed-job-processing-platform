# Distributed Job Processing Platform

A scalable distributed job execution platform built using FastAPI, Redis, MySQL, and async Python.  
This platform is designed to handle high-volume background jobs with reliability, retry mechanisms, worker monitoring, and priority-based execution.

---

## Features

### User APIs
- Create Job
- Get Job Status
- Cancel Job
- Retry Failed Job
- Fetch Job History
- Priority-Based Job Queues

### Worker Engine
- Async Queue Polling
- Retry with Exponential Backoff
- Job Timeout Handling
- Dead Letter Queue (DLQ)
- Worker Heartbeats & Health Checks
- Concurrent Job Processing

### Admin APIs
- Queue Depth Monitoring
- Failed Job Tracking
- Worker Metrics
- Live Dashboard APIs
- System Health Monitoring

---

## Tech Stack

- FastAPI
- MySQL
- Redis
- SQLAlchemy (Async)
- AsyncIO
- Alembic
- Pydantic
- Uvicorn

---

## System Architecture

```text
Client Request
      ↓
 FastAPI API Server
      ↓
   Redis Queue
      ↓
 Async Workers
      ↓
     MySQL
```

---

## Project Structure

```text
distributed-job-processing-platform/
│
├── app/
│   ├── api/
│   ├── core/
│   ├── db/
│   ├── models/
│   ├── schemas/
│   ├── services/
│   ├── workers/
│   └── utils/
│
├── alembic/
├── tests/
├── requirements/
├── .env
├── alembic.ini
├── main.py
└── README.md
```

---

## Core Concepts Implemented

- Distributed Task Processing
- Async Background Workers
- Queue Management
- Idempotent Job Execution
- Retry Strategies
- Failure Recovery
- Dead Letter Queue Handling
- Worker Coordination
- Rate Limiting
- Scalable System Design

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/distributed-job-processing-platform.git
cd distributed-job-processing-platform
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file:

```env
MYSQL_URL=mysql+aiomysql://root:password@localhost/job_platform
REDIS_URL=redis://localhost:6379
SECRET_KEY=your_secret_key
```

---

## Database Migration

```bash
alembic upgrade head
```

---

## Run API Server

```bash
uvicorn main:app --reload
```

---

## Run Worker

```bash
python -m app.workers.worker
```

---

## API Endpoints

### Job APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/jobs` | Create a new job |
| GET | `/jobs/{id}` | Get job status |
| DELETE | `/jobs/{id}` | Cancel job |
| POST | `/jobs/{id}/retry` | Retry failed job |
| GET | `/jobs/history` | Fetch job history |

### Admin APIs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/queue-depth` | Queue statistics |
| GET | `/admin/failed-jobs` | Failed jobs list |
| GET | `/admin/workers` | Worker metrics |

---

## Future Enhancements

- WebSocket Live Monitoring
- Distributed Worker Scaling
- Kubernetes Deployment
- Prometheus + Grafana Monitoring
- Job Scheduling (Cron Jobs)
- Multi-Queue Routing
- Authentication & RBAC
- Rate Limiting Middleware

---

## Why This Project?

This project demonstrates experience with:

- FastAPI Backend Development
- Async Python Programming
- Distributed Systems Concepts
- Queue-Based Architectures
- Retry & Failure Handling
- MySQL Optimization
- Scalable Backend Design
- Production-Ready API Development

---

## License

MIT License

---

## Author

Shailendra Sharma

```