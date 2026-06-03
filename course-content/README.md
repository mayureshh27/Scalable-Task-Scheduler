# Distributed Task Scheduler: Self-Study Edition
Lessons: 60 total | Estimated time: 11 weeks at 2-3 hr/day

## Prerequisites
- **Java 17+** (`java -version` should show 17+)
- **Docker & Docker Compose** (for running databases, Redis, Kafka, etc. - allocate at least 4GB RAM)
- **Maven** (included via wrapper `mvnw` in the repo)
- **Git** (to switch between lessons)

## How to use this course
This is a comprehensive, 60-day curriculum taking you from a simple `@Scheduled` annotation to a highly available, robust, and scalable distributed task scheduler comparable to enterprise solutions.

Each day corresponds to a specific commit or folder in the repository. The standard workflow is:
1. Read the lesson document for the day to understand the concepts, architecture, and tradeoffs.
2. Check out the code for that day (e.g., `git checkout <SHA>`) or navigate to the respective `dayN/` directory.
3. Review the code annotations mapping to the core implementation sections.
4. Complete the daily assignment to validate your understanding.

## Environment setup (one-time)
Clone the repository if you haven't already:
```bash
cd course-repo
```

## Lesson Index
*Detailed lesson files are stored in the respective module directories within `course-content/`.*

### Module 1: Foundations of Task Scheduling & Spring Boot Basics
- Day 1: Introduction to Task Scheduling & Course Overview
- Day 2: Spring Boot's @Scheduled Annotation - The Starting Point
- Day 3: Understanding ThreadPoolTaskScheduler and TaskExecutor
- Day 4: Limitations of @Scheduled in a Distributed Environment
- Day 5: Introducing the Need for a Distributed Scheduler
- Day 6: Designing the Task Definition Model
- Day 7: Task Persistence - Choosing Your Database
- Day 8: Implementing a Basic Task Management API
- Day 9: Dynamic Task Creation and Scheduling
- Day 10: Understanding Runnable and Callable for Task Execution

### Module 2: Achieving Distribution & Concurrency Control
- Day 11: The Distributed Lock Problem
- Day 12: Database-Backed Distributed Locks (Pessimistic Locking)
- Day 13: Database-Backed Distributed Locks (Optimistic Locking)
- Day 14: Introduction to Redis for Distributed Locks
- Day 15: Redlock Algorithm - A Deeper Dive into Distributed Consensus
- Day 16: Leader Election - The Core of a Single-Active Scheduler
- Day 17: Implementing Database-Backed Leader Election
- Day 18: Handling Leader Failover and Re-election
- Day 19: Spring Cloud Commons - Distributed Coordination Abstractions
- Day 20: Idempotency in Task Execution

*(Modules 2 through 6 follow similar day-by-day progression. Refer to `SCHEDULE.md` for the full timeline.)*

## Recommended reading order
Follow the curriculum linearly from Day 1 to Day 60. The system evolves progressively; for instance, Day 12's distributed locking builds on the persistence layer introduced in Day 7. Do not skip the "Failure Modes" and "Tradeoffs" sections, as they contain critical production wisdom.
