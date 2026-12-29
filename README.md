### TaskGrid --Fault-Tolerant Distributed Job Scheduling & Background Processing

<p align="center">
  <strong>Build. Schedule. Execute. Recover.</strong><br/>
  A distributed job scheduler focused on reliable execution, coordination, and failure recovery.
</p><p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?logo=openjdk" alt="Java 17"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=springboot" alt="Spring Boot 3"/>
  <img src="https://img.shields.io/badge/PostgreSQL-database-336791?logo=postgresql" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Redis-coordination-red?logo=redis" alt="Redis"/>
  <img src="https://img.shields.io/badge/Docker-containerized-2496ED?logo=docker" alt="Docker"/>
  <img src="https://img.shields.io/badge/License-See%20Repository-lightgrey" alt="License"/>
</p><p align="center">
  <a href="#overview">Overview</a> •
  <a href="#capabilities">Capabilities</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#reliability-and-coordination">Reliability</a> •
  <a href="#testing-and-observability">Testing & Observability</a> •
  <a href="#api-reference">API</a> •
  <a href="#getting-started">Getting Started</a>
</p>Overview
TaskGrid is a distributed job scheduling and background-processing system built with Java 17 and Spring Boot 3. It is designed to execute asynchronous workloads across multiple worker nodes while addressing the coordination and recovery problems that arise in distributed environments.

When multiple application instances process work concurrently, a scheduler must account for problems such as:
- Duplicate execution attempts
- Worker crashes and missed heartbeats
- Stale or zombie workers
- Scheduler leadership changes
- Retry storms and repeated failures
- Starvation of low-priority jobs
- Orphaned in-flight tasks
- Concurrent updates to persistent state
TaskGrid uses Redis for high-frequency coordination and PostgreSQL for durable application state. Its design combines distributed locks, fencing tokens, leader leases, worker heartbeats, retry policies, and persistent execution history.

The project explores distributed-systems concepts commonly found in workflow engines and background-job platforms.
Capabilities
Area	Implementation
Distributed mutex	Redis SET NX with TTL
Safe lock release	Atomic Lua ownership validation
Stale-worker protection	Monotonic fencing tokens
Leader election	Redis TTL-based leader lease
Priority scheduling	Redis Sorted Sets (ZSET)
Starvation prevention	Dynamic wait-time priority bonus
Retry handling	Exponential backoff with jitter
Dead-letter handling	Persistent DEAD_LETTER state and manual replay
Worker monitoring	TTL-based heartbeat detection
Task recovery	Reclamation of orphaned in-flight tasks
Concurrency control	Redis pessimistic locking and JPA optimistic locking
Execution history	Append-only execution audit trail
Observability	Micrometer, Spring Boot Actuator, Prometheus, and Grafana
Integration testing	JUnit 5 and Testcontainers
Local deployment	Docker and Docker Compose
API documentation	Swagger / OpenAPI
Architecture
High-level architecture
```mermaid
flowchart TB
    Client["Clients / Webhooks / Dashboard"]
    API["TaskGrid API Service<br/>(Spring Boot)"]
    DB[("PostgreSQL<br/>Durable State")]
    Redis[("Redis<br/>Coordination")]
    Leader["Leader Scheduler"]
    W1["Worker Node 1"]
    W2["Worker Node 2"]
    WN["Worker Node N"]
    Metrics["Micrometer / Actuator"]
    Prom["Prometheus"]
    Grafana["Grafana"]

    Client -->|"Submit job"| API
    API -->|"Persist job state"| DB
    API -->|"Queue and coordination data"| Redis
    Redis --> Leader

    Leader -->|"Dispatch"| W1
    Leader -->|"Dispatch"| W2
    Leader -->|"Dispatch"| WN

    W1 <-->|"Locks and heartbeats"| Redis
    W2 <-->|"Locks and heartbeats"| Redis
    WN <-->|"Locks and heartbeats"| Redis

    W1 -->|"Execution state"| DB
    W2 -->|"Execution state"| DB
    WN -->|"Execution state"| DB

    API --> Metrics
    Leader --> Metrics
    W1 --> Metrics
    W2 --> Metrics
    WN --> Metrics
    Metrics --> Prom --> Grafana
```
Execution flow
1. A client submits a job through the REST API.
2. The API persists the job definition and its scheduling metadata in PostgreSQL.
3. Redis stores coordination data used by the scheduler and workers.
4. The active leader evaluates eligible jobs and dispatches work to worker nodes.
5. A worker acquires the job's distributed lock before execution.
6. The worker records execution state and outcome in PostgreSQL.
7. Failed jobs follow the configured retry policy; jobs that exhaust their retries enter the dead-letter state.
8. Worker heartbeats and application metrics support failure detection and operational visibility.
Data responsibilities
PostgreSQL — durable source of application state

