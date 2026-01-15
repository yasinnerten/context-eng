# Context Engineering Guide

> **Goal**: Minimal tokens, maximum clarity for AI assistants

## Quick Start (30 seconds)

1. Copy `.context/` folder to your project
2. Fill in `structure.md` with your file tree + tech stack
3. Add coding rules to `rules.md`
4. Reference in prompts: `"Check .context/structure.md"`

## What is Context Engineering?

**Context engineering** is the practice of structuring information to help AI assistants understand your project and generate better code. Think of it as "documentation for AI."

## Core Principle

**Reference, don't repeat.** Let AI read your context files instead of explaining everything in every prompt.

```
❌ Bad (500 tokens): "I'm using Go 1.21 with chi router, PostgreSQL..."
✅ Good (20 tokens): "Check .context/structure.md for tech stack"
```

## Core Concepts

### 1. Context Window
AI models have a **limited context window** (the amount of text they can process at once). Efficient context engineering maximizes what the AI understands within this limit.

**Example:**
```
❌ Bad: Pasting entire 5000-line file
✅ Good: "See src/utils/validation.js, specifically the isValidEmail function"
```

### 2. Context Layers

```
Global Context (Framework)
    ↓
Project Context (.context/)
    ↓
Module Context (file comments)
    ↓
Immediate Context (selection)
```

### 3. Reference, Don't Repeat

```
❌ "I'm using React 18 with TypeScript, ESLint, and Prettier.
   We follow Airbnb style guide..."

✅ "Check .context/structure.md for tech stack and 
   .context/rules.md for coding conventions"
```

## The 3-File System

### `.context/structure.md` (Keep under 300 lines)
```markdown
## File Structure
[Your actual project tree - use `tree -L 2`]

## Tech Stack
| Area     | Technology |
| -------- | ---------- |
| Language | Go 1.21    |
| Database | PostgreSQL |

## Key Files
- `cmd/server/main.go` - Entry point
- `internal/handlers/` - HTTP handlers
```

### `.context/rules.md` (Keep under 200 lines)
```markdown
## Must Follow
- Error handling: Return error, log, don't panic
- Naming: camelCase for JS, snake_case for Go
- Max function length: 50 lines

## Forbidden
- Hardcoded credentials
- Console.log in production
- Unused imports
```

### `.context/decisions.md` (Add as needed)
```markdown
## ADR-001: Why Go + Vanilla JS
**Date**: 2026-01-15
**Decision**: Go backend (simple, fast) + Vanilla JS (no build tools)
**Alternative**: Node.js + React (rejected: too complex for MVP)
```

## Setting Up Context

### Step 1: Document Structure

Create `.context/structure.md`:
```markdown
## File Structure
[Your project tree]

## Tech Stack
[Your technologies]

## Key Files
[Important files and their purposes]
```

### Step 2: Define Rules

Create `.context/rules.md`:
```markdown
## Must Follow
- [Your conventions]

## Forbidden
- [Anti-patterns to avoid]
```

### Step 3: Track Decisions

Create `.context/decisions.md`:
```markdown
## Why we chose X over Y
[Your architectural decisions]
```

### Step 4: Dockerize the Project

Create Docker configuration for containerization:

#### For Go Backend:
```dockerfile
# Dockerfile
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server ./cmd/server

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

#### For Full-Stack App:
```yaml
# docker-compose.yml
version: '3.8'

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    depends_on:
      - db
    volumes:
      - ./backend:/app
    
  frontend:
    image: nginx:alpine
    ports:
      - "3000:80"
    volumes:
      - ./frontend:/usr/share/nginx/html:ro
    depends_on:
      - backend
  
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

#### Document in `.context/structure.md`:
```markdown
## Docker Configuration

| File                | Purpose                          |
|---------------------|----------------------------------|
| `Dockerfile`        | Backend container configuration  |
| `docker-compose.yml`| Multi-service orchestration      |
| `.dockerignore`     | Files to exclude from build      |

## Running with Docker

```bash
# Build and start all services
docker-compose up --build

