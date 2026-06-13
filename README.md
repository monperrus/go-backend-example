# go-backend-example

A minimal "Hello, World!" HTTP server in Go, containerized and continuously
deployed to [Fly.io](https://fly.io).

## Running locally

```bash
go run .
```

The server listens on port `8080` by default (or the port set by the `PORT`
environment variable) and responds with `Hello, World!` on `/`.

## Running with Docker

```bash
docker build -t go-backend-example .
docker run -p 8080:8080 go-backend-example
```

## Deploying to Fly.io

This repo includes a `fly.toml` and a GitHub Actions workflow
(`.github/workflows/fly-deploy.yml`) that deploys to Fly.io on every push to
`main`.

### One-time setup

1. Install [flyctl](https://fly.io/docs/hands-on/install-flyctl/) and sign in:
   ```bash
   flyctl auth login
   ```
2. Create the app (only needed once, adjust the app name in `fly.toml` if
   needed):
   ```bash
   flyctl launch --no-deploy
   ```
3. Generate a deploy token and add it as a GitHub Actions secret named
   `FLY_API_TOKEN`:
   ```bash
   flyctl tokens create deploy
   ```
   Add the resulting token to the repository secrets at
   **Settings > Secrets and variables > Actions**.

### Manual deploy

```bash
flyctl deploy
```

After that, every push to `main` will automatically build and deploy the app
via GitHub Actions.
