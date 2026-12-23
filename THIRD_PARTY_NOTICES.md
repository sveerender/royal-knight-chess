# Royal Knight Chess — Third-Party Notices

## 1. Application Information

- Application: Royal Knight Chess
- Developer brand: SADHVAN Studios
- Developer type: Independent individual developer
- Application version: 1.0.0
- Documentation date: 2026-12-22

## 2. Purpose

Royal Knight Chess incorporates third-party open-source software.

This document identifies major third-party components and their applicable licence information.

All original copyright notices, licence terms, disclaimers and required acknowledgements remain applicable.

This document supplements, but does not replace, the original third-party licence documents.

## 3. Stockfish Chess Engine

- Component: Stockfish
- Version: 18
- Copyright: The Stockfish developers, 2004–2026
- Licence: GNU GPL version 3 or any later version
- Upstream release tag: sf_18
- Upstream commit: cb3d4ee9b47d0c5aae855b12379378ea1439675c
- Repository: https://github.com/official-stockfish/Stockfish

Preserved documentation:

- licenses/stockfish/LICENSE.txt
- licenses/stockfish/AUTHORS.txt
- licenses/stockfish/CPU_CONTRIBUTORS.txt

Royal Knight Chess uses Stockfish for computer-controlled chess gameplay and chess move analysis.

## 4. Flutter Stockfish Package

- Package: stockfish
- Version: 1.8.1
- Licence document: GNU GPL version 3
- Repository: https://github.com/ArjanAswal/stockfish
- Local source: third_party/stockfish/

Preserved documentation:

- licenses/flutter_stockfish/LICENSE.txt
- third_party/stockfish/LICENSE
- third_party/stockfish/ROYAL_KNIGHT_MODIFICATIONS.md

The package's Android CMake configuration has been modified to prefer bundled NNUE networks, verify SHA256 integrity, and use an upstream download fallback with SHA256 and TLS verification. These changes are documented in third_party/stockfish/ROYAL_KNIGHT_MODIFICATIONS.md.

The original licensing grants and copyright notices remain applicable.

## 5. Stockfish NNUE Networks

The following Stockfish 18 neural network files are used:

- nn-c288c895ea92.nnue
- nn-37f18f62d772.nnue

Applicable upstream terms: CC0 1.0 Universal.

Repository:

https://github.com/official-stockfish/networks

Preserved documentation:

- licenses/nnue/LICENSE.txt
- licenses/nnue/UPSTREAM_README.md
- licenses/nnue/NNUE_LFS_POINTER.txt

Network integrity information is documented in SOURCE_DISTRIBUTION.md.

## 6. INCBIN

The Stockfish source includes INCBIN functionality for embedding binary data.

The applicable Unlicense document is preserved at:

licenses/incbin/UNLICENCE.txt

## 7. Flutter SDK and Engine

- Framework: Flutter
- SDK version used for the verified release build: 3.50.1
- Dart version: 3.14.0
- Flutter framework licence: BSD 3-Clause
- Repository: https://github.com/flutter/flutter

The Flutter engine incorporates multiple third-party components under their respective licence terms.

Preserved documentation:

- licenses/flutter_sdk/LICENSE.txt
- licenses/flutter_engine/LICENSE.txt

## 8. Major Dart and Flutter Dependencies

| Package | Resolved version | Identified licence |
|---|---|---|
| material_ui | 1.11.1 | BSD 3-Clause |
| cupertino_icons | 1.0.9 | MIT |
| chess | 0.8.1 | MIT and BSD 2-Clause |
| stockfish | 1.8.1 | GNU GPL version 3 licence document |
| audioplayers | 6.8.1 | MIT |
| shared_preferences | 2.5.6 | BSD 3-Clause |
| fl_chart | 1.3.2 | MIT |
| share_plus | 13.3.1 | BSD 3-Clause |
| cross_file | 0.3.5+5 | BSD 3-Clause |
| url_launcher | 6.3.3 | BSD 3-Clause |

The chess package includes contributions derived from chess.js. Both applicable licence notices must be preserved.

The complete resolved dependency versions are recorded in pubspec.lock.

## 9. Additional Dependencies

The resolved development and application dependency graph includes additional packages under various open-source licences.

These include MIT, BSD and Apache 2.0 licensed components.

The archive and image packages contain additional third-party attribution documents.

Preserved documentation:

- licenses/archive/LICENSE
- licenses/archive/LICENSE-other.md
- licenses/image/LICENSE
- licenses/image/LICENSE-other.md

Not every resolved dependency is necessarily included in the distributed Android application.

The final release dependency and bundled component inventory remains subject to verification.

## 10. Application Assets

Application graphics, chess pieces, backgrounds, logos and sound effects are documented separately in ASSET_LICENSES.md.

The applicable rights holders have authorized the proposed redistribution terms on 22 December 2026. Original application assets are licensed under GPL-3.0-or-later to the extent that the applicable rights exist and may be granted. Third-party assets retain their original licence terms. See ASSET_LICENSES.md and COPYRIGHT.md.

## 11. Advertisement-Free Release

