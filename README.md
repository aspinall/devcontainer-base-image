# devcontainer-base-image

A pre-built Docker image for development containers with GitHub CLI and Claude Code pre-installed.

## Overview

This repository builds and publishes a customized devcontainer base image to GitHub Container Registry at [`ghcr.io/aspinall/devcontainer-base-image`](https://ghcr.io/aspinall/devcontainer-base-image).

The image extends the Microsoft devcontainers Ubuntu base image and adds:
- **GitHub CLI (`gh`)** — official GitHub command-line tool
- **Claude Code** — Anthropic's CLI for Claude with integrated development tools

## Quick Start

### Pull the Image

```bash
docker pull ghcr.io/aspinall/devcontainer-base-image:latest
```

### Run the Container

```bash
docker run --rm -it ghcr.io/aspinall/devcontainer-base-image:latest bash
```

### Using with Dev Containers

Add to your `.devcontainer/devcontainer.json`:

```json
{
  "image": "ghcr.io/aspinall/devcontainer-base-image:latest"
}
```

## Available Tags

- `latest` — most recent build
- `YYYY-MM-DD` — date-tagged builds
- Short git SHA (e.g., `abc1234`) — commit-specific builds

## Building Locally

Build the image:

```bash
docker build -t devcontainer-base-image .
```

Test the image interactively:

```bash
docker run --rm -it devcontainer-base-image bash
```

Verify the tools are installed:

```bash
docker run --rm -u vscode devcontainer-base-image claude --version
docker run --rm -u vscode devcontainer-base-image gh --version
```

## Architecture

### Dockerfile

The `Dockerfile` uses a multi-step approach:

1. **Base Image** — extends `mcr.microsoft.com/devcontainers/base:ubuntu`
2. **GitHub CLI** — installs `gh` via official GitHub APT repository with keyring verification
3. **Claude Code** — installs via native installer as the `vscode` user
4. **Optimization** — cleans up apt cache to minimize image size

### CI/CD Pipeline

The `.github/workflows/build-image.yml` GitHub Actions workflow:

- **Triggers:**
  - Push to `main` when `Dockerfile` changes
  - Weekly on Mondays at 06:00 UTC (keeps base image up to date)
  - Manual dispatch via `workflow_dispatch`

- **Features:**
  - Builds with Docker Buildx for multi-platform support
  - Uses GitHub Actions cache for efficient layer caching
  - Runs automated tests (Claude Code and GitHub CLI version checks)
  - Pushes to GHCR with generated tags

## Development

### Prerequisites

- Docker or Docker Desktop
- Git

### Modifying the Image

Edit the `Dockerfile` to add tools or dependencies. When modifying, keep these practices:

- Always clean up apt cache in RUN layers: `apt-get clean && rm -rf /var/lib/apt/lists/*`
- Test changes locally before pushing
- The workflow automatically rebuilds on Dockerfile changes to `main`

### Testing Changes

After modifying the Dockerfile:

```bash
docker build -t devcontainer-base-image .
docker run --rm -u vscode devcontainer-base-image claude --version
docker run --rm -u vscode devcontainer-base-image gh --version
```

## Repository Structure

```
.
├── Dockerfile                      # Image definition
├── .github/workflows/
│   └── build-image.yml            # CI/CD pipeline
├── README.md                       # This file
├── CLAUDE.md                       # Claude Code guidance
└── .git/                          # Git repository
```

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Support

For issues or questions:
- Check the [GitHub Issues](https://github.com/aspinall/devcontainer-base-image/issues)
- Review [Claude Code documentation](https://claude.ai/code)
- See [GitHub CLI documentation](https://cli.github.com/manual)
