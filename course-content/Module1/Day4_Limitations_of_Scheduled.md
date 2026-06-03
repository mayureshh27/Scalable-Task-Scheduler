# Day 4: Limitations of @Scheduled in a Distributed Environment

> **The problem today solves:** Our application is successful, so we spun up three instances of it behind a load balancer to handle web traffic. Suddenly, our customers are being billed three times for their monthly subscriptions!

**Estimated time:** 1.5 hours | **Difficulty:** ★★★☆☆ | **Builds on:** Day 3
**Code:** `git checkout 50d9d1e` in `day4/scheduled-duplication-demo/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 3 — Understanding ThreadPoolTaskScheduler

**You need running:**
- Docker & Docker Compose
- The course repo checked out at SHA `50d9d1e`

**Start the environment:**
```bash
cd day4/scheduled-duplication-demo
./scripts/start.sh
```

*This script uses `docker-compose up --scale app=3` to simulate a distributed environment with 3 identical instances running alongside a PostgreSQL database.*

## 1. Concept — The "Why" Before the "What"

So far, we have built a highly optimized scheduling engine running inside a single Java Virtual Machine (JVM). This is known as a **Single-Instance Deployment**.

However, modern cloud-native applications are designed to be stateless and horizontally scalable. If web traffic increases, Kubernetes or AWS Auto Scaling will spin up a second, third, or fourth instance of your application. 

When you scale a Spring Boot application horizontally, **every single instance runs its own scheduler completely unaware of the others.** If you have a `@Scheduled(cron = "0 0 1 * * *")` method to bill customers at 1:00 AM, and you have 3 instances running, at exactly 1:00 AM, all 3 instances will wake up, query the database, and charge the customers. This is catastrophic.

You cannot solve this with Java thread pools (`ThreadPoolTaskScheduler`) because threads cannot talk across different servers. We need to move from in-memory scheduling to **Distributed Scheduling**.

## 2. Architecture Diagram

**Conceptual Topology (ASCII)**
```text
                  [User Traffic]
                        │
                [Load Balancer]
                        │
     ┌──────────────────┼──────────────────┐
     ▼                  ▼                  ▼
[Instance 1]       [Instance 2]       [Instance 3]
 ├── web thread     ├── web thread     ├── web thread
 │                  │                  │
 └── @Scheduled     └── @Scheduled     └── @Scheduled
     (Fires!)           (Fires!)           (Fires!)
        │                  │                  │
        └───────┬──────────┴──────────┬───────┘
                ▼                     ▼
        [Duplicate Bill]      [Duplicate Bill]
```

**Component Detail (Mermaid)**
```mermaid
sequenceDiagram
    participant I1 as Instance 1
    participant I2 as Instance 2
    participant DB as PostgreSQL
    participant Bank as Payment Gateway

    Note over I1, I2: 1:00 AM triggers on both servers
    I1->>DB: SELECT * FROM customers WHERE billed = false
    I2->>DB: SELECT * FROM customers WHERE billed = false
    
    DB-->>I1: Returns Customer A
    DB-->>I2: Returns Customer A
    
    I1->>Bank: Charge Customer A $50
    I2->>Bank: Charge Customer A $50
    
    Bank-->>I1: Success
    Bank-->>I2: Success
    
    I1->>DB: UPDATE customers SET billed = true
    I2->>DB: UPDATE customers SET billed = true
```

## 3. System Requirements

- **Docker**: Required to easily run multiple instances sharing the same PostgreSQL database.
- **Port mapping**: Ensure ports 8081, 8082, and 8083 are free on your host machine to view the individual dashboards.

## 4. Core Implementation

Let's examine the catastrophic code in `ProblematicScheduledService.java`.

### The Problematic Code

```java
@Service
public class ProblematicScheduledService {
    
    @Value("${app.instance.id:UNKNOWN}")
    private String instanceId; // Injected via Docker Compose environment variable
    
