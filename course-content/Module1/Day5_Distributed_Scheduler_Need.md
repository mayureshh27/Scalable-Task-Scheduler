# Day 5: Introducing the Need for a Distributed Scheduler

> **The problem today solves:** We saw our clustered instances duplicating tasks and causing data corruption. We need a way for our nodes to coordinate so only one server picks up a given task at a given time.

**Estimated time:** 2 hours | **Difficulty:** ★★★☆☆ | **Builds on:** Day 4
**Code:** `git checkout 96f42a9` in `day5/distributed-task-scheduler/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 4 — Limitations of @Scheduled

**You need running:**
- Docker & Docker Compose
- JDK 17+
- The course repo checked out at SHA `96f42a9`

**Start the environment:**
```bash
cd day5/distributed-task-scheduler
./start-docker.sh
```

## 1. Concept — The "Why" Before the "What"

Yesterday's duplicate task executions weren't just annoying—they revealed fundamental problems with single-instance scheduling:
- **Race Conditions**: Multiple instances executing the same task simultaneously
- **Single Points of Failure**: One server crash stops all scheduled operations
- **Zero Visibility**: No way to monitor task states across distributed instances

When Netflix updates millions of user profiles every hour, or Uber recalculates rates across thousands of cities simultaneously, they cannot afford duplicate executions or missed tasks. 

To solve this, we must shift our architecture to include:
1. **Leader Election Pattern**: One instance acts as the "leader" coordinating task distribution.
2. **Distributed Locking**: An instance must acquire a digital "Do Not Disturb" sign across the entire cluster before executing.
3. **Task State Management**: Moving state out of memory into a shared database (SCHEDULED → RUNNING → COMPLETED).
4. **Event Sourcing for Task Operations**: Every operation becomes an immutable event for auditability and replay.

## 2. Architecture Diagram

**Conceptual Topology (ASCII)**
```text
      ┌────────────────────────────────────────┐
      │             Shared Database            │
      │ ┌──────────────┐      ┌──────────────┐ │
      │ │   shedlock   │      │ tasks_table  │ │
      │ └──────────────┘      └──────────────┘ │
      └───────▲────────────────────────▲───────┘
              │(Lock Acquired!)        │
              │                        │(Queries Tasks)
[Instance 1]──┘                        │
 @Scheduled(cron) ──▶ [Lock checks DB]─┘

[Instance 2]
 @Scheduled(cron) ──▶ [Lock checks DB] ──▶ (Lock Denied. Sleeps)

[Instance 3]
 @Scheduled(cron) ──▶ [Lock checks DB] ──▶ (Lock Denied. Sleeps)
```

**Component Detail (Mermaid)**
```mermaid
sequenceDiagram
    participant I1 as Node 1
    participant I2 as Node 2
    participant DB as Postgres (shedlock)
    participant Worker as TaskExecutor

    Note over I1, I2: Scheduled trigger fires
    I1->>DB: INSERT INTO shedlock (name, lock_until) VALUES ('taskDiscovery', now+30s)
    DB-->>I1: Success (Lock granted)
    I2->>DB: INSERT INTO shedlock (name, lock_until) VALUES ('taskDiscovery', now+30s)
    DB-->>I2: Conflict (Lock denied)
    
    Note over I2: Node 2 aborts execution silently
    
    I1->>Worker: discoverAndExecuteTasks()
    Note over Worker: Executes tasks...
    I1->>DB: UPDATE shedlock SET lock_until = now (Unlock)
```

*(For higher fidelity visual diagrams of this architecture, you can recreate this topology in Excalidraw).*

## 3. System Requirements

- **Database**: PostgreSQL (provided via `docker-compose.yml`)
- **Table Requirements**: ShedLock requires a specific `shedlock` table to be created on startup to track lock leases.

## 4. Core Implementation

We introduce a central coordinator `DistributedSchedulerService` that uses `ShedLock` to ensure exclusivity.

### The Locking Mechanism (`DistributedSchedulerService.java`)
```java
@Service
public class DistributedSchedulerService {
    
    // [1] Normal Spring scheduling
    @Scheduled(fixedDelay = 30000) 
    
