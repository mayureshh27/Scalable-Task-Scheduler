# Week-by-Week Schedule

## Week 1: Spring Boot Setup & @Scheduled Basics (Days 1–3)
- **Theme:** Getting off the ground with basic scheduling mechanisms in a single instance.
- **Capstone Project:** Building a functional, local-only scheduler using `@Scheduled` and custom thread pools.
- **Back-of-Envelope Calculation:** Sizing a thread pool for blocking versus non-blocking tasks.

## Week 2: Distributed Architecture Design & Core Models (Days 4–10)
- **Theme:** Recognizing the limitations of single-instance scheduling and shifting to a distributed, database-backed model.
- **Capstone Project:** Exposing a REST API to dynamically manage and schedule tasks stored in a relational database.
- **Back-of-Envelope Calculation:** Estimating database queries per minute (QPM) required to poll for due tasks efficiently.

## Week 3: Distributed Locking (Days 11–16)
- **Theme:** Preventing duplicate task executions across multiple instances.
- **Capstone Project:** Implementing pessimistic/optimistic database locks and migrating to Redis-based distributed locks.
- **Back-of-Envelope Calculation:** Comparing Redis memory requirements for lock keys vs. database connection pooling overhead.

## Week 4: Leader Election & Idempotency (Days 17–22)
- **Theme:** Designating a single 'scheduler' node while allowing 'worker' nodes to execute idempotently.
- **Capstone Project:** Building a lease-based leader election protocol and tracking execution history.
- **Back-of-Envelope Calculation:** TTL and Heartbeat interval tuning to prevent split-brain without overwhelming the network.

## Week 5: Error Handling & Resiliency (Days 23–27)
- **Theme:** Building a resilient execution layer with retries, DLQs, and Circuit Breakers.
- **Capstone Project:** Integrating Spring Retry and Resilience4j to handle flaky external dependencies gracefully.
- **Back-of-Envelope Calculation:** Calculating exponential backoff windows and total delay duration for 5 retries.

## Week 6: Asynchronous Execution & Messaging Foundations (Days 28–32)
- **Theme:** Decoupling scheduling from execution using asynchronous pools and message queues.
- **Capstone Project:** Introducing RabbitMQ/Kafka to offload task execution to dedicated consumer nodes.
- **Back-of-Envelope Calculation:** Estimating message queue throughput (MB/s) and consumer latency.

## Week 7: Scaling Consumers & Event-Driven Flows (Days 33–40)
- **Theme:** Optimizing the worker tier with backpressure, batching, and prioritization.
- **Capstone Project:** Building a multi-tiered, event-driven scheduler as a distinct service.
- **Back-of-Envelope Calculation:** Determining optimal batch sizes to balance throughput vs. latency.

## Week 8: Observability (Days 41–44)
- **Theme:** Instrumenting the scheduler with metrics and structured logging.
- **Capstone Project:** Connecting Prometheus and Grafana for real-time dashboarding and alerting.
- **Back-of-Envelope Calculation:** Storage overhead for high-cardinality Prometheus metrics over 15 days.

## Week 9: Centralized Management & Chaos Engineering (Days 45–50)
- **Theme:** Providing visibility and testing system resilience under failure.
- **Capstone Project:** Building a web UI dashboard and simulating network partitions/node crashes.
- **Back-of-Envelope Calculation:** System recovery time objective (RTO) calculations based on chaos test results.

## Week 10: Production Deployment & Edge Cases (Days 51–56)
- **Theme:** Containerization, multi-tenancy, and complex time zone handling.
- **Capstone Project:** Deploying the entire scheduler suite using Helm Charts to Kubernetes.
- **Back-of-Envelope Calculation:** Kubernetes resource requests and limits sizing for the scheduler fleet.

## Week 11: Serverless & Future Horizons (Days 57–60)
- **Theme:** Exploring serverless execution models and ultimate performance tuning.
- **Capstone Project:** Offloading execution to AWS Lambda and benchmarking against the baseline scheduler.
- **Back-of-Envelope Calculation:** Cost comparison between always-on ECS/EKS workers vs. Lambda per-invocation billing.