# Run in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```
```

## Usage Patterns

### Starting New Feature
```
"Based on .context/structure.md, create a new user handler in internal/handlers/
following patterns in rules.md"
```
**Tokens saved**: ~400 (vs explaining entire structure)

### Code Review
```
"Review this code against .context/rules.md conventions"
```
**Tokens saved**: ~300 (vs listing all rules)

### Dockerization
```
"Create Dockerfile for Go backend per .context/structure.md.
Use multi-stage build, alpine base, non-root user"
```
**Tokens saved**: ~200

## Effective Prompting with Context

### Pattern 1: Contextual Generation

```
"Based on .context/structure.md, generate a new UserController 
following the patterns in existing controllers and rules in 
.context/rules.md"
```

### Pattern 2: Contextual Review

```
"Review this code against our conventions in .context/rules.md 
and suggest improvements"
```

### Pattern 3: Contextual Refactoring

```
"Refactor UserService to match the structure of ProductService 
as documented in .context/structure.md"
```

### Pattern 4: Dockerization

```
"Create a Dockerfile for this Go backend following our structure 
in .context/structure.md. Use multi-stage builds and alpine base image."
```

```
"Generate a docker-compose.yml that includes:
- Backend service (Go API)
- Frontend service (Nginx serving static files)
- PostgreSQL database
Follow our conventions in .context/rules.md"
```

## Token Optimization Tips

### ✅ Do This (Efficient)
- **Short file paths**: `internal/handlers/user.go` ✓
- **Tables for tech stack**: Quick to parse ✓
- **Bullet points**: Faster than paragraphs ✓
- **Code examples**: Only for complex patterns ✓

### ❌ Avoid This (Wasteful)
- Long prose explanations ✗
- Multiple examples for same concept ✗
- Detailed history in every file ✗
- Repeating info across files ✗

## Common Pitfalls

### ❌ Over-Documenting
```markdown
<!-- Too detailed -->
Every single variable and function documented
```

### ✅ Right Amount
```markdown
<!-- Just enough -->
Key components, patterns, and decisions documented
```

### ❌ Outdated Context
```markdown
Tech Stack: React 16 (but actually using React 18)
```

### ✅ Maintained Context
```markdown
Tech Stack: React 18.2 (Updated: 2026-01-15)
```

### ❌ Vague Rules
```markdown
- Write good code
- Be consistent
```

### ✅ Specific Rules
```markdown
- Use `const` for non-reassigned variables
- Max function length: 50 lines
- Name event handlers: handle[Event] (e.g., handleClick)
```

### ❌ Missing Docker Configuration
```markdown
No containerization strategy documented
```

### ✅ Docker Best Practices
```markdown
- Multi-stage builds for smaller images
- Use .dockerignore to exclude unnecessary files
- Document environment variables in docker-compose.yml
- Pin specific image versions (postgres:15-alpine, not latest)
```

## Real-World Example

**Bad Context** (2000 tokens):
```markdown
Our project uses Go version 1.21 which we chose because...
[3 paragraphs of explanation]
The file structure is organized as follows with detailed
explanations of each directory...
[10 paragraphs]
```

**Good Context** (300 tokens):
```markdown
## Tech Stack
Go 1.21, chi router, PostgreSQL 15

## Structure
```
project/
├── cmd/server/main.go
├── internal/handlers/
└── .context/
```

## Key Files
- `main.go` - Entry point, starts HTTP server
- `handlers/` - REST endpoints
```

## Advanced Techniques

### 1. Conditional Context

```markdown
<!-- For API endpoints -->
If generating API endpoint:
- Use gorilla/mux router for Go
- Follow RESTful conventions
- Add error handling middleware

<!-- For UI components -->
If generating frontend:
- Use Vanilla JS (no framework)
- Follow fetch API for backend calls
- Handle errors gracefully

<!-- For Docker -->
If dockerizing:
- Use multi-stage builds
- Minimize layer count
- Set proper health checks
```

### 2. Context Linking

```markdown
## Related Files
When modifying UserController:
- Update UserService (internal/services/user.go)
- Update User model (internal/models/user.go)
- Update tests (internal/handlers/user_test.go)
- Update Dockerfile if adding dependencies (go.mod)
```

### 3. Example-Driven Context

```go
// Good example of our error handling pattern in Go
func GetUser(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")
    
    user, err := userService.GetByID(id)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            http.Error(w, "User not found", http.StatusNotFound)
            return
        }
        log.Printf("Error fetching user: %v", err)
        http.Error(w, "Internal server error", http.StatusInternalServerError)
        return
    }
    
    json.NewEncoder(w).Encode(user)
}
```

```dockerfile
# Good example of multi-stage Docker build
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server ./cmd/server

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

## Workflow for New Projects

### 1. Initial Setup (5 minutes)
```bash
# Copy framework
cp -r context-eng/.context your-project/

# Generate structure
cd your-project
tree -L 3 -I 'node_modules|.git' > temp.txt
# Paste into .context/structure.md
```

### 2. First Prompt
```
"I'm building [description]. Check .context/structure.md.
Generate initial project structure with:
- [Feature 1]
- [Feature 2]
Follow .context/rules.md conventions"
```

### 3. Iterative Development
```
# Before each feature
"Check .context/structure.md for patterns"

# When adding code
"Follow rules in .context/rules.md"

# After major decisions
"Update .context/decisions.md with [decision]"
```

### 4. Update Context (Weekly)
```bash
# Update file tree
tree -L 3 > temp.txt
# Copy to structure.md

# Add new patterns to rules.md
# Document major decisions in decisions.md
```

