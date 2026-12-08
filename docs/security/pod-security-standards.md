# Kubernetes Pod Security Standards (PSS)

## Overview
Pod Security Standards provide built-in Kubernetes security controls for workloads.

## Configuration
The following namespaces use the Restricted standard in Audit and Warning modes:
- payments
- risk
- customer
- platform

Labels:
- pod-security.kubernetes.io/audit=restricted
- pod-security.kubernetes.io/warn=restricted

Enforcement mode is not enabled yet to avoid disrupting existing workloads.

## Insecure Workload Test
A test Pod named pss-test was created with:
- Root user (UID 0)
- Privilege escalation enabled
- SYS_ADMIN capability
- No seccomp profile

Kubernetes detected five Restricted standard violations.

The insecure test Pod was deleted.

## Secure Workload Test
A test Pod named secure-test was created with:
- runAsNonRoot: true
- runAsUser: 1000
- allowPrivilegeEscalation: false
- capabilities.drop: ALL
- seccompProfile: RuntimeDefault

Result:
- Pod created without PSS warnings.
- Container reached Running state.
- Ready: 1/1
- Restarts: 0

The secure test Pod was deleted after verification.

## Production Considerations
- Review existing workloads before enabling Enforce mode.
- Ensure application images support non-root execution.
- Drop unnecessary Linux capabilities.
- Use RuntimeDefault seccomp profiles.
- Monitor audit warnings and remediate violations.

This configuration is a development demonstration, not a PCI-DSS certification.
