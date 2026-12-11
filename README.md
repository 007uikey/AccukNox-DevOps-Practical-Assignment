# AccukNox DevOps Practical Assignment

## Wisecow Application: Containerization and Kubernetes Deployment

### 1. Project Overview

This project demonstrates the containerization and deployment of the Wisecow application using Docker and Kubernetes.

The application displays random wisdom messages using `fortune` and `cowsay`. It is containerized using Docker and deployed on an AWS EC2 instance running K3s.

The project also implements an automated CI/CD pipeline using GitHub Actions and secures external application access using HTTPS.

### 2. Technologies Used

| Category | Technologies |
|---|---|
| Cloud Platform | AWS EC2 |
| Operating System | Amazon Linux 2023 |
| Containerization | Docker |
| Container Orchestration | Kubernetes (K3s) |
| CI/CD | GitHub Actions |
| Container Registry | Docker Hub |
| Ingress Controller | Traefik |
| TLS Certificate Management | cert-manager |
| SSL Certificate Provider | Let's Encrypt |
| DNS | DuckDNS |
| Version Control | Git and GitHub |
| Application | Bash, Fortune, Cowsay, Netcat |

### 3. Project Architecture

The project follows this deployment flow:

1. Developer pushes code to the GitHub repository.
2. GitHub Actions triggers the CI pipeline.
3. The pipeline builds the Docker image.
4. The Docker container is tested.
5. The image is pushed to Docker Hub with a commit-specific tag and the `latest` tag.
6. A self-hosted GitHub Actions runner on AWS EC2 executes the CD job.
7. Kubernetes updates the Wisecow Deployment with the newly built image.
8. Traefik Ingress routes external traffic to the application.
9. cert-manager manages the HTTPS certificate through Let's Encrypt.

### 4. Docker Containerization

The application is packaged into a Docker image using a Dockerfile.

The container installs the required dependencies:

- fortune-mod
- cowsay
- netcat-openbsd

The application listens on port 4499.

Docker image:

`deepika02003/wisecow`

### 5. Kubernetes Deployment

The application is deployed on a single-node K3s cluster running on AWS EC2.

Kubernetes resources:

- **Deployment:** Runs two Wisecow application replicas.
- **Service:** Exposes the application internally using ClusterIP.
- **Ingress:** Routes external HTTP/HTTPS traffic through Traefik.
- **ClusterIssuer:** Configures Let's Encrypt certificate issuance.

Kubernetes manifests are stored in the `k8s/` directory.

### 6. CI/CD Pipeline Using GitHub Actions

The CI/CD pipeline is configured in:

`.github/workflows/deploy.yaml`

**Continuous Integration (CI)**

- Checks out the source code.
- Verifies required project files.
- Builds the Docker image.
- Runs the container and tests application availability using curl.
- Logs in to Docker Hub using GitHub repository secrets.
- Pushes the Docker image to Docker Hub.
- Cleans up the test container.

**Continuous Deployment (CD)**

- Runs on a self-hosted GitHub Actions runner.
- Updates the Kubernetes Deployment with the newly built Docker image.
- Checks the rollout status.
- Verifies the running pods and Kubernetes services.

### 7. HTTPS Configuration

External application access is secured using HTTPS.

The following components are configured:

- DuckDNS for domain name resolution.
- Traefik as the Kubernetes Ingress controller.
- cert-manager for certificate management.
- Let's Encrypt for TLS certificates.

The application is accessible through its configured HTTPS domain.

Application URL: `https://wisecow-deepika.duckdns.org`

### 8. Repository Structure


AccukNox-DevOps-Practical-Assignment/
│
├── .github/
│   └── workflows/
│       └── deploy.yaml
│
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── cluster-issuer.yaml
│   └── cluster-issuer-prod.yaml
│
├── Dockerfile
├── .dockerignore
├── wisecow.sh
└── README.md

### 9. GitHub Actions Secrets

The following repository secrets are configured for Docker Hub authentication:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

Sensitive credentials are stored in GitHub Actions Secrets and are not included in the source code.

### 10. Screenshots

The following screenshots demonstrate the implementation and successful deployment:

- GitHub repository and project structure.
- Successful Docker image build.
- Docker Hub image repository.
- Kubernetes pods running successfully.
- Kubernetes Deployment and Service.
- Ingress and TLS certificate status.
- GitHub Actions CI/CD pipeline success.
- Application accessible over HTTPS.

### 11. Conclusion

This project demonstrates an end-to-end DevOps workflow involving Docker containerization, Kubernetes orchestration, automated CI/CD using GitHub Actions, and HTTPS security.

The deployment process automates application delivery from source code changes to a running Kubernetes application.
