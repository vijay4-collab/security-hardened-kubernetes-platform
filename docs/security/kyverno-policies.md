# Kyverno Kubernetes Security Policies

## Overview
Kyverno v1.20.0 is installed in the dedicated kyverno namespace using Helm chart 3.10.0.

## Components
- Admission Controller
- Background Controller
- Reports Controller
- Cleanup Controller

## Implemented Policy

Policy name: disallow-privileged-containers

API: policies.kyverno.io/v1 ValidatingPolicy

File: k8s/policies/disallow-privileged-containers.yaml

Purpose:
Prevent privileged containers in the following namespaces:
- payments
- risk
- customer
- platform

The policy checks regular containers, init containers and ephemeral containers.

## Enforcement Mode
Audit mode is enabled initially. Violations are reported without blocking Pod creation.

## Security Test
A test Pod named privileged-test was created in the customer namespace with:

privileged: true

Kyverno detected the violation.

PolicyReport result:
- Resource: privileged-test
- PASS: 0
- FAIL: 1
- WARN: 0
- ERROR: 0

The insecure test Pod was deleted after verification.

## Limitations
Audit mode reports violations but does not prevent privileged containers from running.
Enforcement should be changed to Deny after reviewing existing workloads and testing compatibility.

## Production Considerations
- Use least-privilege security contexts.
- Test policies before enforcing them.
- Monitor PolicyReports.
- Review policy exceptions carefully.
- Keep Kyverno and policies updated.
