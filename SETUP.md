# Task Management Project - Complete Setup Guide

## Quick Start (2 minutes)

```bash
# 1. Clone the repo
git clone <repo-url> task-app
cd task-app

# 2. Start everything with Docker
docker-compose up

# 3. Open in browser
# Frontend: http://localhost:3000
# Backend API: http://localhost:8080
# Database: localhost:5432
```

## What's Running

| Service  | URL                  | Purpose           |
|----------|----------------------|-------------------|
| Frontend | http://localhost:3000| Web UI (Nginx)    |
| Backend  | http://localhost:8080| REST API (Go)     |
| Database | localhost:5432      | PostgreSQL        |

## Using Context Engineering

### Starting Development

```
"Check .context/structure.md for project layout.
I want to add a category feature to tasks.
What files do I need to modify?"
```

### Adding New Endpoint

```
"Based on .context/structure.md and following rules in .context/rules.md,
create a new endpoint to filter tasks by priority.
Use the same pattern as existing handlers."
```

### Bug Fixes

```
"A task can have duplicate priorities. Review the validation
in .context/rules.md and fix the issue in internal/services/task_service.go"
```

## Project Token Cost Example

### Without Context Files
```
Prompt 1: "Create handler for tasks, remember we use chi router with error handling pattern..."
Tokens: 450

Prompt 2: "Update service to validate title is required..."
Tokens: 380

Prompt 3: "Dockerize this project with Go multi-stage build..."
Tokens: 520

Total for 3 prompts: 1,350 tokens
```

### With Context Files
```
Prompt 1: "Check .context/structure.md and rules.md. Create handler for tasks."
Tokens: 120

Prompt 2: "Review rules.md for validation pattern. Update service for title validation."
Tokens: 95

Prompt 3: "Generate Dockerfile per structure.md Docker section."
Tokens: 60

Total for 3 prompts: 275 tokens

Savings: 1,075 tokens (80% reduction)
```

## File Changes Reference

### Adding a Feature - Which Files to Update

```
Feature: Add task labels

Files to modify:
1. .context/structure.md  # Add labels table to schema
2. .context/rules.md      # Add naming convention for labels
3. migrations/            # Add migration for labels table
4. internal/models/       # Create Label struct
5. internal/repository/   # Add label queries
6. internal/services/     # Add label logic
7. internal/handlers/     # Add label endpoints
8. frontend/js/api.js     # Add label API calls
9. frontend/components/   # Create label component
```

## Common Commands

```bash
# Development
docker-compose up              # Start all
docker-compose logs -f backend # Watch backend logs
docker-compose exec backend sh # Shell into backend
docker-compose exec postgres psql -U taskuser -d taskdb  # Database shell

# Database
docker-compose exec postgres psql -U taskuser -d taskdb
# Inside psql:
\dt                            # List tables
SELECT * FROM tasks;          # Query tasks

# Rebuild
docker-compose build           # Rebuild images
docker-compose down -v         # Stop and remove volumes (reset DB)

# Testing
docker-compose exec backend go test ./...
docker-compose exec backend go test -v ./internal/services
```

## API Examples

```bash
# Register
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret"}'

# Login (returns JWT token)
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret"}'

# Create task (use token from login)
curl -X POST http://localhost:8080/api/tasks \
  -H "Authorization: Bearer <JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy groceries","priority":"high"}'

# List tasks
curl -X GET http://localhost:8080/api/tasks \
  -H "Authorization: Bearer <JWT_TOKEN>"

# Health check
curl http://localhost:8080/health
```

## Using with AI for Next Projects

### Template for New Projects

```
"I'm starting a new project: [description]

Review context-eng example structure for:
1. File organization
2. Naming conventions
3. Docker setup

Create .context/ files for my new [project-type] project"
```

### Reuse the Pattern

1. Copy `.context/` from this example
2. Update with your tech stack
3. Adjust rules to match your style
4. Use in every prompt

### Token Savings

- **Per prompt**: 300-500 tokens saved
- **Per project**: 10,000-20,000 tokens saved
- **Across projects**: 100,000+ tokens saved

## Troubleshooting

### Port Already in Use
```bash
# Kill process on port 8080
lsof -i :8080
kill -9 <PID>

# Or use different port
docker-compose -f docker-compose.yml up -p task-alt
```

### Database Connection Error
```bash
# Check postgres health
docker-compose logs postgres

# Reset database
docker-compose down -v
docker-compose up
```

### Frontend Not Connecting to Backend
```bash
# Check CORS in docker-compose.yml
# Verify backend health
curl http://localhost:8080/health

# Check browser console for errors
# Verify API_BASE_URL in frontend js/api.js
```

## Next Steps

1. **Explore the code** - Follow the structure documented in `.context/`
2. **Run a prompt** - Try the examples above with Claude Code
3. **Make changes** - Use context references to modify code
4. **Track decisions** - Update `.context/decisions.md` as you add features
5. **Reuse pattern** - Copy this framework to your next project

---

**Remember**: The `.context/` folder is your assistant's quick reference. Keep it updated as you build!