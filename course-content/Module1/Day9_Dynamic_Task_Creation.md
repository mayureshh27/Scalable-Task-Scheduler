# Day 9: Dynamic Task Creation and Scheduling

> **The problem today solves:** Static `@Scheduled` annotations require code changes and redeployments every time you want to add, change, or remove a schedule. We need a system that reads task definitions from our database and dynamically creates, manages, and cancels schedules at runtime without bringing the system down.

**Estimated time:** 2.0 hours | **Difficulty:** ★★★☆☆ | **Builds on:** Day 8
**Code:** `git checkout d7b6cde` in `day9/dynamic-task-scheduler/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 8 — Building Your First Task Management API

**You need running:**
- Docker & Docker Compose (PostgreSQL)
- JDK 17+
- The course repo checked out at SHA `d7b6cde`

**Start the environment:**
```bash
cd day9/dynamic-task-scheduler
./start.sh
```

## 1. Concept — The "Why" Before the "What"

Imagine you're building a system like GitHub Actions, AWS Lambda schedulers, or Jenkins. Users need to create scheduled tasks *dynamically* - not hardcoded in your source code. A customer wants to schedule a report every Friday at 3 PM, another needs data backup every 6 hours, and a third wants a reminder system that triggers based on database changes.

Static `@Scheduled` annotations can't handle this—they are evaluated strictly at compile/startup time.

To solve this, we will use Spring's underlying `TaskScheduler` interface directly, which allows us to:
- **Schedule tasks at runtime**
- **Keep a reference to the `ScheduledFuture`**
- **Cancel or reschedule tasks programmatically** based on API events.

## 2. Architecture Diagram

**Dynamic Scheduling Workflow (Mermaid)**
```mermaid
sequenceDiagram
    participant API as REST API
    participant DB as Database
    participant Service as DynamicTaskScheduler
    participant ThreadPool as TaskScheduler (ThreadPool)

    Service->>DB: @PostConstruct findActiveTasks()
    DB-->>Service: List<TaskDefinition>
    loop For each task
        Service->>ThreadPool: schedule(Runnable, CronTrigger)
        ThreadPool-->>Service: ScheduledFuture
        Service->>Service: Store in Map<taskId, ScheduledFuture>
    end

    API->>Service: cancelTask(taskId)
    Service->>Service: future = Map.get(taskId)
    Service->>ThreadPool: future.cancel(true)
    Service->>Service: Map.remove(taskId)
```

## 3. System Requirements

- **Dependencies**: Spring Context (`org.springframework.scheduling.TaskScheduler`)
- **Data Structures**: `ConcurrentHashMap` for thread-safe state management

## 4. Core Implementation

The heart of our system is the `DynamicTaskScheduler` service. It bridges our JPA entities with Spring's multithreading engine.

### The Dynamic Orchestrator (`DynamicTaskScheduler.java`)
```java
@Service
public class DynamicTaskScheduler {
    
    private final TaskScheduler taskScheduler;
    private final TaskDefinitionRepository taskRepository;
    
    // Thread-safe map to keep track of running tasks so we can cancel them
    private final Map<Long, ScheduledFuture<?>> scheduledTasks = new ConcurrentHashMap<>();
    
    @PostConstruct
    public void initializeScheduler() {
        // Load all tasks from DB on startup
        List<TaskDefinition> activeTasks = taskRepository.findActiveTasks();
        for (TaskDefinition task : activeTasks) {
            scheduleTask(task);
        }
    }
    
    @PreDestroy
    public void cleanup() {
        // Graceful shutdown: cancel all running timers
        scheduledTasks.values().forEach(future -> future.cancel(true));
        scheduledTasks.clear();
    }
    
    public void scheduleTask(TaskDefinition taskDef) {
        Runnable taskRunnable = () -> executeTask(taskDef);
        CronTrigger cronTrigger = new CronTrigger(taskDef.getCronExpression());
        
        // Schedule the task and save the Future pointer
        ScheduledFuture<?> scheduledFuture = taskScheduler.schedule(taskRunnable, cronTrigger);
        scheduledTasks.put(taskDef.getId(), scheduledFuture);
    }
    
    public void cancelTask(Long taskId) {
        ScheduledFuture<?> future = scheduledTasks.remove(taskId);
        if (future != null && !future.isCancelled()) {
            future.cancel(true); // Interrupt the running thread if necessary
        }
    }
    
