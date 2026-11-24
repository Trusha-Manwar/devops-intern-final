# DevOps Intern Final Assessment

**Name:** Trusha Manwar

## Project Description

This project demonstrates a DevOps workflow for a containerized NGINX web application using Docker, GitHub Actions, Nomad, and centralized log monitoring.

## Technologies Used

- Git and GitHub
- Linux and Shell Scripting
- Docker and NGINX
- GitHub Actions
- GitHub Container Registry (GHCR)
- HashiCorp Nomad
- Promtail, Loki, and Grafana
- ShellCheck

## Prerequisites

Install or configure the following tools before running the project:

- Git
- Docker Desktop with WSL integration enabled (for WSL users)
- HashiCorp Nomad
- Linux, Ubuntu, or WSL environment
- Internet access to pull the GHCR image

## Project Structure

- `app/index.html` - Web application page
- `app/nginx.conf` - NGINX server configuration
- `app/Dockerfile` - Docker image configuration
- `scripts/sysinfo.sh` - System information script
- `scripts/healthcheck.sh` - Application health check script
- `nomad/nginx-app.nomad.hcl` - Nomad job configuration
- `monitoring/` - Loki, Promtail, and Grafana configuration
- `.github/workflows/ci.yml` - GitHub Actions workflow
- `docs/screenshots/` - Project evidence screenshots

## Application Features

- NGINX web server on port `8080`
- `/healthz` endpoint for health checking
- HTTP 404 response for unknown paths
- Build SHA information
- Non-root Docker container execution
- Automated ShellCheck validation
- Docker image build and application testing
- Automatic image publishing to GHCR

## Quick Start

Run these commands from the repository root:

```bash
docker build --build-arg BUILD_SHA=test -t devops-intern-final:test ./app
docker run -d --name devops-test -p 8085:8080 devops-intern-final:test
curl http://localhost:8085/healthz
```

Expected health response:

```text
healthy
```

Check the application at `http://localhost:8085/`.

Remove the test container when finished:

```bash
docker rm -f devops-test
```

## Additional Commands

### Linux System Information

```bash
./scripts/sysinfo.sh
```

### Application Health Check

```bash
./scripts/healthcheck.sh
```

The default URL is `http://localhost:8080/healthz`. Pass a different URL as an argument when using another host port.

### Check Container User

```bash
docker inspect --format='{{.Config.User}}' devops-test
```

Expected output:

```text
appuser
```

## CI/CD Pipeline

GitHub Actions automatically performs these steps:

1. Checks out the repository.
2. Runs ShellCheck.
3. Builds the Docker image.
4. Starts the container.
5. Performs health checks and application tests.
6. Cleans up the test container.
7. Publishes the image to GitHub Container Registry.

The workflow runs on pushes to `main` and `feature/*` branches and on pull requests targeting `main`.

## GitHub Container Registry

Image:

`ghcr.io/trusha-manwar/devops-intern-final`

The workflow publishes two tags:

- Git commit SHA
- `latest`

## CI Status

[![CI](https://github.com/Trusha-Manwar/devops-intern-final/actions/workflows/ci.yml/badge.svg)](https://github.com/Trusha-Manwar/devops-intern-final/actions/workflows/ci.yml)

## Git Workflow

The project follows a feature-branch workflow:

1. Create a feature branch.
2. Make changes.
3. Commit changes using conventional commit messages.
4. Push the branch.
5. Create a Pull Request.
6. Review and merge into `main`.

## Docker Security

The Docker container runs as a non-root user named `appuser`. Application files and required NGINX directories are configured for this user.

## Architecture

1. GitHub Actions validates the project and builds the Docker image.
2. The image is published to GHCR.
3. Nomad runs the containerized NGINX application.
4. The application exposes `/healthz` for health checks.
5. Promtail collects container logs and sends them to Loki.
6. Grafana queries Loki to explore collected logs.

## Nomad Deployment

Start a local Nomad development agent in a separate terminal and leave it running:

```bash
nomad agent -dev
```

From the repository root, validate the job:

```bash
nomad job validate nomad/nginx-app.nomad.hcl
```

Use the current commit SHA as the image tag. Make sure the GitHub Actions workflow has successfully published that SHA tag to GHCR before deploying:

```bash
IMAGE_TAG=$(git rev-parse HEAD)
nomad job run -var="image_tag=$IMAGE_TAG" nomad/nginx-app.nomad.hcl
```

Check deployment status:

```bash
nomad job status nginx-app
```

Find the allocated host port in the allocation details and test the health endpoint:

```bash
curl http://127.0.0.1:<HOST_PORT>/healthz
```

## Evidence

Project screenshots are stored in `docs/screenshots/`:

- [Project overview](docs/screenshots/project-evidence.png)
- [Docker health check](docs/screenshots/docker-health-check.png)
- [GitHub Actions workflow](docs/screenshots/github-actions-run.png)
- [GitHub Actions successful run](docs/screenshots/github-actions-success.png)
- [Grafana Loki query](docs/screenshots/grafana-loki-query.png)
- [Nomad allocation](docs/screenshots/nomad-allocation.png)

## Troubleshooting

### 1. Docker cannot find the Dockerfile

**Error:** `Dockerfile: no such file or directory`

**Cause:** The Dockerfile is inside the `app/` directory, not the repository root.

**Fix:**

```bash
docker build -t devops-intern-final:test ./app
```

### 2. Docker container name is already in use

**Error:** `Conflict. The container name "/devops-test" is already in use`

**Cause:** A previous container with the same name already exists.

**Fix:**

```bash
docker ps -a
docker rm -f devops-test
```

Then run the container again.

### 3. Nomad connection refused

**Error:** `connect: connection refused` at `127.0.0.1:4646`

**Cause:** The Nomad development agent is not running.

**Fix:** Start the agent in a separate terminal:

```bash
nomad agent -dev
```

Keep that terminal open and retry the Nomad command from another terminal.

## Known Limitations

- Nomad was tested using a local development agent, not a production cluster.
- The deployment uses a single application allocation and does not demonstrate multi-node high availability.
- Monitoring is configured for the local assessment environment.
- A private GHCR image requires registry authentication before Nomad can pull it.

## Deployment and Monitoring Status

The project includes Nomad deployment and centralized observability configuration.

- Nomad job: `nginx-app`
- Application health endpoint: `/healthz`
- Promtail: Collects container logs
- Loki: Stores and serves application logs
- Grafana: Provides log exploration through Loki

The deployment and monitoring setup were tested locally. This is an assessment environment, not a production deployment.

## Project Repository

[GitHub Repository](https://github.com/Trusha-Manwar/devops-intern-final)

