# TaskGrid — Distributed Job Scheduling System

\<p align="center">   \<strong>A fault-tolerant distributed background job scheduling system built with Java, Spring Boot, Redis, and PostgreSQL.\</strong> \</p>

\<p align="center">   TaskGrid coordinates job execution across distributed worker nodes, providing reliable scheduling, concurrency control, automatic recovery, and observability. \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Java-17-orange?logo=openjdk](https://img.shields.io/badge/Java-17-orange?logo=openjdk)" alt="Java 17"/>   \<img src="[https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot](https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot)" alt="Spring Boot 3"/>   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-336791?logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-336791?logo=postgresql)" alt="PostgreSQL"/>   \<img src="[https://img.shields.io/badge/Redis-Coordination-red?logo=redis](https://img.shields.io/badge/Redis-Coordination-red?logo=redis)" alt="Redis"/>   \<img src="[https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker)" alt="Docker"/>   \<img src="[https://img.shields.io/badge/Tests-JUnit%205-green?logo=junit5](https://img.shields.io/badge/Tests-JUnit%205-green?logo=junit5)" alt="JUnit 5"/> \</p>

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Core Features](#core-features)
- [Distributed Systems Engineering](#distributed-systems-engineering)
- [Job Lifecycle](#job-lifecycle)
- [Technology Stack](#technology-stack)
- [Testing and Performance](#testing-and-performance)
- [Observability and Monitoring](#observability-and-monitoring)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Overview

TaskGrid is a distributed job scheduling platform designed to manage and execute background tasks across multiple worker nodes.

The system accepts job submissions through REST APIs, persists job metadata and execution state in PostgreSQL, and leverages Redis for scheduling, distributed locking, and coordination.

A leader scheduler identifies eligible jobs and dispatches them to available workers. Workers execute assigned jobs while coordination and recovery mechanisms help handle concurrent execution, worker failures, stale ownership, and unsuccessful job attempts.

The project focuses on addressing important distributed systems challenges:

- Preventing duplicate job execution.
- Coordinating multiple workers concurrently.
- Managing worker failures and abandoned jobs.
- Maintaining consistent job state across distributed components.
- Implementing retry strategies without creating retry storms.
- Supporting reliable scheduling through leader election and distributed coordination.

## System Architecture

TaskGrid follows a distributed worker architecture with centralized scheduling coordination and durable job-state persistence.

```mermaid
flowchart TB
    Client["Client Applications"]

    API["TaskGrid REST API<br/>Spring Boot"]

    DB[("PostgreSQL<br/>Durable Job State")]
    Redis[("Redis<br/>Queue & Coordination")]

    Leader["Leader Scheduler"]

    W1["Worker Node 1"]
    W2["Worker Node 2"]
    WN["Worker Node N"]

    Metrics["Micrometer / Spring Actuator"]
    Prom["Prometheus"]
    Grafana["Grafana Dashboard"]

    Client --> API

    API --> DB
    API --> Redis

    Redis --> Leader

    Leader --> W1
    Leader --> W2
    Leader --> WN

    W1 <--> Redis
    W2 <--> Redis
    WN <--> Redis

    W1 --> DB
    W2 --> DB
    WN --> DB

    API --> Metrics
    Leader --> Metrics
    W1 --> Metrics
    W2 --> Metrics
    WN --> Metrics

    Metrics --> Prom
    Prom --> Grafana
```

### Architecture Components

| Component        | Responsibility                                                  |
| ---------------- | --------------------------------------------------------------- |
| REST API         | Accepts job submissions and exposes job management endpoints.   |
| PostgreSQL       | Maintains durable job metadata, execution state, and history.   |
| Redis            | Handles scheduling queues, distributed locks, and coordination. |
| Leader Scheduler | Coordinates job dispatching and recovery operations.            |
| Worker Nodes     | Execute jobs concurrently across the distributed system.        |
| Prometheus       | Collects application and scheduler metrics.                     |
| Grafana          | Provides monitoring and visualization dashboards.               |

## Core Features

| Feature                    | Description                                                                |
| -------------------------- | -------------------------------------------------------------------------- |
| Distributed Job Scheduling | Schedules and dispatches jobs across multiple worker nodes.                |
| Distributed Locking        | Redis-based locks using `SET NX` with TTL.                                 |
| Leader Election            | TTL-based Redis lease for scheduler coordination.                          |
| Priority Scheduling        | Redis Sorted Sets for priority-based job selection.                        |
| Worker Heartbeats          | TTL-based heartbeats for worker availability tracking.                     |
| Automatic Recovery         | Reclaims orphaned jobs following worker failures.                          |
| Retry Mechanism            | Exponential backoff with jitter.                                           |
| Dead Letter Queue          | Persistent handling of jobs that exhaust retry attempts.                   |
| Manual Job Replay          | Allows dead-lettered jobs to be resubmitted.                               |
| Concurrency Control        | Hibernate optimistic locking using `@Version`.                             |
| Stale Worker Protection    | Monotonic fencing tokens to reject outdated ownership operations.          |
| Monitoring                 | Application metrics through Actuator, Micrometer, Prometheus, and Grafana. |

## Distributed Systems Engineering

TaskGrid explores several engineering challenges commonly encountered in distributed systems.

### 1. Distributed Locking and Concurrency Control

Workers acquire job-level Redis locks before executing tasks.

- Uses Redis `SET NX` with expiration.
- Prevents concurrent workers from acquiring the same active lock.
- Uses atomic Lua scripts to verify lock ownership before releasing locks.
- Helps reduce duplicate execution caused by concurrent scheduling attempts.

### 2. Fencing Tokens and Stale Worker Protection

Distributed locks alone cannot guarantee that an expired lock holder will stop performing operations.

TaskGrid uses monotonic fencing tokens to distinguish between successive ownership attempts.

Operations associated with outdated ownership tokens can be rejected, helping protect against stale workers modifying job state.

### 3. Leader Election

A Redis TTL-based lease coordinates scheduler leadership.

This helps ensure that scheduler coordination is handled by the current lease holder while allowing leadership to be re-established when a lease expires.

### 4. Worker Failure Detection and Recovery

Workers periodically publish heartbeats to indicate availability.

When a worker becomes unavailable:

- Its heartbeat eventually expires.
- The recovery mechanism identifies potentially abandoned jobs.
- Eligible jobs are reclaimed for subsequent processing.
- Job execution can resume through the scheduling mechanism.

### 5. Retry Handling and Dead Letter Queue

Failed executions are handled using an exponential backoff strategy with jitter.

This approach spreads retry attempts over time and helps reduce synchronized retry spikes.

Jobs that exceed their configured retry limit are moved into a persistent Dead Letter Queue (DLQ), where they can be inspected and manually replayed.

### 6. Priority Scheduling and Starvation Prevention

TaskGrid uses Redis Sorted Sets to support priority-based scheduling.

A wait-time bonus improves the scheduling score of jobs that have remained in the queue for longer, helping reduce starvation of lower-priority jobs.

### 7. Database Concurrency

Hibernate optimistic locking with `@Version` helps detect conflicting updates to job records.

This provides an additional consistency mechanism when multiple distributed components attempt to update job state concurrently.

---

## Job Lifecycle

Jobs progress through a defined state machine from submission to successful completion or failure handling.

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED

    SCHEDULED --> QUEUED
    QUEUED --> RUNNING

    RUNNING --> COMPLETED
    RUNNING --> FAILED

    FAILED --> RETRY_PENDING: Retries available
    RETRY_PENDING --> QUEUED

    FAILED --> DEAD_LETTER: Retry limit reached

    DEAD_LETTER --> QUEUED: Manual replay
```

### Job States

| State         | Description                                                 |
| ------------- | ----------------------------------------------------------- |
| SCHEDULED     | Job has been submitted and scheduled.                       |
| QUEUED        | Job is waiting for worker execution.                        |
| RUNNING       | A worker is currently processing the job.                   |
| COMPLETED     | Job execution completed successfully.                       |
| FAILED        | Job execution failed.                                       |
| RETRY_PENDING | Job is waiting for its next retry attempt.                  |
| DEAD_LETTER   | Job exhausted its retry attempts and requires intervention. |

---

## Technology Stack

| Category               | Technologies                     |
| ---------------------- | -------------------------------- |
| Language               | Java 17                          |
| Backend Framework      | Spring Boot 3                    |
| Persistence            | Spring Data JPA, Hibernate       |
| Primary Database       | PostgreSQL                       |
| In-memory Coordination | Redis                            |
| Scripting              | Redis Lua                        |
| Testing                | JUnit 5, Testcontainers          |
| Monitoring             | Spring Boot Actuator, Micrometer |
| Metrics Collection     | Prometheus                       |
| Visualization          | Grafana                          |
| Containerization       | Docker, Docker Compose           |
| API Documentation      | Swagger / OpenAPI                |
| Development Database   | H2                               |

---

## Testing and Performance

TaskGrid includes integration-testing support using JUnit 5 and Testcontainers, with PostgreSQL and Redis dependencies.

### Recorded Test Scenario

| Parameter                     | Observed Value |
| ----------------------------- | -------------: |
| Jobs Submitted                |         10,000 |
| Concurrent Execution Threads  |             50 |
| Duplicate Executions Observed |              0 |

### Recorded Latency Observations

| Metric               | Observed Latency |
| -------------------- | ---------------: |
| p50 Dispatch Latency |          \~12 ms |
| p95 Dispatch Latency |          \~85 ms |
| p99 Latency          |         \~280 ms |

**Note:** These figures represent observations from the project's test environment. They are not universal performance guarantees and may vary depending on hardware, infrastructure, configuration, and workload.

Re-run the integration tests to validate these results in your own environment.

---

## Observability and Monitoring

TaskGrid integrates application monitoring to provide visibility into scheduler activity, worker health, and job execution.

### Monitored Metrics

- Queue depth and pending jobs.
- Successfully completed jobs.
- Failed and retried jobs.
- Dead-lettered jobs.
- Active worker count.
- Job dispatch latency.
- Scheduler and worker activity.

### Monitoring Stack

- **Spring Boot Actuator:** Application health and operational endpoints.
- **Micrometer:** Application metrics instrumentation.
- **Prometheus:** Metrics collection and storage.
- **Grafana:** Monitoring dashboards and visualization.

---

## API Reference

TaskGrid exposes REST endpoints for job submission, execution tracking, recovery, and monitoring.

| Method | Endpoint                   | Description                              |
| ------ | -------------------------- | ---------------------------------------- |
| `POST` | `/api/jobs`                | Submit a new background job.             |
| `GET`  | `/api/jobs`                | Retrieve the list of jobs.               |
| `GET`  | `/api/jobs/{jobId}`        | Retrieve job details and current status. |
| `POST` | `/api/jobs/{jobId}/retry`  | Replay a dead-lettered job.              |
| `GET`  | `/api/jobs/{jobId}/events` | Retrieve job execution history.          |
| `GET`  | `/api/dashboard`           | Retrieve scheduler and worker metrics.   |

### API Documentation

Swagger UI provides interactive API documentation:

`http://localhost:8080/swagger-ui.html`

---

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Java 17 or later
- Maven 3.8+
- Docker
- Docker Compose

### 1. Clone the Repository

```bash
git clone https://github.com/kunal7216/TaskGrid--Distributed-Job-Scheduling-System.git
```

### 2. Navigate to the Project

```bash
cd TaskGrid--Distributed-Job-Scheduling-System
```

### 3. Start the Application

Using Docker Compose:

```bash
docker compose up --build
```

This starts the containerized application and its configured dependencies.

### Alternative: Run Using Maven

```bash
mvn clean spring-boot:run
```

Ensure the required infrastructure services and application configuration are available before starting through Maven.

### Local Service Endpoints

| Service          | URL                                                                              |
| ---------------- | -------------------------------------------------------------------------------- |
| TaskGrid API     | [http://localhost:8080](http://localhost:8080)                                   |
| Swagger UI       | [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)   |
| Actuator Metrics | [http://localhost:8080/actuator/metrics](http://localhost:8080/actuator/metrics) |
| H2 Console       | [http://localhost:8080/h2-console](http://localhost:8080/h2-console)             |

*Endpoint availability depends on the active application profile and configuration.*

---

## Future Enhancements

Potential areas for extending TaskGrid include:

- **Event-Driven Architecture:** Integrate Apache Kafka for asynchronous event processing.
- **Workflow Orchestration:** Introduce dependency-aware job execution using Directed Acyclic Graphs (DAGs).
- **Dynamic Worker Scaling:** Implement cloud-based worker auto-scaling based on queue depth and workload.
- **Distributed Tracing:** Integrate OpenTelemetry for end-to-end request and execution tracing.
- **Advanced Scheduling:** Explore more sophisticated scheduling and workload distribution strategies.

---

## Author

**Kunal Kumar**

- GitHub: [@kunal7216](https://github.com/kunal7216)
- Project Repository: [TaskGrid — Distributed Job Scheduling System](https://github.com/kunal7216/TaskGrid--Distributed-Job-Scheduling-System)

---

\<p align="center">
&#x20; \<strong>TaskGrid\</strong>
&#x20; \<br/>
&#x20; Engineering reliable background execution through distributed coordination, concurrency control, and fault recovery.
\</p>
