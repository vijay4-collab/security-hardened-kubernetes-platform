# FinServ Digital - Security-Hardened Kubernetes Architecture

## 1. Overview

This project demonstrates a security-hardened Kubernetes platform for a fictional financial services organization, FinServ Digital.

The business scenario represents approximately 2.4 million users, 180,000 daily transactions, and 20 microservices. These figures describe the hypothetical business scenario and are not measured load-test results.

The implementation runs locally on Minikube using Docker Desktop and Calico. It is a learning and demonstration environment, not a production EKS deployment.

The architecture demonstrates:

- Kubernetes namespace isolation and RBAC.
- Calico NetworkPolicies.
- Istio service mesh and strict mTLS for Payments workloads.
- HashiCorp Vault secrets management.
- Kyverno admission policy validation.
- Falco runtime threat detection.
- Trivy container image vulnerability scanning.
- Cosign image signing and signature verification.
- Prometheus and Grafana monitoring.
- Kubernetes Horizontal Pod Autoscaling.
- GitHub Actions YAML and Kubernetes manifest validation.

## 2. Architecture Diagram

```mermaid
flowchart TB
    DEV["Developer"]
    GH["GitHub Repository"]
    CI["GitHub Actions"]
    YAML["YAML Linting"]
    KCONF["Kubernetes Manifest Validation"]

    DEV --> GH
    GH --> CI
    CI --> YAML
    CI --> KCONF

    subgraph K8S["Local Minikube Kubernetes Cluster"]
        subgraph CONTROL["Cluster Security Controls"]
            RBAC["Kubernetes RBAC"]
            NP["Calico NetworkPolicies"]
            PSS["Pod Security Standards: Audit and Warn"]
            KY["Kyverno: Audit Policy"]
        end

        subgraph APP["Application Namespaces"]
            PAY["Payments"]
            CUST["Customer"]
            RISK["Risk"]
            PLAT["Platform"]
            PAY --> PAYAPP["Payments Application"]
        end

        subgraph MESH["Service Mesh"]
            ISTIO["Istio Control Plane"]
            MTLS["Strict mTLS for Payments"]
            ISTIO --> MTLS
        end

        subgraph SECRETS["Secrets Management"]
            VAULT["HashiCorp Vault"]
            AGENT["Vault Agent Integration"]
            VAULT --> AGENT
            AGENT --> PAYAPP
        end

        subgraph RUNTIME["Runtime Security"]
            FALCO["Falco Runtime Detection"]
        end

        subgraph MONITOR["Monitoring"]
            PROM["Prometheus"]
            GRAF["Grafana"]
            PROM --> GRAF
        end

        subgraph SCALE["Workload Scaling"]
            HPA["Payments HPA"]
        end

        RBAC -.-> APP
        NP -.-> APP
        PSS -.-> APP
        KY -.-> APP
        PAYAPP --> MTLS
        FALCO -. monitors .-> APP
        PROM -. collects metrics .-> APP
        HPA -. scales .-> PAYAPP
    end

    TRIVY["Trivy Image Scanning"]
    COSIGN["Cosign Signing and Verification"]

    DEV -. manual image security activities .-> TRIVY
    DEV -. image signing and verification activities .-> COSIGN
```

## 3. Architecture Components

### 3.1 CI/CD and Image Security
- GitHub stores application source code and Kubernetes manifests.
- GitHub Actions validates YAML syntax and Kubernetes manifests on pushes and pull requests to main.
- Trivy image vulnerability scanning is performed manually; it is not part of the GitHub Actions workflow.
- Cosign signing and verification are documented as manual activities. The current Payments image is digest-pinned but has not been signed with the new Cosign key.


### 3.2 Kubernetes Security Controls
- Dedicated namespaces separate Payments, Customer, Risk, and Platform workloads.
- Kubernetes RBAC controls access through roles, role bindings, and service accounts.
- Calico NetworkPolicies restrict permitted ingress and egress traffic.
- Pod Security Standards use Audit and Warn labels; enforcement mode is not enabled.
- Kyverno validates security policies in Audit mode. It does not currently block non-compliant workloads.
- Resource quotas and limit ranges provide resource governance.


### 3.3 Service Mesh and Secrets Management
- Istio provides service mesh capabilities and strict mTLS for the Payments workload.
- The Customer-to-Payments communication path has been tested successfully with HTTP 200 through the mTLS-enabled service path.
- HashiCorp Vault integrates with the Payments workload through Vault Agent and Kubernetes authentication.
- The project includes a separate persistent Vault instance using standalone file storage and a 10Gi persistent volume claim.
- The local Vault configuration has TLS disabled and is not production-ready. High availability, encryption, backups, and recovery procedures remain production hardening requirements.


### 3.4 Runtime Security and Monitoring
- Falco monitors runtime activity and includes a custom rule validated using a test-file write event.
- Prometheus collects metrics from the Kubernetes environment and Payments-related targets.
- Grafana provides dashboards for monitoring and visualization.
- During validation, 12 Prometheus targets were reported as up and Grafana health returned successfully.
- Prometheus and Grafana currently use non-persistent storage in this local demonstration environment.


### 3.5 Workload Scaling
- The Payments workload uses a Horizontal Pod Autoscaler (HPA).
- The configured minimum replica count is 1 and the maximum is 5.
- The HPA targets 70% CPU utilization.
- Scaling behavior is demonstrated in the local Minikube environment and is not a production capacity benchmark.


## 4. Deployment and Validation Environment

The platform is deployed and tested on a local Minikube cluster using Docker Desktop and Calico networking.

The environment includes:
- Windows 11 with PowerShell.
- Docker Desktop as the container runtime environment.
- Minikube running Kubernetes locally.
- Calico for pod networking and NetworkPolicy enforcement.
- Helm for installing supporting platform components.

The GitHub Actions workflow performs YAML linting and Kubernetes manifest validation. It does not deploy workloads to the cluster.


## 5. Security and Operational Limitations

This implementation is an educational local demonstration. The following limitations must be addressed before production use:

- The platform has not been deployed to Amazon EKS or another production Kubernetes environment.
- Vault uses a local configuration with TLS disabled; production requires TLS, secure unsealing, high availability, backups, and recovery procedures.
- Prometheus and Grafana do not currently use persistent storage.
- Pod Security Standards use Audit and Warn rather than Enforce.
- Kyverno policies operate in Audit mode rather than blocking non-compliant resources.
- The current Payments image is digest-pinned but is not signed with the new Cosign key.
- Container image scanning has identified vulnerabilities that require ongoing review and remediation.
- The metrics-server configuration includes a local kubelet TLS verification workaround.
- The fictional business workload figures have not been validated through production-scale load testing.


## 6. Future Enhancements

Potential improvements include:
- Deploying and validating the architecture on Amazon EKS.
- Implementing highly available Vault with TLS, audit logging, and tested backup and recovery.
- Enforcing Pod Security Standards and Kyverno policies after compatibility testing.
- Adding persistent storage and retention policies for Prometheus and Grafana.
- Integrating Trivy scanning, SBOM generation, and Cosign signature verification into CI workflows.
- Strengthening GitHub Actions by pinning third-party actions and validation tool versions.
- Performing load, resilience, disaster recovery, and security testing.
- Conducting an independent PCI DSS assessment if the platform is adapted for a real cardholder data environment.
