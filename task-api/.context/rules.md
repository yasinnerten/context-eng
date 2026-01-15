# Task API - Coding Conventions

## Naming Conventions

### Go Code
- **Packages**: lowercase, no underscores (`handlers`, `services`, `repository`)
- **Types**: PascalCase (`User`, `Task`, `CreateTaskRequest`)
- **Functions/Methods**: PascalCase for exported (`GetTask`), camelCase for internal (`getUserTasks`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_TASKS_PER_PAGE`, `JWT_EXPIRY`)
- **Variables**: camelCase (`userName`, `taskID`, `createdAt`)
- **Interfaces**: Describe behavior, end with -er (`Reader`, `Writer`, `Validator`)

### Files
- Handler files: `task.go`, `user.go` (singular, what they handle)
- Model files: `task.go`, `user.go` (model name)
- Test files: `task_test.go`, `user_test.go` (exact match with `_test` suffix)

### Database
- **Tables**: plural, lowercase (`users`, `tasks`)
- **Columns**: snake_case (`user_id`, `created_at`, `password_hash`)
- **Indexes**: `idx_table_column` (e.g., `idx_tasks_user_id`)

## Must Follow

### Code Organization
- ✅ Handler → Service → Repository → Database (clean architecture)
- ✅ Keep handlers under 30 lines (just request/response)
- ✅ Keep services under 50 lines (single responsibility)
- ✅ One model per file (unless tightly coupled)
- ✅ Group related functions with receiver type

### Error Handling
```go
// ✅ Good: Specific error handling
func (s *TaskService) GetTask(id string) (*Task, error) {
    task, err := s.repo.GetByID(id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            return nil, ErrTaskNotFound
        }
        log.Error("database error", "err", err)
        return nil, ErrInternal
    }
    return task, nil
}

// ❌ Bad: Generic error handling
func (s *TaskService) GetTask(id string) (*Task, error) {
    task, err := s.repo.GetByID(id)
    if err != nil {
        return nil, err // Don't expose DB errors
    }
    return task, nil
}
```

### HTTP Handlers
```go
// ✅ Good: Thin handler, delegates to service
func (h *TaskHandler) GetTask(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")
    
    task, err := h.service.GetTask(id)
    if err != nil {
        h.writeError(w, err)
        return
    }
    h.writeJSON(w, http.StatusOK, task)
}

// ❌ Bad: Business logic in handler
func (h *TaskHandler) GetTask(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")
    task := &Task{}
    err := h.db.QueryRow("SELECT * FROM tasks WHERE id = $1", id).Scan(...)
    // [10 more lines of logic]
}
```

### Database Access
```go
// ✅ Good: Repository pattern, parameterized queries
func (r *TaskRepository) GetByID(ctx context.Context, id string) (*Task, error) {
    task := &Task{}
    err := r.db.QueryRow(ctx, "SELECT id, title, status FROM tasks WHERE id = $1", id).
        Scan(&task.ID, &task.Title, &task.Status)
    return task, err
}

// ❌ Bad: String concatenation (SQL injection risk)
func (r *TaskRepository) GetByID(id string) (*Task, error) {
    query := "SELECT * FROM tasks WHERE id = '" + id + "'"
    // SQL injection vulnerability!
}
```

### Testing
- ✅ Write tests for all services and repositories
- ✅ Use table-driven tests for multiple scenarios
- ✅ Mock external dependencies (database, auth)
- ✅ Test names: `Test<Function><Scenario>` (e.g., `TestGetTask_NotFound`)
- ✅ Aim for >80% coverage on services
- ✅ Use `assert.Equal` from testify for clear messages

```go
// ✅ Good: Table-driven test
func TestCreateTask(t *testing.T) {
    tests := []struct {
        name    string
        task    *Task
        wantErr bool
    }{
        {"valid task", validTask(), false},
        {"missing title", &Task{Title: ""}, true},
        {"invalid priority", &Task{Title: "x", Priority: "critical"}, true},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := service.CreateTask(tt.task)
            if tt.wantErr {
                assert.Error(t, err)
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

### Comments & Documentation
- ✅ Comment exported functions: `// GetTask retrieves a task by ID`
- ✅ Explain "why" not "what" (code shows what)
- ✅ Add comments for complex logic or gotchas
- ✅ Keep comments close to code

```go
// ✅ Good: Explains why
// We use context timeout to prevent hung requests
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

// ❌ Bad: Explains obvious
// Set timeout
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
```

### Validation
```go
// ✅ Good: Early validation
func (s *TaskService) CreateTask(task *Task) error {
    if task.Title == "" {
        return ErrTitleRequired
    }
    if len(task.Title) > 255 {
        return ErrTitleTooLong
    }
    // Then process
    return s.repo.Create(task)
}
```

## Forbidden

- ❌ Ignore errors (always handle or return them)
- ❌ Panic in handlers (return error instead)
- ❌ Expose database errors to clients (wrap them)
- ❌ Log sensitive data (passwords, tokens)
- ❌ Use `interface{}` unless necessary (use generics or specific types)
- ❌ Hardcoded config values (use environment variables)
- ❌ Global variables (inject dependencies)
- ❌ String concatenation for SQL queries (use parameterized)
- ❌ Unused imports (run `go fmt ./...`)
- ❌ Magic numbers (use named constants)

```go
// ❌ Forbidden examples
err := someFunc() // Ignored error
// Error ignored ☝️

if err != nil {
    panic(err) // Panic in handler
}

rows, _ := db.Query(sql) // Ignore error

log.Println("Password:", user.Password) // Log sensitive data

const TasksPerPage = 20 // Magic number
// Should be: const DefaultPageSize = 20

query := "SELECT * FROM tasks WHERE id = " + id // SQL injection
```

## Docker Best Practices

- ✅ Multi-stage builds (builder → runtime)
- ✅ Use alpine base image (small footprint)
- ✅ Pin specific image versions (not `latest`)
- ✅ Run containers as non-root user
- ✅ Create `.dockerignore` file
- ✅ Use health checks in docker-compose

```dockerfile
# ✅ Good: Multi-stage, alpine, minimal
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server ./cmd/server

FROM alpine:3.18
RUN addgroup -g 1000 appuser && adduser -D -u 1000 appuser
COPY --from=builder /app/server .
USER appuser
EXPOSE 8080
CMD ["./server"]
```

## Performance Guidelines

- Avoid N+1 queries (fetch related data in one query)
- Use indexes on frequently filtered columns (user_id, status)
- Implement pagination (default limit 20, max 100)
- Connection pooling for database
- Request logging for monitoring

## Deployment Checklist

- [ ] All tests passing (`go test ./...`)
- [ ] No hardcoded credentials
- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] Health check endpoint working
- [ ] Logs are structured (JSON format)
- [ ] CORS configured properly
- [ ] Rate limiting enabled (if applicable)