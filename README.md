# go-bid

Auction House API written in Go, built to demonstrate real-world backend concepts: authentication, an auction/bidding domain and a clean, idiomatic project structure.

## Features

- User authentication: signup, login and logout
- Auction and bidding domain
- Standard Go project layout (`cmd` / `internal`)
- Containerized local setup with Docker Compose
- Live reload in development with Air

## Tech

- **Go** — application language
- **PostgreSQL** — database (via Docker Compose)
- **Docker Compose** — local infrastructure
- **Air** — live reload during development

## Architecture

See `fluxo.excalidraw` for a diagram of the request flow and architecture.

## Getting started

    # clone the repository
    git clone https://github.com/marcelodiasdev/go-bid.git
    cd go-bid

    # start infrastructure (database, etc.)
    docker compose up -d

    # run with live reload (Air)
    air

    # or run directly
    go run ./cmd/...

> Adjust the database, environment variables and cmd path to match your setup.
