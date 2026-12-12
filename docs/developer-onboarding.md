# FinServ Digital - Developer Onboarding Guide



## 1. Introduction



This guide explains how developers can set up, access, and work with the Security-Hardened Kubernetes Platform.



The project uses a local Minikube Kubernetes cluster to demonstrate secure microservices deployment.



## 2. Prerequisites



Install the following tools before starting:



| Tool | Purpose |

|---|---|

| Docker Desktop | Container runtime |

| Minikube | Local Kubernetes cluster |

| kubectl | Kubernetes command-line tool |

| Helm | Kubernetes package manager |

| Git | Source code management |

| PowerShell | Windows command-line environment |



Verify installations:



```powershell

docker --version

minikube version

kubectl version --client

helm version

git --version

```



## 3. Clone the Repository



```powershell

git clone https://github.com/vijay4-collab/security-hardened-kubernetes-platform.git

cd security-hardened-kubernetes-platform

```



## 4. Start the Kubernetes Environment



1. Start Docker Desktop.

2. Start Minikube using the configured profile.



```powershell

minikube start -p minikube-calico

```



Check cluster status:



```powershell

minikube status -p minikube-calico

kubectl cluster-info

kubectl get nodes

```



Expected result: The Kubernetes node should show Ready status.



## 5. Understand the Namespaces



The project separates workloads into four namespaces.



| Namespace | Purpose |

|---|---|

| payments | Payment demonstration workload |

| risk | Risk-related workloads |

| customer | Customer-facing workloads |

| platform | Platform services and workloads |



Check namespaces:



```powershell

kubectl get namespaces

```



Check workloads:



```powershell

kubectl get pods -A

```



## 6. Working with the Payments Namespace



Check deployments:



```powershell

kubectl get deployments -n payments

```



Check Pods:



```powershell

kubectl get pods -n payments

```



Check services:



```powershell

kubectl get services -n payments

```



Inspect the Payments deployment:



```powershell

kubectl describe deployment payments-app -n payments

```



## 7. Security Guidelines



Developers should follow these guidelines:



- Use the correct namespace for workloads.

- Follow Kubernetes RBAC permissions.

- Do not use privileged containers.

- Do not store secrets directly in application manifests.

- Use Vault for configured secret-management workflows.

- Follow existing NetworkPolicies.

- Use approved and scanned container images.

- Verify image signatures where applicable.

- Review Kyverno policy reports.

- Avoid exposing application services unnecessarily.



## 8. Monitoring and Observability



The platform uses Prometheus and Grafana.



Prometheus port forwarding:



```powershell

kubectl port-forward -n monitoring svc/prometheus-server 9090:80

```



Open in a browser:



http://localhost:9090



Grafana port forwarding:



```powershell

kubectl port-forward -n monitoring svc/grafana 3000:80

```



Open in a browser:



http://localhost:3000



Use the configured lab credentials. Do not reuse development credentials in production.



## 9. Troubleshooting



### Minikube is not starting



- Verify Docker Desktop is running.

- Check Minikube status.

- Restart the configured Minikube profile if necessary.



### Pods are not running



```powershell

kubectl get pods -A

kubectl describe pod POD_NAME -n NAMESPACE

kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp

```



Replace POD_NAME and NAMESPACE with the actual values.



### Check application logs



```powershell

kubectl logs POD_NAME -n NAMESPACE

```



For a multi-container Pod, specify the container:



```powershell

kubectl logs POD_NAME -c CONTAINER_NAME -n NAMESPACE

```



### Check resource quotas



```powershell

kubectl describe resourcequota -n payments

```



## 10. Important Notes



- This project is implemented locally using Minikube.

- It is a demonstration environment, not a production financial platform.

- Vault, Prometheus, and Grafana currently use non-persistent lab configurations.

- Some security controls operate in audit or warning mode.

- Do not store production credentials in this repository.

- Review the security and architecture documentation before making configuration changes.



## 11. Additional Documentation



Refer to these project documents:



- docs/architecture/kubernetes-architecture.md

- docs/compliance/pci-dss-mapping.md

- docs/security/istio-mtls.md

- docs/security/vault-integration.md

- docs/security/falco-runtime-security.md

- docs/security/cosign-image-signing.md

- docs/security/kyverno-policies.md

- docs/security/pod-security-standards.md



## 12. Conclusion



This guide provides the basic steps for developers to access and understand the FinServ Digital Kubernetes platform while following its security practices.
