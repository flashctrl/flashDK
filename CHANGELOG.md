# Changelog

Every entry gives its type, a pull request or commit, and why the change was made.

flashDK uses [semantic versioning](https://semver.org), because a library's users rely on
the number to judge risk. While the version starts with `0`, a minor bump may break
callers. **Nothing has been tagged or released yet.** The `0.0.1` in `Cargo.toml` was
never published, so there is no release history, only the two sections below.

## Unreleased

### Breaking changes

These matter if you build from `main` and last updated before 2026-11-26.

- **Changed (breaking)**: `NanoKvm::connect` (password login) now returns `NotSupported`.
  Sign in through the device's web page and use `NanoKvm::connect_with_token`.
  ([#22](https://github.com/flashctrl/flashDK/pull/22), `a08656c`)
- **Changed (breaking)**: `NanoKvm::connect_with_token` and `JetKvm::connect` take a
  `TlsPolicy` and a `PinStore`. Pass `RequireTls` unless your user chose otherwise;
  NanoKVM and JetKVM ship with HTTPS off.
  ([#23](https://github.com/flashctrl/flashDK/pull/23), `f2739c2`)
- **Changed (breaking)**: The UniFFI `connect` takes a `TlsPolicy` before the pin store.
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)
- **Changed (breaking)**: `Error` is `#[non_exhaustive]` and has new variants, so a match
  on it needs a wildcard arm. Kotlin gains `TlsRequired` and `CertificateChanged`.
  ([#24](https://github.com/flashctrl/flashDK/pull/24),
  [#28](https://github.com/flashctrl/flashDK/pull/28))

### Security

No version has been released, so no released version is affected and there is no fixed
version to name. No exploitation of any item below was recorded.

- **Security**: Updated `rustls` 0.23.45 to 0.23.46 (RUSTSEC-2026-0346 to -0349),
  `rustls-webpki` 0.103.14 to 0.103.16 (RUSTSEC-2026-0382, certificate verification may
  accept distrusted intermediates) and `tokio` 1.53.1 to 1.54.1 (RUSTSEC-2026-0386).
  ([#21](https://github.com/flashctrl/flashDK/pull/21), `cf0fa96`)
- **Security**: Updated `url` 2.5.8 to 2.5.9 (RUSTSEC-2026-0592, stack overflow) and
  `cookie` 0.18.2 to 0.18.3 (RUSTSEC-2026-0594, repeating private-cookie nonces).
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)
- **Removed**: NanoKVM password login, because it relied on a secret taken from the
  vendor's web client, which `CLEANROOM.md` forbids. The old code is still in the git
  history. See [decisions.md](docs/decisions.md) #10.
  ([#22](https://github.com/flashctrl/flashDK/pull/22), `a08656c`)

### Added

- **Added**: `TlsPolicy` (`RequireTls`, `PreferTls`, `CleartextOnly`),
  `Device::security()`, and TLS for the NanoKVM and JetKVM connections with
  trust-on-first-use pinning, so credentials and keystrokes are not sent in cleartext by
  accident. `PreferTls` falling back to cleartext has not been run against a device.
  ([#23](https://github.com/flashctrl/flashDK/pull/23), `f2739c2`)
- **Added**: `flashdk-ffi`, a UniFFI layer, so Android and iOS apps can use the SDK. It
  generates Kotlin and builds for Android. Swift has not been tried.
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)
- **Added**: A NanoKVM token connect and `security()` over FFI, and a `TlsRequired` error
  for a device that redirects plain HTTP to HTTPS, so an app can offer a different
  policy instead of showing an unclear failure.
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)
- **Added**: `CertificateChanged`, carrying the host and the new certificate's SHA-256,
  so an app can warn about a possible interception and trust only the certificate the
  user saw. Tested against a local TLS server only. It reached `main` inside `88be469`.
  ([#28](https://github.com/flashctrl/flashDK/pull/28))

### Changed

- **Changed**: The UniFFI connect calls give up after 30 s, because a JetKVM connect on
  Android hung with no error.
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)
- **Changed**: PiKVM and GL.iNet report their pinned certificate, and `tls_pinnable` is
  true for NanoKVM and JetKVM, which can pin once HTTPS is enabled on the device.
  ([#23](https://github.com/flashctrl/flashDK/pull/23),
  [#24](https://github.com/flashctrl/flashDK/pull/24))
- **Changed**: Upgraded `reqwest` 0.12.28 to 0.13.5, `sha2` 0.10.9 to 0.11.1,
  `tokio-tungstenite` 0.24.0 to 0.30.0 and `base64` 0.22.1 to 0.23.1 to stay current, not
  as security fixes. `reqwest` 0.13 brought `CDLA-Permissive-2.0` into the lockfile; see
  [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)
- **Changed**: `str0m` went from 0.6.3 to 0.24.1, not as a security fix. An interim
  0.26.0 was rolled back before release by the cooldown below.
  ([#24](https://github.com/flashctrl/flashDK/pull/24),
  [#25](https://github.com/flashctrl/flashDK/pull/25))
- **Changed**: New dependency versions wait 7 days, or 14 for a major one, because a
  release taken the minute it appears is how a hijacked package reaches users. Security
  fixes are exempt. See [decisions.md](docs/decisions.md) #12.
  ([#25](https://github.com/flashctrl/flashDK/pull/25), `02b33a3`)
- **Changed**: CI now runs the tests (it never had), cross-compiles for Android, checks
  release age, and calls the conformIT audit at `almadon/conformIT@v4`.
  ([#26](https://github.com/flashctrl/flashDK/pull/26), `d268263`)

### Fixed

- **Fixed**: Mounting media on a NanoKVM whose virtual disk is switched off now says so,
  instead of returning an unexplained error code.
  ([#24](https://github.com/flashctrl/flashDK/pull/24), `7cd6862`)

### Docs

- **Docs**: Rewrote the README and updated `STATE.md`, which still said there was no
  GL.iNet adapter and no UniFFI layer, and replaced private network addresses with
  documentation addresses.
  ([#27](https://github.com/flashctrl/flashDK/pull/27), `88be469`)
- **Docs**: Rebuilt this changelog with types, references and reasons, and corrected
  `security.md`, `SECURITY.md` and `credits.md`, which still described the removed
  login and cleartext-only transports. ([#30](https://github.com/flashctrl/flashDK/pull/30))

## Work before 2026-11-26, never released (reconstructed from git history)

This section was written on 2026-12-05 from pull requests and commits, not at the time.
It covers 2026-08-20 to 2026-10-08. Where a later entry above replaces something here,
the entry above describes the current behaviour.

### Added

- **Added**: The vendor-neutral core, per-vendor adapters, the clean-room charter and a
  live PiKVM keyboard and mouse. (`7e7edad`)
- **Added**: NanoKVM keyboard and mouse (`61e7d49`), power state and virtual media
  (`db13fdf`) and power actions, correcting the reset capability to match the device
  (`c53044d`). The password login added here was later removed (see Security).
- **Added**: PiKVM power and virtual media. (`5fd9cfb`)
- **Added**: JetKVM keyboard and mouse over WebRTC using `str0m`, chosen as a permissive,
  sans-IO stack (`9c17959`, `5fa21d5`), and its JSON-RPC channel with the firmware
  version (`185cd64`, `7c4ff8a`). Keyboard and click are currently unverified; see
  [STATE.md](docs/STATE.md).
- **Added**: Text paste on every adapter, from the public US keyboard layout. (`60ab81e`)
- **Added**: Real model and firmware details for PiKVM and NanoKVM. (`8ff627e`)
- **Added**: Power-outlet and UPS traits, ahead of any adapter
  ([#3](https://github.com/flashctrl/flashDK/pull/3)), and a NUT UPS client built from
  RFC 9271, not yet run against a server
  ([#4](https://github.com/flashctrl/flashDK/pull/4)).
- **Added**: A first Redfish adapter for iDRAC and iLO from the DMTF schemas, not yet run
  against hardware ([#6](https://github.com/flashctrl/flashDK/pull/6)), and the Intel AMT
  protocol layer, with no transport yet
  ([#12](https://github.com/flashctrl/flashDK/pull/12)).
- **Added**: A GL.iNet Comet adapter from wire observation
  ([#9](https://github.com/flashctrl/flashDK/pull/9)) and its relative mouse
  ([#10](https://github.com/flashctrl/flashDK/pull/10)).
- **Added**: JetKVM virtual media over the RPC channel, which also fixed a panic in
  `JetKvm::connect`. ([#13](https://github.com/flashctrl/flashDK/pull/13))
- **Added**: The conformIT audit workflow.
  ([#11](https://github.com/flashctrl/flashDK/pull/11))

### Changed

- **Changed**: Renamed the project and crates from `flashctrl-*` to `flashDK` and
  `flashdk-*`. (`fdbce59`)
- **Changed**: PiKVM certificates are pinned on first use, replacing acceptance of any
  certificate. (`999ead4`)
- **Changed**: CI gained format, lint, check and licence gates (`4b195a5`), then
  advisory, ban, source, provenance and trademark checks, to keep the project legally and
  operationally defensible (`8aa8c41`, `4c7105a`).
- **Changed**: An unmaintained-crate notice for `fxhash` is ignored, because it is not a
  vulnerability and had no safe upgrade. (`2ddd8fb`)
- **Changed**: The audit workflow moved to `placidIT/conformIT` and `v4`, because
  conformIT had moved and the old reference no longer resolved.
  ([#16](https://github.com/flashctrl/flashDK/pull/16))

### Fixed

- **Fixed**: GL.iNet media listing always said nothing was mounted.
  ([#17](https://github.com/flashctrl/flashDK/pull/17))
- **Fixed**: JetKVM firmware 0.5.9 removed the old signaling route, so the adapter now
  signals over the device's WebSocket.
  ([#19](https://github.com/flashctrl/flashDK/pull/19))

### Security

- **Security**: Updated `rustls` 0.23.43 to 0.23.45 for RUSTSEC-2026-0285 (TLS 1.3
  handshake messages accepted across encryption levels). No released version existed.
  ([#15](https://github.com/flashctrl/flashDK/pull/15))

### Docs

- **Docs**: Added the standard documentation set after a conformIT review, and removed em
  dashes from docs and comments. ([#1](https://github.com/flashctrl/flashDK/pull/1),
  [#2](https://github.com/flashctrl/flashDK/pull/2))
- **Docs**: Roadmap entries for enterprise BMCs (`fa8bcfc`) and power hardware
  (`520a2ac`), a correction of an unchecked UniFi PDU claim
  ([#5](https://github.com/flashctrl/flashDK/pull/5)), and Intel AMT, Proxmox and Unraid
  notes ([#7](https://github.com/flashctrl/flashDK/pull/7),
  [#8](https://github.com/flashctrl/flashDK/pull/8)).
- **Docs**: JetKVM capture and investigation notes (`61d0230`, `16a1dd2`, `7392a5d`,
  `eebf81a`), recorded as evidence of how each protocol detail was observed.
- **Docs**: Records of what was observed on real hardware for GL.iNet
  ([#14](https://github.com/flashctrl/flashDK/pull/14),
  [#18](https://github.com/flashctrl/flashDK/pull/18)) and a read-only Proxmox probe
  ([#20](https://github.com/flashctrl/flashDK/pull/20)).
