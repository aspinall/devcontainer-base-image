# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository builds a pre-built devcontainer base image and publishes it to GitHub Container Registry (`ghcr.io/aspinall/devcontainer-base-image`). The image extends `mcr.microsoft.com/devcontainers/base:ubuntu` and adds GitHub CLI and Claude Code.

## Building and Testing

Build the image locally:
```bash
docker build -t devcontainer-base-image .
```

Test the image interactively:
```bash
docker run --rm -it devcontainer-base-image bash
```

## CI/CD

The GitHub Actions workflow (`.github/workflows/build-image.yml`) builds and pushes to GHCR on:
- Push to `main` when `Dockerfile` changes
- Weekly on Monday at 06:00 UTC (keeps base image up to date)
- Manual `workflow_dispatch`

Tags produced: `latest`, `YYYY-MM-DD` date, and short git SHA.

## Architecture

- **`Dockerfile`** — single-file image definition; extends the Microsoft devcontainers Ubuntu base, installs `gh` (GitHub CLI) via its official APT repository, then installs Claude Code via its native installer
- **`.github/workflows/build-image.yml`** — builds with Docker Buildx, uses GitHub Actions cache (`cache-from/cache-to: type=gha`) for layer caching, and pushes to GHCR using `GITHUB_TOKEN`

When modifying the Dockerfile, keep `apt-get clean && rm -rf /var/lib/apt/lists/*` at the end of any `apt-get install` layer to minimise image size.
