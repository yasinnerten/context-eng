# Project Structure Template

> **Instructions:** Copy this template and fill in your project-specific details.

## File Structure

```
your-project/
├── src/                    # Source code directory
│   ├── components/        # Reusable components
│   ├── utils/             # Utility functions
│   └── main.{ext}         # Entry point
├── tests/                 # Test files
│   └── unit/              # Unit tests
├── docs/                  # Documentation
├── .context/              # AI context files
│   ├── structure.md       # This file
│   ├── rules.md           # Project rules & conventions
│   └── decisions.md       # Architecture decisions
├── commands/              # Common AI commands
│   ├── generate.txt       # Generation commands
│   └── execute.txt        # Execution commands
├── .gitignore
├── README.md
└── package.json           # Or equivalent (requirements.txt, Cargo.toml, etc.)
```

## Tech Stack

| Area          | Technology | Version | Notes |
|---------------|------------|---------|-------|
| Language      | [TBD]      | [TBD]   |       |
| Framework     | [TBD]      | [TBD]   |       |
| Database      | [TBD]      | [TBD]   |       |
| Testing       | [TBD]      | [TBD]   |       |
| Build Tool    | [TBD]      | [TBD]   |       |

## Key Files & Their Purpose

| File/Directory | Purpose | Dependencies |
|----------------|---------|--------------|
| `src/main.*`   | [TBD]   | [TBD]        |
| `tests/`       | [TBD]   | [TBD]        |

## Module Dependencies

```
main
├── module1
│   └── utils
└── module2
    └── utils
```

---

## Example: Web Application

```
web-app/
├── public/
│   ├── index.html
│   └── assets/
├── src/
│   ├── components/
│   ├── services/
│   ├── utils/
│   └── app.js
├── tests/
├── .context/
└── package.json
```

## Example: Go Backend API

```
go-api/
├── cmd/
│   └── server/
│       └── main.go           # Application entry point
├── internal/
│   ├── handlers/             # HTTP handlers
│   │   ├── user.go
│   │   └── health.go
│   ├── models/               # Data models
│   │   └── user.go
│   ├── database/             # Database connection
│   │   └── db.go
│   └── middleware/           # Middleware functions
│       └── auth.go
├── pkg/                      # Public packages
│   └── utils/
│       └── validator.go
├── configs/                  # Configuration files
│   └── config.yaml
├── migrations/               # Database migrations
│   └── 001_initial.sql
├── .context/
├── go.mod
├── go.sum
└── README.md
```

**Tech Stack Example:**
| Area       | Technology              |
| ---------- | ----------------------- |
| Language   | Go 1.21+                |
| Router     | gorilla/mux or chi      |
| Database   | PostgreSQL + pgx driver |
| Migration  | golang-migrate          |
| Testing    | testing + testify       |

## Example: Vanilla JS Frontend (Easiest)

```
frontend/
├── index.html                # Main HTML file
├── css/
│   ├── style.css            # Custom styles
│   └── reset.css            # CSS reset
├── js/
│   ├── app.js               # Main app logic
│   ├── api.js               # API calls
│   └── utils.js             # Helper functions
├── assets/
│   ├── images/
│   └── icons/
├── .context/
└── README.md
```

**Tech Stack Example:**
| Area       | Technology                  |
| ---------- | --------------------------- |
| HTML       | HTML5                       |
| CSS        | CSS3 (no framework)         |
| JavaScript | Vanilla ES6+ (no framework) |
| API Calls  | Fetch API                   |
| Build      | None (direct browser use)   |

## Example: Full-Stack (Go + Vanilla JS)

```
fullstack-app/
├── backend/
│   ├── cmd/
│   │   └── server/
│   │       └── main.go
│   ├── internal/
│   │   ├── handlers/
│   │   ├── models/
│   │   └── database/
│   ├── go.mod
│   └── .context/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── app.js
│   │   └── api.js
│   └── .context/
├── docs/
├── .gitignore
└── README.md
```

**Tech Stack Example:**
| Layer    | Technology         |
| -------- | ------------------ |
| Backend  | Go 1.21+ (net/http)|
| Frontend | HTML/CSS/Vanilla JS|
| Database | SQLite or PostgreSQL|
| API      | REST (JSON)        |
| CORS     | rs/cors            |
