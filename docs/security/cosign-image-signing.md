# Container Image Signing with Cosign

## Objective
Protect the Payments application container image using cryptographic signing and verification.

## Image Details
- Registry: Docker Hub
- Repository: vijay2204/payments-app
- Tag: 1.0
- Digest: sha256:5fa52b9493ccae58b850274d6dcd64e4ec8cf6ab3d2db3120a3ea28aa01aef2a

## Security Implementation
1. Scanned the Nginx image using Trivy.
2. Tagged the image for the Payments application.
3. Pushed the image to Docker Hub.
4. Generated a Cosign private/public key pair.
5. Signed the image digest using the private key.
6. Verified the signature using the public key.

## Verification
Cosign successfully verified the image signature against the public key. The image digest and claims were validated, and the transparency-log entry was verified.

## Key Management
- cosign.key: Private key. Never commit or share it.
- cosign.pub: Public verification key. Safe to publish.
- .gitignore excludes the private key.

## Important Note
The image is based on the official Nginx stable image. This demonstrates image supply-chain security, not a complete production Payments microservice.
