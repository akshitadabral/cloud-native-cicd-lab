# Cloud-Native CI/CD Pipeline – Order Service

## Lab Overview

This project demonstrates the implementation of an end-to-end CI/CD pipeline for a Spring Boot application using Java 17, Maven, Docker, GitHub Actions, GitHub Container Registry (GHCR), and Kubernetes (k3d).

The pipeline automates application testing, Docker image creation, image publishing, and Kubernetes deployment. It also demonstrates automated failure detection through pull requests and recovery from unsuccessful deployments using Kubernetes rollback.

## Technologies Used

- **Java 17** – Application development
- **Spring Boot** – REST API development
- **Maven** – Build management and dependency handling
- **JUnit 5** – Unit testing
- **MockMvc** – REST endpoint testing
- **Docker** – Application containerization
- **GitHub Actions** – CI/CD automation
- **GitHub Container Registry (GHCR)** – Docker image storage
- **Kubernetes** – Container orchestration
- **k3d** – Lightweight Kubernetes cluster
- **kubectl** – Kubernetes resource management

## Application Endpoints

The Order Service application exposes the following REST endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/api/v1/status` | GET | Returns the application service name, operational status, and version |
| `/healthz` | GET | Returns the application health status |

### Example Responses

**Application Status – `/api/v1/status`**

```json
{
  "service": "order-service",
  "status": "OPERATIONAL",
  "version": "1.0.0-local"
}
```

**Health Check – `/healthz`**

```json
{
  "probe": "READY"
}
```

The application version is configurable through the `APP_VERSION` environment variable.

## CI/CD Pipeline Workflow

The GitHub Actions workflow is defined in `.github/workflows/ci-cd.yml` and consists of three jobs.

### 1. Unit Test

- Checks out the source code.
- Configures Java 17.
- Runs Maven test cases using `mvn -B clean test`.
- Verifies the application endpoints using JUnit 5 and MockMvc.
- Prevents subsequent jobs from executing if tests fail.

### 2. Build and Push Docker Image

- Runs after successful completion of the unit-test job.
- Builds the multi-stage Docker image.
- Authenticates with GitHub Container Registry.
- Tags the image using the short Git commit SHA.
- Publishes the Docker image to GHCR.

**GHCR Image:**

`ghcr.io/akshitadabral/cloud-native-cicd-lab`

### 3. Deploy Application to Kubernetes

- Runs after successful image publishing.
- Creates an ephemeral k3d Kubernetes cluster inside the GitHub Actions runner.
- Applies the Kubernetes Deployment configuration.
- Deploys the published GHCR image.
- Verifies the deployment using Kubernetes rollout status.
- Performs an HTTP smoke test to check application availability.

The ephemeral cluster is created for automated deployment verification during the workflow execution.

## Docker Configuration

The application is containerized using a multi-stage Dockerfile.

- Uses Maven and Java 17 for building the application.
- Separates the build environment from the runtime environment.
- Uses Eclipse Temurin JRE for the final runtime image.
- Creates a non-root Linux user named `appuser`.
- Runs the application without root privileges.
- Uses Docker layer caching to improve build efficiency.

### Build Docker Image

```bash
docker build -t order-service:1.0.0-local .
```

### Run Docker Container

```bash
docker run -d --name test-order -p 8080:8080 -e APP_VERSION=1.0.0-local order-service:1.0.0-local
```

### Verify Application

```bash
curl http://localhost:8080/api/v1/status
curl http://localhost:8080/healthz
```

### Verify Non-Root Execution

```bash
docker exec test-order whoami
```

Expected output:

```text
appuser
```

### Remove Test Container

```bash
docker rm -f test-order
```

## Kubernetes Configuration

The Kubernetes configuration is maintained in `k8s/deployment.yaml`.

The application deployment includes:

- Two application replicas.
- RollingUpdate deployment strategy.
- `maxSurge: 1` and `maxUnavailable: 0`.
- Readiness probe using `/healthz`.
- Liveness probe using `/healthz`.
- CPU and memory resource requests and limits.
- NodePort Service for application access.

### Local Kubernetes Deployment

A local k3d cluster named `local-cicd` was created to test the application deployment.

The locally built Docker image was imported into the cluster, and the Kubernetes Deployment and Service manifests were applied using kubectl.

## Verification Commands

The following commands can be used to verify the application and CI/CD pipeline.

### 1. Unit Testing

```bash
mvn -B clean test
```

Runs the Maven test suite.

### 2. Docker Image Build

```bash
docker build -t order-service:1.0.0-local .
```

Builds the multi-stage Docker image.

### 3. Docker Non-Root Verification

```bash
docker exec test-order whoami
```

Checks whether the container runs as `appuser`.

### 4. GitHub Actions Verification

```bash
gh run list --limit 3
```

Displays recent GitHub Actions workflow executions.

### 5. Kubernetes Deployment Verification

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl rollout status deployment/order-service
```

Checks the status of Kubernetes resources and deployment rollout.

### 6. Application Verification

```bash
curl http://localhost:8081/api/v1/status
```

Checks application accessibility through the configured Kubernetes port mapping.

### 7. Rollback Verification

```bash
kubectl rollout history deployment/order-service
kubectl rollout undo deployment/order-service
kubectl rollout status deployment/order-service
```

Displays deployment history, restores the previous working revision, and verifies the rollout.

## CI/CD Failure Verification

A separate branch named `test/broken-status` was created to demonstrate pipeline failure handling.

The application status response was temporarily modified from `OPERATIONAL` to `DEGRADED`, while the unit test continued expecting `OPERATIONAL`.

A pull request was created with the modified code.

The GitHub Actions unit-test job detected the failure. Consequently, the dependent build-and-push and deployment jobs were skipped.

This demonstrated how automated quality gates prevent faulty code from progressing through the CI/CD pipeline.

## Kubernetes Rollback Demonstration

A deployment failure was simulated by temporarily changing the application image to an invalid image tag.

```bash
kubectl set image deployment/order-service order-service=order-service:broken-tag
```

Kubernetes attempted to retrieve the invalid image, resulting in an image pull failure.

The previous working deployment revision was restored using:

```bash
kubectl rollout undo deployment/order-service
kubectl rollout status deployment/order-service
```

The application was then verified to confirm that the previous working version was restored.

## Lab Deliverables

- **GitHub Repository:** https://github.com/akshitadabral/cloud-native-cicd-lab
- **Verification Log:** https://github.com/akshitadabral/cloud-native-cicd-lab/blob/main/verification-log.txt

## Conclusion

This project demonstrates an end-to-end CI/CD pipeline for a Spring Boot application using GitHub Actions, Docker, GHCR, and Kubernetes.

It covers automated unit testing, multi-stage containerization, non-root container execution, Docker image publishing, Kubernetes deployment, health checks, rolling updates, pipeline failure detection, and rollback.

The implementation provides practical experience with cloud-native application development and automated deployment workflows.
