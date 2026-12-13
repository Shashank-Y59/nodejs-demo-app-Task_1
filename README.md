# Node.js Demo App - CI/CD Pipeline

Task 1: Automate Code Deployment Using a CI/CD Pipeline

This project demonstrates an automated CI/CD workflow for a containerized Node.js application. A push or pull request targeting `main` triggers GitHub Actions to scan secrets and dependencies, run tests and static analysis, build a Docker image, and scan the image for vulnerabilities.

Verified Docker images are published to Docker Hub only after a successful push to the `main` branch.

## Technology Stack

- **Application:** Node.js 20 and Express
- **CI/CD:** GitHub Actions
- **Containerization:** Docker and Docker Buildx
- **Secret scanning:** Gitleaks
- **Dependency scanning:** npm audit
- **Static analysis:** Semgrep
- **Container scanning:** Trivy
- **Image registry:** Docker Hub

## Application

The Express application listens on port `3000` by default and exposes:

| Method | Endpoint | Response |
|---|---|---|
| `GET` | `/` | `200 OK` with JSON status and pipeline message |

Example response:

```json
{
  "status": "ok",
  "message": "CI/CD Pipeline Working!"
}
```

## Project Structure

```text
nodejs-demo-app/
├── .github/
│   └── workflows/
│       └── main.yml       # CI/CD pipeline
├── .dockerignore          # Files excluded from the Docker build context
├── .gitignore             # Local and secret files excluded from Git
├── Dockerfile             # Container image definition
├── index.js               # Express application
├── package.json           # Dependencies and npm scripts
├── test.js                # Automated smoke test
└── README.md
```

## How the Pipeline Works

The workflow is defined in [`.github/workflows/main.yml`](.github/workflows/main.yml) and runs for:

- Pull requests targeting `main`
- Pushes to `main`

The default GitHub Actions token permission is restricted to read contents and write security events.

### 1. Secret and Dependency Checks

The `security-checks` job:

1. Checks out the complete Git history for secret scanning.
2. Runs Gitleaks to detect exposed credentials or sensitive values.
3. Uses Node.js 20 with npm.
4. Installs the project dependencies.
5. Runs `npm audit --audit-level=high`.
6. Runs the test suite with `npm test`.

This job blocks the remaining jobs if secret scanning, dependency auditing, or tests fail.

### 2. Static Application Security Testing

The `sast-scan` job runs Semgrep with the Node.js and OWASP Top Ten rule sets. Its `--error` option fails the pipeline when findings are detected.

### 3. Docker Build and Vulnerability Scan

The `build-scan-push` job runs only after both preceding jobs succeed. It:

1. Builds the Docker image locally with Buildx.
2. Tags it using the Git commit SHA and Docker Hub username.
3. Runs Trivy against the image.
4. Fails on unfixed or fixed `CRITICAL` or `HIGH` OS/library vulnerabilities.
5. Pushes only when the event is a push to `main`.

Published tags are:

- `<DOCKERHUB_USERNAME>/nodejs-demo-app:latest`
- `<DOCKERHUB_USERNAME>/nodejs-demo-app:<COMMIT_SHA>`

Pull requests only build and scan the image; they do not publish it.

## Run Locally

### Prerequisites

- Node.js 20 or later
- npm
- Docker Desktop or Docker Engine
- Git

### Node.js

```bash
npm install
npm test
npm start
```

Open <http://localhost:3000>.

### Docker

Build the image:

```bash
docker build -t nodejs-demo-app .
```

Run it:

```bash
docker run --rm -p 3000:3000 nodejs-demo-app
```

Open <http://localhost:3000>.

Stop the container with `Ctrl+C`.

## Configure GitHub Actions

Add these repository secrets in **GitHub -> Settings -> Secrets and variables -> Actions**:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub account name or organization |
| `DOCKERHUB_TOKEN` | Docker Hub access token |

The `GITHUB_TOKEN` is provided automatically by GitHub Actions.

The Docker Hub token should be a scoped access token rather than the account password. Grant it permission to push the target repository.

## Docker Hub Usage

After a successful push to `main`:

```bash
docker pull <DOCKERHUB_USERNAME>/nodejs-demo-app:latest
docker run --rm -p 3000:3000 <DOCKERHUB_USERNAME>/nodejs-demo-app:latest
```

To run a specific verified build:

```bash
docker run --rm -p 3000:3000 <DOCKERHUB_USERNAME>/nodejs-demo-app:<COMMIT_SHA>
```

## Test and Security Checks

Run the available local checks with:

```bash
npm test
npm audit --audit-level=high
docker build -t nodejs-demo-app .
```

The application test currently verifies that the Express application module loads successfully. Gitleaks, Semgrep, and Trivy are executed in GitHub Actions.

## Deployment Flow

```text
Code push or pull request
        |
        v
Gitleaks + npm audit + npm test
        |
        v
Semgrep SAST scan
        |
        v
Build Docker image
        |
        v
Trivy vulnerability scan
        |
        +-- Pull request / failure
        |     +-- Stop or scan only
        |
        +-- Push to main / success
              +-- Login to Docker Hub
              +-- Push latest and commit-SHA tags
```

## Troubleshooting

### Docker login fails

- Confirm `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` are repository secrets.
- Verify that the Docker Hub token is active and authorized to push to the target repository.
- Ensure the repository name is available under the configured Docker Hub namespace.

### Dependency audit fails

Review the `npm audit` output, update vulnerable dependencies, and rerun:

```bash
npm audit
npm install
npm audit --audit-level=high
```

### Semgrep or Trivy fails

Open the GitHub Actions log for the exact finding. Update the affected source or dependency, rebuild the image, and rerun the workflow. Trivy findings configured as unfixed by the workflow are ignored.

### Image cannot be pulled

Confirm that the workflow ran as a push to `main`, not a pull request, and verify that Docker Hub contains the image tag.

## Task Deliverables

- Node.js Express application
- Dockerized application
- GitHub Actions CI/CD workflow
- Gitleaks secret detection
- npm dependency vulnerability audit
- Semgrep SAST scanning
- Trivy container image scanning
- Verified Docker image publishing to Docker Hub
- Automated unit test execution
- Project documentation