    // [2] ShedLock configuration
    // name: The unique ID of this lock in the database
    // lockAtMostFor: Failsafe. If the node crashes, the lock auto-releases after 29s
    // lockAtLeastFor: Prevents a fast-running task from releasing the lock before other nodes' clocks trigger
    @SchedulerLock(name = "taskDiscovery", lockAtMostFor = "29s", lockAtLeastFor = "5s")
    public void discoverAndExecuteTasks() {
        
        // [3] Only ONE instance will ever reach this line at a time
        logger.debug("Starting task discovery cycle...");
        List<TaskDefinition> eligibleTasks = taskDefinitionRepository.findEligibleTasks(LocalDateTime.now());
        
        for (TaskDefinition task : eligibleTasks) {
            executeTaskIfNotRunning(task);
        }
    }
}
```

## 5. Configuration Deep Dive

ShedLock requires configuration in `application.yml` and a configuration bean to tell it which database to use.

| Property/Parameter | Value used | Effect |
|--------------------|-----------|--------|
| `lockAtMostFor` | `29s` | **CRITICAL**: If Node 1 acquires the lock, begins executing the task, and then suffers a catastrophic hardware failure, it will never unlock the DB. The lock will automatically expire after 29s, allowing Node 2 to take over. |
| `lockAtLeastFor` | `5s` | Prevents "double execution" caused by clock drift. If Node 1's clock is 2 seconds faster than Node 2's, Node 1 might finish in 1 second and release the lock. Then Node 2 triggers, gets the lock, and runs it again. |

## 6. Best Practices

1. **Keep `lockAtMostFor` much longer than your expected execution time**
   - **Why**: If your task takes 2 minutes, but `lockAtMostFor` is 1 minute, the lock will expire halfway through the job. Another node will grab the lock and start the job *while the first node is still running it*.
   - **Enforcement**: Buffer it by at least 50%. If task takes 10m, lock for 15m.

2. **Use `lockAtLeastFor` to combat NTP drift**
   - **Why**: Servers in a cluster rarely have identical system clocks. They can easily drift by milliseconds or seconds.
   - **Rule of thumb**: Set it to half your `fixedDelay`, or a few seconds for cron jobs.

3. **Separate Task Discovery from Task Execution**
   - **Why**: If `discoverAndExecuteTasks` is locked, and the execution of the tasks happens synchronously inside that method, the lock is held for a very long time.
   - **Enforcement**: The `@SchedulerLock` method should only find the tasks and dispatch them to an asynchronous `TaskExecutorService` (as seen in the Day 5 code).

## 7. Performance Benchmarks

```text
Benchmark: ShedLock Overhead
Environment: 3 nodes querying PostgreSQL
─────────────────────────────────────────────────────
Pessimistic DB query overhead per schedule trigger: ~5-15ms
If task takes 5 seconds: Overhead is negligible (0.2%).
If task takes 10ms: Overhead is massive (150%).
─────────────────────────────────────────────────────
Decision: Database-backed distributed locks are excellent for tasks that run every few seconds or minutes. They are NOT suitable for high-frequency trading or tasks requiring sub-millisecond coordination.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** We have 50 microservices, each with 10 `@Scheduled` methods, all pointing to a single PostgreSQL database for ShedLock. They all trigger every 5 seconds. Will the DB crash?

**GIVENS:**
- Services: 50
- Tasks per service: 10
- Total distinct locks: 500
- Interval: 5 seconds

**CALCULATION:**
- Queries per second (QPS) = 500 locks / 5 seconds = 100 QPS.
- A modern PostgreSQL instance on decent hardware can comfortably handle 10,000+ simple primary-key UPDATE/INSERT queries per second.
- 100 QPS is a drop in the ocean.

**ANSWER:** The database will not crash. Using the primary database for scheduling locks is extremely safe for typical enterprise workloads. You only need to migrate locks to Redis when you hit thousands of locks per second.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Lock Provider | PostgreSQL (JDBC) | Redis | Zookeeper / Etcd | We already have a relational DB for our business data. Using it for ShedLock requires zero new infrastructure. Redis would require spinning up and maintaining a new cluster. |
| Granularity | Lock the "Discovery" method | Lock individual tasks | - | Locking the discovery loop prevents simultaneous DB polling. However, it means discovery is single-threaded across the cluster. |

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 5) | Production |
|--------|----------------------|-------------------------------|
| Lock Provider | ShedLock (JDBC) | Redisson (Redis) or Consul for higher throughput |
| Task Storage | Spring Data JPA | Specialized engines like Quartz or Temporal.io |

## 11. Common Failure Modes

FAILURE MODE 1: Long-running task exceeds `lockAtMostFor`

**Symptom**: You see "Duplicate execution" logs even though ShedLock is configured.
**Root cause**: The task took 45 seconds, but `lockAtMostFor` was 30s. The lock expired in the DB at T=30. Node 2 saw the lock was free and started execution at T=31. Now both Node 1 and Node 2 are running the task.
**Fix**:
Increase `lockAtMostFor`, or implement a heartbeat mechanism to continuously renew the lock lease (which we will build in Week 4).

FAILURE MODE 2: Database Outage freezes Scheduler

**Symptom**: Task execution stops entirely. `SQLTransientConnectionException` in logs.
**Root cause**: Since locking requires DB access, a DB blip means no locks can be acquired, so no tasks run.
**Fix**:
This is an acceptable tradeoff in most systems. If the DB is down, your tasks probably can't do their work anyway. Ensure Spring Retry is configured for DB connections.

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Connect to the PostgreSQL database (e.g., using DBeaver on `localhost:5432`). Query the `shedlock` table: `SELECT * FROM shedlock;`. Observe the `lock_until` and `locked_at` columns.

**TIER 2 — Extend (30 min)**
Open `DistributedSchedulerService.java`. Change `lockAtMostFor = "29s"` to `lockAtMostFor = "1s"`. 
Add a `Thread.sleep(5000)` inside the `discoverAndExecuteTasks()` method to simulate slow discovery. 
Run 3 instances. What happens? Watch the logs as multiple instances begin acquiring the lock because it's expiring too quickly.

**TIER 3 — Production-harden (45 min)**
Read the [ShedLock Documentation](https://github.com/lukas-krecan/ShedLock) on integrating with Redis. Modify the `pom.xml` to include `shedlock-provider-redis-spring` and change the `SchedulerConfig` to use a `RedisLockProvider` instead of the `JdbcTemplateLockProvider`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [ShedLock GitHub Repository & Documentation](https://github.com/lukas-krecan/ShedLock)
2. [Free] [Baeldung: Guide to ShedLock with Spring](https://www.baeldung.com/shedlock-spring)
3. [Free] [Martin Fowler: Distributed Locks](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) (A famous critique of Redis locking algorithms)
