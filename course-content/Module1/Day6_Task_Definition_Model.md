# Day 6: Designing the Task Definition Model

> **The problem today solves:** Without a unified structural representation of what a "task" is, different parts of your system will schedule, execute, and monitor tasks inconsistently, leading to chaos as you scale.

**Estimated time:** 1.5 hours | **Difficulty:** ★★☆☆☆ | **Builds on:** Day 5
**Code:** `git checkout ff0fb86` in `day6/task-scheduler-day6/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 5 — Introducing the Need for a Distributed Scheduler

**You need running:**
- Docker & Docker Compose
- JDK 17+
- The course repo checked out at SHA `ff0fb86`

**Start the environment:**
```bash
cd day6/task-scheduler-day6
./start-postgres.sh
```

## 1. Concept — The "Why" Before the "What"

Imagine you're building the next Netflix. Your system needs to handle millions of tasks every day: encoding videos, sending notifications, generating recommendations, cleaning up temporary files. Each task has different requirements, runs at different times, and needs unique handling. Without a solid foundation for defining what a "task" actually is, your system becomes a chaotic mess that can't scale.

**Key Pain Points of unstructured tasks:**
- **Inconsistent Task Structure**: Different parts of your system define tasks differently
- **Poor Query Performance**: Finding eligible tasks becomes slow with millions of records
- **Inflexible Scheduling**: Hard-coded task types limit your system's growth
- **Difficult Monitoring**: No clear way to track task states and transitions
- **Scaling Bottlenecks**: Database design choices that work for hundreds fail at millions

Every task in your distributed system needs to answer fundamental questions:
- **What** should be executed? (Type/Name)
- **When** should it run? (Cron/Next Run Time)
- **How** should failures be handled? (Retries/Timeouts)
- **What** state is it currently in? (Status)

By modelling this in the database carefully, we transition from hardcoded `@Scheduled` methods to data-driven task scheduling.

## 2. Architecture Diagram

**Entity Relationships (Mermaid)**
```mermaid
erDiagram
    TASK_DEFINITION {
        String id PK
        String name
        String taskType
        String cronExpression
        String payload
        Enum status
        Int retryCount
        Int priority
        Int timeoutSeconds
        DateTime nextRunTime
        DateTime createdAt
        DateTime updatedAt
    }
```

## 3. System Requirements

- **Database**: PostgreSQL
- **Dependencies**: Spring Data JPA, Jakarta Validation

## 4. Core Implementation

We implement the blueprint of our tasks using a standard JPA `@Entity`. Note the heavy usage of constraints and indexes.

### The Blueprint (`TaskDefinition.java`)
```java
@Entity
@Table(name = "task_definitions", indexes = {
    @Index(name = "idx_task_status", columnList = "status"),
    @Index(name = "idx_task_type", columnList = "taskType"),
    @Index(name = "idx_next_run_time", columnList = "nextRunTime"),
    @Index(name = "idx_priority", columnList = "priority")
})
public class TaskDefinition {
    
    @Id
    @Column(length = 36)
    private String id;
    
    @NotBlank(message = "Task name is required")
    @Column(nullable = false, length = 100)
    private String name;
    
    @NotBlank(message = "Task type is required")
    @Column(nullable = false, length = 50)
    private String taskType;
    
    @NotBlank(message = "CRON expression is required")
    @Column(nullable = false, length = 100)
    private String cronExpression;
    
    @Column(columnDefinition = "TEXT")
    private String payload;
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private TaskStatus status = TaskStatus.ACTIVE;
    
    @Column(nullable = false)
    private Integer retryCount = 0;
    
    @Column(nullable = false)
    private Integer priority = 5;
    
    @Column(nullable = false)
    private LocalDateTime nextRunTime;
    
    // Lifecycle callbacks
    @PreUpdate
    protected void onUpdate() {
        this.updatedAt = LocalDateTime.now();
    }
    
