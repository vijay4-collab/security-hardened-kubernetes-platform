# PCI DSS v4.0.1 Security Control Mapping

## 1. Purpose

This document maps the security controls implemented in the FinServ Digital Security-Hardened Kubernetes Platform project to relevant PCI DSS v4.0.1 requirements.

The project demonstrates technical security controls in a local Minikube environment. This mapping is for educational and design purposes only. It does not establish PCI DSS compliance or replace a formal assessment.

## 2. Project Environment

- Platform: Kubernetes (Minikube)
- Container runtime: containerd
- Network security: Calico NetworkPolicies
- Service mesh: Istio
- Secrets management: HashiCorp Vault
- Policy enforcement: Kyverno
- Runtime security: Falco
- Image scanning: Trivy
- Image signing: Cosign
- Monitoring: Prometheus and Grafana
- CI/CD validation: GitHub Actions

## 3. PCI DSS Control Mapping

### Requirement 1 – Install and Maintain Network Security Controls

**Project controls:**
- Kubernetes default-deny ingress and egress NetworkPolicies.
- Namespace-level network isolation.
- Explicit DNS and service communication permissions.
- Istio service mesh with strict mTLS for Payments.
- Customer-to-Payments traffic restricted through policies.

**Evidence:**
- `k8s/network-policies/`
- `k8s/policies/payments-strict-mtls.yaml`
- Successful network isolation and connectivity tests.

**Status:** Partially implemented.

**Gap:** Production firewall architecture, CDE boundary definition, network diagrams, and formal segmentation testing are not implemented.

### Requirement 2 – Apply Secure Configurations to All System Components

**Project controls:**
- Pod Security Standards audit and warn labels.
- Kyverno policy to detect privileged containers.
- ResourceQuotas and LimitRanges.
- Kubernetes namespace isolation.
- Secure workload configuration practices.

**Evidence:**
- `k8s/policies/disallow-privileged-containers.yaml`
- `k8s/` namespace and quota manifests.
- Pod Security Standards test documentation.

**Status:** Partially implemented.

**Gap:** Complete secure configuration baselines, configuration reviews, and production enforcement are still required.

### Requirement 3 – Protect Stored Account Data

**Project controls:**
- HashiCorp Vault integration.
- Kubernetes authentication to Vault.
- Restricted Vault policy for Payments application secrets.
- Secret injection into the application Pod.

**Evidence:**
- `vault/policies/payments-read.hcl`
- Vault Kubernetes authentication configuration.
- Payments application secret injection test.

**Status:** Partially implemented.

**Gap:** The project does not implement cardholder-data storage protection, PAN masking, retention and deletion controls, or production-grade persistent and highly available key management. No real payment card data is used.

### Requirement 4 – Protect Cardholder Data with Strong Cryptography During Transmission

**Project controls:**
- Istio service mesh.
- Strict mTLS through PeerAuthentication.
- Encrypted service-to-service communication between workloads.

**Evidence:**
- `k8s/policies/payments-strict-mtls.yaml`
- Customer-to-Payments connectivity test.
- Istio sidecar and mTLS configuration.

**Status:** Partially implemented.

**Gap:** Public-network TLS configuration, certificate lifecycle management, and production cryptographic configuration reviews are not demonstrated.

### Requirement 5 – Protect All Systems and Networks from Malicious Software

**Project controls:**
- Trivy container image vulnerability scanning.
- Falco runtime threat detection.
- Custom Falco rule for detecting test file writes.

**Evidence:**
- Trivy image scan results.
- `docs/security/falco-runtime-security.md`
- Falco custom alert test.

**Status:** Partially implemented.

**Gap:** Enterprise anti-malware coverage, centralized alert response, and continuous security operations are not implemented. Vulnerability scanning is not a replacement for anti-malware protection.

### Requirement 6 – Develop and Maintain Secure Systems and Software

**Project controls:**
- GitHub Actions CI validation.
- YAML linting and Kubernetes manifest validation.
- Trivy image scanning.
- Cosign container image signing and verification.
- Kyverno workload security policies.

**Evidence:**
- `.github/workflows/kubernetes-security.yml`
- `docs/security/cosign-image-signing.md`
- `docs/security/kyverno-policies.md`

**Status:** Partially implemented.

**Gap:** Automated image scanning and signature verification are not fully integrated into CI/CD. Secure development lifecycle procedures, code reviews, and vulnerability remediation tracking need further work.

### Requirement 7 – Restrict Access to System Components and Cardholder Data

**Project controls:**
- Namespace-based team isolation.
- Kubernetes Roles and RoleBindings.
- Dedicated developer service accounts.
- Restricted Vault secret access policies.

