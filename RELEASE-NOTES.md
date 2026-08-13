# Heimdall v2.2.2 macOS ARM64 offline candidate evidence — 2026-08-13

**NON-DEPLOYABLE pre-release. Offline evidence only.**

The sole asset for this pre-release is:

`heimdall-v2.2.2-macos-arm64-offline-candidate-evidence-20260813.tar.gz`

- Size: `60,763` bytes
- SHA-256: `33fecef855fbb956491dacabdbe3340f95256808a713eadd7596df6f00a7777c`
- Internal candidate SHA-256:
  `15c7747eae890cc977d5759b838988585a418349c5fb0c5a02a41848c213875d`

The archive records two byte-identical offline builds and static inspection.
It does not establish trusted source identity: the recorded OpenPGP result is
a limited custom cross-check, the key was expired at build time, and signer
identity/trust was not independently established. The executable is only
ad-hoc signed, loads libusb from an absolute Homebrew path, and depends on a
libusb build with macOS 26.0 minimum. It is therefore not a portable generic
macOS 12 build.

No USB, ADB, `detect`, `download-pit`, or `flash` action was performed. Device
liveness is unvalidated. This release grants no device-access or device-write
authorization.

The bundle contains the verbatim Heimdall MIT notice and the verbatim
LGPL-2.1 text applicable to dynamically used libusb 1.0.30. No libusb binary
is included.