The database stores job definitions and execution records, including:
- Job definition, current state, priority, and scheduling metadata
- Retry configuration and fencing-token information
- Execution attempt number, start and end times, duration, and result
- Error details and stack traces
- Job dependency relationships
Redis — distributed coordination

Redis is used for high-frequency coordination data, including:
scheduler:leader
  └── Leader lease

job:{id}:lock
  └── Worker mutex

fencing:token:job:{id}
  └── Monotonically increasing fencing token

priority:queue
  └── Sorted-set scheduling queue

heartbeat:{workerId}
  └── Worker liveness key with TTL
Reliability and Coordination
TaskGrid uses multiple mechanisms because no single distributed-systems primitive addresses every failure mode.
1. Distributed locking
Before executing a job, a worker attempts to acquire a job-level Redis lock:
SET job:{jobId}:lock {workerId} NX PX 30000
- NX allows the lock to be created only when it does not already exist.
- PX 30000 sets a 30-second lease.
- The TTL allows the lock to expire if the owning worker crashes or stops renewing it.
The lock provides exclusive ownership during the lease. It is not, by itself, a guarantee of exactly-once side effects; job handlers still need suitable idempotency where external effects are involved.
2. Atomic lock release
A worker must not delete a lock that has since been acquired by another worker. TaskGrid uses a Lua script to compare the stored owner with the requesting worker before deleting the key:
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
The comparison and deletion execute atomically in Redis. This prevents a delayed worker from deleting a newer worker's lock.
3. Fencing tokens
A TTL-based lock cannot prevent a paused worker from resuming after its lease has expired. For example:
Worker A                         Worker B
   |                                |
   | Acquires lock                  |
   | Token: 41                      |
   | Pauses / loses connectivity    |
   |                                | Acquires new lock
   | Lock expires                   | Token: 42
   |                                | Executes job
   | Resumes with stale token 41    |
   |                                |
   └──────── stale write rejected ──┘
TaskGrid obtains monotonically increasing tokens using:
INCR fencing:token:job:{jobId}
A newer owner receives a higher token. Persistent updates are guarded by the token so an older worker cannot overwrite state written by a newer owner. The project uses a conditional update pattern:
UPDATE jobs
SET status = 'COMPLETED',
    updated_at = NOW()
WHERE id = :jobId
  AND fencing_token <= :myToken;
The database-side condition is important: fencing is effective only when the protected resource validates the token as part of the write.
4. Leader election
Only one scheduler instance should perform global scheduling responsibilities at a time. TaskGrid uses a Redis key named scheduler:leader with an expiration to represent the active leader lease.

The leader is responsible for:
- Detecting workers whose heartbeats have expired
- Reclaiming orphaned tasks
- Evaluating overdue scheduled jobs
- Publishing eligible priority tasks
- Performing catch-up dispatching
If the active scheduler becomes unavailable and its lease expires, another scheduler can acquire leadership.
5. Priority scheduling and starvation prevention
TaskGrid uses Redis Sorted Sets (ZSET) to order jobs by scheduling score. Lower scores are consumed first with ZPOPMIN.

A purely priority-based queue can indefinitely delay lower-priority jobs. TaskGrid therefore incorporates a wait-time bonus:
Effective Priority = Base Priority - Wait-Time Bonus
As a job waits longer, its effective score improves, increasing its chance of being selected.
6. Retry policy and exponential backoff
Failed jobs are not retried immediately. TaskGrid uses exponential backoff with random jitter:
Delay = BaseDelay × 2^attempt ± RandomJitter
Illustrative retry progression:
Attempt	Backoff delay
1	1 second
2	2 seconds
3	4 seconds
4	8 seconds
5	16 seconds
Jitter helps prevent many failed jobs from retrying at the same moment and creating a thundering-herd effect against a downstream dependency.
7. Dead-letter queue
When a job exhausts its configured retry limit, it transitions to DEAD_LETTER. The stored execution information includes:
- Attempt count
- Failure reason and stack trace
- Timestamps
- Worker information
- Execution history
Dead-lettered jobs can be manually replayed through the REST API.
8. Worker heartbeats and task recovery
Workers periodically publish heartbeat keys:
heartbeat:{workerId}
The documented example configuration uses a 10-second heartbeat interval and a 30-second TTL. If a worker stops renewing its heartbeat, the scheduler can identify it as potentially unavailable and reclaim its orphaned tasks.
```mermaid
flowchart TD
    A["Worker executes jobs"] --> B["Publish heartbeat"]
    B --> C{"Heartbeat renewed?"}
    C -->|Yes| B
    C -->|No| D["Heartbeat TTL expires"]
    D --> E["Leader detects unavailable worker"]
    E --> F["Identify orphaned in-flight tasks"]
    F --> G["Reclaim and requeue eligible tasks"]
```
The TTL allows some tolerance for temporary JVM pauses and transient scheduling delays.
9. Dual-layer concurrency control
TaskGrid combines two complementary mechanisms:

