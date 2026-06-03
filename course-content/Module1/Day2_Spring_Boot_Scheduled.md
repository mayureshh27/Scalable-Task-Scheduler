# Day 2: Spring Boot's @Scheduled Annotation - The Starting Point

> **The problem today solves:** We know *how* to turn on scheduling (Day 1), but we need to execute different types of background jobs—some need strict intervals, some must wait until the last job finished, and some run at specific calendar times.

**Estimated time:** 2 hours | **Difficulty:** ★★☆☆☆ | **Builds on:** Day 1
**Code:** `git checkout ed47c3d` in `day2/task-scheduler-day2/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 1 — Introduction to Task Scheduling

**You need running:**
- JDK 17+
- The course repo checked out at SHA `ed47c3d`

**Start the environment:**
```bash
cd day2/task-scheduler-day2
./mvnw spring-boot:run
```

*Note: Day 2 includes a web dashboard at `http://localhost:8080` to visualize the execution of these tasks in real-time.*

## 1. Concept — The "Why" Before the "What"

Not all scheduled tasks have the same operational requirements. 

If you are pulling live stock ticker prices, you want it every 5 seconds exactly, regardless of how long it took to parse the last batch. But if you are performing a heavy database backup or cleanup, you absolutely **do not** want a second cleanup job to start if the first one is still running and dragging the database down. For generating a daily PDF report for users, "every 10 seconds" is useless—you need it to run exactly at 00:01 AM every day.

Spring Boot’s `@Scheduled` annotation solves this by providing three distinct scheduling semantics:
1. **fixedRate**: Fire at a strict cadence (e.g., every 5s).
2. **fixedDelay**: Fire X seconds *after* the previous execution finishes.
3. **cron**: Fire based on calendar patterns.

## 2. Architecture Diagram

**Conceptual Topology (ASCII)**
```text
[Spring App Context]
      │
      ├──▶ [Health Check] ───(fixedRate=5s)─────▶ [Execution History Queue]
      │                                                │
      ├──▶ [Cleanup Task] ───(fixedDelay=15s)───▶ [Execution History Queue]
      │                                                │
      └──▶ [Daily Report] ───(cron="0 * * * *")─▶ [Execution History Queue]
                                                       │
                                            [REST API / Web Dashboard]
```

**Component Detail (Mermaid)**
```mermaid
sequenceDiagram
    participant S as Spring Scheduler
    participant FR as HealthCheck (fixedRate)
    participant FD as Cleanup (fixedDelay)
    
    Note over S, FR: fixedRate = 5s
    S->>FR: T=0s
    Note over FR: Takes 2s
    S->>FR: T=5s (Starts exactly 5s later)
    
    Note over S, FD: fixedDelay = 15s
    S->>FD: T=0s
    Note over FD: Takes 5s (Finishes T=5s)
    S->>FD: T=20s (Starts 15s after finish)
```

## 3. System Requirements

- **Hardware**: 1 CPU core, 512MB RAM
- **JVM settings**: Default

## 4. Core Implementation

This lesson introduces three distinct methods in `TaskSchedulerService.java`.

### 4.1 Fixed Rate Scheduling
```java
// [1] Triggers every 5000ms from the START of the last execution
@Scheduled(fixedRate = 5000)
public void systemHealthCheck() {
    long startTime = System.currentTimeMillis();
    try {
        // [2] Simulate varying workload (1-3 seconds)
        Thread.sleep(1000 + (long)(Math.random() * 2000)); 
        logger.info("✅ Health Check completed");
    } catch (Exception e) {
        logger.error("❌ Health check failed", e);
    }
}
```

### 4.2 Fixed Delay Scheduling
```java
// [3] Triggers 15000ms after the END of the last execution
@Scheduled(fixedDelay = 15000)
public void performCleanup() {
    try {
        // [4] Simulates heavy cleanup (3-8 seconds)
        Thread.sleep(3000 + (long)(Math.random() * 5000));
        logger.info("🧹 Cleanup Task completed");
    } catch (Exception e) {
        // Handle error
    }
}
```

### 4.3 Cron Expressions
```java
// [5] Triggers at the 0th second of every minute (for demo purposes)
@Scheduled(cron = "0 * * * * ?") 
public void generateDailyReport() {
    try {
        Thread.sleep(2000); 
        logger.info("📊 Daily Report generated");
    } catch (Exception e) {
        // Handle error
    }
}
```

## 5. Configuration Deep Dive

| Property | Value used | Range | Effect of increasing | Effect of decreasing |
|----------|-----------|-------|---------------------|---------------------|
| `fixedRate` | `5000` | `> 0` ms | Runs less frequently. | Runs more frequently. High risk of overlapping tasks if execution time > rate. |
| `fixedDelay`| `15000` | `> 0` ms | Waits longer between runs. | Less waiting. Safe from overlaps, but higher CPU utilization. |
| `cron` | `0 * * * * ?` | Cron string | (e.g., `0 0 1 * * ?` = 1AM daily) | (e.g., `* * * * * ?` = every second) |

## 6. Best Practices

1. **Use `fixedDelay` for stateful or heavy jobs**
   - **Why**: Prevents multiple heavy jobs from running concurrently and choking the database or memory.
   - **Failure Story**: A batch job takes 3 minutes but has a `fixedRate` of 1 minute. Slowly, threads pile up until an `OutOfMemoryError` crashes the node.

2. **Always externalize cron expressions**
   - **Why**: You shouldn't need to recompile the app to change a schedule.
   - **Enforcement**: Use `@Scheduled(cron = "${app.report.schedule}")` and define the value in `application.properties`.

