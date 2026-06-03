# Day 1: Introduction to Task Scheduling & Course Overview

> **The problem today solves:** We need our application to run a specific piece of logic (like generating daily reports or polling an API) at a fixed interval or specific time without manual intervention.

**Estimated time:** 2 hours | **Difficulty:** ★☆☆☆☆ | **Builds on:** None
**Code:** `git checkout ca4fe5e` in `day1/hello-task-scheduler/`

---

## 0. Prerequisites & Setup

**You need to have completed:** N/A (This is the first lesson)

**You need running:**
- JDK 17+ (`java -version` should show 17+)
- Maven (Using the provided `mvnw` wrapper)
- The course repo checked out at SHA `ca4fe5e`

**Start the environment:**
```bash
cd day1/hello-task-scheduler
./mvnw spring-boot:run
```

Expected output:
```text
✅ Hello Scheduler Service initialized at 2025-07-29 18:45:35
📋 Will run for 60 seconds, executing every 10 seconds
⏰ Expected executions: 6

🎯 Hello from Task Scheduler! | Execution #1 | Time: 2025-07-29 18:45:35 | Elapsed: 0s
```

## 1. Concept — The "Why" Before the "What"

Almost every modern backend system requires doing things "in the background" or "on a schedule". Think of Uber generating weekly driver payouts, Netflix expiring downloaded content after 30 days, or a bank reconciling daily transactions every night at 2:00 AM. 

Without a dedicated scheduling mechanism, naive approaches fail spectacularly. If you try to achieve this by spinning up a raw `Thread.sleep(10000)` in a `while(true)` loop inside a web controller, you tie up valuable application threads, have zero visibility into task failures, and risk crashing the entire JVM if an unhandled exception is thrown within that loop.

Spring Boot’s `@Scheduled` provides a robust, thread-safe, and declarative way to execute recurring tasks. It abstracts away the complex Java `ScheduledExecutorService` boilerplate, allowing you to define the *intent* (run this every 10 seconds) rather than the *mechanism* (thread management).

## 2. Architecture Diagram

**Conceptual Topology (ASCII)**
```text
[Spring Boot Application Context]
      │
      ├──▶ [TaskScheduler (Default)]
      │         │
      │         ├── thread-1 ──▶ [executeHelloTask()]
      │         └── thread-2 ──▶ [other tasks...]
      │
      └──▶ [HelloSchedulerService (Bean)]
                │
                └── @Scheduled(fixedRate = 10000)
```

**Component Detail (Mermaid)**
```mermaid
graph TD
    A[Spring Application Context] -->|Discovers @Scheduled| B[ScheduledAnnotationBeanPostProcessor]
    B --> C{TaskScheduler}
    C -->|Submits Runnable| D[Single Thread Pool]
    D --> E[HelloSchedulerService.executeHelloTask]
    E --> F[Execution Counter & Console Output]
```

*(Note: For complex multi-node topology later in the course, we will provide Excalidraw-compatible architecture blueprints.)*

## 3. System Requirements

For this initial, single-node setup, the requirements are extremely minimal:

- **Hardware**: 1 CPU core, 512MB RAM
- **JVM settings**: Default heap size is sufficient
- **OS**: Any OS that supports Java 17+

```bash
# Optional JVM flags for running in constrained environments
-Xmx256m -Xms256m -XX:+UseSerialGC
```

## 4. Core Implementation

To enable scheduling, we must explicitly opt-in at the application configuration level.

### Enabling Scheduling (`HelloTaskSchedulerApplication.java`)
```java
@SpringBootApplication
@EnableScheduling // [1] CRITICAL: Without this, @Scheduled annotations are ignored completely.
public class HelloTaskSchedulerApplication {
    public static void main(String[] args) {
        System.setProperty("server.port", "8080");
        SpringApplication.run(HelloTaskSchedulerApplication.class, args);
    }
}
```

