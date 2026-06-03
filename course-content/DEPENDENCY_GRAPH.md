# Lesson Dependency Graph

This graph shows the conceptual progression of the course. You should ideally proceed chronologically.

```text
Day 1 (Intro)
 └── Day 2 (@Scheduled)
      └── Day 3 (ThreadPoolTaskScheduler)
           └── Day 4 (Limitations & Single-Instance Problem)
                └── Day 5 (Need for Distributed Scheduler)
                     ├── Day 6 (Task Definition Model)
                     │    ├── Day 7 (Task Persistence)
                     │    │    ├── Day 8 (Task Management API)
                     │    │    └── Day 9 (Dynamic Scheduling)
                     │    │         └── Day 10 (Runnable and Callable)
                     │    │              ├── Day 11 (Distributed Lock Problem)
                     │    │              │    ├── Day 12 (DB Pessimistic Lock)
                     │    │              │    ├── Day 13 (DB Optimistic Lock)
                     │    │              │    ├── Day 14 (Redis Lock)
                     │    │              │    └── Day 15 (Redlock Algorithm)
                     │    │              │
                     │    │              └── Day 16 (Leader Election)
                     │    │                   ├── Day 17 (DB Leader Election)
                     │    │                   ├── Day 18 (Leader Failover)
                     │    │                   └── Day 19 (Spring Cloud Commons)
                     │    │                        └── Day 20 (Idempotency)
                     │    │                             └── Day 21 (Execution Tracking)
                     │    │                                  └── Day 22 (Task Statuses)
                     │    │                                       └── Day 23 (Basic Error Handling)
                     │    │                                            ├── Day 24 (Exponential Backoff)
                     │    │                                            ├── Day 25 (Spring Retry)
                     │    │                                            ├── Day 26 (DLQ)
                     │    │                                            └── Day 27 (Circuit Breaker)
                     │    │
                     │    └── ... (Continues through Day 60)
```
