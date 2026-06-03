# Day 3: Understanding ThreadPoolTaskScheduler and TaskExecutor

> **The problem today solves:** We saw in Day 2 that long-running tasks can block other tasks from running because Spring Boot defaults to a single-threaded scheduler. We need parallel execution.

**Estimated time:** 2 hours | **Difficulty:** ★★☆☆☆ | **Builds on:** Day 2
**Code:** `git checkout 172fb6e` in `day3/thread-pool-scheduler/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 2 — Spring Boot's `@Scheduled` Annotation

**You need running:**
- JDK 17+
- The course repo checked out at SHA `172fb6e`

**Start the environment:**
```bash
cd day3/thread-pool-scheduler
./mvnw spring-boot:run
```

## 1. Concept — The "Why" Before the "What"

By default, Spring Boot's scheduling infrastructure uses a single thread to execute all `@Scheduled` methods. If you have ten tasks scheduled to run at 2:00 AM, and the first task takes 5 minutes to run, the other nine tasks won't start until 2:05 AM. This is disastrous in a production environment where timely execution is critical (e.g., payment processing or daily snapshotting).

To solve this, we must replace the default single-threaded engine with a **ThreadPoolTaskScheduler**. This is Spring's abstraction over Java's `ScheduledThreadPoolExecutor`. It allows multiple tasks to execute concurrently by drawing from a pool of worker threads. Furthermore, configuring a custom thread pool allows us to define what happens when the pool is full (Rejected Execution Policy) and how to handle tasks that are running when the application is asked to shut down (Graceful Shutdown).

## 2. Architecture Diagram

**Conceptual Topology (ASCII)**
```text
[Spring App Context]
      │
      └──▶ [Custom ThreadPoolTaskScheduler]
                ├── thread-pool size: 10
                │
                ├── worker-1 ──▶ [Health Check Task]
                ├── worker-2 ──▶ [Cleanup Task]
                ├── worker-3 ──▶ [Report Task]
                └── worker-4 ──▶ (idle)
```

**Component Detail (Mermaid)**
```mermaid
graph TD
    A[@Scheduled Methods] -->|Submit| B(ThreadPoolTaskScheduler)
    B --> C{Thread Pool}
    C -->|Thread 1| D[Task A]
    C -->|Thread 2| E[Task B]
    C -->|No threads free?| F[RejectedExecutionHandler]
    F -->|CallerRunsPolicy| G[Execute in Main Thread]
```

## 3. System Requirements

- **Hardware**: Multi-core CPU recommended (to actually realize parallel execution).
- **JVM settings**: Standard heap size.

## 4. Core Implementation

We introduce a dedicated `@Configuration` class to override Spring's default scheduling behavior.

### Custom Thread Pool Configuration (`SchedulerConfig.java`)

```java
@Configuration
public class SchedulerConfig {
    
    // [1] Define a custom ThreadPoolTaskScheduler and mark it @Primary
    // so Spring injects this instead of the default single-thread scheduler.
    @Bean(name = "customTaskScheduler")
    @Primary
    public ThreadPoolTaskScheduler customTaskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        
        // [2] Core pool size: The number of threads kept alive concurrently.
        scheduler.setPoolSize(10);
        
        // [3] Thread name prefix makes debugging logs infinitely easier to read.
        scheduler.setThreadNamePrefix("custom-scheduler-");
        
        // [4] Graceful Shutdown: Wait for running tasks to finish before killing the app.
        scheduler.setWaitForTasksToCompleteOnShutdown(true);
        scheduler.setAwaitTerminationSeconds(20);
        
        // [5] What happens if all 10 threads are busy? CallerRunsPolicy means
        // the thread trying to submit the task will just execute it itself.
        scheduler.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        
        return scheduler;
    }
}
```

## 5. Configuration Deep Dive

| Property | Value used | Effect of increasing | Effect of decreasing |
|----------|-----------|---------------------|---------------------|
| `poolSize` | 10 | More concurrent tasks possible. Higher CPU/memory usage. | Tasks may block if >10 run simultaneously. |
| `threadNamePrefix` | `"custom-scheduler-"` | N/A | N/A |
| `waitForTasksToCompleteOnShutdown` | `true` | Prevents data corruption during restarts. | Kills tasks mid-execution (bad for DB ops). |
| `awaitTerminationSeconds` | 20 | Gives long tasks more time to finish cleanly. | Faster app shutdown, but risks forced kills. |

## 6. Best Practices

1. **Always name your threads**
   - **Why**: When a deadlock or latency issue occurs, logging `custom-scheduler-3` is instantly identifiable. Logging `pool-1-thread-3` is useless.
   - **Enforcement**: `scheduler.setThreadNamePrefix("my-domain-scheduler-")`

2. **Enable Graceful Shutdown**
   - **Why**: Without it, deploying a new version of your app will aggressively kill the JVM, terminating database transactions or API calls mid-flight.
   - **Enforcement**: `setWaitForTasksToCompleteOnShutdown(true)`

3. **Choose a deliberate Rejected Execution Policy**
   - **Why**: If you have 10 threads, and 11 tasks trigger, the default is to throw a `TaskRejectedException` and drop the 11th task.
   - **Alternative**: `CallerRunsPolicy` slows down the submitter instead of dropping data.

4. **Size your pool based on task type (I/O vs CPU)**
   - **Why**: If tasks are CPU-bound (hashing, math), `poolSize` should be close to CPU core count. If tasks are I/O-bound (database, API calls), `poolSize` can be much larger (e.g., 50+).

5. **Separate pools for different workloads**
   - **Why**: You shouldn't let a heavy nightly reporting job starve out a critical 5-second health check.
   - **Enforcement**: Create multiple `TaskScheduler` beans and reference them specifically via `@Scheduled(scheduler = "healthCheckScheduler")` (Spring 6+ feature or custom abstraction).

## 7. Performance Benchmarks

```text
Benchmark: Single-thread vs Multi-thread overlapping tasks
Environment: 3 tasks triggered at the exact same time, each taking 5 seconds.
─────────────────────────────────────────────────────
Default (Single Thread): 
Task 1 completes at T=5s
Task 2 completes at T=10s
Task 3 completes at T=15s

