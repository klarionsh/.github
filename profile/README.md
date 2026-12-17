<p align="left">
  <a href="https://klarion.sh">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/klarionsh/.github/main/assets/klarion-banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/klarionsh/.github/main/assets/klarion-banner-light.svg" />
      <img src="https://raw.githubusercontent.com/klarionsh/.github/main/assets/klarion-banner-dark.svg" alt="Klarion Guard — Anti-AI-Agent API Defense" width="100%" />
    </picture>
  </a>
</p>

**Klarion Guard** protects web applications and APIs against autonomous AI pentest agents, credential-stuffing fleets, SSRF/SQLi/prototype-pollution probes and stolen canary token replay — with sub-millisecond edge enforcement, polymorphic honeypots and Ed25519 decision receipts.

### Official Client SDKs (`v1.0.1`)

All five official SDKs are MIT-licensed thin signed forwarders with 100% parity (deterministic JA4H fingerprinting, `kg_canary_*` honeytoken forwarding, bounded structural head/tail sampling, per-request HMAC-SHA256 signing and constant-time `v1` response MAC verification).

| Runtime | Package | Repository | Install |
| :--- | :--- | :--- | :--- |
| **JavaScript / TypeScript** | `@klarion/guard` | [`klarionsh/klarion-guard-js`](https://github.com/klarionsh/klarion-guard-js) | `npm install @klarion/guard` |
| **Python (ASGI / WSGI)** | `klarion-guard` | [`klarionsh/klarion-guard-python`](https://github.com/klarionsh/klarion-guard-python) | `pip install klarion-guard` |
| **Go (`net/http`)** | `github.com/klarionsh/klarion-guard-go` | [`klarionsh/klarion-guard-go`](https://github.com/klarionsh/klarion-guard-go) | `go get github.com/klarionsh/klarion-guard-go@v1.0.1` |
| **PHP / Laravel** | `klarion/guard-laravel` | [`klarionsh/klarion-guard-laravel`](https://github.com/klarionsh/klarion-guard-laravel) | `composer require klarion/guard-laravel` |
| **Rust (Axum 0.8)** | `klarion-axum` | [`klarionsh/klarion-axum`](https://github.com/klarionsh/klarion-axum) | `cargo add klarion-axum` |

### Developer & Security Ecosystem

| Project | Repository | Purpose |
| :--- | :--- | :--- |
| **Offline Receipt Verifier** | [`klarionsh/klarion-verify`](https://github.com/klarionsh/klarion-verify) | Zero-dependency offline Ed25519 decision receipt verifier CLI & library (`@klarion/verify`) |
| **MCP Bridge & Agent Skill** | [`klarionsh/klarion-mcp`](https://github.com/klarionsh/klarion-mcp) | Stdio MCP bridge (`@klarion/mcp`) + `SKILL.md` for Claude Code, Cursor, Codex and Antigravity |
| **Starter Templates** | [`klarionsh/klarion-examples`](https://github.com/klarionsh/klarion-examples) | Copy-paste setups for Next.js, Cloudflare Workers, Express, FastAPI, Go, Laravel, Axum and NGINX/Caddy |
| **Wire Protocol & Vectors** | [`klarionsh/klarion-protocol`](https://github.com/klarionsh/klarion-protocol) | Signed v1 wire spec, OpenAPI 3.1 schema and deterministic HMAC/JA4H conformance vectors |

### Links

- **Cloud & Self-Hosted Enterprise**: [https://klarion.sh](https://klarion.sh)
- **Agent & Developer Setup Handbook**: [https://klarion.sh/agent.md](https://klarion.sh/agent.md)
- **Security & Vulnerability Disclosure**: [security@klarion.sh](mailto:security@klarion.sh)
