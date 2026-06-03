# Day 8: Building Your First Task Management API

> **The problem today solves:** Yesterday you built a database to store task definitions, but there's no way for external systems to interact with it. You need a bridge between the outside world and your task scheduler - a clean, professional API that can handle millions of requests.

**Estimated time:** 1.5 hours | **Difficulty:** ★★☆☆☆ | **Builds on:** Day 7
**Code:** `git checkout a05ad20` in `day7/task-scheduler-api/` (Note: The repository folder structure might be named day7, but this commit is for Day 8).

---

## 0. Prerequisites & Setup

**You need to have completed:** Day 7 — Task Persistence

**You need running:**
- Docker & Docker Compose (PostgreSQL)
- JDK 17+
- The course repo checked out at SHA `a05ad20`

**Start the environment:**
```bash
cd day7/task-scheduler-api
./start.sh
```

## 1. Concept — The "Why" Before the "What"

Every production system like Kubernetes, GitHub Actions, or AWS EventBridge uses REST APIs as their primary interface. Today, you're building that critical gateway.

In production systems like Airflow or Kubernetes CronJobs, the API layer serves three critical functions:

1. **Abstraction Boundary**: Your API hides the complexity of database schemas and business rules behind clean, predictable interfaces.
2. **Integration Point**: External systems, monitoring tools, and future microservices will interact through these endpoints, not direct database access.
3. **Validation Gateway**: Every task definition gets validated at the API layer, preventing corrupt data from entering your system.

If a developer accidentally tries to schedule a backup job to run every millisecond instead of every day, your API should reject the request *before* it hits the database.

## 2. Architecture Diagram

**API Component Interaction (Mermaid)**
```mermaid
graph LR
    Client[Web UI / External Service] --> |HTTP POST /tasks| Controller[TaskDefinitionController]
    Controller --> |Validates DTO| Service[TaskDefinitionService]
    Service --> |Translates to Entity| Repo[TaskDefinitionRepository]
    Repo --> DB[(PostgreSQL)]
```

## 3. Core Implementation

We expose a standard set of REST endpoints mapped to `/tasks`.

### The Controller (`TaskDefinitionController.java`)
```java
@RestController
@RequestMapping("/tasks")
@CrossOrigin(origins = "*", maxAge = 3600)
public class TaskDefinitionController {
    
    private final TaskDefinitionService taskService;
    
    public TaskDefinitionController(TaskDefinitionService taskService) {
        this.taskService = taskService;
    }
    
    @PostMapping
    public ResponseEntity<TaskDefinitionResponse> createTask(
            @Valid @RequestBody TaskDefinitionCreateRequest request) {
        
        TaskDefinitionResponse response = taskService.createTask(request);
        URI location = URI.create("/api/tasks/" + response.id());
        return ResponseEntity.created(location).body(response);
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<TaskDefinitionResponse> getTask(@PathVariable Long id) {
        TaskDefinitionResponse response = taskService.getTaskById(id);
        return ResponseEntity.ok(response);
    }
    
    @GetMapping("/search")
    public ResponseEntity<Page<TaskDefinitionResponse>> searchTasks(
            @RequestParam(required = false) TaskDefinition.TaskStatus status,
            @RequestParam(required = false) String namePattern,
            @RequestParam(defaultValue = "0") Integer page,
            @RequestParam(defaultValue = "20") Integer size,
            @RequestParam(defaultValue = "createdAt") String sortBy,
            @RequestParam(defaultValue = "desc") String sortDir) {
        
        var searchRequest = new TaskDefinitionSearchRequest(
            status, namePattern, null, null, page, size, sortBy, sortDir
        );
        
        Page<TaskDefinitionResponse> tasks = taskService.searchTasks(searchRequest);
        return ResponseEntity.ok(tasks);
    }
}
```

## 4. Deep Dive: DTO Pattern

Notice that the Controller does NOT return or accept the `TaskDefinition` JPA Entity directly. Instead, it uses `TaskDefinitionCreateRequest` and `TaskDefinitionResponse`.

