# Istio Service Mesh and Mutual TLS

## 1. Objective
Implement service-to-service encryption and workload identity using Istio.

## 2. Installation
- Istio version: 1.30.9
- Installation method: Helm
- Kubernetes environment: Local Minikube cluster
- CNI: Calico

## 3. Sidecar Injection
Istio automatic sidecar injection is enabled in:
- payments namespace
- customer namespace

Each application Pod receives an Envoy proxy sidecar.

## 4. Strict Mutual TLS
File: k8s/policies/payments-strict-mtls.yaml

PeerAuthentication enforces STRICT mTLS in the Payments namespace.

This requires incoming mesh traffic to use mutual TLS.

## 5. Network Security
NetworkPolicies restrict:
- Customer access to approved Payments workloads.
- Customer egress to Payments on TCP port 80.
- Payments and Customer access to Istiod on TCP port 15012.
- Unapproved cross-namespace communication.

## 6. Validation
Test client: mtls-client in customer namespace.

Command:
kubectl exec -n customer mtls-client -c curl -- curl -i --max-time 10 http://payments-service.payments.svc.cluster.local

Result:
HTTP/1.1 200 OK

PeerAuthentication verification:
kubectl get peerauthentication -n payments

Result:
payments-strict-mtls STRICT

Both application workloads have Istio sidecars. Istio transparently encrypts the service-to-service connection using mTLS, while the application uses HTTP.

## 7. Istio vs Linkerd

| Feature | Istio | Linkerd |
|---|---|---|
| Mutual TLS | Supported | Supported |
| Traffic management | Extensive | Simpler |
| Security policies | Extensive | Supported |
| Observability | Extensive | Built-in |
| Complexity | Higher | Lower |

Istio was selected for its extensive security policies, traffic management, and observability capabilities.

## 8. Security Benefits
- Encrypted service-to-service communication.
- Workload identity through Istio certificates.
- Strict mTLS enforcement for Payments.
- Reduced unauthorized cross-namespace access.
- Centralized service mesh security.

## 9. Limitations
- This implementation uses a local Minikube environment.
- The Payments application currently uses Nginx as a demonstration service.
- Production deployment requires high availability, certificate lifecycle planning, and additional security testing.
- PodSecurity warnings from Istio injected containers require separate production hardening.

