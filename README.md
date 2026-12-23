# Yuforik's Chess Fusion (YCF)

**YCF** is an experimental Android chess-variant project built around *Chess Fusion*: a local, two-player game where a rook can fuse with another friendly piece to create a hybrid piece.

> **Development status:** prototype. This repository is not yet a complete or rules-verified Chess Fusion game. The current build is an early Android/WebView interface prototype; do not assume that every rule described below is implemented in the app.

## Project goals

- Two players on one Android device.
- Dark Glass visual direction.
- Offline-first play.
- A move history using FCAN (Fusion Chess Algebraic Notation).
- A rules engine for standard chess and the Chess Fusion pieces.

## Fusion pieces

| FCAN code | Name | Fusion |
|---|---|---|
| `RP` | Torreón | Rook + pawn |
| `RN` | Torraballo | Rook + knight |
| `RB` | Torralfil | Rook + bishop |
| `RK` | Torrey | Rook + king |
| `RQ` | Torrama | Rook + all other piece abilities |

The names and codes are part of the project's proposed notation. Rule details and edge cases still need to be formalized and tested before the engine can be considered complete.

## FCAN notation

FCAN extends standard algebraic chess notation:

- `x` is mandatory for every capture.
- `+` means check.
- `#` means checkmate.
- `~` marks a special Torrama jump.
- `%` marks Torrey's defusion.
- For defusion, write the rook's destination first, then a comma, then the king's destination.

Examples:

| Notation | Meaning |
|---|---|
| `RPxd4+` | Torreón captures on d4 and gives check. |
| `RBxf7#` | Torralfil captures on f7 and gives checkmate. |
| `RKxc3` | Torrey captures on c3. |
| `RNc8` | Torraballo moves to c8. |
| `RQxe4#` | Torrama captures on e4 and gives checkmate. |
| `~RQxe4#` | Torrama captures on e4 with its special jump and gives checkmate. |
| `%RKe6,e8` | Torrey defuses; the rook remains/goes to e6 and the king goes to e8. |

Ordinary pieces retain standard algebraic notation. Disambiguation, promotion notation, castling, en passant, and other edge cases need to be specified consistently in the full FCAN standard.

## Android project

The Android app uses a native `WebView` activity to display local HTML assets.

- Application ID: `com.yuforik.ycf`
- Minimum SDK: 31 (Android 12)
- Compile SDK: 35
- Target SDK: 35
- Android Gradle Plugin: 8.7.3

## Build a debug APK

### Requirements

- JDK 17 or later compatible with the Android Gradle Plugin.
- Android SDK Platform 35 and Android Build Tools 35.0.0.
- Gradle 8.9 (or a compatible Gradle wrapper).

From the Android project root (the directory containing `settings.gradle`), run:

```bash
gradle --no-daemon assembleDebug
```

The debug APK is normally written to:

```text
app/build/outputs/apk/debug/app-debug.apk
```

A debug APK is for testing. Before publishing, configure a release build, create and securely store a signing key, and review application permissions and distribution requirements.

## Build with GitHub Actions

A workflow can build the project in the cloud so development can be managed from a phone. The workflow must first extract the source archive (if the project is uploaded as a ZIP), then run `assembleDebug` from the directory containing the Android Gradle files. Upload the resulting `app-debug.apk` as a workflow artifact.

Do not commit signing keys, passwords, tokens, or other secrets to the repository.

## Planned work

- Implement and validate all standard chess legal moves and game-ending conditions.
- Implement fusion creation, fused-piece movement, capture consequences, and fusion restrictions.
- Formalize Torreón promotion behavior.
- Implement Torraballo's knight-move cooldown.
- Implement Torrey's check counter, safe defusion, and destination selection.
- Implement Torrama's special jump and two-own-turn cooldown.
- Complete FCAN parsing, generation, and move-history replay.
- Add automated rules tests and save/resume support.

## Contributing and rule changes

Chess Fusion is an evolving variant. Proposed rule changes should include a clear description, an example position or move sequence where useful, and the expected FCAN notation. Update the rules documentation and tests together when a rule is accepted.

## License

No license has been assigned yet. All rights are reserved by the project author unless a license is added explicitly.
