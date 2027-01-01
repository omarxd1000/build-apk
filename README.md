# build-apk

Standalone pure-Java Android APK builder for AI agents and developers — zero Gradle, zero Android Studio, and zero required companion apps.

Auto-detects either:
- **`sdk` mode** (Linux/macOS with JDK + Android SDK `build-tools`: `aapt2`, `javac`, `d8`, `zipalign`, `apksigner`)
- **`termux` mode** (on-phone Android Termux ART: `aapt2`, `aapt`, `ecj`, `dx`, `zipalign`, `apksigner-dex.jar`)

## Install

```bash
chmod +x scripts/build-apk
ln -sf "$(pwd)/scripts/build-apk" ~/.local/bin/build-apk
```

## Quick Start

```bash
build-apk --check
build-apk --init ./my-app com.example.myapp MyApp
build-apk ./my-app --adb
```

Full usage, architecture, and ADB setup instructions are in [SKILL.md](SKILL.md).
