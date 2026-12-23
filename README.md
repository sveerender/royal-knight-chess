# Royal Knight Chess

**Learn. Play. Master Chess.**

Royal Knight Chess is an offline Android chess application developed independently under the SADHVAN Studios developer brand.

The application combines a traditional wooden chessboard design with beginner-friendly learning features, computer opponents, game reviews and player statistics.

## Application Information

| Item | Details |
|---|---|
| Application | Royal Knight Chess |
| Developer brand | SADHVAN Studios |
| Developer type | Independent individual developer |
| Version | 1.0.0 |
| Platform | Android |
| Framework | Flutter |
| Chess engine | Stockfish 18 |
| Release model | Advertisement-free |
| Project status | Pre-release verification |

## Features

### Game Modes

- Local two-player chess on a single device.
- Player versus computer.
- Play as White or Black.
- Five computer difficulty levels.
- Offline computer gameplay.

### Difficulty Levels

| Level | Difficulty |
|---|---|
| Level 1 | Very Easy |
| Level 2 | Easy |
| Level 3 | Normal |
| Level 4 | Hard |
| Level 5 | Very Hard |

Beginner levels use simplified computer move selection. Higher difficulty levels use the Stockfish chess engine.

### Chess Gameplay

- Traditional wooden chessboard.
- Custom chess piece graphics.
- Legal move highlighting.
- Check and checkmate notifications.
- Castling.
- En passant.
- Pawn promotion.
- Stalemate detection.
- Captured piece display.
- Move history.
- Undo and restart.
- Draw and resignation options.

### Chess Clocks

- No time limit.
- 5-minute games.
- 10-minute games.
- 15-minute games.
- Time expiration detection.

### Learning Features

- Beginner-friendly chess piece explanations.
- Chess move hints.
- Local hint credits.
- Daily hint credit bonuses.

### Game Review

- Final game results.
- Total moves and game duration.
- Final move review.
- Full game move-by-move review.

### Player Statistics

- Game history.
- Win, loss and draw statistics.
- Game mode filters.
- Performance charts.
- Progress over time.
- Game history export.
- Local statistics management.

### Sound and Appearance

- Move and capture sound effects.
- Check and checkmate notifications.
- Sound settings.
- Royal-themed application interface.

## Privacy and Offline Gameplay

Royal Knight Chess is designed to support local chess gameplay without requiring a remote chess server.

Game statistics, preferences and hint credits are maintained locally.

The application includes privacy setup and age-category preferences.

Version 1.0.0 is planned as an advertisement-free release. The Google Mobile Ads SDK has been removed from the current application configuration.

Internet access may be required for development dependencies, build resources and external links.

## Technology Stack

- Flutter
- Dart
- Stockfish 18
- Flutter Stockfish 1.8.1
- Android native development tools
- SharedPreferences
- FL Chart
- AudioPlayers

## Project Structure

```text
chess_app/
├── android/
├── assets/
│   ├── chess_pieces/
│   ├── royal/
│   └── sounds/
├── lib/
├── licenses/
├── test/
├── third_party/
│   └── stockfish/
├── ASSET_LICENSES.md
├── BUILD_INSTRUCTIONS.md
├── COPYRIGHT.md
├── LICENSE
├── README.md
├── SOURCE_DISTRIBUTION.md
├── THIRD_PARTY_NOTICES.md
├── pubspec.yaml
└── pubspec.lock
```

## Getting Started

Install Flutter and the required Android development tools.

Detailed setup and build instructions are available in [BUILD_INSTRUCTIONS.md](BUILD_INSTRUCTIONS.md).

From the project root, install dependencies:

```powershell
flutter pub get --enforce-lockfile
```

Run static analysis:

```powershell
flutter analyze
```

Run automated tests:

```powershell
flutter test
```

Run the application on a compatible Android device:

```powershell
flutter run
```

Build an ARM64 release APK:

```powershell
flutter build apk --release --split-per-abi --target-platform android-arm64
```

