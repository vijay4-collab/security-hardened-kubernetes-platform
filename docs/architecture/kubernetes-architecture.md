# FinServ Digital - Security-Hardened Kubernetes Architecture



## 1. Overview



This project demonstrates a security-hardened Kubernetes platform for financial microservices.



The architecture includes:

- Namespace isolation and Kubernetes RBAC.

- Calico NetworkPolicies.

- Istio service mesh with strict mTLS.

- HashiCorp Vault secrets management.

- Kyverno policy validation.

- Falco runtime security.

- Trivy image vulnerability scanning.

- Cosign image signing.

- Prometheus and Grafana monitoring.

- GitHub Actions CI/CD validation.



**Environment:** Local Minikube Kubernetes cluster. This is a learning and demonstration environment, not a production EKS deployment.



## 2. Architecture Diagram



```mermaid

flowchart TB

   DEV["Developer"]

   GH["GitHub Repository"]

   CI["GitHub Actions CI/CD"]

   SCAN["Trivy Image Scanning"]

   SIGN["Cosign Image Signing"]



   DEV --> GH

   GH --> CI

   CI --> SCAN

   SCAN --> SIGN



   subgraph K8S["Minikube Kubernetes Cluster"]

       direction TB



       subgraph CONTROL["Cluster Security Controls"]

           RBAC["Kubernetes RBAC"]

           NP["Calico NetworkPolicies"]

           PSS["Pod Security Standards"]

           KY["Kyverno Policy Validation"]

       end



       subgraph APP["Application Namespaces"]

           PAY["Payments Namespace"]

           RISK["Risk Namespace"]

           CUST["Customer Namespace"]

           PLAT["Platform Namespace"]



           PAY --> PAYAPP["Payments Application"]

           CUST --> CUSTAPP["Customer Workload"]

           RISK --> RISKAPP["Risk Workloads"]

           PLAT --> PLATAPP["Platform Workloads"]

       end



       subgraph MESH["Service Mesh"]

           ISTIO["Istio Control Plane"]

           MTLS["Strict mTLS"]

       end



       subgraph SECRETS["Secrets Management"]

           VAULT["HashiCorp Vault"]

           AGENT["Vault Agent Injector"]

       end



       subgraph SECURITY["Runtime Security"]

           FALCO["Falco Runtime Detection"]

       end



       subgraph MONITOR["Monitoring"]

           PROM["Prometheus"]

           GRAF["Grafana Dashboard"]

       end



       RBAC --> APP

       NP --> APP

       PSS --> APP

       KY --> APP



       PAYAPP --> MTLS

       CUSTAPP --> MTLS

       ISTIO --> MTLS



       VAULT --> AGENT

       AGENT --> PAYAPP



       FALCO -. monitors .-> APP

       PROM --> GRAF

       PROM -. collects metrics .-> APP

   end



   SIGN -. image signing workflow .-> K8S

```



## 3. Architecture Components



### 3.1 CI/CD and Image Security



- GitHub stores application source code and Kubernetes manifests.

- GitHub Actions validates YAML and Kubernetes manifests.

- Trivy scans container images
