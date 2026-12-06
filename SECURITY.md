# Security Policy

## Reporting a vulnerability

Please report security issues privately via GitHub Security Advisories
("Report a vulnerability" on the Security tab) rather than a public issue.

We aim to acknowledge reports within a few days.

## Scope

flashDK is a client library. It talks to IP-KVM devices over the network using each
device's own protocol. Transport security depends on the device: some serve only
HTTPS with a certificate the client pins, others serve cleartext HTTP until HTTPS is
enabled on them. flashDK reports what each connection actually used, through
`Device::security()`. See [docs/security.md](docs/security.md) for the full trust model; this
file covers only how to report a vulnerability.

## Supply chain

Dependencies are gated in CI by `cargo-deny` (licenses, RustSec advisories, bans, and
source integrity). See `deny.toml`.