    public void rescheduleTask(TaskDefinition taskDef) {
        cancelTask(taskDef.getId());
        if (taskDef.getStatus() == TaskDefinition.TaskStatus.ACTIVE) {
            scheduleTask(taskDef);
        }
    }
}
```

## 5. Configuration Deep Dive

**Thread Safety with `ConcurrentHashMap`**: 
We use `ConcurrentHashMap` because REST API threads might be calling `cancelTask()` at the exact same moment a scheduled thread is trying to access the map or remove itself upon completion. A standard `HashMap` would throw `ConcurrentModificationException` or corrupt internal state under load.

**Graceful Shutdown (`@PreDestroy`)**:
When the application context closes, we loop through the map and call `.cancel(true)` on every `ScheduledFuture`. This sends an interrupt signal to the threads running the tasks, preventing the Java process from hanging indefinitely during deployment rollouts.

## 6. Best Practices

1. **Decouple Task Execution**: Notice that the `executeTask()` method acts as a router. In production, this method shouldn't contain heavy logic. It should either call a dedicated service or drop a message onto a queue (like Kafka/RabbitMQ).
2. **Defensive Scheduling**: Always validate the CRON expression *before* attempting to schedule it. If a bad cron expression makes it into the DB, it could crash the `@PostConstruct` initialization loop, taking down your entire application on startup.
3. **Stateless Operations**: If your server crashes, the in-memory `ConcurrentHashMap` is lost. That is exactly why we rely on the Database as the source of truth during `@PostConstruct`.

## 7. Performance Benchmarks

```text
Benchmark: In-Memory Map Lookups vs Database Polling
Scenario: Checking if a task is currently running (10,000 tasks)
─────────────────────────────────────────────────────
Database Polling (SELECT count(*) WHERE status='RUNNING'):
Execution Time: ~15-30ms per check
DB Load: High if checked frequently
─────────────────────────────────────────────────────
ConcurrentHashMap Lookup (scheduledTasks.get(id)):
Execution Time: O(1) ~0.001ms
DB Load: Zero
─────────────────────────────────────────────────────
Decision: Keep references to `ScheduledFuture` in memory for instantaneous lifecycle management, but persist state to DB for durability.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** How much RAM does `ConcurrentHashMap<Long, ScheduledFuture<?>>` consume for 100,000 tasks?

**GIVENS:**
- 100,000 entries
- Map Entry overhead (Java): ~32 bytes
- Long wrapper (Key): 24 bytes
- ScheduledFuture object (Value): ~40 bytes
- Total per entry: ~96 bytes

**CALCULATION:**
- 100,000 * 96 bytes = 9,600,000 bytes
- ~9.6 Megabytes

**ANSWER:** Storing 100,000 task futures in memory consumes less than 10MB of RAM. The bottleneck will be the `ThreadPoolTaskScheduler` thread count, not the memory footprint of the futures map.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Task Mapping | `ConcurrentHashMap` | DB `status='SCHEDULED'` polling | Guava Cache | We need strict O(1) cancellation capabilities. DB polling introduces delays. Guava cache is overkill since we don't evict based on time. |
| Cancellation | `future.cancel(true)` | `future.cancel(false)` | Flag checking | Passing `true` allows Spring to interrupt the underlying thread if it's currently running (e.g., blocking on I/O). |

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 9) | Production |
|--------|----------------------|-------------------------------|
| Architecture | Single Node Memory Map | The map only knows about tasks on *this* specific JVM. In a cluster, calling `cancelTask` via API might hit Node B, but the task is running on Node A. This requires a message bus (Redis Pub/Sub) to broadcast cancellation events to all nodes. |

## 11. Common Failure Modes

FAILURE MODE 1: Zombie Tasks

**Symptom**: You update a task's cron expression in the database manually via SQL, but the task keeps running on the old schedule.
**Root cause**: The `DynamicTaskScheduler` map still holds the old `ScheduledFuture`. The database update didn't trigger `rescheduleTask()`.
**Fix**: Never update schedules directly in the DB. Always go through the API, which coordinates the DB update *and* the memory map update.

FAILURE MODE 2: Startup Crash Loop

**Symptom**: The application crashes immediately upon startup with `IllegalArgumentException: Invalid cron expression`.
**Root cause**: A malformed cron string bypassed API validation and is sitting in the database. When `@PostConstruct` tries to load it, `new CronTrigger(badCron)` throws an exception, aborting the Spring context initialization.
**Fix**: Catch exceptions inside the `for` loop in `loadAndScheduleActiveTasks()` and mark the specific task as `ERROR` in the DB, allowing the rest of the application to boot successfully.

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Open `DynamicTaskScheduler.java`. Put a breakpoint on the `scheduleTask()` method. Use the API to create a new task and watch how Spring creates a `ScheduledFuture` and puts it into the map.

**TIER 2 — Extend (30 min)**
The current implementation doesn't remove completed tasks from the `scheduledTasks` map if they are non-recurring (e.g., run once at a specific date). Implement a cleanup mechanism that removes a task ID from the map after its final execution.

**TIER 3 — Production-harden (45 min)**
Integrate the REST API from Day 8 with the `DynamicTaskScheduler`. When `PUT /tasks/{id}` is called to update a cron expression, ensure that `rescheduleTask(taskDef)` is invoked so the changes take effect immediately without a restart.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [Spring TaskScheduler API documentation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/TaskScheduler.html)
2. [Free] [Java ScheduledFuture](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ScheduledFuture.html)
3. [Free] [Understanding ConcurrentHashMap](https://www.baeldung.com/java-concurrent-map)
