# Glossary

| Term | Definition | Introduced In |
|------|------------|---------------|
| `@Scheduled` | A Spring Boot annotation used to run methods at fixed intervals or via cron expressions. | Day 2 |
| `ThreadPoolTaskScheduler` | Spring's abstraction for scheduling tasks asynchronously using a thread pool. | Day 3 |
| **Distributed Lock** | A mechanism to ensure that only one node in a cluster can execute a specific block of code or task at a time. | Day 11 |
| **Pessimistic Locking** | A locking strategy where a record is locked in the database exclusively for the duration of a transaction. | Day 12 |
| **Optimistic Locking** | A non-blocking strategy using version numbers to prevent concurrent updates to the same record. | Day 13 |
| **Redlock** | A distributed lock algorithm implemented by Redis to ensure safety across multiple independent Redis nodes. | Day 15 |
| **Leader Election** | A pattern where one node is designated as the master/leader to orchestrate tasks, while others remain on standby or act as workers. | Day 16 |
| **Idempotency** | The property of an operation that guarantees the same result whether it is executed once or multiple times. | Day 20 |
| **Exponential Backoff** | An algorithm that uses feedback to multiplicatively decrease the rate of some process, often used in retry logic for failed network calls. | Day 24 |
| **Dead Letter Queue (DLQ)** | A secondary queue or table where messages (or tasks) that have failed all processing attempts are sent for manual inspection. | Day 26 |
| **Circuit Breaker** | A design pattern that prevents an application from repeatedly trying to execute an operation that's likely to fail. | Day 27 |

*(Note: This glossary will be expanded as more modules are generated.)*
