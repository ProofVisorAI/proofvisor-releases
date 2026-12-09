# ProofVisor Releases

Official prebuilt binary releases and SHA-256 checksums for ProofVisor (`proofvisord` and `pvctl`), the fail-closed runtime firewall and cryptographic attestation proxy for AI agents.

## Reproduce the Demo in 30 Seconds

### Option A: 1-Click Browser Policy & Receipt Sandbox (Zero Install)

Open [https://proofvisor.com/site-rules/?demo=1](https://proofvisor.com/site-rules/?demo=1) to run the live Site Rules + Netool + ODIS v3 receipt sandbox with zero install and zero login:

- Automatically loads a sample Netool audit JSON and fetches `docs.stripe.com` (`robots.txt` and `llms.txt`) live.
- Evaluates governed read vs. write actions and seals an ODIS v3 Ed25519 receipt binding the Netool evidence hash.
- Verifies the Ed25519 signature locally in your browser using Web Crypto (RFC 8785 JCS) and lets you click **Simulate 1-Byte Tamper** immediately to watch verification fail.
- Try another site directly with [https://proofvisor.com/site-rules/?demo=1&domain=netyon.co.il](https://proofvisor.com/site-rules/?demo=1&domain=netyon.co.il) or any public domain via `?demo=1&domain=<host>`.

### Option B: Real Live Routed MCP Proxy Traffic on Your Machine (2 Commands)

```sh
curl -fsSL https://proofvisor.com/install.sh | sh
pvctl site-rules
```

This starts `proofvisord` on loopback together with a real loopback MCP web-tool upstream server, auto-generates a local Ed25519 signing key, watches `~/Downloads` for Netool Chrome extension JSON exports, and opens the local dashboard pre-authenticated on the **Run Live Proxied Traffic (/mcp) & Seal Receipt** tab (no manual token copy-paste needed).

- Run an automated end-to-end live MCP proxy proof directly from the terminal (forwards real `fetch_page` read through `POST /mcp`, blocks `submit_form` write fail-closed with 0 upstream write hits, seals an Ed25519 receipt via `DELETE /mcp`, and verifies it cryptographically):
  ```sh
  pvctl site-rules --test-proxy docs.stripe.com
  ```
- Route real AI agents (Claude Code, Cursor, or Playwright MCP) through `http://127.0.0.1:8484/mcp`, or connect your own upstream MCP server:
  ```sh
  pvctl site-rules --mcp-upstream http://127.0.0.1:8931/mcp
  ```

## Install

Install the latest signed release for Linux (x86_64/arm64 static musl) or macOS (Apple Silicon / Intel):

```sh
curl -fsSL https://proofvisor.com/install.sh | sh
```

Windows (x86_64) archives and manual downloads for every supported target are published on the [Releases page](https://github.com/ProofVisorAI/proofvisor-releases/releases), along with `SHA256SUMS` for verification. See [supported platforms](https://proofvisor.com/PLATFORMS.md) for the full target matrix.

## Zero-Config Quickstart (Site Rules + Local Dashboard)

Launch a local `proofvisord` instance with Site Rules enabled, auto-bootstrapped Ed25519 signing keys, and the local dashboard:

```sh
pvctl site-rules
```

Or run the guided interactive setup for full proxy configuration:

```sh
pvctl setup
```

From the local dashboard, scan any domain's `robots.txt` and `llms.txt`, click Export JSON in the Netool Chrome extension (automatically ingested from `~/Downloads` when present, or upload manually), run a governed action test, seal an ODIS v3 Ed25519 receipt, and verify it in one click.

## Browser Tools (No Install Required)

- **Site Rules Playground:** [proofvisor.com/site-rules/](https://proofvisor.com/site-rules/) (also supports 1-click Netool handoff via `#netool=<base64url>` or `postMessage` `{ type: "proofvisor:netool-audit", payload }`)
- **Offline Receipt Verifier:** [proofvisor.com/verify/](https://proofvisor.com/verify/)
- **ProofVisor Console:** [proofvisor.com/app/](https://proofvisor.com/app/)

## Verify Downloads

Each release ships a `SHA256SUMS` file. Verify an archive before unpacking:

```sh
sha256sum -c SHA256SUMS --ignore-missing
```

Verify any sealed receipt offline with `pvctl`:

```sh
pvctl receipt-verify --odis --public-key-hex <64-hex-public-key> receipt.json
```

## Security and Support

- Report a vulnerability privately via [GitHub Security Advisories](https://github.com/ProofVisorAI/proofvisor-releases/security/advisories/new) (see [SECURITY.md](./SECURITY.md)).
- File download, installer, or product issues in [Issues](https://github.com/ProofVisorAI/proofvisor-releases/issues/new).
- License: [Apache 2.0](https://github.com/ProofVisorAI/proofvisor-releases/blob/main/LICENSE).
