# Hermes builds

Prebuilt iOS frameworks of [Hermes](https://github.com/facebook/hermes), the JavaScript engine React
Native uses, with a few patches applied. They are made for our own apps and come without support.

Each [release](https://github.com/UniverseLabsInc/hermes-builds/releases) holds:

| File | Contents |
| --- | --- |
| `hermes-ios-*-debug.tar.gz` | `hermesvm.xcframework` with the debugger, and the public headers |
| `hermes-ios-*-release.tar.gz` | `hermesvm.xcframework` without the debugger, and the public headers |
| `hermes-ios-*-dsyms.tar.gz` | Debug symbols for both |
| `hermes.patch` | The changes made to the Hermes source |
| `manifest.json` | The source archive, React Native version, Xcode version and SHA-256 hashes |

The archives have the same layout as the official `hermes-ios` ones on Maven Central, for iPhone
(arm64) and the iPhone simulator (arm64 and x86_64) only.

A release is never replaced. A different source, patch or build setting gets a new tag.

Hermes is copyright Meta Platforms, Inc. and affiliates, under the [MIT license](LICENSE). This
repository is not affiliated with Meta.
