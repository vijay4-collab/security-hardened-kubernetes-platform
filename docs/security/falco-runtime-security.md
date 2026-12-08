# Falco Runtime Threat Detection

## Overview
Falco provides runtime security monitoring for Kubernetes workloads.

## Installation
- Helm chart: 9.2.2
- Falco version: 0.45.2
- Namespace: falco
- Driver: modern_ebpf
- Status: Running (2/2 containers)

## Default Runtime Detection
Tested interactive shell execution inside a container.

Detection:
- Event: Shell spawned in a container with an attached terminal
- Process: sh
- Namespace: customer
- Pod: secure-test

Result: Falco generated a Notice alert.

## Custom File-Write Detection

Custom rule file:
falco/custom-rules-values.yaml

Rule name:
Detect Custom Test File Write

Condition:
Detects write operations to:
/tmp/falco-custom-test.txt

Priority: WARNING

Custom rule validation:
Schema validation successful.

## Custom Rule Test

Test Pod: falco-file-test
Namespace: customer
Image: busybox:1.36

Test operation:
echo FalcoTest > /tmp/falco-custom-test.txt

Result:
Falco generated the alert:
Custom Falco Alert: File write detected

Detected process: sh
Detected file: /tmp/falco-custom-test.txt

The temporary test Pod was deleted after verification.

## Production Considerations
- Configure alert forwarding to a centralized monitoring platform.
- Review and tune Falco rules to reduce false positives.
- Protect Falco configuration and logs.
- Validate eBPF support on production Kubernetes nodes.
- Test rules before enforcing automated responses.

This is a local Minikube demonstration, not a production deployment or PCI-DSS certification.