Redis pessimistic lock
- Controls worker ownership before execution.
- Reduces the chance of multiple workers executing the same job concurrently.
Hibernate optimistic locking

Persistent entities use a version field:
@Version
private Long version;
Optimistic locking detects conflicting database updates. Together, the mechanisms address execution ownership and concurrent persistent-state modification at different layers.
Job Lifecycle
```mermaid
stateDiagram-v2
    [*] --> SCHEDULED
    SCHEDULED --> QUEUED
    QUEUED --> RUNNING
    RUNNING --> COMPLETED
    RUNNING --> FAILED
    FAILED --> RETRY_PENDING: retries < maxRetries
    RETRY_PENDING --> QUEUED
    FAILED --> DEAD_LETTER: retries >= maxRetries
    DEAD_LETTER --> QUEUED: Manual replay
```
State	Meaning
SCHEDULED	Job has been accepted and is waiting for its schedule
QUEUED	Job is ready for dispatch
RUNNING	A worker is executing the job
COMPLETED	Execution completed successfully
FAILED	The current execution attempt failed
RETRY_PENDING	Job is waiting for its next retry window
DEAD_LETTER	Maximum retry count has been reached
Architectural Trade-offs
Consistency and availability
TaskGrid prioritizes consistency for critical coordination operations. During certain Redis coordination failures or network partitions, dispatching can temporarily pause rather than proceed when worker ownership cannot be trusted.

The objective is to avoid conflicting execution of non-idempotent workloads when distributed coordination is unavailable. This is a design choice with an availability trade-off, not a claim that the system provides universal exactly-once execution.
Redis Sentinel vs. Redis Cluster
TaskGrid uses Redis Sentinel for primary-replica monitoring and failover. This keeps the coordination model straightforward for operations involving:
- Distributed locks and leader leases
- Global sorted-set queues
- Lua scripts
- Multi-key coordination
Redis Cluster can offer greater horizontal scalability, but its key-slot model introduces additional considerations for multi-key operations and scripts.
Leader dispatcher vs. distributed polling
With distributed polling, every worker may repeatedly query the database for eligible jobs. As the worker count grows, frequent polling can increase database I/O and row-lock pressure.

TaskGrid instead uses a leader dispatcher for global scheduling decisions, allowing worker nodes to focus primarily on job execution.
Testing and Observability
Testing
The project includes integration-testing support using:
- JUnit 5
- Testcontainers
- PostgreSQL
- Redis
- CountDownLatch
- java.time.Clock
Recorded concurrency test scenario

The README's recorded test scenario seeds 10,000 jobs and uses 50 concurrent execution threads.
Test input / result	Recorded value
Jobs submitted	10,000
Concurrent threads	50
Duplicate executions	0
These figures describe the project's recorded test scenario. Re-run the test in the environment being evaluated before treating them as a reproducible benchmark.

Deterministic time testing