The permanent Android application identity is com.sadhvanstudios.royalknightchess. Local production signing configuration and certificate verification have been completed. Production APK and AAB technical verification has been completed with recorded limitations.

## Development Verification

The private clean-source distribution build verified on
22 December 2026 achieved:

| Verification | Result |
|---|---|
| Automated tests | 195 of 195 passed |
| Mobile regression checklist | 17 of 17 completed |
| Analyzer errors | 0 |
| Analyzer warnings | 0 |
| Analyzer informational diagnostics | 25 |
| NNUE checksum checks | 8 of 8 passed |
| Original source file integrity | 394 of 394 verified |
| Private source archive | 397 files |
| ARM64 release APK size | Approximately 94.42 MiB |
| Average repeated cold launch | 490.67 ms |
| New application crashes in reviewed logs | None observed |

The application was successfully built from an independently
extracted private source archive and tested on a physical
Android 16 ARM64 device.

The build used existing development tools and dependency caches.
Fresh-machine reproducibility and Unix build execution testing are optional and deferred. Production signing verification and 16 KB static alignment checks have passed. Actual 16 KB runtime testing and final distribution readiness review remain outstanding.

## Open-Source Licensing

Royal Knight Chess is being prepared for an open-source release.

The proposed licence for the original application software is GNU GPL version 3 or any later version, subject to final copyright ownership and licensing confirmation.

Third-party software retains its applicable original licensing terms.

Refer to:

- [LICENSE](LICENSE)
- [COPYRIGHT.md](COPYRIGHT.md)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- [ASSET_LICENSES.md](ASSET_LICENSES.md)
- [SOURCE_DISTRIBUTION.md](SOURCE_DISTRIBUTION.md)

The public corresponding source distribution location will be confirmed before publication.

## Stockfish Attribution

Royal Knight Chess incorporates the Stockfish chess engine and the Flutter Stockfish integration package.

Upstream projects:

- Stockfish: https://github.com/official-stockfish/Stockfish
- Flutter Stockfish: https://github.com/ArjanAswal/stockfish
- Stockfish networks: https://github.com/official-stockfish/networks

Royal Knight Chess is an independent application. No official affiliation with or endorsement by the Stockfish project is claimed.

## Development Roadmap

### Version 1.0.0

- Offline chess gameplay.
- Local two-player mode.
- Computer opponents.
- Beginner learning features.
- Game review and statistics.
- Advertisement-free experience.

### Potential Future Releases

- Additional learning features.
- Further accessibility and performance improvements.
- Optional advertising, subject to applicable privacy and age-related requirements.
- Online multiplayer functionality.

Future features are proposals and are not included in the current release.

## Developer

**SADHVAN Studios**

Independent developer brand.

## Release Status

Royal Knight Chess is currently undergoing final licensing, security, build reproducibility and publication preparation.

Public release availability will be announced after the required verification stages are completed.

## Version 1.0.0 Production Verification

- Android application ID: com.sadhvanstudios.royalknightchess
- Application version: 1.0.0
- Minimum Android SDK: 24
- Target Android SDK: 36
- Production architecture: ARM64-v8a
- Production APK version code: 2001
- Corrected AAB version code: 1
- Production APK size: approximately 94.45 MiB
- Corrected AAB size: approximately 176.77 MiB

Production verification completed:

- Production signing certificate verification.
- Android Bundletool structural validation.
- Ten native library alignment inspections.
- Production APK ZIP alignment verification.
- Ten physical mobile regression checks.
- Seventy-two bundled licensing document and package notice checks.

The production release is advertisement-free.

The different APK and AAB version codes must be considered
when assessing application update compatibility.

Static 16 KB compatibility checks have passed. Actual runtime
testing on a 16 KB page-size device has not been performed.

A Java JarInputStream consistency warning remains recorded
despite successful JAR signature and Bundletool validation.

Final corresponding source distribution and publication
readiness arrangements remain subject to review.
