# DeepSeek Harness — Intel Mac build

This repository publishes one locally built macOS Intel (x86_64) DMG for personal use.

- App version: `0.2.3-alpha.3` (pre-release)
- Target: macOS, Intel x86_64
- Upstream source: [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)
- Source commit: `841f76d3c51966375ebed9b25512ebce4ac02079`
- Build command: `pnpm run package:desktop:mac:x64:unsigned`
- Verification: DMG integrity check passed locally

The DMG is an unsigned, unnotarized local build and is not an official DeepSeek release. macOS may warn before opening it. Only proceed if you trust this source and build. DeepSeek Harness is experimental software; review its security guidance before granting filesystem or command-execution permissions.

The source code and all upstream notices remain with the upstream project. The DMG includes dependency notices in its application bundle.

## Download

Download the Intel DMG from the [Releases](https://github.com/Semobjg/deepseek-harness-intel-mac-build/releases) page.
