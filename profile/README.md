<p align="left">
  <a href="https://klarion.sh">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/klarionsh/.github/main/assets/klarion-banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/klarionsh/.github/main/assets/klarion-banner-light.svg" />
      <img src="https://raw.githubusercontent.com/klarionsh/.github/main/assets/klarion-banner-dark.svg" alt="Klarion Guard" width="100%" />
    </picture>
  </a>
</p>

[Klarion Guard](https://klarion.sh) protects web applications and APIs from automated AI agents, credential stuffing and automated probing using signed edge decisions, decoys and Ed25519 receipts.

### Client SDKs

| Runtime | Package | Repo | Install |
| :--- | :--- | :--- | :--- |
| JS / TS | `@klarion/guard` | [`klarion-guard-js`](https://github.com/klarionsh/klarion-guard-js) | `npm install @klarion/guard` |
| Python | `klarion-guard` | [`klarion-guard-python`](https://github.com/klarionsh/klarion-guard-python) | `pip install klarion-guard` |
| Go | `github.com/klarionsh/klarion-guard-go` | [`klarion-guard-go`](https://github.com/klarionsh/klarion-guard-go) | `go get github.com/klarionsh/klarion-guard-go@v1.0.1` |
| PHP / Laravel | `klarion/guard-laravel` | [`klarion-guard-laravel`](https://github.com/klarionsh/klarion-guard-laravel) | `composer require klarion/guard-laravel` |
| Rust / Axum | `klarion-axum` | [`klarion-axum`](https://github.com/klarionsh/klarion-axum) | `cargo add klarion-axum` |

### Web Servers, Proxies & Tooling

- [`klarion-nginx`](https://github.com/klarionsh/klarion-nginx): native NGINX `njs` and OpenResty Lua integrations
- [`klarion-proxy`](https://github.com/klarionsh/klarion-proxy): Go reverse-proxy and `auth_request` sidecar for Apache 2.4, NGINX, Docker (`ghcr.io`) and Kubernetes (`.deb`/`.rpm`) (`go install github.com/klarionsh/klarion-proxy@v1.0.1`)
- [`cargo-ward`](https://github.com/klarionsh/cargo-ward): deterministic static taint, dominator-tree auth and panic-safety verifier for Rust workspaces (`cargo install cargo-ward`)
- [`klarion-verify`](https://github.com/klarionsh/klarion-verify): offline Ed25519 decision receipt verifier CLI and library
- [`klarion-mcp`](https://github.com/klarionsh/klarion-mcp): MCP stdio bridge and coding-agent skill (`SKILL.md`)
- [`klarion-examples`](https://github.com/klarionsh/klarion-examples): starter templates for Next.js, Cloudflare Workers, Express, FastAPI, Go, Laravel, Axum and NGINX/Caddy
- [`klarion-protocol`](https://github.com/klarionsh/klarion-protocol): signed wire protocol spec, OpenAPI 3.1 schema and conformance vectors

Security disclosures: [security@klarion.sh](mailto:security@klarion.sh)
