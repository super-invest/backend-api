# Super Invest Backend

## Language Rule

**All code, comments, documentation, commit messages, variable names, API definitions, and any other text MUST be written in English. No exceptions.**

## Tech Stack

- Go 1.22
- Gin (HTTP framework)
- GORM (ORM)
- PostgreSQL (database)
- Entry point: `cmd/api/main.go`

## Project Structure

```
super-invest-backend/
├── cmd/api/              # Application entry point
├── internal/
│   ├── config/           # Configuration (env vars, config files)
│   ├── handler/          # HTTP request handlers (controller layer)
│   ├── middleware/        # Gin middleware (auth, logging, CORS, etc.)
│   ├── model/            # Data models (GORM models)
│   ├── repository/       # Data access layer (database operations)
│   ├── router/           # Route definitions
│   └── service/          # Business logic layer
├── pkg/
│   ├── database/         # Database connection and initialization
│   ├── response/         # Unified response format
│   └── validation/       # Request parameter validation
├── docs/api/             # API documentation (Swagger / Markdown)
├── scripts/              # Build and deployment scripts
├── migrations/           # Database migration scripts
├── go.mod
└── CLAUDE.md
```

## Coding Conventions

- Follow Go standard project layout: `internal/` for private packages, `pkg/` for reusable public packages
- Layered architecture: Handler → Service → Repository, strict unidirectional dependency
- Handlers only handle parameter parsing and response formatting; no business logic
- Service layer handles all business logic
- Repository layer handles database operations only; no business decisions
- All API responses use the unified format from `pkg/response/`
- Database migrations go in `migrations/`, named by timestamp
- Error handling: wrap errors with `fmt.Errorf` for context; never ignore an error

## API Conventions

- Base path: `/api/v1`
- Unified response format:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {}
  }
  ```
- Authentication: JWT (to be implemented)
- CORS: allow `localhost:3000` in development

## Commands

```bash
# Start dev server
go run cmd/api/main.go

# Download dependencies
go mod tidy
```