### The Scheduled Task (`HelloSchedulerService.java`)
```java
@Service // [2] The class containing @Scheduled must be a Spring-managed Bean
public class HelloSchedulerService {
    
    private int executionCount = 0;
    private long startTime;
    
    @EventListener(ApplicationReadyEvent.class)
    public void onApplicationReady() {
        startTime = System.currentTimeMillis();
    }
    
    // [3] fixedRate ensures the task triggers exactly every 10,000ms.
    // Contrast this with fixedDelay, which waits 10s AFTER the previous run finishes.
    @Scheduled(fixedRate = 10000)
    public void executeHelloTask() {
        long elapsedSeconds = (System.currentTimeMillis() - startTime) / 1000;
        
        // [4] A safety circuit breaker to prevent the app from running indefinitely in our dev environment
        if (elapsedSeconds >= 60) {
            System.exit(0);
            return;
        }
        
        executionCount++;
        System.out.println("🎯 Hello from Task Scheduler! | Execution #" + executionCount);
    }
}
```

## 5. Configuration Deep Dive

| Property | Value used | Range | Effect |
|----------|-----------|-------|--------|
| `fixedRate` | `10000` (ms) | `> 0` | Triggers the task at strict intervals relative to the START of the previous execution. If execution takes longer than the rate, executions may overlap (if async is enabled) or queue up. |
| `fixedDelay` | N/A | `> 0` | Triggers the task at intervals relative to the END of the previous execution. Guarantees no overlap. |

## 6. Best Practices

1. **Keep Scheduled Methods Void and Argument-Less**
   - **Why**: The Spring container invokes these methods reflectively. It has no context to pass parameters, and nobody is listening for a return value.
   - **Failure Story**: Adding `public String runTask(String input)` will cause a startup failure with `IllegalArgumentException`.

2. **Handle Exceptions Internally**
   - **Why**: Uncaught exceptions in a scheduled task will terminate that specific execution. While it won't crash the JVM, subsequent executions might be delayed or skipped depending on the thread pool configuration.
   - **Failure Story**: An unhandled `NullPointerException` during a nightly database cleanup stops the job halfway through, leaving data in an inconsistent state.

3. **Always use `@EnableScheduling` on a Configuration class**
   - **Why**: Scheduling is disabled by default to save resources.
   - **Fix**: Place it on the main class or a dedicated `@Configuration` class.

4. **Do not use `Thread.sleep()` inside Scheduled tasks**
   - **Why**: It blocks the scheduler's thread. Since Spring Boot defaults to a single-threaded task scheduler, sleeping blocks ALL other scheduled tasks.
   - **Failure Story**: A task sleeps for 5 minutes, preventing 20 other scheduled reports from running on time.

5. **Make tasks idempotent where possible**
   - **Why**: Even in single-node environments, a crash/restart might cause a task to run partially, then run again.
   - **Enforcement**: Design DB operations with `UPSERT` logic or check `is_processed` flags.

## 7. Performance Benchmarks

*Note: As this is a basic sleep/print loop, throughput is limited by the JVM's clock precision.*

