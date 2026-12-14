# Chess-engine — Reckless for Android

Android (aarch64) port of the [Reckless](https://github.com/codedeliveryservice/Reckless) chess engine (upstream commit 8d7d1dd8), AGPL-3.0.

Built by GitHub Actions (`.github/workflows/android.yml`) with the Android NDK. Releases contain a UCI executable for 64-bit ARM phones:

- `reckless-android-arm64-dotprod` — ARMv8.2-A with dot-product (fastest; most phones from 2019 on)
- `reckless-android-arm64-generic` — any 64-bit ARM phone

Syzygy tablebase support is disabled in the Android build.
