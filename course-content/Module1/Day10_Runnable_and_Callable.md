# Day 10: Understanding Runnable and Callable for Task Execution

> **The problem today solves:** Modern applications need to handle millions of background tasks - from sending notifications to processing complex calculations. The challenge is building a scheduler that can handle both "fire-and-forget" operations (like email sending) and result-producing computations (like price calculations) efficiently. Today we're refactoring our dynamic scheduler to work with Java's fundamental task execution interfaces, creating the foundation for ultra-scalable distributed systems.

**Estimated time:** 1.5 hours | **Difficulty:** ★★★☆☆ | **Builds on:** Day 9
**Code:** `git checkout c51af5a` in `day10/enhanced-task-scheduler/`

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 9 — Dynamic Task Creation and Scheduling

**You need running:**
- Docker & Docker Compose (PostgreSQL)
- JDK 17+
- The course repo checked out at SHA `c51af5a`

**Start the environment:**
```bash
cd day10/enhanced-task-scheduler
./start.sh
```

## 1. Concept — The "Why" Before the "What"

Think of your task scheduler as a sophisticated kitchen where different types of recipes (tasks) need different cooking approaches. Some recipes just need to be executed (like boiling water), while others need to return a result (like baking a cake that you'll taste-test). In Java's world, these two fundamental patterns are captured by the `Runnable` and `Callable` interfaces.

Major platforms like Netflix's task scheduling infrastructure and Uber's workflow orchestration systems rely heavily on these interfaces. They provide the foundation for everything from processing millions of ride requests to encoding video content for streaming.

- **Runnable**: Perfect for fire-and-forget tasks like sending notifications, logging events, or cleanup operations. These tasks execute but don't return meaningful data.
- **Callable**: Essential for tasks that compute and return results - like calculating pricing algorithms, processing payments, or generating reports that other parts of your system need.

## 2. Architecture Diagram

**Task Execution Architecture (Mermaid)**
```mermaid
classDiagram
    class TaskWrapper {
        <<interface>>
        +execute() TaskResult
        +getTaskName() String
        +getTaskId() Long
    }
    
    class RunnableTaskWrapper {
        -Runnable task
        -TaskDefinition definition
        +execute() TaskResult
    }
    
    class CallableTaskWrapper {
        -Callable~T~ task
        -TaskDefinition definition
        +execute() TaskResult
    }
    
    TaskWrapper <|.. RunnableTaskWrapper
    TaskWrapper <|.. CallableTaskWrapper
    
    RunnableTaskWrapper --> Runnable : delegates to
    CallableTaskWrapper --> Callable : delegates to
```

## 3. Core Implementation

We introduce a `TaskWrapper` interface (the Command pattern) that normalizes execution of both `Runnable` and `Callable` tasks, wrapping them with timing, logging, and error handling.

### The Runnable Wrapper (`RunnableTaskWrapper.java`)
```java
public class RunnableTaskWrapper implements TaskWrapper {
    
    private final TaskDefinition taskDefinition;
    private final Runnable task;
    
    public RunnableTaskWrapper(TaskDefinition taskDefinition, Runnable task) {
        this.taskDefinition = taskDefinition;
        this.task = task;
    }
    
    @Override
    public TaskResult execute() {
        TaskResult result = new TaskResult();
        result.setTaskDefinition(taskDefinition);
        result.setStatus(TaskStatus.RUNNING);
        result.setStartedAt(LocalDateTime.now());
        
        try {
            long startTime = System.currentTimeMillis();
            task.run(); // Execute the fire-and-forget task
            long endTime = System.currentTimeMillis();
            
            result.setStatus(TaskStatus.COMPLETED);
            result.setCompletedAt(LocalDateTime.now());
            result.setExecutionTimeMs(endTime - startTime);
            result.setResult("Task executed successfully");
            
        } catch (Exception e) {
            result.setStatus(TaskStatus.FAILED);
            result.setCompletedAt(LocalDateTime.now());
            result.setErrorMessage(e.getMessage());
        }
        
        return result;
    }
    
    // ... other methods
}
```

### The Callable Wrapper (`CallableTaskWrapper.java`)
```java
public class CallableTaskWrapper<T> implements TaskWrapper {
    
    private final TaskDefinition taskDefinition;
    private final Callable<T> task;
    
    public CallableTaskWrapper(TaskDefinition taskDefinition, Callable<T> task) {
        this.taskDefinition = taskDefinition;
        this.task = task;
    }
    
    @Override
    public TaskResult execute() {
        TaskResult result = new TaskResult();
        result.setTaskDefinition(taskDefinition);
        result.setStatus(TaskStatus.RUNNING);
        result.setStartedAt(LocalDateTime.now());
        
        try {
            long startTime = System.currentTimeMillis();
            T taskResult = task.call(); // Execute and capture result
            long endTime = System.currentTimeMillis();
            
            result.setStatus(TaskStatus.COMPLETED);
            result.setCompletedAt(LocalDateTime.now());
            result.setExecutionTimeMs(endTime - startTime);
            // Serialize the result to string for storage
            result.setResult(taskResult != null ? taskResult.toString() : "Task completed with null result");
            
        } catch (Exception e) {
            result.setStatus(TaskStatus.FAILED);
            result.setCompletedAt(LocalDateTime.now());
            result.setErrorMessage(e.getMessage());
        }
        
        return result;
    }
    
    // ... other methods
}
```

## 4. Deep Dive: Exception Handling Differences

The primary difference between `Runnable` and `Callable` (besides returning a value) is how they handle exceptions.

- `Runnable.run()` **cannot** throw checked exceptions. You must catch them inside the `run()` block.
- `Callable.call()` **can** throw `Exception`. This bubbles up to our wrapper, where we can catch it generically and record a `FAILED` state in the `TaskResult`.

By wrapping both in our `execute()` method, the rest of our scheduling engine doesn't need to care whether a task is `Runnable` or `Callable`. It just calls `execute()` and persists the `TaskResult`.

## 5. Engineering Choices & Tradeoffs

| Feature | Implemented Choice | Alternative | Why this choice? |
|---------|-------------------|-------------|------------------|
| Task Wrapper | Common `TaskWrapper` interface returning `TaskResult` | Handle `Runnable`/`Callable` distinctly in the scheduler | Normalizes the execution flow. The scheduler only needs to understand `TaskWrapper`, cleanly separating orchestration from execution logic. |
| Result Storage | `toString()` serialization | JSON serialization | For a simple learning implementation, `toString()` is adequate. In a real system, you would serialize complex results into a JSON column in PostgreSQL. |

## 6. Real-World Production Considerations

1. **Context Propagation**: In distributed systems, tasks often need trace IDs (MDC context in Logback, or OpenTelemetry spans). The wrapper is the *perfect* place to inject this context into the ThreadLocal before calling `.run()` or `.call()`, and clearing it afterward.
2. **Timeouts**: What if a `Callable` gets stuck in a network call for 3 hours? We'll tackle `Future.get(timeout)` in a later lesson, but the wrapper is where that logic will eventually live.

## 7. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Run the application and navigate to the dashboard at `http://localhost:8080/dashboard.html`. Create an "Email Task" (Runnable) and a "Calculation Task" (Callable). Observe how the results differ in the database table `task_results`.

**TIER 2 — Extend (30 min)**
Modify `RunnableTaskWrapper` to implement basic ThreadLocal MDC context propagation. Add a `String traceId` to the `TaskResult` and log it.

**TIER 3 — Production-harden (45 min)**
Currently, if `task.call()` throws an exception, we catch it and set `TaskStatus.FAILED`. Add logic to distinguish between business exceptions (e.g., `IllegalArgumentException`) and system errors (e.g., `OutOfMemoryError`), perhaps using different status codes or alerting mechanisms.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 8. Further Reading

1. [Free] [Java Runnable vs Callable](https://www.baeldung.com/java-runnable-vs-extending-thread)
2. [Free] [The Command Design Pattern](https://refactoring.guru/design-patterns/command)
3. [Free] [SLF4J MDC (Mapped Diagnostic Context)](https://logback.qos.ch/manual/mdc.html)
