# Royal Knight Chess — Source Distribution

## 1. Application Information

- Application: Royal Knight Chess
- Developer: SADHVAN Studios
- Application version: 1.0.0
- Framework: Flutter
- Initial platform: Android
- Distribution model: Open source
- Authorized original application licence: GPL-3.0-or-later, subject to applicable rights and final third-party licence compatibility verification.
- Documentation date: 22 December 2026

## 2. Stockfish Chess Engine

Royal Knight Chess integrates the Stockfish chess engine through the Flutter Stockfish package and its native Foreign Function Interface (FFI).

- Stockfish engine version: 18
- Flutter Stockfish package version: 1.8.1
- Engine licence: GNU General Public License, version 3 or later
- Flutter Stockfish package licence: GNU General Public License, version 3
- Integration method: Local Flutter path dependency
- Local source location: `third_party/stockfish/`

Official Stockfish repository:

https://github.com/official-stockfish/Stockfish

Flutter Stockfish repository:

https://github.com/ArjanAswal/stockfish

Upstream Stockfish release tag: `sf_18`

Upstream Stockfish reference commit:

`cb3d4ee9b47d0c5aae855b12379378ea1439675c`

## 3. Local Source Modifications

The local Flutter Stockfish package contains the following project-specific changes:

- Integration as a local Flutter path dependency.
- SHA256 integrity verification for both NNUE network downloads.
- Explicit TLS certificate verification for NNUE downloads.
- Local bundled NNUE network support.
- SHA256 verification before and after copying bundled networks.
- Rejection of bundled networks with invalid checksums.
- Hash-verified upstream download fallback.
- Updated minimum Android CMake version to 3.13.

Generated compilation files and development caches are excluded from version control.

Existing Android native compilation settings and 16 KB page-size linker options have been retained.

## 4. NNUE Neural Networks

Stockfish uses the following neural network files.

### Large Network

- Filename: `nn-c288c895ea92.nnue`
- Size: 108919594 bytes
- SHA256:

`c288c895ea924429ea9092e3f36b2b3c1f00f2a3a4c759ff7e57e79e3b43e4a7`

Download location:

https://tests.stockfishchess.org/api/nn/nn-c288c895ea92.nnue

### Small Network

- Filename: `nn-37f18f62d772.nnue`
- Size: 3519630 bytes
- SHA256:

`37f18f62d772f3107e1d6aaca3898c130c3c86f2ab63e6555fbbca20635a899d`

Download location:

https://tests.stockfishchess.org/api/nn/nn-37f18f62d772.nnue

Official neural network repository:

https://github.com/official-stockfish/networks

Neural network licence: CC0 1.0 Universal, as documented in the upstream network repository.

Both network files have been preserved locally and verified against their expected SHA256 checksums.


### Bundled Network Distribution

The verified private draft corresponding source archive includes
both exact NNUE network files in:

`third_party/stockfish/networks/`

The directory also includes a `SHA256SUMS.txt` checksum manifest.

The Android CMake configuration prefers these bundled networks
and verifies their integrity before native compilation.

When a bundled network is unavailable, CMake can retrieve it
from the official Stockfish network service using SHA256
integrity verification and TLS certificate verification.

Invalid bundled networks are rejected.

Local network preparation, invalid checksum rejection and
upstream download fallback have been verified using isolated
CMake tests.

Clean-source Android ARM64 release build verification was
completed on 22 December 2026 in the tested Windows environment.

CMake configuration logs confirmed bundled NNUE selection for
arm64-v8a, armeabi-v7a and x86_64.

Both bundled networks and all six generated network copies
passed SHA256 integrity verification.

Fresh-machine reproducibility testing is optional and deferred. Production binary technical verification has been completed with recorded limitations.

## 5. Corresponding Source Contents

The planned corresponding source distribution includes:

- Royal Knight Chess application source code.
- Local Flutter Stockfish package source code.
- Stockfish native C++ source code.
- Native FFI integration source code.
- Required neural network files.
- Android compilation configuration.
- CMake and Gradle build configuration.
- Flutter dependency configuration and lock file.
- Required build and installation scripts.
- Applicable licence and copyright notices.
- Required application assets, subject to redistribution rights verification.
- Build and installation instructions.

Any additional material required to satisfy the applicable GPL corresponding source requirements will be included before public distribution.

## 6. Licence Documentation

Stockfish and related licence documents are maintained in:

- `licenses/stockfish/`
- `licenses/flutter_stockfish/`
- `licenses/incbin/`
- `licenses/nnue/`

Original copyright notices, licence notices and contributor acknowledgements will be preserved.

## 7. Source Distribution Method

The corresponding source for each distributed application release will be made available through an appropriate public distribution location.

Large neural network files may be provided through a corresponding source archive or suitable large-file hosting mechanism.

The exact public source distribution URL is pending.

Source archives must correspond to the distributed application version and include the material necessary to build that version.

## 8. Private and Generated Files

The public source distribution will not contain unrelated private information, including:

- Private signing keys and passwords.
- Developer credentials.
- Personal user information.
- Player statistics or saved privacy preferences.
- Local development environment paths.
- Unnecessary generated compilation caches.

Any installation information required under the applicable licence will be evaluated separately.

## 9. Verification Status