**Evidence:**
- Namespace RBAC manifests.
- Payments developer access tests.
- `vault/policies/payments-read.hcl`

**Status:** Partially implemented.

**Gap:** RBAC permissions need further least-privilege refinement, formal access reviews, and documented business need-to-know approvals.

### Requirement 8 – Identify Users and Authenticate Access to System Components

**Project controls:**
- Dedicated Kubernetes service accounts.
- Kubernetes authentication integration with Vault.
- Vault role restrictions by service account and namespace.

**Evidence:**
- Payments service account configuration.
- Vault Kubernetes authentication configuration.
- Successful Vault authentication test.

**Status:** Partially implemented.

**Gap:** Human user MFA, centralized identity management, account lifecycle management, and periodic authentication reviews are not implemented.

### Requirement 9 – Restrict Physical Access to Cardholder Data

**Project controls:**
- No direct physical security implementation in this local Kubernetes project.

**Evidence:**
- Not demonstrated.

**Status:** Not implemented / outside the project scope.

**Gap:** Physical facility access, visitor management, media handling, and physical security monitoring require separate organizational controls.

### Requirement 10 – Log and Monitor All Access to System Components and Cardholder Data

**Project controls:**
- Prometheus metrics collection.
- Grafana monitoring dashboards.
- Falco runtime security alerts.
- Kubernetes workload monitoring.

**Evidence:**
- Grafana Kubernetes Monitoring Dashboard.
- Prometheus target health checks.
- `docs/security/falco-runtime-security.md`

**Status:** Partially implemented.

**Gap:** Centralized audit logging, protected log retention, access monitoring, time synchronization, and documented incident response procedures are not fully implemented. Metrics are not a substitute for audit logs.

### Requirement 11 – Test Security of Systems and Networks Regularly

**Project controls:**
- Trivy vulnerability scanning.
- Kubernetes manifest validation in CI.
- NetworkPolicy isolation testing.
- Kyverno policy testing.
- Falco runtime detection testing.

**Evidence:**
- Trivy scan results.
- GitHub Actions workflow.
- NetworkPolicy connectivity tests.
- Kyverno and Falco security test results.

**Status:** Partially implemented.

**Gap:** Formal internal and external penetration testing, recurring vulnerability scans, and independent segmentation validation are not demonstrated.

### Requirement 12 – Support Information Security with Organizational Policies and Programs

**Project controls:**
- Security documentation.
- Kubernetes security architecture.
- Security implementation and testing records.
- Planned operational and onboarding documentation.

**Evidence:**
- `docs/security/`
- `docs/compliance/`
- Project README and GitHub Actions workflow.

**Status:** Partially implemented.

**Gap:** Formal organizational security policies, risk assessments, employee awareness training, incident response governance, and third-party service provider management are outside this project.

## 4. Summary

| PCI DSS Requirement | Project Status |
|---|---|
| 1 – Network Security | Partial |
| 2 – Secure Configurations | Partial |
| 3 – Stored Account Data | Partial |
| 4 – Transmission Encryption | Partial |
| 5 – Malware Protection | Partial |
| 6 – Secure Development | Partial |
| 7 – Access Restriction | Partial |
| 8 – Authentication | Partial |
| 9 – Physical Security | Not implemented |
| 10 – Logging and Monitoring | Partial |
| 11 – Security Testing | Partial |
| 12 – Information Security Policy | Partial |

## 5. Important Production Gaps

The following improvements are required before considering a real payment-card environment:

1. Production-grade, persistent and highly available Vault deployment.
2. Formal cardholder data environment (CDE) architecture and segmentation.
3. Strong identity management and MFA.
4. Centralized, protected audit logging and retention.
5. Production TLS and certificate lifecycle management.
6. Automated image scanning and signature verification in CI/CD.
7. Enforced workload security policies after compatibility testing.
8. Regular vulnerability assessments and penetration testing.
9. Physical security and organizational policy controls.
10. Independent PCI DSS assessment by an appropriately qualified assessor where required.

## 6. Conclusion

The FinServ Digital Kubernetes project demonstrates several technical security capabilities relevant to PCI DSS v4.0.1, including network segmentation, workload isolation, secrets management, encryption between services, image scanning, runtime threat detection, access control, and monitoring.

However, this is a local educational implementation, not a PCI DSS-compliant payment environment. All mappings require validation against the actual cardholder data environment, applicable PCI DSS requirements, and assessment evidence.

## 7. Reference

PCI Security Standards Council (PCI SSC).

Payment Card Industry Data Security Standard (PCI DSS) v4.0.1 – Requirements and Testing Procedures.

Official document library:
https://www.pcisecuritystandards.org/document_library/

Accessed: December 2026.
