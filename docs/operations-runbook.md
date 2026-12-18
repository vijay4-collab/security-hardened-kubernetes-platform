# Operations and Troubleshooting Runbook

## 1. Purpose

This document explains how to operate, monitor, and troubleshoot the Security-Hardened Kubernetes Platform for FinServ Digital.

The project currently runs locally on Minikube. These procedures are intended for the local development and demonstration environment.

## 2. Environment Overview

| Component | Configuration |
|---|---|
| Kubernetes | Minikube |
| Container Runtime | containerd |
| Networking | Calico |
| Service Mesh | Istio |
| Secrets Management | HashiCorp Vault |
| Monitoring | Prometheus and Grafana |
| Runtime Security | Falco |
| Policy Enforcement | Kyverno |
| Image Security | Trivy and Cosign |

### Important Namespaces

- payments: Payment application workloads.
- customer: Customer-facing workloads.
- risk: Risk management workloads.
- platform: Platform-related workloads.
- monitoring: Prometheus and Grafana.
- vault: HashiCorp Vault.
- istio-system: Istio control plane.
- falco: Runtime security monitoring.

## 3. Cluster Startup

1. Start Docker Desktop.
2. Open PowerShell.
3. Navigate to the project directory.
4. Check the Minikube cluster.

    minikube status -p minikube-calico
    kubectl get nodes
    kubectl get namespaces

## 4. Cluster Health Checks

Use these commands to inspect cluster health:

    kubectl get nodes -o wide
    kubectl get pods -A
    kubectl get services -A
    kubectl get deployments -A
    kubectl get events -A --sort-by=.metadata.creationTimestamp

Investigate pods that are Pending, CrashLoopBackOff, ImagePullBackOff, or not Ready.


## 5. Payments Application Operations

Check the Payments deployment and pods:

    kubectl get deployments -n payments
    kubectl get pods -n payments
    kubectl get services -n payments

Check application logs:

    kubectl logs deployment/payments-app -n payments -c payments-app --tail=50

Restart the application if required:

    kubectl rollout restart deployment/payments-app -n payments

Verify rollout status:

    kubectl rollout status deployment/payments-app -n payments

## 6. NetworkPolicy Troubleshooting

List NetworkPolicies:

    kubectl get networkpolicies -A

Describe a policy:

    kubectl describe networkpolicy -n payments

When connectivity fails, check:

- Whether ingress traffic is allowed.
- Whether egress traffic is allowed.
- Whether DNS traffic is permitted.
- Whether the correct namespace and pod labels are used.
- Whether required cross-namespace communication is configured.

### Verify customer-to-payments connectivity

Run an HTTP request from the customer namespace to the Payments Service:

    kubectl exec -n customer mtls-client -c curl -- sh -c "curl -sS --connect-timeout 5 --max-time 10 -o /dev/null -w 'HTTP_STATUS=%{http_code}\n' http://payments-service.payments.svc.cluster.local/"

Expected result:

    HTTP_STATUS=200

Repeat the request three times to confirm stable connectivity. All three requests should return HTTP 200.

This verifies DNS resolution, service connectivity, Envoy request forwarding, and a successful Payments application response. The Payments namespace has strict mTLS configured; use Envoy telemetry or TLS connection evidence to independently verify successful mTLS handshakes.

## 7. Vault Troubleshooting

Check Vault pods:

    kubectl get pods -n vault

Check Vault logs:

    kubectl logs vault-0 -n vault --tail=50

Check the Payments application pod for injected Vault secrets:

    kubectl get pods -n payments

Vault is configured in development mode for this local project. Do not treat this configuration as production-ready.


## 8. Istio and mTLS Troubleshooting

Check Istio control plane:

    kubectl get pods -n istio-system

Check injected application pods:

    kubectl get pods -n payments

Check PeerAuthentication policies:

    kubectl get peerauthentication -A

Check proxy configuration and sidecar logs when investigating mTLS or connectivity problems.

## 9. HPA Autoscaling Troubleshooting

Check the Payments HPA:

    kubectl get hpa -n payments

Describe the HPA:

    kubectl describe hpa payments-hpa -n payments

Check resource metrics:

    kubectl top pods -n payments

Check deployment replicas:

    kubectl get deployment payments-app -n payments

The HPA targets 70% CPU utilization for the payments-app container, with a minimum of one and maximum of five replicas.

## 10. Prometheus and Grafana Operations

Check monitoring workloads:

    kubectl get pods -n monitoring

Check monitoring services:

    kubectl get services -n monitoring

Check Prometheus targets through its web interface.

Access Grafana using port forwarding:

    kubectl port-forward svc/grafana 3000:80 -n monitoring

Open http://localhost:3000 in your browser.