    // [1] Every instance will trigger this method simultaneously
    @Scheduled(cron = "0 */2 * * * *")
    public void generateDailyReport() {
        logger.error("🚨 DUPLICATE ALERT: Instance {} executing generateDailyReport", instanceId);
        
        try {
            // [2] All instances do the heavy lifting
            Thread.sleep(1000); 
            
            // [3] All instances write to the shared database
            TaskExecutionRecord record = new TaskExecutionRecord(
                "DAILY_REPORT_GENERATION", 
                instanceId, 
                LocalDateTime.now(), 
                "COMPLETED",
                "Generated daily sales report with 1,000 records processed"
            );
            taskExecutionRepository.save(record);
            
        } catch (Exception e) {
            // Error handling omitted
        }
    }
}
```

## 5. Configuration Deep Dive

This lesson relies on Docker Compose configuration rather than Spring configuration. Let's look at how we force the problem to manifest:

| Docker Property | Value | Effect |
|-----------------|-------|--------|
| `deploy.replicas` | `3` | Tells Docker Compose to run 3 exact clones of the application container. |
| `environment.APP_INSTANCE_ID` | `node-{{.Task.Slot}}` | Dynamically injects an ID so we know which clone is doing the work. |
| `depends_on` | `postgres` | Ensures the shared database is up before the clones start hammering it. |

## 6. Best Practices (For identifying the issue)

1. **Log the Instance/Pod ID**
   - **Why**: When you see duplicate executions in Kibana or Splunk, you need to know if it's one JVM firing twice, or two JVMs firing once.
   - **Enforcement**: Use MDC (Mapped Diagnostic Context) to attach `host_name` or `pod_ip` to every log line.

2. **Never scale a cron-heavy app horizontally without locking**
   - **Why**: Basic `@Scheduled` is fundamentally incompatible with horizontal scaling.
   - **Failure Story**: A team deployed their monolithic app to a 10-node auto-scaling group for Black Friday. Their daily marketing email was sent to 500,000 users 10 times in one second, getting their domain permanently blacklisted as spam.

## 7. Performance Benchmarks

```text
Benchmark: Database writes during scheduled execution
Environment: 3 Spring Boot instances, 1 shared PostgreSQL DB
─────────────────────────────────────────────────────
Target: 1 report generated per schedule.
Result: 
Instance 1: writes 1 record.
Instance 2: writes 1 record.
Instance 3: writes 1 record.
Total IOPS: 3x expected.
Total processing time: 3x expected CPU cycles burned across the fleet.
─────────────────────────────────────────────────────
Decision: Horizontal scaling without distributed locks wastes compute resources and causes data corruption.
```

## 8. Back-of-Envelope Calculation

**SCENARIO:** What is the financial impact of this bug?

**GIVENS:**
- Application instances: 5
- Scheduled task: Monthly Subscription Billing ($15 / user)
- Active Users: 10,000

**CALCULATION:**
- Expected revenue: 10,000 * $15 = $150,000
- Actual charges processed: 5 instances * 10,000 = 50,000 API calls to Stripe
- Actual revenue collected: $750,000 ($600,000 overcharged)
- Refund fees (Stripe keeps fixed fees): 40,000 refunds * $0.30 fee = **-$12,000 direct loss**, plus massive customer churn and potential legal action.

**ANSWER:** The "Single-Instance Problem" is not a minor bug; it is a company-ending architectural flaw if dealing with payments, emails, or data deletion.

## 9. Engineering Choices & Tradeoffs

| Decision | Choice made | Alternative A | Alternative B | Why this choice |
|----------|------------|--------------|--------------|-----------------|
| Scaling approach | Horizontal (Clones) | Vertical (Bigger server) | Microservices | Horizontal scaling is the industry standard for high availability. We must fix the scheduler to adapt to this architecture, rather than restricting the app to a single server. |

## 10. Course vs. Production Reality

| Aspect | Course implementation (Day 4) | Production |
|--------|----------------------|-------------------------------|
| Container Orchestration | Docker Compose | Kubernetes (`Deployment` with `replicas: 3`) |
| Shared State | Single Postgres Container | Managed RDS / Aurora Cluster |

## 11. Common Failure Modes

FAILURE MODE 1: Database Deadlocks

**Symptom**: `org.postgresql.util.PSQLException: ERROR: deadlock detected`
**Root cause**: Three instances wake up at the exact same millisecond and try to `UPDATE customers SET status = 'INACTIVE' WHERE id = 5`. They grab locks in different orders depending on index traversal, deadlocking the DB.
**Fix**: 
You cannot fix this with database tuning alone. You must prevent multiple instances from running the task simultaneously (Module 2).

FAILURE MODE 2: Race conditions on external APIs

**Symptom**: External API returns HTTP 429 Too Many Requests or HTTP 409 Conflict.
**Root cause**: All instances hit an external API simultaneously.
**Fix**:
Implement a Distributed Lock or Leader Election before calling the API.

## 12. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Run `./scripts/start.sh`. Navigate to `http://localhost:8080/dashboard`. Watch the dashboard for 3 minutes. You will see three entries for every scheduled task (one from Node 1, Node 2, and Node 3).

**TIER 2 — Extend (30 min)**
Open `docker-compose.yml` and scale the `app` service to 5 replicas. Restart the environment. Verify the dashboard now shows 5 duplicate executions for every task.

**TIER 3 — Production-harden (Mental Exercise)**
Without looking ahead to Day 5, sketch out on a piece of paper how you might use the shared PostgreSQL database to stop Node 2 and Node 3 from running the task if Node 1 is already running it. What new SQL tables or queries would you need?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 13. Further Reading

1. [Free] [DDIA (Kleppmann) - Chapter 8: The Trouble with Distributed Systems](https://dataintensive.net/)
2. [Free] [Spring Framework Issues: @Scheduled in a cluster](https://github.com/spring-projects/spring-framework/issues/21295) (Read the community discussions)
3. [Free] [High Scalability: The Architecture of Distributed Systems](http://highscalability.com/)