Royal Knight Chess version 1.0.0 is planned as an advertisement-free release.

The Google Mobile Ads SDK has been removed from the current application dependency configuration.

## 12. Source Code Availability

Corresponding source distribution arrangements are documented in SOURCE_DISTRIBUTION.md.

GitHub has been selected as the source distribution platform. The complete corresponding source archive, including the exact NNUE network files, will be made available in accordance with applicable GPL requirements. The final public repository and release URLs remain pending.

## 13. Independent Application

Royal Knight Chess is independently developed under the SADHVAN Studios developer brand.

No official affiliation with or endorsement by Stockfish, Flutter, Google or other third-party projects is claimed.

## 14. Licence Review Status

This document records the current third-party licensing preparation for the planned open-source release. Final attribution coverage and production distribution verification remain required.

Final verification must include:

- Complete runtime dependency licence notices.
- Applicable native Android dependency licences.
- Flutter engine bundled component licences.
- Font and icon asset licences.
- Application asset redistribution rights.
- Corresponding source distribution requirements.
- Final application copyright and licensing grants.

All third-party components retain their applicable original licence terms.

## Gradle Wrapper

**Component:** Gradle Wrapper

**Version:** 9.5.0

**Upstream project:** https://github.com/gradle/gradle

**Project website:** https://gradle.org/

**Licence:** Apache License, Version 2.0, as identified in the generated wrapper scripts. Additional applicable licensing terms are retained in the original embedded licence document.

The Gradle wrapper is included as a development and build tool for building Royal Knight Chess from its source code.

The following wrapper files are maintained:

- android/gradlew
- android/gradlew.bat
- android/gradle/wrapper/gradle-wrapper.jar
- android/gradle/wrapper/gradle-wrapper.properties

The wrapper files were regenerated using Gradle 9.5.0 on 21 December 2026.

The generated scripts retain their original copyright and licensing notices.

The following licensing documents are preserved:

- licenses/gradle_wrapper/LICENSE.txt
- licenses/gradle_wrapper/JAR_LICENSE.txt

The wrapper JAR SHA256 checksum has been verified against the expected Gradle 9.5.0 release checksum.

Gradle distribution download checksum verification is configured in gradle-wrapper.properties.

The Gradle wrapper is a build-time component and is not intended to be bundled into the Android application APK.

Royal Knight Chess is an independent project and is not affiliated with or endorsed by Gradle or its contributors.


## 15. Android Runtime Dependencies

The Android release runtime dependency graph includes
the following selected components.

| Component | Version | Declared licence |
|---|---|---|
| Kotlin Standard Library | 2.4.20 | Apache 2.0 |
| Kotlin Coroutines | 1.11.0 | Apache 2.0 |
| Kotlin Serialization | 1.7.3 | Apache 2.0 |
| JetBrains Java Annotations | 23.0.0 | Apache 2.0 |
| JSpecify | 1.0.0 | Apache 2.0 |
| AndroidX Core | 1.17.0 | Apache 2.0 |
| AndroidX Annotation | 1.10.0 | Apache 2.0 |
| AndroidX DataStore | 1.2.1 | Apache 2.0, with separately licensed components |
| DataStore External Protobuf | 1.2.1 | BSD 3-Clause |
| Square Okio | 3.9.1 | Apache 2.0 |
| Guava ListenableFuture | 1.0 | Apache 2.0 |
| ReLinker | 1.4.5 | Apache 2.0 |

Upstream project references:

- Kotlin: https://github.com/JetBrains/kotlin
- Kotlin Coroutines: https://github.com/Kotlin/kotlinx.coroutines
- Kotlin Serialization: https://github.com/Kotlin/kotlinx.serialization
- JetBrains Annotations: https://github.com/JetBrains/java-annotations
- JSpecify: https://github.com/jspecify/jspecify
- AndroidX: https://developer.android.com/jetpack/androidx
- Okio: https://github.com/square/okio
- Guava: https://github.com/google/guava
- ReLinker: https://github.com/KeepSafe/ReLinker

Preserved licence documents:

- licenses/android_runtime/APACHE-2.0.txt
- licenses/android_runtime/ANDROIDX-CORE-LICENSE.txt
- licenses/android_runtime/ANDROIDX-ANNOTATION-LICENSE.txt
- licenses/android_runtime/DATASTORE-CORE-OKIO-LICENSE.txt
- licenses/android_runtime/DATASTORE-PROTOBUF-LICENSE.txt

The shared Apache 2.0 licence text supplements the
component-specific licensing documents.

Original copyright notices, applicable NOTICE files
and additional attribution requirements remain applicable.

The component list above is not an exhaustive inventory
of all distributed Android runtime code.

## 16. Fonts and Icon Assets

### Material Icons

- Component: Material Icons supplied with Flutter SDK 3.50.1
- Upstream project: Google Material Icons
- Source: https://github.com/google/material-design-icons
- SDK-supplied licence: Creative Commons Attribution 4.0 International
- Licence reference: https://creativecommons.org/licenses/by/4.0/
- Preserved document: licenses/material_icons/LICENSE.txt

The release APK contains a subset of the original
Material Icons font produced by Flutter icon tree shaking.

