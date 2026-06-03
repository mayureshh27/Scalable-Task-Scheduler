# Day 7: Task Persistence - Choosing Your Database (RDBMS Focus)

> **The problem today solves:** Storing tasks in memory works for a hobby project. In production, a single server restart will wipe out all scheduled tasks. We need a durable storage layer that survives crashes, supports ACID transactions, and handles concurrent queries efficiently.

**Estimated time:** 2.0 hours | **Difficulty:** ★★★☆☆ | **Builds on:** Day 6
**Code:** `git checkout 7f95d5d` in `day7/task-scheduler-persistence/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 6 — Designing the Task Definition Model

**You need running:**
- Docker & Docker Compose
- JDK 17+
- The course repo checked out at SHA `7f95d5d`

**Start the environment:**
```bash
cd day7/task-scheduler-persistence
# The docker-compose will spin up Postgres
docker-compose -f docker/docker-compose.yml up -d
```

## 1. Concept — The "Why" Before the "What"

Imagine you've spent weeks building the perfect task scheduler. It handles complex schedules, manages recurring jobs beautifully, and executes tasks flawlessly. Everything works perfectly in development. Then you deploy to production, and disaster strikes - a simple server restart wipes out all your carefully configured tasks. Your users are furious, your boss is asking questions, and you're frantically trying to recreate hundreds of task definitions manually.

This nightmare scenario happens because many developers initially store task definitions in memory, thinking it's simpler. While in-memory storage works for quick prototypes, it's a ticking time bomb for any system that needs to survive restarts, crashes, or scaling events.

Real-world task schedulers like Quartz, Airflow, and even simpler systems like cron jobs all rely on persistent storage. Quartz stores job definitions in database tables, Airflow uses PostgreSQL or MySQL for its metadata, and even cron persists jobs to the filesystem. The pattern is universal: serious schedulers need serious persistence.

Why RDBMS Wins for Task Definitions:
1. **Structured Data Nature**: Task definitions follow a predictable schema—every task has a name, schedule, status, creation time, and execution parameters. 
2. **ACID Transactions**: When you're updating a task definition, you need atomicity. RDBMS transactions prevent dangerous partial states that could corrupt your scheduling system.
3. **Query Flexibility**: Production systems need complex queries: "Show me all failed tasks from the last week that belong to the payroll system and have retry counts above 3." SQL makes this straightforward.
4. **Operational Maturity**: Your database administrators know SQL. Your monitoring tools understand relational metrics.

## 2. Architecture Diagram

**Schema and App Interaction (Mermaid)**
```mermaid
graph TD
    App[Spring Boot Application] --> |JPA Repository| DB[(PostgreSQL)]
    DB --> |Table| TD[task_definitions]
    
    subgraph Flyway Migrations
        V1[V1__Create_task_definitions_table.sql]
    end
    V1 --> DB
    
    subgraph Indexes
        idx1[idx_task_definitions_status]
        idx2[idx_task_definitions_next_run]
    end
    TD -.-> idx1
    TD -.-> idx2
```

## 3. System Requirements

- **Database Engine**: PostgreSQL 14+
- **Migrations**: Flyway

## 4. Core Implementation

We use Flyway to version-control our database schema instead of relying on Hibernate's `spring.jpa.hibernate.ddl-auto=update`, which is a terrible idea for production.

### The Database Schema (`V1__Create_task_definitions_table.sql`)
```sql
-- Create sequence for task definitions
CREATE SEQUENCE IF NOT EXISTS task_definition_seq START WITH 1 INCREMENT BY 1;

-- Create task_definitions table
CREATE TABLE task_definitions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE,
    type VARCHAR(50) NOT NULL,
    schedule_expression VARCHAR(100) NOT NULL,
    payload TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'INACTIVE',
    description VARCHAR(500),
    enabled BOOLEAN NOT NULL DEFAULT true,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(50),
    updated_by VARCHAR(50)
);