## Workflow Integration

### Starting a Session

```bash
# 1. Review context
"Show me .context/structure.md"

# 2. State your goal
"I want to add user authentication"

# 3. Reference context
"Follow patterns in .context/rules.md"
```

### During Development

```bash
# Before generating code
"Check existing auth implementation for patterns"

# After generating code
"Review this against .context/rules.md"

# When unsure
"What's our convention for error handling? Check .context/rules.md"

# For deployment
"Check our Docker setup in .context/structure.md"
```

### Ending a Session

```bash
# Update context if needed
"Update .context/decisions.md with why we chose JWT over sessions"

# Update Docker documentation
"Add the new service to docker-compose.yml documentation"
```

## Docker Integration (Minimal)

Add to `.context/structure.md`:
```markdown
## Docker
- `Dockerfile` - Multi-stage Go build
- `docker-compose.yml` - Backend + DB + Frontend
- Run: `docker-compose up`
```

Prompt:
```
"Create Dockerfile per .context/structure.md Docker section.
Go 1.21 alpine, multi-stage, non-root user"
```

## Measuring Success

Good context engineering produces:
1. ✅ **Consistent code style** across AI-generated code
2. ✅ **Fewer corrections** needed after generation
3. ✅ **Accurate references** to existing patterns
4. ✅ **Better error handling** following your conventions
5. ✅ **Proper file placement** in your structure
6. ✅ **Containerized applications** that work first try
7. ✅ **Reproducible environments** via Docker

Your context engineering is working if:
1. ✅ You reference `.context/` in 80%+ of prompts
2. ✅ AI generates correct code without re-explaining
3. ✅ New team members understand project from `.context/`
4. ✅ Context files stay under token budget
5. ✅ Updates take <5 minutes per week

## Tips for Different Project Types

### Web Applications
Focus on:
- Component structure
- State management patterns
- API integration patterns
- Docker configuration for frontend serving

### APIs/Backends (Go)
Focus on:
- Route organization (chi/gorilla/mux)
- Error handling middleware
- Database query patterns
- Multi-stage Docker builds
- Health check endpoints

### CLI Tools
Focus on:
- Command structure
- Argument parsing
- Output formatting
- Single-binary Docker images

### Libraries
Focus on:
- Public API design
- Type definitions
- Documentation standards
- Module versioning

### Full-Stack Applications
Focus on:
- Clear backend/frontend separation
- docker-compose orchestration
- Environment variable management
- Volume mounts for development
- Production-ready builds

## Docker Best Practices in Context Engineering

### Document These in `.context/rules.md`:

```markdown
## Docker Conventions

### Must Follow
- ✅ Use multi-stage builds to minimize image size
- ✅ Pin specific image versions (golang:1.21-alpine, not latest)
- ✅ Create .dockerignore file (exclude .git, node_modules, etc.)
- ✅ Run containers as non-root user when possible
- ✅ Use health checks in docker-compose
- ✅ Document environment variables clearly

### Forbidden
- ❌ Using `latest` tag in production
- ❌ Storing secrets in Dockerfile or docker-compose.yml
- ❌ Running containers as root without justification
- ❌ Building images without .dockerignore
```

### Example Context Reference:

```
"Dockerize this Go backend following our conventions in .context/rules.md:
- Multi-stage build
- Alpine base image
- Non-root user
- Health check endpoint
Reference the structure in .context/structure.md for file organization"
```

**Remember**: Context engineering is an iterative process. Start simple, refine as you learn what works for your projects. Include Docker configuration as part of your standard setup for consistent, reproducible environments.

**Pro Tip**: Start with 50 lines per file. Add only when AI repeatedly asks same questions.

Small Project (MVP):
- structure.md: 50-100 lines
- rules.md: 30-50 lines
- Total: ~100-150 lines

Medium Project:
- structure.md: 150-200 lines
- rules.md: 80-100 lines
- decisions.md: 30-50 lines
- Total: ~260-350 lines

Large Project:
- structure.md: 200-300 lines
- rules.md: 150-200 lines
- decisions.md: 100-200 lines
- Total: ~450-700 lines


## Resources

### Tools
- **Tree generators**: `tree -I 'node_modules|dist'`
- **Doc generators**: TypeDoc, JSDoc, Sphinx, godoc
- **Linters**: ESLint, Pylint, golangci-lint
- **Docker tools**: docker-slim, dive (image analysis)

### Docker Resources
- **Dockerfile best practices**: https://docs.docker.com/develop/dev-best-practices/
- **Multi-stage builds**: https://docs.docker.com/build/building/multi-stage/
- **docker-compose**: https://docs.docker.com/compose/

### Learning
- Experiment with different context structures
- Track what works for your workflow
- Share findings with your team
- Test Docker builds locally before deploying

---