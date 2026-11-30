# Kanban Application Deployment Using Jenkins CI/CD Pipeline on AWS

## Project Overview

Automated deployment of a Kanban Task Manager application using Docker, Jenkins, and AWS EC2. The project implements a CI/CD pipeline that builds, publishes, and deploys the application whenever changes are pushed to GitHub.

## Source Repository

**Original Application:**  
https://github.com/Vennilavanguvi/kanban-dashboard

**Project Repository:**  
https://github.com/premvishalx/kanban-cicd-aws-deployment

## Technologies Used

- React, TypeScript, Vite
- Docker and Nginx
- Jenkins
- Git and GitHub
- Docker Hub
- AWS EC2 (Amazon Linux 2023)

## Application Setup

Clone the repository:

```bash
git clone https://github.com/premvishalx/kanban-cicd-aws-deployment.git
cd kanban-cicd-aws-deployment
npm install
npm run dev
```

**Application Configuration:**

- Development start command: `npm run dev`
- Production build command: `npm run build`
- Production container port: `8080`
- EC2 application port: `80`
- Production application files are generated in the `dist` directory and served using Nginx.
- No application-specific environment variables are currently configured for this deployment.

Before containerization, the application was started locally and its availability was verified in a browser to confirm that it was working correctly.

## Docker

The application is containerized using a multi-stage Dockerfile. The first stage uses Node.js to install dependencies and build the React application. The second stage uses an unprivileged Nginx image to serve only the generated production files.

**Docker implementation includes:**

- Multi-stage build to separate the build environment from the runtime environment.
- Lightweight Alpine-based images.
- Only the production build artifacts are copied into the final image.
- Nginx runs as a non-root user.
- Container health checks are configured to monitor application availability.
- Port `8080` is exposed by the container.

Build and run locally:

```bash
docker build -t kanban-dashboard:v1 .
docker run -d --name kanban-local -p 8080:8080 kanban-dashboard:v1
```

### Docker Security

The project follows basic Docker security practices:

- Uses lightweight base images to reduce the image size and attack surface.
- Runs Nginx using a non-root user instead of the root user.
- Uses `.dockerignore` to exclude unnecessary files and directories such as `node_modules`, `.git`, `.env`, and build output from the Docker build context.
- Does not include application secrets, access tokens, or credentials in the Dockerfile or image layers.
- Exposes only the application port required by the container.
- Avoids unnecessary packages, dependencies, and exposed ports in the final runtime image to keep the container lightweight and reduce its attack surface.

## Jenkins CI/CD Pipeline

Jenkins is installed on AWS EC2 and connected to the GitHub repository.

The following Jenkins plugins are used:

- Git – to retrieve source code from GitHub.
- Docker Pipeline – to support Docker operations in the pipeline.
- Credentials Binding – to securely provide stored credentials to pipeline steps.

The `Jenkinsfile` defines the following pipeline stages:

1. **Checkout** – Retrieves the latest source code from GitHub.
2. **Build Docker Image** – Builds the application image and tags it with the Jenkins build number and Git commit SHA.
3. **Push to Docker Hub** – Authenticates with Docker Hub and publishes the image.
4. **Deploy to EC2** – Pulls the published image and deploys the application container on the EC2 instance.
5. **Health Check** – Verifies container health and application response.

The pipeline also includes failure handling and rollback using the previously deployed image.

A GitHub webhook triggers the Jenkins pipeline automatically when code is pushed to the repository.

**Credentials Management:**

- GitHub and Docker Hub credentials are stored securely in Jenkins Credentials.
- The EC2 SSH key is also configured in Jenkins Credentials.
- Credentials are not hardcoded in the Jenkinsfile or application source code.
- The current deployment runs locally on the same EC2 instance as Jenkins, so the pipeline does not require SSH to deploy to a separate server.

## Docker Hub

**Repository:**  
https://hub.docker.com/r/premvishalx/kanban-cicd-aws-deployment

Docker images are published with versioned tags using the Jenkins build number and Git commit SHA. This allows individual builds to be identified and previous application versions to be used during rollback.

The published image was pulled from Docker Hub onto the EC2 environment and used for deployment, confirming that the registry image was available for use.

## AWS Deployment

The project is deployed on the active AWS EC2 instance:

- **Instance Name:** `kanban-cicd-server`
- **Operating System:** Amazon Linux 2023
- **Services:** Jenkins and Docker
- **Application Deployment:** Docker container running on the same EC2 instance
- **Application Port:** 80 (HTTP)

Jenkins manages the CI/CD pipeline, while Docker manages the application container on this instance.

### AWS Security Group Configuration

The EC2 instance requires the following inbound ports for the project:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH administration |
| 8080 | TCP | Jenkins web interface |
| 80 | TCP | Application access over HTTP |

Inbound access should be restricted to the appropriate trusted source IP addresses wherever possible. The application is served publicly over HTTP through port `80`.

**Live Application URL:**  
http://65.2.152.216

## Validation and Monitoring

The deployment is validated through Jenkins, Docker, and application-level checks.

- **Jenkins Build History:** Review successful and failed pipeline executions.
- **Jenkins Console Output:** Inspect stage execution, build results, and deployment logs.
- **Container Status:** Use `docker ps` to verify that the application container is running.
- **Container Logs:** Use `docker logs kanban-app` to inspect application and container output.
- **Container Health:** Use `docker inspect` to check the Docker health-check status.
- **Application Response:** Use `curl http://127.0.0.1:80/` to verify that the application responds successfully.
- **Failure Handling:** Verify that the pipeline detects deployment failures and attempts rollback using the previously deployed image.

## Docker Resource Limits

The application container is configured with resource limits to control its resource consumption on the EC2 instance.

- Memory limit: 512 MB
- CPU limit: 0.5 CPU

These limits are applied to the running container to prevent it from consuming excessive system resources.

The 512 MB memory and 0.5 CPU limits were selected to provide resources for the lightweight Kanban application while preventing excessive container resource consumption on the EC2 host.

## Bonus: Blue-Green Deployment

Implemented a Blue-Green deployment setup using two application environments and an Nginx reverse proxy.

The new environment is started and health-checked before traffic is switched. The previous environment is retained for rollback.

This approach helps minimize application downtime during deployment and provides a recovery option if the new environment fails validation.

The application remains reachable during deployment because the existing environment continues serving traffic until the new environment passes its health check and traffic is switched.

## Deliverables

- GitHub repository
- Dockerfile and `.dockerignore`
- Jenkinsfile
- Docker Hub repository
- AWS EC2 application deployment
- Application URL
- Project documentation and supporting screenshots

**Submitted by:** Prem Vishal