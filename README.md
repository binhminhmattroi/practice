# test-api

A small Go REST API, built as a personal project to practice containers, CI and deploying to AWS.

## What it does

`GET /health` returns:

```json
{"status":"ok"}
```

## Run it locally

Requires Go (see the version in `go.mod`).

```
go run .
```

Then open http://localhost:8080/health.

## Run it with Docker

```
docker build -t test-api .
docker run -p 8080:8080 test-api
```

The Dockerfile uses a two-stage build, so the final image holds only the compiled program on Alpine Linux (about 28 MB on disk).

## Tests

```
go test ./...
```

## CI

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push:

1. `go vet ./...`
2. `go test ./...`
3. `docker build`

### AWS deployment (took this out temporarily to save money in running server Dec 17, 2026)
#
#A GitHub Actions job deploys the app to a temporary Amazon EC2 server (Amazon Linux 2023) when changes are merged into `main`. It logs in over SSH with a dedicated key stored as a GitHub secret, pulls the latest code, rebuilds the Docker image and restarts the container, then checks the `/health` endpoint.
#
#This was a learning project. I shut down the server and removed the keys and secrets afterward to avoid cost and exposure, so the deploy job no longer runs.