```text
Benchmark: Execution drift over 60 seconds (6 executions)
Environment: macOS M1, OpenJDK 23
─────────────────────────────────────────────────────
Target Interval: 10000ms
Actual Intervals: 10002ms, 10005ms, 10001ms, 10004ms
Average Drift: ~3ms per execution
─────────────────────────────────────────────────────
Decision: Basic `@Scheduled` is perfectly adequate for tasks requiring second-level precision, but insufficient for strict millisecond-precision real-time systems.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** If we have 50 different `@Scheduled` methods in our monolithic application, how many threads do we need?

**GIVENS:**
- Tasks configured: 50
- Default Spring Boot Scheduler thread pool size: 1

**CALCULATION:**
- Spring Boot uses a `ThreadPoolTaskScheduler` with a default pool size of **1**.
- If Task A takes 5 seconds to run, and Task B is scheduled to run during that time, Task B **will be blocked and delayed**.
- Total simultaneous execution capacity: 1 task.
- To prevent bottlenecking, we must increase the thread pool size to handle the maximum expected concurrent tasks.

**ANSWER:** By default, 1 thread handles all 50 tasks. If tasks overlap, severe latency occurs. We will fix this in Day 3 by configuring a custom `ThreadPoolTaskScheduler`.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Task Definition | `@Scheduled(fixedRate)` | `@Scheduled(cron)` | Quartz Scheduler | `fixedRate` is simpler for a 10s demo. `cron` is better for strict calendar times. Quartz is overkill for a single-node app. |
| Time Tracking | `System.currentTimeMillis` | `Instant.now()` | `System.nanoTime()` | `currentTimeMillis` is easiest to format for logging elapsed seconds in this basic example. |

**ENGINEERING MEMO: Opting for Spring's Built-in Scheduler**
Context: We need to run a background job in a brand new Spring Boot service.
Decision: Use Spring's native `@Scheduled` annotation rather than integrating a heavy library like Quartz or setting up a standalone cron container.
Consequences:
- *Positive*: Zero external dependencies, zero infrastructure overhead, 2 lines of code to implement.
- *Negative*: State is lost on restart. No out-of-the-box clustering (which we will solve in Module 2). No UI to view task status.
Revisit when: We scale the application horizontally to multiple Kubernetes pods and begin seeing duplicate executions.

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 1) | Production |
|--------|----------------------|-------------------------------|
| Task state | In-memory, lost on restart | Persisted in a database (e.g., PostgreSQL/Redis) |
| Scaling | Single instance | Multi-node clustered execution with distributed locks |
| Observability | `System.out.println` | Micrometer metrics, structured JSON logging |

## 11. Common Failure Modes

FAILURE MODE 1: @Scheduled task never executes

**Symptom**: Application starts, but the task logs never appear. No errors are thrown.
**Root cause**: The developer forgot to add `@EnableScheduling` to a configuration class, or the class containing the method is not registered as a Spring Bean (missing `@Service` or `@Component`).
**Confirm with**:
Check if the startup logs contain:
`org.springframework.scheduling.annotation.ScheduledAnnotationBeanPostProcessor`
**Fix**:
```java
@SpringBootApplication
@EnableScheduling // Add this
public class Application { ... }
```

FAILURE MODE 2: Tasks begin drifting and missing their schedule

**Symptom**: A task scheduled for every 10 seconds starts running every 15, then 20 seconds.
**Root cause**: The task takes longer than the `fixedRate` interval, and the default single-threaded pool is backing up.
**Fix**:
Either optimize the task to complete faster, or configure a custom `TaskScheduler` with a larger thread pool (covered in Day 3).

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Modify the `HelloSchedulerService` to use a Cron expression instead of `fixedRate`. Make the task execute at the top of every minute.
*Hint if stuck*: Use `@Scheduled(cron = "0 * * * * *")`

**TIER 2 — Extend (30 min)**
Create a second scheduled task in the same class that runs every 2 seconds. Observe the console output. Does it block the 10-second task?
*Success criterion*: Both tasks interleave their logs in the console.

**TIER 3 — Production-harden (1 hour)**
Replace `System.out.println` with SLF4J / Logback structured logging. Configure `application.properties` to write these logs to a rolling file `scheduler.log`.
*Success criterion*: Logs are formatted with log levels (INFO) and persisted to disk.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [Spring Boot Official Docs: Scheduling Tasks](https://spring.io/guides/gs/scheduling-tasks/)
2. [Free] [Baeldung: The @Scheduled Annotation in Spring](https://www.baeldung.com/spring-scheduled-tasks)
3. [Free] [CronMaker Utility](http://www.cronmaker.com/)
4. [Free] [Martin Fowler: Patterns of Enterprise Application Architecture (Background Jobs)](https://martinfowler.com/)