- Local Stockfish dependency integration: Completed.
- Native ARM64 release compilation: Completed.
- NNUE checksum verification: 8 files verified.
- Automated regression tests: 195 of 195 passed.
- Clean-source mobile regression checklist: 17 of 17 completed.
- Static analysis: 0 errors, 0 warnings, 25 informational diagnostics.
- Private draft corresponding source archive: Completed.
- Source archive integrity verification: Completed.
- Clean-source Android ARM64 build: Completed on Windows.
- Physical Android device verification: Completed on a 4 KB device.
- Public source distribution location: Pending.
- Clean Git checkout build verification: Optional; not performed.
- Fresh-machine reproducibility: Optional; deferred.
- Unix build verification: Optional; deferred.
- Final 16 KB static alignment verification: Passed. Actual 16 KB runtime testing: Not performed.
- Production signing configuration and production certificate matching: Verified. AAB JarInputStream consistency warning remains recorded.
- Final copyright and licensing authorization: Reported by the developer on 22 December 2026.
- Application asset redistribution authorization: Recorded on 22 December 2026, subject to applicable rights and provider terms.
- Final licence compatibility review: Pending.

The private draft source archive contains 397 files, including
394 original source files, two NNUE networks and their checksum
manifest.

The clean-source build was successfully completed using the
existing Windows development environment and dependency caches.

These results do not independently establish or certify complete
GPL compliance, fresh-machine reproducibility or publication
readiness.

## Approved Source Distribution and Publication Method

Approval date: 22 December 2026

GitHub has been selected as the official open-source
distribution platform for Royal Knight Chess,
developed under the SADHVAN Studios brand.

### Repository and Release Hosting

- Platform: GitHub.
- Proposed repository name: royal-knight-chess.
- Repository visibility: Public at release.
- Initial release tag: v1.0.0.
- Source archive hosting: GitHub Releases.
- Public source access: Free of charge.

The final repository URL will be recorded after
repository creation and verification.

### Corresponding Source Distribution

The final release source archive will contain the
complete applicable corresponding source for the
distributed application, including:

- Original application source code.
- Application assets and applicable licences.
- Local Flutter Stockfish package.
- Stockfish engine source code.
- Exact required NNUE network files.
- Build scripts and configuration files.
- Required licence and copyright notices.
- Build and installation instructions.
- Stockfish modification documentation.

The exact NNUE files will be included in the
release source archive rather than relying solely
on external download links.

The final source archive will be accompanied by
a SHA-256 checksum.

### Release Coordination

The existing verified private source draft is not
the final production source archive.

The final archive must be refreshed to reflect
the actual production release, including updated
licensing documents, application identifiers,
build configuration and other applicable changes.

The final corresponding source must be available
before or alongside distribution of the applicable
production binary.

Clear source access information will be provided
to application recipients.

Source availability must be maintained in accordance
with applicable GPL distribution obligations.

### Security and Privacy

Public source distribution must exclude:

- Private signing keys and keystores.
- Passwords, credentials and private tokens.
- Machine-specific private configuration.
- Personal application user data.
- Unnecessary generated build artifacts.
- Private development backups.

Required corresponding source and build scripts
must not be excluded merely because they are
used during the build process.

### Current Publication Status

The source hosting platform and distribution
method have been approved.

Public repository creation, final source archive
preparation, public URL verification and source
publication remain pending.

Final publication is subject to completion of
third-party licensing and applicable release
compliance requirements.

## Version 1.0.0 Production Artifact Identification

Application: Royal Knight Chess
Developer brand: SADHVAN Studios
Application ID: com.sadhvanstudios.royalknightchess
Application version: 1.0.0
Runtime architecture: ARM64-v8a

### Production APK

Filename:
Royal_Knight_Chess_v1.0.0_ARM64_Production.apk

Version code: 2001

SHA-256:
E6F6FD4128E4A84976C9762390437FBC3BE84EC6987A53504B7A30D5721E2B25

### Corrected Production AAB

Filename:
Royal_Knight_Chess_v1.0.0_ARM64_Corrected.aab

Version code: 1

SHA-256:
161CAE09077411F7C57D5903077363D499CBBC6D4EDF01A70F6F074FA00C60BD

### Verification Summary

- Production signing certificate matches the expected certificate.
- Production APK signature verification passed.
- Corrected AAB JAR signature verification passed.
- Android Bundletool structural validation passed.
- Both production artifacts contain five ARM64 native libraries.
- All ten native ELF alignment inspections passed.
- Production APK ZIP alignment verification passed.
- Ten final physical mobile regression checks passed.
- Seventy-two bundled licensing verification checks passed.
- Both production artifacts remain unchanged.

### Corresponding Source Preparation

The two exact Stockfish NNUE network files and their checksum
manifest have been recovered from the preserved, verified private
source draft archive.

Both NNUE files and the checksum manifest must be included in the
updated corresponding source archive, independently of their
Git ignore status.

The updated source archive must exclude production signing keys,
passwords, machine-specific private configuration, generated
build artifacts and private development backups.

### Recorded Limitations

- Actual runtime testing on a 16 KB page-size Android device
  has not been performed.
- Fresh-machine reproducibility has not been established.
- Unix build execution has not been verified.
- A Java JarInputStream consistency warning remains recorded.
- APK and AAB version codes differ.
- Final public source URLs remain pending.
- Complete legal and distribution obligations remain subject
  to applicable review.

This document records technical verification evidence and
does not independently certify complete GPL compliance.