3. **Time zone awareness for Cron**
   - **Why**: `0 0 9 * * *` means 9 AM. But 9 AM in which timezone? Server time? UTC?
   - **Enforcement**: Use `@Scheduled(cron = "0 0 9 * * *", zone = "America/New_York")`.

4. **Understand Cron Syntax differences**
   - **Why**: Spring's cron syntax extends standard UNIX cron by adding a sixth field for *seconds* (at the beginning).
   - **Rule**: Standard Unix: `Min Hour Day Month DayOfWeek`. Spring: `Sec Min Hour Day Month DayOfWeek`.

5. **Isolate Scheduled Beans**
   - **Why**: Mixing REST controller logic with scheduled methods breaks separation of concerns.
   - **Code**: Place `@Scheduled` methods in dedicated `@Service` or `@Component` classes.

## 7. Performance Benchmarks

*Since we simulate work with `Thread.sleep`, true throughput is artificial. But we can observe drift.*

```text
Benchmark: fixedRate vs fixedDelay Thread Utilization
Environment: Spring Default Single-Thread Scheduler
─────────────────────────────────────────────────────
Time T=0: HealthCheck (fixedRate=5s) starts. Takes 2s.
Time T=2: HealthCheck finishes.
Time T=2: Cleanup (fixedDelay=15s) starts (delayed because thread was busy). Takes 5s.
Time T=7: Cleanup finishes.
Time T=7: HealthCheck (which was scheduled for T=5) finally fires, 2 seconds late!
─────────────────────────────────────────────────────
Decision: By default, Spring handles `@Scheduled` with exactly 1 thread. If one task sleeps, all others are blocked. 
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** We are building a polling service that fetches new orders via API every 500ms using `fixedDelay`.

**GIVENS:**
- API Response Time: 200ms
- Parsing & Saving to DB: 300ms
- Total task execution time: 500ms
- `fixedDelay`: 500ms

**CALCULATION:**
- Time between start of Job 1 and start of Job 2:
- Execution (500ms) + Delay (500ms) = 1000ms
- The job actually fires **once per second**, not twice per second.
- If we used `fixedRate=500ms`, and it takes 500ms, the next job triggers immediately, yielding **two per second**.

**ANSWER:** Use `fixedRate` if you need a guaranteed number of operations per second. Use `fixedDelay` if you need a guaranteed "cool down" period between network calls to prevent rate-limiting yourself.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Schedule Definition | Hardcoded annotations | Externalized config (`${}`) | Database-driven | Hardcoded is fine for a quick demo, but production requires dynamic scheduling (which we tackle in Day 9). |

**ENGINEERING MEMO: The Single-Thread Trap**
Context: We noticed in Section 7 that `Cleanup` blocked `HealthCheck`.
Decision: For Day 2, we leave it as default to explicitly demonstrate the blocking behavior.
Consequences:
- *Negative*: Tasks drift from their intended schedules if any other task runs long.
- *Positive*: It serves as a forcing function to understand Java Concurrency and Thread Pools, which we will solve in Day 3.

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 2) | Production |
|--------|----------------------|-------------------------------|
| Cron Strings | Hardcoded `"0 * * * * ?"` | Pulled from Config Server/HashiCorp Vault, evaluated dynamically |
| Time zones | Default server time | Explicitly defined UTC `zone = "UTC"` |
| Task History | `ConcurrentLinkedQueue` in memory | Distributed datastore (Elasticsearch / Postgres) |

## 11. Common Failure Modes

FAILURE MODE 1: Cron expression throws exception on startup

**Symptom**: App crashes on startup with `java.lang.IllegalArgumentException: Cron expression must consist of 6 fields`.
**Root cause**: You copied a 5-field UNIX cron expression from the internet (e.g., `0 * * * *`). Spring expects 6 fields (Seconds, Minutes, Hours, Day of month, Month, Day of week).
**Fix**:
Add the seconds field. `0 0 * * * *` (run at second 0 of every minute).

FAILURE MODE 2: `fixedRate` tasks piling up / overlapping

**Symptom**: Memory usage spikes and thread pool exhausts.
**Root cause**: Task takes 10 seconds, but `fixedRate` is 5 seconds. If `@Async` is also enabled, a new thread spawns every 5 seconds indefinitely until the app runs out of memory.
**Fix**:
Change to `fixedDelay`, or ensure the task has strict timeouts on HTTP/DB calls.

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (30 min)**
Open `TaskSchedulerService.java`. Change the `generateDailyReport` cron to run every 10 seconds. Check the UI dashboard to watch it execute.
*Hint if stuck*: `"*/10 * * * * *"`

**TIER 2 — Extend (1 hour)**
Add a new task: `purgeLogs()`. It should run with a `fixedDelay` of 8 seconds. Simulate a very long run time (sleep for 15 seconds). Watch the dashboard and observe how it destroys the schedules of the `HealthCheck` and `DailyReport` tasks.

**TIER 3 — Production-harden (30 min)**
Externalize all three schedule values (`5000`, `15000`, and the `cron` string) into `application.properties`. Inject them into the `@Scheduled` annotations.
*Success criterion*: You can change the intervals without recompiling the Java code.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [Spring Documentation: Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
2. [Free] [CronTrigger Reference](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/support/CronTrigger.html)
3. [Free] [Baeldung: A Guide To Cron Expressions](https://www.baeldung.com/cron-expressions)