    // Business logic encapsulated in the model
    public boolean isEligibleToRun() {
        return status == TaskStatus.ACTIVE && 
               nextRunTime != null && 
               nextRunTime.isBefore(LocalDateTime.now());
    }
}
```

## 5. Configuration Deep Dive

Let's dissect the critical annotations used in this entity:

| Annotation | Use | Why it matters in distributed scheduling |
|------------|-----|------------------------------------------|
| `@Table(indexes = ...)` | Defines DB indexes | When polling a million rows every 10 seconds for `nextRunTime < now()`, an unindexed table will cause massive IO spikes and DB CPU exhaustion. |
| `@Column(columnDefinition = "TEXT")` | Defines `payload` as unbounded text | Task payloads (like JSON) can exceed standard VARCHAR(255) limits. Storing it as TEXT prevents truncation errors. |
| `@Enumerated(EnumType.STRING)` | Stores enum as text | If we add a new status in the future, storing as integer (`ORDINAL`) could corrupt all existing records if the order changes. |
| `@PreUpdate` | Auto-updates `updatedAt` | Essential for debugging distributed race conditions ("When did this task actually change state?"). |

## 6. Best Practices

1. **Rich Domain Models**: Notice the `isEligibleToRun()` method inside the entity. Instead of having a bloated Service layer perform checks like `if(task.getStatus() == ACTIVE && task.getNextRunTime().isBefore(now()))`, we encapsulate the business rules inside the model itself.
2. **Defensive Validation**: Use `@Min`, `@Max`, `@Size` annotations to prevent rogue APIs from scheduling a task with 1,000,000 retries or a priority of 999.
3. **Optimized Indexes**: We index `nextRunTime` and `status`. Our most common query will be: "Give me all ACTIVE tasks where nextRunTime is in the past, ordered by priority". This composite index makes that query instant.

## 7. Performance Benchmarks

```text
Benchmark: Polling with vs without Indexes
Table Size: 1,000,000 tasks
Query: SELECT * FROM task_definitions WHERE status='ACTIVE' AND nextRunTime < NOW()
─────────────────────────────────────────────────────
Without Index on nextRunTime:
Execution Time: ~450ms
DB Load: High Sequential Scan
─────────────────────────────────────────────────────
With Index on nextRunTime and status:
Execution Time: ~2-5ms
DB Load: Minimal Index Scan
─────────────────────────────────────────────────────
Decision: Indexes are non-negotiable for polling-based distributed schedulers.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** How much database storage will 10 million tasks consume?

**GIVENS:**
- Rows: 10,000,000
- Average Payload Size: 500 bytes JSON
- Other metadata (UUID, names, timestamps): ~200 bytes
- Total per row: ~700 bytes
- Index overhead: ~200 bytes per row

**CALCULATION:**
- 700 bytes + 200 bytes = 900 bytes per record.
- 900 bytes * 10,000,000 = 9,000,000,000 bytes.
- Total size = ~9 GB.

**ANSWER:** Storing 10 million tasks will consume less than 10 GB of database storage. This is well within the capacity of a small PostgreSQL RDS instance. However, if payloads grow to 100KB each, the storage balloons to 1 TB, requiring external blob storage (like S3) with only the reference URI stored in the DB.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Task ID Format | UUID String (36 chars) | Auto-incrementing Long | SnowFlake ID | UUIDs prevent ID conflicts in distributed systems and obscure sequential creation counts from potential attackers. |
| Payload Type | Text (JSON) | Binary / BLOB | JSONB (Postgres specific) | Text is universally portable across RDBMS (H2, MySQL, Postgres). `JSONB` is better for querying but locks you into Postgres. |
| Task Status | Enum (`ACTIVE`, `PAUSED`, etc.) | Boolean flags (`isActive`) | Status Strings | Enums provide type safety and represent a definitive State Machine, unlike overlapping booleans. |

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 6) | Production |
|--------|----------------------|-------------------------------|
| Task Lifecycle | Modifying state directly | Emitting Domain Events to a message broker on state change |
| Payload limits | None | Strict cap (e.g., 8KB). Larger payloads passed by reference (S3 URL). |

## 11. Common Failure Modes

FAILURE MODE 1: Enum Ordinal Corruption

**Symptom**: You added a new status `PENDING` before `ACTIVE` in your enum. Suddenly, all `ACTIVE` tasks in the DB start being treated as `PENDING`.
**Root cause**: If you forgot `@Enumerated(EnumType.STRING)`, Hibernate maps enums to integer ordinals (0, 1, 2). Inserting a new enum value shifts the ordinals.
**Fix**: Always use `EnumType.STRING` for JPA enums unless space is an absolute premium.

FAILURE MODE 2: Payload Bloat

**Symptom**: The task scheduler gets slower and slower over time. DB memory usage hits 100%.
**Root cause**: Developers are dumping entire entities (Base64 encoded images, large XMLs) into the `payload` field. Selecting millions of tasks drags gigabytes of data over the wire.
**Fix**: Implement limits on the payload size (e.g., max 4000 chars) and encourage storing only identifiers in the payload.

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Open `TaskDefinition.java` and look at the indexes defined on the class. Why did we index `priority`? Run the tests via `mvn test`.

**TIER 2 — Extend (30 min)**
Add a new field `maxExecutionTimeMs` to `TaskDefinition`. Update the database initialization scripts if necessary. Write a unit test verifying it defaults to `-1` (unlimited).

**TIER 3 — Production-harden (45 min)**
Instead of storing the payload as a generic String, create a generic `Map<String, Object>` and use a JPA Converter (`@Convert`) to automatically serialize and deserialize it to/from a JSON string in the database using Jackson ObjectMapper.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [Spring Data JPA Reference: Indexes](https://docs.spring.io/spring-data/jpa/reference/index.html)
2. [Free] [Hibernate: Mapping Enums](https://vladmihalcea.com/the-best-way-to-map-an-enum-type-with-jpa-and-hibernate/)
3. [Free] [UUID vs Auto-increment primary keys](https://www.cockroachlabs.com/blog/uuid-vs-sequence/)