TaskGrid abstracts time through java.time.Clock, allowing tests to simulate retry delays, backoff intervals, scheduling windows, and TTL-related scenarios without waiting for real-world time to pass.
Metrics and monitoring
The application exposes metrics through the following pipeline:
```mermaid
flowchart LR
    App["API, Scheduler and Workers"]
    Actuator["Spring Boot Actuator"]
    Micrometer["Micrometer"]
    Prometheus["Prometheus"]
    Grafana["Grafana"]

    App --> Actuator --> Micrometer --> Prometheus --> Grafana
```
Example application metrics:
taskgrid.queue.depth
taskgrid.jobs.completed
taskgrid.jobs.failed
taskgrid.jobs.retried
taskgrid.jobs.dead_lettered
taskgrid.worker.active
taskgrid.dispatch.latency
Recorded latency observations
Metric	Recorded value
Dispatch latency p50	~12 ms
Dispatch latency p95	~85 ms
Latency p99	~280 ms
These are project test-environment observations, not universal performance guarantees. Results depend on hardware, deployment topology, workload, and test methodology.
Technology Stack
Layer	Technology	Responsibility
Language	Java 17	Application development
Framework	Spring Boot 3	Application framework
Persistence	Spring Data JPA / Hibernate	ORM and optimistic locking
Database	PostgreSQL	Durable job and execution state
Development database	H2	Local / in-memory testing
Coordination	Redis	Locks, queues, heartbeats, leader election
Redis scripting	Lua	Atomic lock operations
Testing	JUnit 5	Unit and integration tests
Integration testing	Testcontainers	PostgreSQL and Redis test containers
API documentation	Swagger / OpenAPI	Interactive API documentation
Metrics	Micrometer	Application metrics
Health and metrics	Spring Boot Actuator	Health and metrics endpoints
Monitoring	Prometheus and Grafana	Metrics collection and dashboards
Containerization	Docker	Application packaging
Local orchestration	Docker Compose	Multi-container local environment
API Reference
Method	Endpoint	Description
POST	/api/jobs	Submit a background job
GET	/api/jobs	Retrieve paginated jobs
GET	/api/jobs/{jobId}	Retrieve job status and metadata
POST	/api/jobs/{jobId}/retry	Replay a dead-lettered job
GET	/api/jobs/{jobId}/events	Retrieve execution history
GET	/api/dashboard	Retrieve scheduler and worker metrics
Submit a job
curl -X POST http://localhost:8080/api/jobs \
  -H "Content-Type: application/json" \
  -d '{
    "jobType": "PAYMENT",
    "payload": "invoice_id=98721&amount=5000",
    "priority": "CRITICAL",
    "maxRetries": 3
  }'
Replay a dead-lettered job
curl -X POST http://localhost:8080/api/jobs/1/retry
Getting Started
Prerequisites
Install the following tools:
- Java 17 or later
- Maven 3.8 or later
- Docker
- Docker Compose
1. Clone the repository
git clone https://github.com/kunal7216/TaskGrid--Distributed-Job-Scheduling-System.git
cd TaskGrid--Distributed-Job-Scheduling-System
2. Start with Docker Compose
docker compose up --build
This starts the application and supporting infrastructure defined in the project's Docker Compose configuration.
3. Run with Spring Boot
Alternatively, run the application through Maven:
mvn clean spring-boot:run
Use the configuration appropriate to your local environment for PostgreSQL and Redis.
Local endpoints
Service	URL
TaskGrid API	http://localhost:8080
Swagger UI	http://localhost:8080/swagger-ui.html
H2 Console	http://localhost:8080/h2-console
Actuator metrics	http://localhost:8080/actuator/metrics
H2 JDBC URL
jdbc:h2:mem:jobschedulerdb
Endpoint availability depends on the active application profile and configuration.

Project Structure
The repository is organized as a Maven / Spring Boot application. The following is a high-level view; expand the package paths to match the current source tree when navigating the repository.
TaskGrid/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   │       └── application.yml
│   └── test/
├── docker/
├── docker-compose.yml
├── pom.xml
├── README.md
└── .gitignore
Scalability Roadmap
The following items are potential future extensions, not descriptions of the current implementation.
Kafka-backed event streams
Replace the simulated event loop with Kafka-backed event streams and dedicated consumer groups.
```mermaid
flowchart LR
    TaskGrid["TaskGrid"]
    Topics[("Kafka Topics")]
    A["Consumer Group A"]
    B["Consumer Group B"]
    C["Consumer Group C"]

    TaskGrid --> Topics
    Topics --> A
    Topics --> B
    Topics --> C
```
Dynamic DAG execution
Add native workflow dependencies with:
- DAG validation
- Cycle detection
- Topological sorting
- Dependency-aware execution
Cloud worker auto-scaling
Use operational metrics such as taskgrid.queue.depth with cloud monitoring (for example, AWS CloudWatch) to scale worker capacity dynamically.
Distributed tracing
Add OpenTelemetry instrumentation across the API, Redis, PostgreSQL, scheduler, and worker execution paths.
Design Goals
Goal	What it means in TaskGrid
Correctness	Guard against duplicate ownership and stale state transitions during concurrent execution
Fault tolerance	Recover from worker and scheduler failures, retries, and orphaned tasks
Scalability	Use Redis for high-frequency coordination while keeping durable state in PostgreSQL
Observability	Expose execution history and operational metrics for debugging
Author
Kunal Kumar
- GitHub: @kunal7216
- Repository: TaskGrid — Distributed Job Scheduling System
<p align="center">
  <strong>TaskGrid — Distributed Scheduling with Reliability, Coordination, and Fault Tolerance.</strong>
</p>
