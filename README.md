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

### 8. GitHub Actions Secrets

The following repository secrets are configured for Docker Hub authentication:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

Sensitive credentials are stored in GitHub Actions Secrets and are not included in the source code.

### 9. Screenshots

The following screenshots demonstrate the implementation and successful deployment:

- GitHub repository and project structure.
  <img width="1920" height="1080" alt="Screenshot 2026-12-11 203408" src="https://github.com/user-attachments/assets/3ad45296-ad0e-4cf7-8ca7-378d00f6c9a1" />

- Successful Docker image build.
  <img width="1920" height="1080" alt="Screenshot 2026-12-11 203552" src="https://github.com/user-attachments/assets/3c983803-5f47-40d9-94d4-4b170b2d5177" />

- Docker Hub image repository.
  <img width="1920" height="1080" alt="Screenshot 2026-12-11 203552" src="https://github.com/user-attachments/assets/0d6b2051-cf44-4930-a77d-387901afb06b" />

- Kubernetes pods running successfully.
  <img width="863" height="68" alt="Screenshot 2026-12-11 203004" src="https://github.com/user-attachments/assets/5bbb5bfb-dad2-455d-acc8-9449776bbb6c" />

- Kubernetes Deployment and Service.
 
  <img width="525" height="92" alt="Screenshot 2026-12-11 203107" src="https://github.com/user-attachments/assets/afb4f89b-99ae-4c94-bae1-6344c0f842e4" />


- Ingress and TLS certificate status.
  
  <img width="655" height="100" alt="Screenshot 2026-12-11 203927" src="https://github.com/user-attachments/assets/de316237-950e-40ea-bf51-b4f03f428744" />


- GitHub Actions CI/CD pipeline success.
  <img width="1920" height="1080" alt="Screenshot 2026-12-11 203719" src="https://github.com/user-attachments/assets/b54ba24a-c858-4349-80c1-7bce12a2c012" />
  <img width="1920" height="1080" alt="Screenshot 2026-12-11 203729" src="https://github.com/user-attachments/assets/196756c9-c36e-4621-8702-cad8cc9106f4" />

- Application accessible over HTTPS web server.
  <img width="1920" height="1080" alt="Screenshot 2026-12-11 203346" src="https://github.com/user-attachments/assets/b20053af-a5f6-4a9e-8724-29b3b82a9ab0" />


### 10. Conclusion

This project demonstrates an end-to-end DevOps workflow involving Docker containerization, Kubernetes orchestration, automated CI/CD using GitHub Actions, and HTTPS security.

The deployment process automates application delivery from source code changes to a running Kubernetes application.
