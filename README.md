# HTML + Docker + Docker Compose + Jenkins CI/CD

A small starter project that serves a static HTML page using Nginx in Docker and
builds/deploys it through a Jenkins Declarative Pipeline.

## Project structure

```text
html-docker-jenkins-starter/
├── site/
│   └── index.html
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── .dockerignore
├── .gitignore
└── README.md
```

## Requirements

For local execution:
- Docker Desktop (Windows/macOS) or Docker Engine (Linux)
- Docker Compose v2 (`docker compose`)

For Jenkins CI/CD:
- A running Jenkins controller and an agent that executes this job
- Git available on the agent
- Docker Engine available to the agent
- Docker Compose v2 available to the agent
- `curl` available to the agent
- The Jenkins agent user must be allowed to access the Docker daemon

> The pipeline uses Linux shell commands (`sh`), so run it on a Linux Jenkins
> agent (or a suitable Linux container agent), not a native Windows agent.

## 1. Run locally

Open a terminal in this project directory.

Build the image:

```bash
docker compose build
```

Start the application:

```bash
docker compose up -d
```

Open this URL in your browser:

```text
http://localhost:8080
```

Check the running container:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f web
```

Stop and remove the container:

```bash
docker compose down
```

## 2. Run without Compose (optional)

Build:

```bash
docker build -t html-demo:local .
```

Run:

```bash
docker run -d --name html-demo-manual -p 8080:80 html-demo:local
```

Open `http://localhost:8080`, then clean up:

```bash
docker rm -f html-demo-manual
```

## 3. Configure Jenkins

1. Push this project to a Git repository that your Jenkins agent can access.
2. In Jenkins, select **New Item** and create a **Pipeline** job.
3. Under **Pipeline**, select **Pipeline script from SCM**.
4. Choose **Git**, enter your repository URL, and configure credentials if the
   repository is private.
5. Set the branch (for example, `*/main`) and script path to `Jenkinsfile`.
6. Save the job and select **Build Now**.

The Jenkins agent must have Docker and the Docker Compose v2 plugin installed.
It must also be able to run these commands without interactive sudo:

```bash
docker version
docker compose version
curl --version
```

On a Linux host, an administrator may need to grant the Jenkins agent user
permission to access the Docker socket. Docker socket access is effectively
root-level access on that machine, so grant it only to trusted agents.

## 4. What the Jenkins pipeline does

1. **Checkout** — retrieves the repository configured in the Jenkins job.
2. **Validate files** — checks that the Docker and HTML files exist.
3. **Build image** — builds the Nginx image using Docker Compose.
4. **Deploy** — starts or updates the service in the background.
5. **Smoke test** — requests `http://localhost:8080` and checks the page content.

The pipeline leaves the application running after a successful build. It deploys
to the Docker host used by the Jenkins agent. This is a simple demo deployment,
not a production deployment strategy.

## 5. Change the page

Edit `site/index.html`, commit and push the change. Run the Jenkins job again.
The pipeline rebuilds the image and recreates the service with the updated page.

## Troubleshooting

- **Port 8080 is already in use:** change the left side of `8080:80` in
  `docker-compose.yml`, then use the new port in the Jenkinsfile and README.
- **Permission denied on Docker:** ensure the Jenkins agent can access the
  Docker daemon; do not blindly run the entire Jenkins service as root.
- **`docker compose` not found:** install the Docker Compose v2 plugin on the
  Jenkins agent.
- **Smoke test fails:** check `docker compose ps`, `docker compose logs web`,
  and whether port 8080 is reachable from the Jenkins agent.
- **Jenkins `sh` step fails on Windows:** use a Linux Jenkins agent for this
  Jenkinsfile, or rewrite the shell steps as Windows batch/PowerShell steps.

## Notes

This starter does not publish the image to a container registry. For a real
deployment, add image tagging, registry credentials, vulnerability scanning,
approval gates, and deployment to a separate target environment.
