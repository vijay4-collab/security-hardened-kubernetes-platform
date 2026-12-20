# Security-Hardened Kubernetes Platform for Financial Microservices

A Kubernetes security engineering and DevSecOps demonstration for **FinServ Digital**, a fictional financial-services company.

## Project Overview

This project demonstrates the design and implementation of a security-focused Kubernetes platform for a financial microservices environment.

It applies defense-in-depth security practices across workload isolation, access control, network security, secrets management, service-to-service encryption, container image security, runtime threat detection, monitoring, and autoscaling.

**Current deployment:** Local Kubernetes cluster using Minikube, Docker Desktop, and Calico.

**Cloud deployment:** AWS EKS is a planned future enhancement. This project is not currently deployed on EKS.

## Business Scenario

The fictional FinServ Digital environment is designed around the following scenario:

- 2.4 million active users
- Approximately 180,000 daily transactions
- 20 microservices

These figures describe the project scenario, not measured production traffic or load-test results.

## Project Objectives

- Implement Kubernetes namespace isolation and RBAC.
- Apply Kubernetes Pod Security standards.
- Configure network segmentation using Calico NetworkPolicies.
- Integrate HashiCorp Vault for application secrets.
- Configure Istio mutual TLS for selected workloads.
- Scan container images using Trivy.
- Demonstrate image signature verification using Cosign.
- Detect suspicious container activity using Falco.
- Apply Kubernetes security policies using Kyverno.
- Monitor workloads using Prometheus and Grafana.
- Configure Horizontal Pod Autoscaling.

## Technology Stack

| Area | Technologies |
|---|---|
| Containerization | Docker |
| Container orchestration | Kubernetes, Minikube |
| Networking | Calico, Kubernetes NetworkPolicies |
| Access control | Kubernetes RBAC, Pod Security Standards |
| Secrets management | HashiCorp Vault |
| Service mesh | Istio |
| Image security | Trivy, Cosign |
| Policy enforcement | Kyverno |
| Runtime security | Falco |
| Monitoring | Prometheus, Grafana |
| Autoscaling | Kubernetes HPA, Metrics Server |
| Package management | Helm |
| Version control | Git, GitHub |

## Architecture Overview

The platform uses separate Kubernetes namespaces to isolate application workloads and platform components.

Application namespaces include:

- `payments`
- `customer`
- `risk`
- `platform`

The platform combines network policies, workload security settings, secrets management, service-to-service encryption, image security checks, runtime monitoring, and observability.

## Security Implementations

### 1. Namespace Isolation and RBAC

- Separate namespaces for application workloads.
- Kubernetes RBAC for access control.
- Pod Security Standards configured with audit and warning settings.

### 2. Network Security

- Calico NetworkPolicies to restrict communication between workloads.
- Explicit traffic allowances for required application communication.
- Monitoring access to the Payments workload's metrics endpoint.

### 3. Secrets Management

- HashiCorp Vault integration with the Payments application.
- Vault Agent injection configured for application secrets.
- Persistent Vault instance configured with file storage and a 10 GiB persistent volume claim.

### 4. Service Mesh Security

- Istio configured for selected application workloads.
- Strict mutual TLS configured for the Payments namespace.

### 5. Container Image Security

- Trivy used to scan container images for vulnerabilities.
- Cosign used to demonstrate container image signature verification.
- Payments workload image configured using an immutable image digest.

### 6. Runtime Security

- Falco deployed for runtime threat detection.
- Custom Falco rule tested to detect a designated file-write activity inside a container.

### 7. Kubernetes Policy Security

- Kyverno used to validate workload security configurations.
- A policy for privileged containers configured in Audit mode.

### 8. Monitoring and Autoscaling

- Prometheus for metrics collection.
- Grafana for monitoring and visualization.
- Kubernetes Horizontal Pod Autoscaler configured for the Payments workload.

## Validation Results

The following checks were successfully demonstrated during project validation:

| Component | Validation |
|---|---|
| Payments workload | Deployment rollout succeeded |
| Application connectivity | HTTP 200 response received |
| Vault persistence | 10 GiB PVC bound successfully |
| Vault health | Initialized and unsealed during verification |
| Prometheus | 12 active targets reported UP during verification |
| Grafana | Health endpoint returned database status OK |
| Falco | Custom file-write alert successfully generated |
| Kyverno | ValidatingPolicy reported Ready; 15 passes and 0 failures |
| Istio | Strict mTLS configured for selected workloads |
| Cosign | Historical Payments image digest successfully verified |

These are local lab validation results, not production performance or security certification results.

## Important Limitations

- The project currently runs locally on Minikube, not AWS EKS.
- The currently deployed NGINX image digest is pinned, but its signature has not been verified with the newly generated Cosign key.
- The Kyverno privileged-container policy is configured in Audit mode; it reports violations rather than blocking them.
- The latest Trivy scan identified vulnerabilities, including a critical vulnerability for which no fixed version was listed at scan time.
- Prometheus and Grafana are configured without persistent storage in this demonstration.
- Metrics Server uses an insecure kubelet TLS verification workaround in the local lab.
- Istio and Vault configurations are demonstration implementations and require additional production hardening.

## Future Enhancements

- Deploy the platform to AWS EKS.
- Integrate AWS IAM and cloud-native security controls.
- Configure production-grade Vault high availability, TLS, audit logging, and backups.
- Enable persistent monitoring storage.
- Move Kyverno policies from Audit to enforcement after testing.
- Build and sign a project-owned application image.
- Integrate image scanning, SBOM generation, and signature verification into CI/CD.
- Perform application load testing and performance validation.
- Conduct a formal compliance assessment against applicable PCI DSS requirements.

## Repository Structure

The repository contains Kubernetes manifests, configuration files, and documentation for the platform's security, deployment, and operational components.

See the repository directories and `docs` folder for the implementation details and operational documentation.

## Disclaimer

This is an educational DevSecOps and Kubernetes security demonstration. It is not a production financial-services deployment, an AWS EKS implementation, or a PCI DSS certification.

## Author

**Vijay R**

GitHub: https://github.com/vijay4-collab/security-hardened-kubernetes-platform
