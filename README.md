##TaskGrid — Distributed Job Scheduling System

A fault-tolerant background job scheduling system built with Java 17, Spring Boot 3, Redis, and PostgreSQL. TaskGrid coordinates job execution across worker nodes and explores reliability challenges such as duplicate execution, worker failures, retries, and concurrent state updates.
<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?logo=openjdk" alt="Java 17"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-3-brightgreen?logo=springboot" alt="Spring Boot 3"/>
  <img src="https://img.shields.io/badge/PostgreSQL-Database-336791?logo=postgresql" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Redis-Coordination-red?logo=redis" alt="Redis"/>
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker" alt="Docker"/>
</p>Overview
TaskGrid accepts background jobs through REST APIs, persists job state in PostgreSQL, and uses Redis for scheduling and distributed coordination. A leader scheduler dispatches eligible jobs to workers, while recovery mechanisms help handle unavailable workers and failed executions.
Architecture
```mermaid
flowchart TB
    Client["Client"] --> API["TaskGrid API<br/>Spring Boot"]
    API --> DB[("PostgreSQL<br/>Durable job state")]
    API --> Redis[("Redis<br/>Queue and coordination")]
    Redis --> Leader["Leader Scheduler"]
    Leader --> W1["Worker 1"]
    Leader --> W2["Worker 2"]
    Leader --> WN["Worker N"]
    W1 --> DB
    W2 --> DB
    WN --> DB
    W1 <--> Redis
    W2 <--> Redis
    WN <--> Redis
    API --> Metrics["Micrometer / Actuator"]
    Leader --> Metrics
    W1 --> Metrics
    Metrics --> Prom["Prometheus"] --> Grafana["Grafana"]
```
Key Features
Feature	Implementation
Distributed locking	Redis SET NX with TTL
Safe lock release	Atomic Lua ownership check
Stale-worker protection	Monotonic fencing tokens
Leader election	Redis TTL-based lease
Priority scheduling	Redis Sorted Sets
Worker failure detection	TTL-based heartbeats
Automatic recovery	Reclaiming orphaned jobs
Retry handling	Exponential backoff with jitter
Dead-letter handling	Persistent DLQ state and manual replay
Database concurrency	Hibernate optimistic locking (@Version)
Monitoring	Actuator, Micrometer, Prometheus, Grafana
Engineering Highlights
- Preventing duplicate execution: Workers acquire a job-level Redis lock before execution.
- Protecting lock ownership: A Lua script verifies the lock owner before releasing it.
- Handling stale workers: Fencing tokens help reject writes from workers holding outdated ownership tokens.
- Recovering from failures: Heartbeats and leader election support worker-failure detection and orphaned-job recovery.
- Avoiding retry storms: Exponential backoff with jitter spreads retry attempts over time.
- Reducing starvation: A wait-time bonus improves the scheduling score of jobs that have waited longer.
Job Lifecycle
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
Tech Stack
- Backend: Java 17, Spring Boot 3, Spring Data JPA, Hibernate
- Database: PostgreSQL, H2
- Coordination: Redis, Lua
- Testing: JUnit 5, Testcontainers
- Monitoring: Spring Boot Actuator, Micrometer, Prometheus, Grafana
- Deployment: Docker, Docker Compose
- API documentation: Swagger / OpenAPI
Testing & Observability
The project includes integration-testing support with JUnit 5 and Testcontainers, using PostgreSQL and Redis.

Recorded project test scenario:
- 10,000 jobs submitted
- 50 concurrent execution threads
- 0 duplicate executions observed in that scenario
Recorded latency observations from the project test environment:
Metric	Observed
p50 dispatch latency	~12 ms
p95 dispatch latency	~85 ms
p99 latency	~280 ms
These are environment-dependent project observations, not universal performance guarantees. Re-run the tests to reproduce them in your environment.

Example metrics include queue depth, completed/failed/retried jobs, dead-lettered jobs, active workers, and dispatch latency.
API Reference
Method	Endpoint	Description
POST	/api/jobs	Submit a job
GET	/api/jobs	List jobs
GET	/api/jobs/{jobId}	Get job details and status
POST	/api/jobs/{jobId}/retry	Replay a dead-lettered job
GET	/api/jobs/{jobId}/events	Get execution history
GET	/api/dashboard	Get scheduler and worker metrics
Getting Started
Prerequisites
- Java 17+
- Maven 3.8+
- Docker and Docker Compose
Run locally
git clone https://github.com/kunal7216/TaskGrid--Distributed-Job-Scheduling-System.git
cd TaskGrid--Distributed-Job-Scheduling-System
docker compose up --build
Alternatively, run with Maven:
mvn clean spring-boot:run
Local endpoints
Service	URL
API	http://localhost:8080
Swagger UI	http://localhost:8080/swagger-ui.html
Actuator metrics	http://localhost:8080/actuator/metrics
H2 Console	http://localhost:8080/h2-console
Endpoint availability depends on the active application profile and configuration.
Future Scope
- Kafka-backed event processing
- Dependency-aware workflows using DAGs
- Cloud-based worker auto-scaling
- Distributed tracing with OpenTelemetry
Author
Kunal Kumar · GitHub · TaskGrid Repository
<p align="center"><strong>TaskGrid — Reliable scheduling through coordination, recovery, and fault tolerance.</strong></p>