Custom ThreadPoolTaskScheduler (Pool=10):
Task 1 completes at T=5s
Task 2 completes at T=5s
Task 3 completes at T=5s
─────────────────────────────────────────────────────
Decision: A multi-threaded pool completely eliminates scheduling drift caused by overlapping jobs.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** How many threads do we need for an I/O bound notification service?

**GIVENS:**
- Target notification rate: 1,000 notifications / second
- API latency per notification: 200ms

**CALCULATION:**
- 1 thread can process: 1 second / 200ms = 5 notifications / second.
- To reach 1,000 notifications / second:
- Threads needed = 1,000 / 5 = **200 threads**.

**ANSWER:** We need a `poolSize` of 200. Since this is an I/O bound task (mostly waiting on the network), having 200 threads on an 8-core machine is perfectly acceptable because the threads will be in a `WAITING` state while the network round-trip happens.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Rejection Policy | `CallerRunsPolicy` | `AbortPolicy` (Throw exception) | `DiscardPolicy` (Silent drop) | For scheduled background jobs, throwing an exception drops the trigger. Caller runs provides backpressure safely. |
| Configuration | Code `@Bean` | `application.properties` | XML | Defining the `@Bean` gives programmatic control over the `ThreadPoolExecutor` (e.g., dynamically changing max pool size). |

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 3) | Production |
|--------|----------------------|-------------------------------|
| Thread sizing | Static `10` | Tuned carefully via load testing |
| Monitoring | Console prints | Micrometer metrics tracking active/idle threads |
| Dynamic pools | Hardcoded | `ThreadPoolExecutor` dynamically resized based on queue depth |

## 11. Common Failure Modes

FAILURE MODE 1: OutOfMemoryError due to unbound queues

**Symptom**: JVM crashes with `java.lang.OutOfMemoryError`.
**Root cause**: If tasks are submitted faster than they can be processed, and the executor's backing queue is unbounded (the default for some basic executors), the queue fills memory.
**Fix**:
The `ThreadPoolTaskScheduler` handles this by scheduling on a delay queue. Ensure you don't use raw `ThreadPoolExecutor` with `LinkedBlockingQueue` without a capacity limit.

FAILURE MODE 2: Shutdown hangs indefinitely

**Symptom**: You deploy a new version, but the old container refuses to die. Kubernetes eventually sends a `SIGKILL` after 30 seconds.
**Root cause**: `setWaitForTasksToCompleteOnShutdown(true)` is set, but `setAwaitTerminationSeconds` is either not set or set to 1 hour. The app waits forever for a stuck DB query.
**Fix**:
Always set a reasonable `awaitTerminationSeconds` (e.g., 20-30s) so the app eventually terminates forcefully if tasks are deadlocked.

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Run the application. Review the console logs and verify that the thread names executing the tasks are prefixed with `custom-scheduler-` instead of `pool-1-thread-`.

**TIER 2 — Extend (30 min)**
Set `poolSize` to `1`. Add three `@Scheduled(fixedRate = 1000)` methods that each do `Thread.sleep(3000)`. Observe the log timestamps. Then change `poolSize` back to `10` and observe how the latency disappears.

**TIER 3 — Production-harden (45 min)**
Spring Boot 2.1+ allows configuring the default TaskScheduler directly from `application.properties` without writing a `@Bean`. 
Delete the `SchedulerConfig.java` file and recreate the exact same thread pool, prefix, and shutdown behavior using ONLY the `spring.task.scheduling.*` properties in `application.yml`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [Spring Docs: Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
2. [Free] [Baeldung: ThreadPoolTaskScheduler Guide](https://www.baeldung.com/spring-task-scheduler)
3. [Free] [Java Docs: ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
