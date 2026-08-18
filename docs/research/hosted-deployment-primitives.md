# Hosted deployment primitives

Decision-input research for issue [#4](https://github.com/zanellig/r6-data-reports/issues/4), checked 2026-08-18. This note compares credible hosted primitives for the product's FastAPI-compatible API, separate Python workers, durable queue, relational/catalog data, and report artifacts. It does **not** select a final deployment profile. Sources are first-party documentation.

## Scope and product constraints

The product needs five separable capabilities:

1. An HTTP API that can run a FastAPI application.
2. One or more independently deployable Python worker processes for report jobs and dataset work.
3. A durable queue with retry/redelivery semantics and a dead-letter or equivalent recovery path.
4. Relational/catalog storage for account/report-job metadata, dataset snapshots, provenance, and statuses.
5. Durable object storage for report artifacts and potentially large source captures.

The domain terms matter operationally: a report job is asynchronous and must have observable status; a dataset snapshot and report artifact are immutable outputs; account identifiers and match records are private. A deployment profile therefore needs durable state, idempotent workers, explicit retention, and access controls rather than relying on process memory or local disk.

FastAPI can be packaged as a normal Python container. Its deployment guidance shows a Docker image and notes that container platforms commonly run one Uvicorn process per container while the platform handles replication and lifecycle; multiple workers are mainly a single-host or Compose concern. [FastAPI deployment with Docker](https://fastapi.tiangolo.com/deployment/docker), [FastAPI server workers](https://fastapi.tiangolo.com/deployment/server-workers)

## At-a-glance comparison

| Profile | API | Python worker shape | Queue | Relational/catalog | Artifact storage | Main integration question |
| --- | --- | --- | --- | --- | --- | --- |
| Render PaaS | Web Service (native Python/FastAPI or Docker) | Background Worker, typically Celery | Render Key Value (Valkey/Redis-compatible) or an external queue | Managed Render Postgres | External S3-compatible/object store; local filesystem is ephemeral | Is a continuously running worker plus Redis-style queue sufficient, and which external object store should be paired? |
| AWS managed containers | ECS service on Fargate | ECS service or standalone Fargate task | SQS Standard/FIFO | RDS for PostgreSQL | S3 | More IAM/VPC/networking and more separately operated resources, in exchange for broad controls and mature primitives |
| Google Cloud managed containers | Cloud Run Service | Cloud Run Worker Pool for pull consumers, or Cloud Run Jobs for run-to-completion work | Pub/Sub for pull/event workloads or Cloud Tasks for HTTP task dispatch | Cloud SQL for PostgreSQL | Cloud Storage | Choose between worker-pool/job execution and a queue delivery model; database connectivity and serverless instance lifecycle need testing |
| Azure managed containers | Container Apps | Container App or Container Apps Job (manual, scheduled, event-driven) | Service Bus queue | Azure Database for PostgreSQL Flexible Server | Azure Blob Storage | Configure KEDA/event-driven scaling, identity, and network integration across the services |
| Cloudflare examples | Python Worker/FastAPI-compatible Worker is possible, but Python Workers are beta | Queue consumer Worker, not a general CPython process | Queues | D1 (SQLite semantics) | R2 (S3 API compatible) | Runtime and D1 limits may conflict with arbitrary Python worker dependencies and a growing shared relational catalog; treat as an option to validate, not a default |

The table is a map of primitives, not a ranking. Every queue option below is at-least-once by default or has a mode where duplicate processing remains possible; worker transitions must therefore be idempotent and tied to authoritative report-job state.

## Verified facts

### Conventional PaaS: Render

- Render Web Services explicitly support Python/FastAPI and Docker images; the service must bind to `0.0.0.0`. Web services can communicate with other Render services over the private network. [Render Web Services](https://render.com/docs/web-services)
- A Render Background Worker is a continuously running service with no incoming network traffic, normally polling a task queue. Render documents Python/Celery with a Redis-like store as a common pattern for report-generation work. [Render Background Workers](https://render.com/docs/background-workers)
- Render Key Value is compatible with virtually all Redis clients, and newly created instances run Valkey 8. Paid instances support disk-backed persistence, enabled by default. It exposes internal and external connection URLs; same-region internal connections use the private network. [Render Key Value](https://render.com/docs/key-value)
- Render Postgres is a managed PostgreSQL service with backups/PITR, read replicas, high availability, connection pooling, and PostgreSQL extensions. [Render Postgres](https://render.com/docs/postgresql), [Render Postgres extensions](https://render.com/docs/postgresql-extensions), [Render Postgres recovery and backups](https://render.com/docs/postgresql-backups)
- Render services have an ephemeral filesystem by default. A persistent disk can be attached to a paid web service, private service, or background worker, but a disk is accessible to only one service instance and prevents scaling that service to multiple instances. That makes a disk a poor report-artifact store for a horizontally scaled API/worker pair. [Render deploys](https://render.com/docs/deploys), [Render persistent disks](https://render.com/docs/disks)
- Render's documented managed datastores are Postgres and Key Value; its service catalog does not provide an S3-like artifact store. The likely design is external object storage, with artifact metadata and content-addressed keys recorded in Postgres. This is an inference from the service catalog and should be validated against the chosen object provider. [Render service types](https://render.com/docs/service-types)

### AWS: ECS/Fargate + SQS + RDS + S3

- ECS services maintain a desired number of tasks and can increase or decrease service tasks automatically; Fargate runs the task without managing EC2 hosts. Standalone tasks are available for one-off or separately scheduled worker runs. [Amazon ECS developer guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html), [ECS Fargate task and service walkthrough](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_AWSCLI_Fargate.html)
- ECS task definitions use container images, CPU/memory, networking, environment/secrets, and IAM task roles. A FastAPI API and a worker can use the same base image with different commands and independent service scaling; this is a compatibility fit, not a requirement to put both processes in one container. [ECS task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
- SQS Standard provides very high/near-unlimited throughput and at-least-once delivery; duplicate delivery is possible, so consumers must be idempotent. FIFO adds ordering/deduplication controls with different throughput and cost characteristics. [SQS queue types](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-queue-types.html), [SQS at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)
- RDS for PostgreSQL is managed and supports backups, point-in-time restores, Multi-AZ deployments, read replicas, VPC placement, and normal PostgreSQL clients. [RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
- S3 is object storage with strong read-after-write consistency for object PUT and DELETE in all AWS Regions; individual object-key updates are atomic. [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)

Operationally, this profile has a clean separation of stateless API/worker containers, queue, SQL metadata, and artifacts. The tradeoff is the largest control-plane surface in this comparison: IAM roles/policies, VPC/subnets/security groups, load balancing, task autoscaling, SQS visibility/retry/dead-letter settings, RDS connection limits/pooling, and S3 lifecycle/access policy all need explicit configuration and monitoring.

### Google Cloud: Cloud Run + Pub/Sub or Cloud Tasks + Cloud SQL + Cloud Storage

- Cloud Run services provide a stable HTTPS endpoint for stateless containers. Cloud Run also has Worker Pools for always-on pull workloads and Jobs for manual/scheduled/run-to-completion workloads. [What is Cloud Run](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run)
- Cloud Run Jobs run containers to completion, support multiple parallel tasks (up to 10,000), retry failed tasks, and allow task timeouts up to seven days. A job is not an HTTP server. This supports batch-like report work, but a continuously polling worker should use a Worker Pool or another event-driven pattern. [Create Cloud Run Jobs](https://docs.cloud.google.com/run/docs/create-jobs), [Cloud Run container runtime contract](https://docs.cloud.google.com/run/docs/container-contract)
- Cloud Tasks dispatches HTTP tasks and is designed for at-least-once delivery; handlers must be idempotent. Pub/Sub is a broader topic/subscription primitive: by default it is at-least-once with no ordering guarantee, while exactly-once is available for pull subscriptions within a region and has higher latency/operational conditions. [Cloud Tasks overview](https://docs.cloud.google.com/tasks/docs/dual-overview), [Pub/Sub subscription overview](https://docs.cloud.google.com/pubsub/docs/subscription-overview), [Pub/Sub exactly-once delivery](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)
- Cloud SQL is a fully managed PostgreSQL service with backups, high availability/failover, replication, maintenance, monitoring, and public or private connectivity. [Cloud SQL for PostgreSQL overview](https://docs.cloud.google.com/sql/docs/postgres/introduction)
- Cloud Storage offers strong consistency for object read-after-write, metadata updates, delete, and listing. [Cloud Storage consistency](https://docs.cloud.google.com/storage/docs/consistency)

The key decision is whether report jobs are short, independently retryable HTTP tasks (Cloud Tasks to an API/worker endpoint), long-running pull work (Worker Pool plus Pub/Sub), or bounded batch executions (Jobs). Cloud Run's container contract is a good FastAPI fit, but DB connection pooling, private networking, scale-to-zero/wake-up behavior, and job execution limits need a small production-shaped test.

### Azure: Container Apps + Service Bus + PostgreSQL Flexible Server + Blob Storage

- Azure Container Apps provides serverless Consumption profiles that autoscale and can scale to zero, plus dedicated workload profiles. It supports revisions and containerized HTTP services. [Container Apps workload profiles](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview), [Container Apps revisions](https://learn.microsoft.com/en-us/azure/container-apps/revisions)
- Container Apps Jobs run a containerized task and stop; they can be manual, scheduled, or event-driven. This is a direct fit for bounded batch/report tasks, while a long-running queue consumer can be a Container App with a minimum replica count. [Container Apps Jobs quickstart](https://learn.microsoft.com/en-us/azure/container-apps/jobs-get-started-portal), [Deploy Container App Jobs](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/container-apps-workflows)
- Azure Service Bus is a fully managed message broker. Queues retain messages until a receiver is available, use durable triple-redundant storage in zone-enabled namespaces, and support pull delivery. Peek-lock mode provides at-least-once delivery; lock expiry, restarts, and transient failures can cause redelivery, so workers must be idempotent and use explicit settlement/dead-letter handling. [Service Bus overview](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview), [Service Bus delivery and duplicates](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-message-loss-and-duplicates)
- Container Apps can use a Service Bus KEDA scale rule based on pending message count, so worker replica count can follow queue backlog rather than HTTP traffic. [Container Apps Service Bus scaling example](https://learn.microsoft.com/en-us/azure/container-apps/dapr-keda-scaling)
- Azure Database for PostgreSQL Flexible Server is managed PostgreSQL with optional zone-redundant high availability and synchronous primary/standby commit in HA mode. [PostgreSQL Flexible Server high availability](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-high-availability)
- Azure Blob Storage is object storage for large amounts of unstructured data, accessible over HTTP(S) and with Python client libraries; lifecycle management and tiering can control artifact retention cost. [Blob Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-overview), [Blob lifecycle management](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)

This profile offers an integrated event-driven worker story and strong enterprise identity/networking options. Its costs are service-specific identity, networking, KEDA/scale configuration, and the need to choose Service Bus entity settings (lock duration, TTL, max delivery count, dead lettering) that match report-job duration.

### Cloudflare examples: Workers + Queues + D1 + R2

These are examples to assess, not requirements or a recommendation for the product.

- Cloudflare Python Workers support FastAPI and bindings to D1, R2, and Queues, but Python Workers are explicitly in open beta and execute Python through Pyodide/WebAssembly. [Python Workers](https://developers.cloudflare.com/workers/languages/python/), [How Python Workers work](https://developers.cloudflare.com/workers/languages/python/how-python-workers-work)
- Python Workers' `threading` and `multiprocessing` modules are not functional, and their filesystem is ephemeral/in-memory. This is a major compatibility constraint for arbitrary CPython libraries, process-based worker pools, and local report staging. [Python Workers standard library](https://developers.cloudflare.com/workers/languages/python/stdlib/)
- Queues provides guaranteed at-least-once delivery and retry support, integrated with Workers. Current documented limits include 128 KiB messages, up to 14 days retention, 25 GB per-queue backlog, 15 minutes consumer wall time, and up to 5 minutes consumer CPU time on the configurable limit. A queue can have one active consumer; duplicates remain part of the delivery model. [Queues overview](https://developers.cloudflare.com/queues/), [Queues limits](https://developers.cloudflare.com/queues/platform/limits/), [How Queues works](https://developers.cloudflare.com/queues/reference/how-queues-works/)
- D1 uses SQLite semantics. On the paid plan, a database is limited to 10 GB, each individual database is single-threaded and processes queries one at a time, and a query can run for at most 30 seconds. D1 is designed to scale through many smaller databases rather than one large shared relational database. [D1 SQL statements](https://developers.cloudflare.com/d1/sql-api/sql-statements/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/)
- R2 offers S3 API compatibility, presigned URLs, strong consistency, and no direct internet egress charge; operation/storage pricing and any charges from connected metered services still apply. [R2 S3 API](https://developers.cloudflare.com/r2/api/s3), [R2 how it works](https://developers.cloudflare.com/r2/how-r2-works/), [R2 pricing](https://developers.cloudflare.com/r2/pricing/)

R2 is a plausible artifact backend even when compute and SQL are hosted elsewhere because the S3 API reduces client coupling. D1 is a more consequential choice: SQLite compatibility, per-database size, single-threaded query execution, and 30-second query limits must be checked against catalog growth, migrations, concurrent report-job updates, and any PostgreSQL-specific requirements. A Cloudflare-only profile would also need a proof-of-compatibility for FastAPI dependencies and for running the separate Python worker model; it should not be assumed from the existence of a FastAPI example.

## Compatibility constraints

- **Container/process boundary:** The API and workers should be independently deployable and scalable. The API serves HTTP; workers consume queue messages and write authoritative report-job transitions. A provider that only offers request handlers is not automatically a fit for long-running or CPU-heavy Python workers.
- **At-least-once processing:** Queue delivery can duplicate messages (SQS Standard, Cloud Tasks, Pub/Sub default, Service Bus peek-lock, Cloudflare Queues). The report-job transition must be idempotent, with a stable job identifier, attempt metadata, lease/visibility handling, and a dead-letter/retry policy. Exactly-once delivery is not a substitute for idempotent writes because publishing and side effects can still be retried.
- **Long-running work:** Establish an expected p50/p95/p99 report-job duration and peak memory/CPU. Compare it with Cloud Run job timeout, Cloudflare Queue consumer wall/CPU limits, Service Bus lock renewal, and the runtime limits of any PaaS worker. If work can exceed a provider's task/lock window, split it into checkpoints or use a continuously running worker.
- **Artifact commit protocol:** Write the report artifact to object storage under an immutable key, verify checksum/size, then commit the artifact reference and provenance in SQL. Never use API/worker local disk as the source of truth. Presigned/download links must not expose private account identifiers in keys or URLs.
- **SQL access and pooling:** Serverless/container autoscaling can create many concurrent DB connections. Require a pool/proxy strategy, bounded concurrency, migration ownership, backups/PITR, and a tested restore. Confirm required PostgreSQL features before considering SQLite/D1.
- **Networking and identity:** API-to-queue, worker-to-SQL, and worker-to-object-store paths should use workload identity/short-lived credentials where available. Private networking, egress policy, regional placement, and secret rotation are first-class design inputs, especially for RDS/Cloud SQL/Flexible Server paired with serverless containers.
- **Privacy and retention:** Keep account identifiers, raw match records, dataset snapshots, and generated reports out of logs and queue payloads where possible. Define object and queue retention, deletion, access audit, and backup/restore behavior before production.
- **Provider portability:** Keep queue, SQL, and object interfaces behind small application ports. S3-compatible APIs help for artifacts, but queue semantics and SQL dialects are not interchangeable; portability should preserve domain invariants, not flatten provider-specific reliability controls.

## Operational tradeoffs

| Concern | PaaS profile | Managed cloud profiles |
| --- | --- | --- |
| Initial setup | Lowest control-plane work; web/worker/datastore are easy to provision | More IAM, networking, service accounts, and policy wiring |
| Worker model | Simple always-on polling worker; queue semantics depend on Redis/Celery configuration | Native jobs, worker pools, event-driven scaling, visibility/lock controls, and dead-letter features |
| SQL | Managed Postgres with a straightforward connection URL and optional HA/PITR | Managed Postgres with deeper network/identity/replication options; more tuning and connection plumbing |
| Artifacts | Must pair Render with an external object store; persistent disks are single-instance | Native object stores with lifecycle, access policy, versioning/retention options |
| Scaling cost shape | Continuous worker and Redis-style queue may run while idle; autoscaling plan constraints apply | Scale-to-zero/jobs can reduce idle compute, but queue, DB, networking, and observability charges are separate |
| Portability | Familiar containers and PostgreSQL; queue coupling to Redis/Celery | Strong provider integrations; more provider-specific IAM, queue, job, and networking behavior |
| Failure recovery | Need to validate Redis persistence, worker restart, and queue recovery behavior | Native retry/dead-letter/PITR controls, but they still need deliberate policy and incident testing |

## Rough decision criteria

Score candidate profiles against the actual workload rather than provider popularity:

1. **Python compatibility (20%)** — CPython/package support, native dependencies, process model, memory/CPU, and ability to run API and workers as separate commands.
2. **Durable job semantics (20%)** — enqueue durability, visibility/lease behavior, retries, dead letters, replay, idempotency support, and observability of a report job.
3. **Data correctness and recovery (20%)** — PostgreSQL fit or proven catalog alternative, transaction semantics, connection limits, backups/PITR, restore drills, and immutable artifact commit.
4. **Operational simplicity (15%)** — number of services, deployment workflow, local development parity, migrations, secrets, logs/metrics/traces, and on-call burden.
5. **Cost and scaling shape (10%)** — idle cost, burst handling, queue/storage/egress pricing, DB minimum footprint, and predictable growth of datasets/artifacts.
6. **Privacy/security (10%)** — least-privilege identity, private networking, encryption, retention/deletion, auditability, and safe artifact delivery.
7. **Portability and exit (5%)** — container/image portability, PostgreSQL and S3-compatible interfaces, export/restore path, and ability to move the queue without changing domain transitions.

The weighting is intentionally rough. The most important gating tests are Python worker compatibility, report-job duration, queue redelivery/idempotency, SQL connection behavior under autoscaling, and artifact durability/access control.

## Unresolved questions

- What are expected report-job duration and memory/CPU distributions, including worst-case account histories and concurrent jobs?
- Must workers run arbitrary CPython/native dependencies, multiprocessing, or local scratch space, or can they be decomposed into bounded container tasks?
- Is PostgreSQL (including extensions, full-text/search needs, and transactional status transitions) a hard requirement, or is a SQLite-compatible catalog acceptable at expected scale?
- What are the expected catalog size, dataset snapshot growth, artifact size/count, retention period, and restore point/recovery time objectives?
- Should the queue support scheduled retry/backoff, per-job priority, cancellation, progress events, replay, and a dead-letter review workflow?
- Are report artifacts public after publication, or do they require authenticated/expiring access? What deletion and unpublish guarantees are required?
- Which deployment regions and data-residency constraints apply, and can compute, SQL, queue, and object storage be co-located?
- What is the acceptable idle monthly cost versus burst latency/cold-start behavior?
- Is the team willing to operate provider-specific IAM, networking, dashboards, and incident procedures, or is a smaller PaaS control plane preferred?
- If R2 is used with a non-Cloudflare compute provider, are S3 credentials, egress paths, presigned URLs, and lifecycle policies acceptable? If D1 is considered, can a production-shaped concurrency/migration benchmark demonstrate catalog correctness?

## Suggested validation work (not a final profile)

Build one synthetic end-to-end report job for each shortlisted profile: enqueue a job, run a separate Python worker, write a transactionally updated status, upload a content-addressed artifact, and recover from a forced worker restart and duplicate delivery. Measure cold start, queue-to-start latency, DB connections, artifact read-after-write, retry/dead-letter behavior, and restore procedure. Use invented account identities and reduced fixtures only; do not use real player data.