The monitoring setup uses local development configuration without persistent storage.


## 11. Falco Runtime Security

Check Falco pods:

    kubectl get pods -n falco

Review Falco logs:

    kubectl logs -n falco -l app.kubernetes.io/name=falco --tail=50

Falco monitors runtime activity and detects suspicious behavior using configured security rules.

## 12. Kyverno Policy Troubleshooting

Check Kyverno pods:

    kubectl get pods -n kyverno

Check configured policies:

    kubectl get validatingpolicies

Review policy reports:

    kubectl get policyreports -A

Investigate policy violations before changing workload configurations.

## 13. Resource Quota Troubleshooting

Check namespace resource quotas:

    kubectl get resourcequota -A

Describe the Payments quota:

    kubectl describe resourcequota -n payments

Check resource limits:

    kubectl get limitrange -A

If a pod cannot be scheduled, inspect its resource requests, limits, quota usage, and Kubernetes events.

## 14. Operational Safety Guidelines

- Do not expose Kubernetes secrets or Vault tokens.
- Use least-privilege RBAC permissions.
- Review NetworkPolicies before allowing new traffic.
- Scan container images for vulnerabilities.
- Verify image signatures where applicable.
- Monitor application and infrastructure health.
- Avoid deleting production resources without approval.
- Keep backups of important configuration and data.

## 15. Production Readiness Limitations

This project is a local demonstration environment, not a production deployment.

Important limitations include:

- Minikube is used instead of a production-managed Kubernetes cluster.
- Vault uses development configuration without persistent storage.
- Prometheus and Grafana use non-persistent storage.
- Production-grade backup and disaster recovery are not configured.
- CI/CD security scanning and deployment automation are not fully integrated.
- PCI DSS mapping documents technical controls but does not establish compliance certification.

## 16. Conclusion

This runbook provides operational procedures for the FinServ Digital Kubernetes platform, including application management, networking, secrets management, service mesh security, autoscaling, monitoring, and runtime protection.

## 17. Prometheus Scrape and Metrics Validation

### Start Prometheus port forwarding

Run the following command and keep the PowerShell window open:

    kubectl port-forward --address 127.0.0.1 -n monitoring svc/prometheus-server 9090:80

Open Prometheus at:

    http://127.0.0.1:9090

### Check Prometheus target health

Use the Prometheus Targets API:

    Invoke-RestMethod http://127.0.0.1:9090/api/v1/targets |
      Select-Object -ExpandProperty data |
      Select-Object -ExpandProperty activeTargets |
      Select-Object @{Name='Job';Expression={$_.labels.job}}, health, scrapeUrl

All expected active targets should report UP.

### Verify Payments metrics scraping

Check the Payments pod metrics target:

    Invoke-RestMethod http://127.0.0.1:9090/api/v1/targets |
      Select-Object -ExpandProperty data |
      Select-Object -ExpandProperty activeTargets |
      Where-Object { $_.scrapeUrl -like '*/stats/prometheus' } |
      Select-Object scrapeUrl, health, lastError

The Payments metrics endpoint should report UP.

### Query Envoy metrics

Check Envoy proxy health:

    Invoke-RestMethod 'http://127.0.0.1:9090/api/v1/query?query=envoy_server_live'

Check completed upstream request counters:

    Invoke-RestMethod 'http://127.0.0.1:9090/api/v1/query?query=envoy_cluster_upstream_rq_completed'

Filter request counters for Payments:

    Invoke-RestMethod 'http://127.0.0.1:9090/api/v1/query?query=envoy_cluster_upstream_rq_completed%7Bapp%3D%22payments-app%22%7D'

These metrics provide visibility into Envoy proxy health and completed upstream request activity.

### NetworkPolicy for Prometheus metrics

The Payments namespace uses a dedicated NetworkPolicy:

    kubectl describe networkpolicy allow-prometheus-to-payments-metrics -n payments

The policy allows ingress to TCP port 15020 only from Prometheus server pods in the monitoring namespace, targeting Payments application pods.

When metrics scraping fails, inspect:

- Prometheus target health and lastError.
- Prometheus pod readiness.
- Payments pod labels and metrics endpoint.
- NetworkPolicy namespace and pod selectors.
- TCP port 15020 connectivity.

### Validation record

On December 18, 2026, the local Minikube environment was validated successfully:

- All 12 active Prometheus targets reported UP.
- Payments pod metrics scraping reported UP.
- Prometheus returned the Payments `up` time series.
- Envoy server metrics were available for customer and Payments workloads.
- Completed upstream request counters were queryable for Payments.
- The dedicated Prometheus metrics NetworkPolicy was applied and verified.

These results represent a validation snapshot, not a guarantee of future cluster health. Repeat the checks after significant configuration changes or cluster restarts.
