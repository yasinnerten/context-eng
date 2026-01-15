# Task Management API - Project Structure

## File Structure

```
task-api/
├── cmd/
│   └── server/
│       └── main.go                 # Application entry point
├── internal/
│   ├── handlers/
│   │   ├── task.go                # Task CRUD endpoints
│   │   ├── user.go                # User endpoints
│   │   └── health.go              # Health check endpoint
│   ├── models/
│   │   ├── task.go                # Task data model
│   │   └── user.go                # User data model
│   ├── services/
│   │   ├── task_service.go        # Business logic for tasks
│   │   └── user_service.go        # Business logic for users
│   ├── database/
│   │   └── db.go                  # PostgreSQL connection pool
│   ├── middleware/
│   │   ├── auth.go                # JWT authentication
│   │   ├── cors.go                # CORS handling
│   │   └── logger.go              # Request logging
│   └── repository/
│       ├── task_repo.go           # Task data access
│       └── user_repo.go           # User data access
├── pkg/
│   └── utils/
│       ├── validator.go           # Input validation
│       ├── errors.go              # Error types
│       └── jwt.go                 # JWT utilities
├── migrations/
│   ├── 001_create_users_table.sql
│   ├── 002_create_tasks_table.sql
│   └── 003_add_user_email_index.sql
├── tests/
│   ├── handlers/
│   │   └── task_test.go
│   └── services/
│       └── task_service_test.go
├── configs/
│   ├── config.go                  # Configuration loader
│   └── .env.example               # Environment variables template
├── docker/
│   ├── Dockerfile                 # Go app container
│   └── docker-compose.yml         # Full stack orchestration
├── .context/
│   ├── structure.md               # This file
│   ├── rules.md                   # Coding conventions
│   └── decisions.md               # Architecture decisions
├── .dockerignore
├── .gitignore
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

## Tech Stack

| Area           | Technology          | Version | Notes                          |
|----------------|---------------------|---------|--------------------------------|
| Language       | Go                  | 1.21+   | Fast, statically typed         |
| HTTP Router    | chi                 | v5.0+   | Lightweight, stdlib-based      |
| Database       | PostgreSQL          | 15+     | Relational data                |
| DB Driver      | pgx                 | v5.0+   | Pure Go, high performance      |
| Migrations     | golang-migrate      | v4.17+  | SQL-based migrations           |
| Authentication | JWT (golang-jwt)    | v5.0+   | Token-based auth               |
| Validation     | go-playground/v10   | v10.0+  | Field validation               |
| Testing        | testing + testify   | v1.8+   | Standard + assertions          |
| Container      | Docker              | 20.10+  | Multi-stage builds             |
| Composition    | docker-compose      | 3.8+    | Local development              |
| HTTP Client    | Standard net/http   | -       | No external client needed      |
| Logging        | slog (Go 1.21)      | -       | Structured logging             |

## Key Files & Dependencies

| File/Directory      | Purpose                           | Key Dependencies              |
|---------------------|-----------------------------------|-------------------------------|
| `cmd/server/main.go`| Entry point, initializes server   | chi, pgx, middleware          |
| `internal/handlers` | HTTP request handlers             | chi, models, services         |
| `internal/services` | Business logic layer              | repository, models            |
| `internal/repository`| Data access layer                 | pgx, models                   |
| `pkg/utils`         | Shared utilities                  | jwt, validator, errors        |
| `migrations/`       | Database schema                   | postgres                      |
| `docker/`           | Containerization                  | postgres, go:alpine           |

## Database Schema

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tasks table
CREATE TABLE tasks (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(50) DEFAULT 'todo', -- todo, in_progress, done
    priority VARCHAR(50) DEFAULT 'medium', -- low, medium, high
    due_date TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_status ON tasks(status);
```

## API Endpoints

```
POST   /api/auth/register          # Register new user
POST   /api/auth/login             # Login, returns JWT token
POST   /api/auth/refresh           # Refresh token

GET    /api/tasks                  # List user's tasks (paginated)
POST   /api/tasks                  # Create new task
GET    /api/tasks/:id              # Get single task
PUT    /api/tasks/:id              # Update task
DELETE /api/tasks/:id              # Delete task

GET    /health                     # Health check
```

## Environment Variables

```bash
# Server
PORT=8080
ENV=development

# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=taskuser
DB_PASSWORD=secure_password
DB_NAME=taskdb
DB_SSL_MODE=disable

# JWT
JWT_SECRET=your-secret-key-min-32-chars-long
JWT_EXPIRY=24h

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001
```

## Running the Project

```bash
# Development with Docker
docker-compose up

# Development locally
go mod download
go run ./cmd/server

# Build for production
go build -o task-api ./cmd/server
./task-api

# Run tests
go test ./...

# Run specific test
go test -v ./internal/services

# Generate migrations
migrate create -ext sql -dir migrations -seq create_tasks_table
```

## Module Dependencies

```
main (cmd/server)
├── handlers (HTTP)
│   ├── services (business logic)
│   │   └── repository (data access)
│   │       └── database (pgx)
│   └── middleware
│       ├── auth (JWT)
│       └── logger
├── middleware
│   └── auth
└── database
    └── migrations
```

## Performance Notes

- **Pagination**: Tasks endpoint supports limit/offset
- **Indexing**: User_id and status indexed for quick queries
- **Connection Pool**: pgx with default pool size of 25
- **Caching**: No caching layer (add Redis if needed)
- **Rate Limiting**: Not implemented (add if needed)

## TODO for Expansion

- [ ] Add WebSocket support for real-time updates
- [ ] Add task filtering by status/priority
- [ ] Add task comments/notes feature
- [ ] Add role-based access control (admin, user, viewer)
- [ ] Add Redis caching for frequently accessed tasks
- [ ] Add Swagger/OpenAPI documentation
- [ ] Add metrics with Prometheus