-- Create indexes for better query performance
CREATE INDEX idx_task_definitions_name ON task_definitions(name);
CREATE INDEX idx_task_definitions_type ON task_definitions(type);
CREATE INDEX idx_task_definitions_status ON task_definitions(status);
CREATE INDEX idx_task_definitions_enabled ON task_definitions(enabled);
CREATE INDEX idx_task_definitions_created_at ON task_definitions(created_at);
```

## 5. Configuration Deep Dive

In `application.yml`, we configure Flyway and HikariCP connection pooling:

| Property | Value | Effect |
|----------|-------|--------|
| `spring.flyway.enabled` | `true` | Runs SQL scripts located in `db/migration` on startup. Ensures the DB schema always matches the application code expectations. |
| `spring.datasource.hikari.maximum-pool-size` | `10` | Limits the number of concurrent connections to PostgreSQL. For a scheduler polling every few seconds, a small connection pool prevents overwhelming the DB. |
| `spring.jpa.hibernate.ddl-auto` | `validate` | CRITICAL: Never use `update` in production. `validate` ensures the DB schema matches the JPA `@Entity`, but does not attempt to alter tables itself. |

## 6. Best Practices

1. **Use DB Migrations**: Never let Hibernate generate your schema in production. Tools like Flyway or Liquibase give you explicit control over indexes, constraints, and data migrations.
2. **UNIQUE constraints**: Notice `name VARCHAR(100) NOT NULL UNIQUE`. This database-level constraint prevents race conditions from creating duplicate tasks with the same name, acting as a second line of defense if application logic fails.
3. **Audit Columns**: `created_at`, `updated_at`, `created_by`. When a critical nightly job gets paused, you need to know *who* paused it and *when*.

## 7. Performance Benchmarks

```text
Benchmark: Flyway Migration vs Hibernate Auto-Update
Environment: Deployment of new version with table changes
─────────────────────────────────────────────────────
Hibernate Update:
Execution: Implicit on startup
Risk: High (Might drop columns, block tables implicitly)
─────────────────────────────────────────────────────
Flyway Migration:
Execution: Explicit SQL execution
Risk: Low (You write the exact ALTER TABLE statements)
─────────────────────────────────────────────────────
Decision: Flyway is mandatory for production persistence.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** We are executing a query `SELECT * FROM task_definitions WHERE status = 'ACTIVE' AND enabled = true` every 1 second across 5 application nodes. Will the database handle it?

**GIVENS:**
- Nodes: 5
- Frequency: 1/sec
- Total QPS: 5

**CALCULATION:**
- 5 QPS is absolutely trivial for PostgreSQL.
- With the indexes `idx_task_definitions_status` and `idx_task_definitions_enabled`, Postgres will perform an Index Only Scan or Bitmap Index Scan.
- Query execution time will likely be `< 1ms`.

**ANSWER:** The database will not even break a sweat. This architecture safely scales to dozens of nodes polling the database frequently, provided the indexes are in place.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| ID Strategy | `BIGINT AUTO_INCREMENT` | UUID v4 | CUID | Sequences/Auto-increments are highly efficient for B-Tree indexes and consume less space than UUIDs, optimizing the primary key index size. |
| Schema Tool | Flyway | Liquibase | Hibernate Auto | Flyway uses plain SQL, which DBAs prefer. Liquibase uses XML/YAML, which adds abstraction overhead. |

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 7) | Production |
|--------|----------------------|-------------------------------|
| Polling queries | `SELECT * FROM ...` | `SELECT id, status FROM ...` (Projections) to save network bandwidth. |
| DB Technology | RDBMS (PostgreSQL) | RDBMS is standard. Distributed NoSQL (Cassandra/Dynamo) used only for hyper-scale task execution histories. |

## 11. Common Failure Modes

FAILURE MODE 1: Flyway Checksum Mismatch

**Symptom**: Application fails to start. `FlywayException: Validate failed: Migrations have failed validation`.
**Root cause**: A developer modified `V1__Create_task_definitions_table.sql` *after* it was already applied to the database.
**Fix**: Never modify an applied migration. Always create a new script (e.g., `V2__Add_new_column.sql`) for schema changes.

FAILURE MODE 2: Connection Pool Exhaustion

**Symptom**: `HikariPool-1 - Connection is not available, request timed out after 30000ms`.
**Root cause**: If a task executes synchronously on the same thread that polls the DB, and the task takes 10 minutes, the DB connection is held open for 10 minutes. If 10 tasks run, the pool of 10 connections is exhausted.
**Fix**: Ensure task execution is completely decoupled from DB polling (using `@Async` or a message queue, which we will cover in Module 4).

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Connect to the Postgres instance in Docker. Run `\d task_definitions` (psql) to inspect the table schema. Verify that all indexes were created. Look at the `flyway_schema_history` table to see the migration record.

**TIER 2 — Extend (30 min)**
Create a new file `V2__Add_last_execution_time.sql` in the migrations folder. Add a `last_execution_time TIMESTAMP` column to the `task_definitions` table. Restart the application and verify Flyway successfully applies V2.

**TIER 3 — Production-harden (45 min)**
Currently, `payload` is `TEXT`. If you were using PostgreSQL specifically, you could use `JSONB`. Change the migration to use `JSONB` for the payload and update the JPA Entity using Hibernate's `@Type(JsonType.class)` to map it directly to a Java `Map` or `JsonNode`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [Flyway Documentation](https://flywaydb.org/documentation/)
2. [Free] [Vlad Mihalcea: Why you should never use hibernate.hbm2ddl.auto=update](https://vladmihalcea.com/hibernate-hbm2ddl-auto-schema/)
3. [Free] [PostgreSQL Indexing Strategies](https://www.postgresql.org/docs/current/indexes-intro.html)