The SDK-supplied licence is preserved without modification.
Applicable creator attribution and other supplied notices
must be retained.

### Cupertino Icons

- Package: cupertino_icons
- Version: 1.0.9
- Copyright: Vladimir Kharlampidi, 2016
- Licence: MIT
- Preserved document: licenses/cupertino_icons/LICENSE.txt

The release APK contains a subset of the Cupertino Icons
font produced by Flutter icon tree shaking.

Both icon fonts retain their respective third-party
licence terms and are not relicensed as original
Royal Knight Chess application assets.

## 17. Release Licensing Verification

The current licensing preparation includes:

- Resolved Dart dependency licence identification.
- Selected Android runtime dependency licence metadata.
- Preserved original Android licence documents.
- Flutter framework and engine licence documents.
- Original Material Icons and Cupertino Icons licences.
- Stockfish source and modification documentation.
- Application asset licensing authorization.
- Approved GitHub source distribution arrangements.

Remaining release requirements include:

- Completion of applicable component-specific attribution.
- Verification of the final production licence bundle.
- Confirmation of the final public corresponding source location.
- Publication of the matching corresponding source archive.

This record is not an independent legal certification.
All applicable third-party licence obligations remain in force.

## 18. Version-Specific Runtime Attribution

### Kotlin Standard Library 2.4.20

- Licence: Apache-2.0, with separately licensed embedded components.
- Copyright: JetBrains s.r.o. and Kotlin Programming Language contributors, 2010–2026.
- Source: https://github.com/JetBrains/kotlin/tree/v2.4.20
- Licensing inventory: https://github.com/JetBrains/kotlin/blob/v2.4.20/license/README.md

Applicable embedded components include:

| Component | Copyright attribution | Licence |
|---|---|---|
| GWT-derived collections | Google Inc., 2007–2008 | Apache-2.0 |
| Guava-derived unsigned operations | The Guava Authors, 2011 | Apache-2.0 |
| ThreeTenBP-derived time functionality | Stephen Colebourne and Michael Nascimento Santos, 2007–present | BSD 3-Clause |
| Boost-derived mathematical functions | Eric Ford and Hubert Holin, 2001 | Boost Software License 1.0 |

Preserved additional licence documents:

- licenses/android_runtime/KOTLIN-THREETENBP-LICENSE.txt
- licenses/android_runtime/KOTLIN-BOOST-LICENSE.txt

The shared Apache 2.0 licence applies where identified by
the upstream licensing inventory. The separately licensed
components retain their respective original terms.

### Kotlin Coroutines 1.11.0

- Licence: Apache-2.0.
- Copyright attribution: JetBrains s.r.o. and contributors, 2016–2025.
- Source: https://github.com/Kotlin/kotlinx.coroutines/tree/1.11.0
- Original NOTICE: licenses/android_runtime/KOTLIN-COROUTINES-NOTICE.txt

### Kotlin Serialization 1.7.3

- Licence: Apache-2.0.
- Copyright attribution: JetBrains s.r.o. and respective authors and developers, 2017–2019.
- Source: https://github.com/Kotlin/kotlinx.serialization/tree/v1.7.3
- Original NOTICE: licenses/android_runtime/KOTLIN-SERIALIZATION-NOTICE.txt

### Additional Android Runtime Copyright Attribution

| Component | Version | Copyright attribution |
|---|---|---|
| JetBrains Java Annotations | 23.0.0 | JetBrains s.r.o., 2000–2016 |
| JSpecify | 1.0.0 | The JSpecify Authors, 2018–2020 and 2022 |
| Square Okio | 3.9.1 | Square, Inc. and other contributors, 2014–2024 |
| Guava ListenableFuture | 1.0 | The Guava Authors, 2007 |
| ReLinker | 1.4.5 | KeepSafe Software Inc., 2015 |

These attributions supplement the original licences,
copyright notices and component-specific documentation.

### Material Icons Attribution

- Font: Material Icons.
- Copyright: 2019 Google LLC.
- Font version: 2022-09-06T15:00:38.819903.
- Distribution source: Flutter SDK material fonts archive.
- Archive identifier: 3012db47f3130e62f7cc0beabff968a33cbec8d8.
- SDK-supplied licence: Creative Commons Attribution 4.0 International.
- Licence URL: https://creativecommons.org/licenses/by/4.0/
- Preserved licence: licenses/material_icons/LICENSE.txt

The icon font included in the inspected Android release
APK was subsetted by Flutter icon tree shaking.

### Flutter Engine Licence Verification

- Verified Flutter SDK: 3.50.1.
- Engine revision: 4d35714800b9266b6693a58e1225ecd7e9e45ed7.
- Preserved licence: licenses/flutter_engine/LICENSE.txt.
- SDK licence and preserved licence SHA256 checksums match.

The original framework and engine component licensing
terms remain applicable.

### Review Scope

The version-specific attributions above are supported
by inspected upstream licensing documents, published
source artifacts and the recorded SDK environment.

This supplements the existing runtime dependency
inventory and does not replace applicable original
licence terms or outstanding production distribution
verification.
