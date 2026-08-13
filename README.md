# SM-T860 WoA host-tool evidence

> **NON-DEPLOYABLE — offline evidence only**

This repository is a publication index for sanitized host-tool build evidence
used by the Samsung Galaxy Tab S6 (`SM-T860`, `gts6lwifi`) Windows-on-ARM
research project. No executable is committed to Git. The only intended binary
distribution is the exact compressed evidence bundle attached to its matching
GitHub pre-release.

## Published bundle

| Field | Value |
| --- | --- |
| Release tag | `heimdall-v2.2.2-macos-arm64-offline-candidate-evidence-20260813` |
| Asset | `heimdall-v2.2.2-macos-arm64-offline-candidate-evidence-20260813.tar.gz` |
| Size | `60,763` bytes |
| SHA-256 | `33fecef855fbb956491dacabdbe3340f95256808a713eadd7596df6f00a7777c` |
| Status | `NON-DEPLOYABLE` |

The bundle contains the candidate executable, provenance, two normalized
offline build records, static inspection results, checksums, sensitivity-scan
result, third-party notices, and verbatim license texts. It does not contain
the source archive, signing key, libusb binary, or any device-derived data.

After downloading, verify the outer archive before extracting it:

```sh
shasum -a 256 heimdall-v2.2.2-macos-arm64-offline-candidate-evidence-20260813.tar.gz
tar -tzf heimdall-v2.2.2-macos-arm64-offline-candidate-evidence-20260813.tar.gz
```

## Candidate facts and limitations

- The internal candidate is a Mach-O ARM64 CLI executable reporting Heimdall
  `v2.2.2`. Two fresh offline builds were byte-identical; the executable's
  SHA-256 is
  `15c7747eae890cc977d5759b838988585a418349c5fb0c5a02a41848c213875d`.
- Source objects are recorded as tag object
  `2316fe346fece34726619498f34446b6d3df7c3a`, peeled commit
  `d9554e7fa30a00abed7f0ac86b10e63c2c3b8e20`, and tree
  `5ea9109a5005fbdc075443ebe16955b87d002ed5`.
- Source identity is **not trusted**. The bundle records only a limited custom
  OpenPGP cross-check, not native Git/GnuPG verification; the key was expired
  at build time, and signer identity/trust was not independently established.
- The executable has a linker-generated **ad-hoc** signature. It is not signed
  with an Apple Developer ID and is not represented as notarized.
- It loads libusb from the absolute Homebrew path
  `/opt/homebrew/opt/libusb/lib/libusb-1.0.0.dylib`. The exact Homebrew libusb
  dependency was built with a macOS 26.0 minimum, so this is not a portable
  generic-macOS-12 build even though the executable's own minimum is 12.0.
- Only the offline `version` action was executed. No USB, ADB, `detect`,
  `download-pit`, or `flash` action was run during this evidence workflow.
  Device liveness is unvalidated.
- This repository and release create **no authorization** to access, inspect,
  reboot, repartition, or write any device. Future device use requires a
  separate review and explicit authorization.

## Licensing and notices

The candidate executable is derived from Heimdall v2.2.2, distributed under
the MIT License. The release bundle includes the verbatim Heimdall copyright
and permission notice at `public/LICENSES/Heimdall-MIT.txt`.

The candidate dynamically uses, but the bundle does not redistribute, libusb
1.0.30. libusb is licensed under the GNU Lesser General Public License v2.1 or
later (`LGPL-2.1-or-later`). The bundle includes the verbatim LGPL-2.1 text at
`public/LICENSES/libusb-LGPL-2.1-or-later.txt` and dependency/distribution
details at `public/THIRD-PARTY-NOTICES.md`. Upstream libusb information is
available at <https://libusb.info/>.

This is not an official Heimdall release and is not affiliated with its
upstream maintainers, Samsung, Microsoft, Apple, Homebrew, or libusb.
