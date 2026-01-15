# Architecture Decisions

## ADR-001: Go + Chi for Backend

**Date**: 2026-01-15
**Status**: Accepted

### Context
Need a lightweight API server for task management. Team has Go experience. Want to minimize dependencies.

### Decision
Use Go 1.21 with chi router instead of Node.js/Express or Python/FastAPI.

### Consequences
**Positive:**
- Fast HTTP performance
- Single binary deployment
- Minimal memory footprint
- Strong type safety
- Easy Docker containerization

**Negative:**
- Smaller ecosystem than Node.js
- Steeper learning curve than Python
- More verbose than some alternatives

### Alternatives Considered
- Node.js + Express (rejected: overkill for task API)
- Python + FastAPI (rejected: deployment complexity)
- Rust + Actix (rejected: learning curve too steep)

---

## ADR-002: PostgreSQL over SQLite

**Date**: 2026-01-15
**Status**: Accepted

### Context
Task API needs reliable concurrent access and multi-user support.

### Decision
Use PostgreSQL 15 as primary database.

### Consequences
**Positive:**
- ACID compliance
- Support concurrent users
- Scalable to production
- Good Go support via pgx
- Can add Read replicas later

**Negative:**
- Requires separate service/container
- More complex than SQLite
- Additional infrastructure cost

### Alternatives Considered
- SQLite (rejected: not suitable for multi-user, concurrent access)
- MongoDB (rejected: tasks need relational structure)

---

## ADR-003: JWT Authentication

**Date**: 2026-01-15
**Status**: Accepted

### Context
Need stateless authentication for API. Clients include web browser and mobile app.

### Decision
Implement JWT token-based authentication with refresh tokens.

### Consequences
**Positive:**
- Stateless (no session storage)
- Works with mobile apps
- Self-contained token information
- Can be used across services

**Negative:**
- Token revocation difficult
- Need to handle token expiry on client
- Larger request headers

### Alternatives Considered
- Session-based cookies (rejected: doesn't work well with mobile)
- API Keys (rejected: less secure, not user-specific)

---

## ADR-004: Repository Pattern for Data Access

**Date**: 2026-01-15
**Status**: Accepted

### Context
Want to decouple business logic from database implementation.

### Decision
Use Repository pattern with interfaces for data access.

### Consequences
**Positive:**
- Easy to test services with mocked repositories
- Can swap database implementation
- Clear separation of concerns
- Reusable query logic

**Negative:**
- Extra abstraction layer
- Slightly more code to write
- Can be over-engineered for simple queries

### Alternatives Considered
- Direct database calls from handlers (rejected: tight coupling)
- Active Record pattern (rejected: less testable)

---

## ADR-005: Docker for Local Development & Deployment

**Date**: 2026-01-15
**Status**: Accepted

### Context
Need consistent development environment across team and easy deployment.

### Decision
Use Docker with docker-compose for development, same image for production.

### Consequences
**Positive:**
- Identical dev and prod environments
- Easy onboarding (docker-compose up)
- Straightforward deployment
- Database included in compose stack

**Negative:**
- Docker knowledge required
- Slightly slower development on non-Linux
- Container debugging more complex

### Alternatives Considered
- Makefile + local setup (rejected: inconsistent environments)
- Kubernetes locally (rejected: too complex for MVP)

---

## ADR-006: No ORM - Raw SQL with pgx

**Date**: 2026-01-15
**Status**: Accepted

### Context
Keep dependencies minimal. API is straightforward enough to not need ORM abstractions.

### Decision
Use pgx directly with repository pattern instead of GORM or sqlc.

### Consequences
**Positive:**
- Minimal dependencies
- Fast queries (no ORM overhead)
- Clear SQL understanding
- Full control over queries

**Negative:**
- More SQL to write
- Manual scanning of rows
- Need to handle NULL values
- More boilerplate

### Alternatives Considered
- GORM (rejected: too much magic, slower)
- sqlc (rejected: code generation complexity)

---

## ADR-007: golang-migrate for Schema Management

**Date**: 2026-01-15
**Status**: Accepted

### Context
Need version control for database schema as code.

### Decision
Use golang-migrate with SQL migration files.

### Consequences
**Positive:**
- Migrations tracked in git
- Repeatable schema changes
- Easy rollback
- Clear history of changes

**Negative:**
- SQL knowledge required
- Manual migration writing
- Need to think about reversibility

### Alternatives Considered
- No migrations/manual DDL (rejected: error-prone)
- Go-based migrations (rejected: less clear than SQL)