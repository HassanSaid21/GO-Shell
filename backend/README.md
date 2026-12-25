# Backend

A Go backend service for the GO-Shell monorepo.

## Prerequisites

- Go 1.22 or newer
- GolangCI-Lint 2.x

## Getting Started

Install dependencies:

```powershell
cd backend
go mod tidy
```

Run the application:

```powershell
go run ./...
```

Run tests:

```powershell
go test ./...
```

## Code Quality

Format the code:

```powershell
go fmt ./...
```

Run the configured linters:

```powershell
golangci-lint run
```

Apply available formatting changes:

```powershell
golangci-lint fmt
```

## Configuration

Copy the environment template when one is added:

```powershell
Copy-Item .env.example .env
```

Do not commit real secrets or `.env` files.

## Recommended Structure

```text
backend/
├── cmd/          # Executable entry points
├── internal/     # Application-specific private packages
├── pkg/          # Reusable packages
├── migrations/   # Database migrations
├── .golangci.yml # Linter configuration
└── README.md
```
