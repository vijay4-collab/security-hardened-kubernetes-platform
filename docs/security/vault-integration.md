# HashiCorp Vault Integration

## Objective
Securely manage application database credentials using HashiCorp Vault instead of storing credentials directly in Kubernetes manifests.

## Architecture
1. Vault stores database credentials in the KV v2 secrets engine.
2. A Kubernetes ServiceAccount named payments-app identifies the application.
3. Vault Kubernetes authentication validates the ServiceAccount.
4. The payments-read policy grants read-only access to the Payments database secret.
5. Vault Agent Injector adds a sidecar to the Payments application Pod.
6. Vault Agent retrieves the secret and renders it inside /vault/secrets/database.txt.

## Security Controls
- Kubernetes ServiceAccount authentication.
- Namespace-bound Vault authentication role.
- Least-privilege Vault ACL policy.
- Read-only access to Payments database credentials.
- Unauthorized write operations denied.
- Cross-team Risk secret access denied.
- NetworkPolicy restricts Payments egress to the Vault server on TCP port 8200.

## Validation
- Vault authentication successful.
- Payments application Pod running with 2/2 containers.
- Secret successfully rendered inside the application container.
- Unauthorized write request returned HTTP 403.
- Risk database secret access returned HTTP 403.

## Development Environment Warning
This implementation uses Vault development mode, disabled TLS, an in-memory backend and a demo root token. It is for local learning only and is not production-ready.

Production hardening should include persistent encrypted storage, TLS, proper unseal procedures, secure token management, audit logging and appropriate authentication token audiences.
