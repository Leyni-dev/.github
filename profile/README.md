# Leyni

**An open source secrets management platform built in Rust.**

Leyni is a secrets management platform that provides encrypted storage, access
control, and lifecycle management for secrets, credentials, certificates, and
encryption keys. It features multi-tenant isolation, policy-driven authorisation,
and deployment targets spanning single binaries to distributed clusters.

The name derives from the Old Norse word for "conceal" — secrets infrastructure
should protect what matters while remaining invisible to the applications it
serves.

## Why Leyni

Secrets management is critical infrastructure, yet existing solutions force
operators to choose between security and operational simplicity:

- **Cloud-native key management services** like AWS KMS and Azure Key Vault
  provide managed convenience but create vendor lock-in, limit extensibility,
  and leave organisations dependent on a single provider for their most
  sensitive data.

- **Enterprise secrets platforms** offer comprehensive features but carry
  significant operational complexity, licensing costs, and architectural
  assumptions that don't fit every deployment model.

- **Configuration-based approaches** like encrypted environment variables or
  sealed secrets solve narrow use cases but lack lifecycle management, access
  control, and audit capabilities that production environments require.

Leyni addresses these gaps. A single Rust binary provides encrypted secret
storage with memory safety, multi-tenant isolation through multiple defence
layers (storage, process, network, encryption), and a policy engine for
fine-grained authorisation. Cluster mode via Raft consensus enables high
availability, while the single-binary deployment model keeps operational
overhead low.

## Architecture

Leyni is in its early architecture phase. The following repositories are part of
the project:

| Repository | Purpose |
|---|---|
| [architecture](https://github.com/Leyni-dev/architecture) | Architectural proposals (ADRs and RFCs) |

Core, storage, policy, and SDK repositories will follow once the architectural
foundations are established.

## Current status

Leyni is in the **early architecture phase**. The project is defining its
architectural foundations through architecture decision records and requests for
comments before implementation begins. This deliberate approach ensures that
core design choices — encryption model, storage backends, tenant isolation,
policy engine, and cluster coordination — are well-reasoned and documented
before code is written.

Browse the [architecture repository](https://github.com/Leyni-dev/architecture)
to see proposals in progress and join the discussion.

## Key features (planned)

- **Encrypted secret storage** — secrets are encrypted at rest with
  tenant-specific keys derived from a hierarchical key management system.
- **Multi-tenant isolation** — defence in depth through storage encryption,
  process isolation, network segmentation, and tenant-scoped access control.
- **Policy-driven authorisation** — Open Policy Agent integration for
  fine-grained, auditable access control with dynamic path resolution.
- **Secret lifecycle management** — versioning, rotation, expiration, and
  revocation for secrets, certificates, and encryption keys.
- **Multiple storage backends** — RocksDB for maximum per-tenant isolation,
  TiKV for scalable shared clusters.
- **Cluster mode** — Raft consensus for high availability, leader election,
  and distributed state across multiple nodes.
- **Authentication backends** — token, certificate, and cloud provider identity
  integration.
- **Structured logging, metrics, and OpenTelemetry** — production-grade
  observability with tenant-scoped audit trails.

## Contributing

Leyni is a Rust project and contributions are welcome. During the current
architecture phase, the best way to contribute is through the
[architecture repository](https://github.com/Leyni-dev/architecture) — review
open proposals, comment on pull requests, or submit your own ADR or RFC.

Once implementation begins, contribution guidelines for code, testing, and
documentation will be published in each repository.

## Licensing

- **Platform code** — dual-licensed under LGPL 3.0 and MPL 2.0. This
  combination ensures strong copyleft protections for the core platform while
  allowing integration into a broad range of projects through MPL 2.0's
  file-level copyleft.
- **Architecture proposals** — CC BY-SA 4.0. Design documents and architectural
  decisions are shared knowledge.

## Governance

Leyni is governed by the [Omnifi Foundation](https://omnifi.foundation), a
community-driven organisation that stewards open source projects. The
architecture decision process — how proposals are written, reviewed, and
decided — is defined in the
[Omnifi Foundation handbook](https://handbook.omnifi.foundation/engineering/architecture/)
and applies equally to all contributors.
