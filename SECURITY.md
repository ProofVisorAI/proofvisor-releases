# Security Policy

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities.

Report vulnerabilities privately through GitHub Security Advisories on this repository:

- https://github.com/ProofVisorAI/proofvisor-releases/security/advisories/new

## What to Include

To help us reproduce and resolve the issue quickly, please include:

- The ProofVisor version (`proofvisord --version` / `pvctl --version`) or hosted endpoint affected
- Clear reproduction steps or a minimal proof of concept
- Expected versus observed security behavior
- Any relevant receipt JSON, configuration snippet (with secrets redacted), or logs

## Response Targets

- Acknowledgement within 48 hours
- Triage and severity assessment within 5 business days
- Coordinated disclosure once a fix is verified and released

## Scope

In scope:
- `proofvisord` and `pvctl` release binaries (policy enforcement, fail-closed guarantees, cryptographic receipt signing and verification, Site Rules enforcement)
- `https://proofvisor.com` and `https://api.proofvisor.com` (Console, Interactive Demo, Site Rules Playground, Offline Receipt Verifier, hosted API)
- Release distribution integrity (`install.sh`, release archives, `SHA256SUMS`)

## Verifying Releases

Every release published under `ProofVisorAI/proofvisor-releases` includes a `SHA256SUMS` manifest. Always verify archive checksums before deploying binaries to production environments.
