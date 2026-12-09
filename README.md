# ProofVisor Releases

Official prebuilt binaries and SHA-256 checksums for ProofVisor (`proofvisord` and `pvctl`), the runtime firewall and signed receipt gateway for AI agents.

## Try ProofVisor in Your Browser (No Install, No Login)

- **Interactive Console Demo:** [https://proofvisor.com/demo/](https://proofvisor.com/demo/) — explore live agent sessions, policy blocks, spend caps, and signed receipts with zero sign-in required.
- **Site Rules Playground:** [https://proofvisor.com/site-rules/?demo=1](https://proofvisor.com/site-rules/?demo=1) — test domain policy evaluation, generate a signed receipt, and simulate tampering directly in your browser.
- **Offline Receipt Verifier:** [https://proofvisor.com/verify/](https://proofvisor.com/verify/) — verify any exported ProofVisor receipt bundle locally in your browser.
- **ProofVisor Console (Hosted App):** [https://proofvisor.com/app/](https://proofvisor.com/app/)

## Install

Install the latest signed release for Linux (`x86_64` / `arm64`) or macOS (Apple Silicon / Intel):

```sh
curl -fsSL https://proofvisor.com/install.sh | sh
```

Windows (`x86_64`) archives and manual downloads for every supported target are published on the [Releases page](https://github.com/ProofVisorAI/proofvisor-releases/releases), along with `SHA256SUMS` for verification. See [supported platforms](https://proofvisor.com/PLATFORMS.md) for the full target matrix.

## Quickstart

Run the guided interactive setup to connect your agent runtime and launch ProofVisor:

```sh
pvctl setup
```

Or start the local Site Rules playground and dashboard directly:

```sh
pvctl site-rules
```

## Verify Downloads & Receipts

Each release ships a `SHA256SUMS` file. Verify an archive before unpacking:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

Verify any sealed receipt offline with `pvctl`:

```sh
pvctl receipt-verify receipt.json
```

## Security and Support

- Report a vulnerability privately via [GitHub Security Advisories](https://github.com/ProofVisorAI/proofvisor-releases/security/advisories/new) (see [SECURITY.md](./SECURITY.md)).
- File download, installer, or product issues in [Issues](https://github.com/ProofVisorAI/proofvisor-releases/issues/new).
- License: [Apache 2.0](https://github.com/ProofVisorAI/proofvisor-releases/blob/main/LICENSE).