**Why not expose JPA Entities directly?**
1. **Security**: An attacker could send a payload with `{"id": 1, "status": "COMPLETED"}` during a creation POST, overwriting an existing critical job.
2. **Coupling**: If you change the database schema (e.g., renaming a column), you automatically break the API contract for all your clients.
3. **Serialization Issues**: Hibernate lazy-loading often causes `LazyInitializationException` or infinite recursion when Jackson tries to convert entities to JSON.

## 5. Best Practices

1. **RESTful Response Codes**: 
   - Use `201 Created` for POST, and include the `Location` header pointing to the new resource.
   - Use `200 OK` for GET requests.
   - Use `404 Not Found` (handled by `GlobalExceptionHandler`) when a task ID doesn't exist.
   - Use `400 Bad Request` when validation fails.
2. **Pagination Strategy**: The `/search` endpoint returns a Spring Data `Page<T>`, standardizing pagination metadata (total elements, total pages, current page) for clients.
3. **Global Exception Handling**: A centralized `@ControllerAdvice` ensures all exceptions are translated into a consistent JSON error schema.

## 6. Testing

**Unit Testing Controllers**
Spring's `@WebMvcTest` allows you to test the API layer without spinning up the database or the entire Spring Context.

```java
@WebMvcTest(TaskDefinitionController.class)
class TaskDefinitionControllerTest {
    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private TaskDefinitionService taskService;

    @Test
    void createTask_ValidRequest_Returns201() throws Exception {
        // ... Mockito setup ...
        mockMvc.perform(post("/tasks")
                .contentType(MediaType.APPLICATION_JSON)
                .content(jsonPayload))
               .andExpect(status().isCreated());
    }
}
```

## 7. Operational Tradeoffs

| Feature | Implemented Choice | Why this choice for a task scheduler |
|---------|-------------------|--------------------------------------|
| **Search filtering** | Explicit `@RequestParam` bindings | Exposing GraphQL or arbitrary RSQL might lead to massive database table scans if a user queries a non-indexed column. |
| **API Versioning** | None (Currently) | For an internal task scheduler, versioning might be overkill initially. For an external SaaS scheduler, URI versioning (`/v1/tasks`) is mandatory. |

## 8. Common Failure Modes

FAILURE MODE 1: N+1 Query problem on GET /tasks

**Symptom**: The `/tasks` endpoint takes 5 seconds to return 100 tasks. The database CPU spikes.
**Root cause**: The `TaskDefinition` entity contains a nested entity (e.g., execution history logs). Fetching 100 tasks results in 1 query for the tasks, and 100 separate queries for the nested history logs.
**Fix**: Ensure `fetch = FetchType.LAZY` is used on `@OneToMany` relationships and use `JOIN FETCH` in your JPA queries if you absolutely need the child data. (The DTO pattern helps prevent accidental triggers of lazy loading at the JSON serialization phase).

## 9. Assignment / Challenge

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**TIER 1 — Understand (15 min)**
Start the application and execute the following cURL command to create a task:
```bash
curl -X POST http://localhost:8080/tasks \
     -H "Content-Type: application/json" \
     -d '{"name": "test-task", "type": "EMAIL", "scheduleExpression": "0 0 * * * ?"}'
```
Observe the response.

**TIER 2 — Extend (30 min)**
Add a new endpoint `PUT /tasks/{id}/pause` in the Controller. Implement the service logic to fetch the task, set the status to `PAUSED`, save it, and return the updated `TaskDefinitionResponse`.

**TIER 3 — Production-harden (45 min)**
Add a `cronValidator` to the `TaskDefinitionCreateRequest`. Currently, you can submit `"scheduleExpression": "invalid cron"` and it will save to the DB, but crash the scheduler engine later. Use Spring's `CronExpression.isValidExpression()` inside a custom `javax.validation.ConstraintValidator`.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 10. Further Reading

1. [Free] [Richardson Maturity Model for REST APIs](https://martinfowler.com/articles/richardsonMaturityModel.html)
2. [Free] [Spring Data Web Support (Pagination & Sorting)](https://docs.spring.io/spring-data/jpa/reference/web-support.html)
3. [Free] [Building REST services with Spring](https://spring.io/guides/tutorials/rest)
