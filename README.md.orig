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

## AWS

I ran the container by hand on a small Amazon EC2 server (Amazon Linux 2023), with the network rules limited to my own IP address, and confirmed the `/health` endpoint answered from the browser. The server has since been shut down. An automatic deploy step is not built yet.
