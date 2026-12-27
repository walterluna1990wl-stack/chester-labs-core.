# Reverse Engineering and Analysis Tool Notes

Review date: 2026-12-27. Documentation-only review; no installation or execution performed.

| Tool | Release found | License | Platform / key requirements | Chester Labs status |
|---|---|---|---|---|
| Ghidra | 12.2 (2026-10-22) | Apache-2.0; bundled components may differ | Windows 10 1809+, Linux, macOS; JDK 25 x64; 4 GB RAM minimum | Later-stage lab candidate |
| JADX | 1.5.7 (2026-11-18) | Apache-2.0 | Windows MSI/ZIP; JRE-bundled options | Priority static APK-analysis candidate |
| Apktool | 3.0.3 (2026-07-20) | Apache-2.0 | Java 8 minimum; Windows/Linux/macOS | Priority JADX companion |
| Frida | 17.32.3 (2026-12-23) | GitHub SPDX metadata is NOASSERTION; review component notices | CLI requires Python 3.x; Windows/macOS/Linux | Restricted to owned or explicitly authorized app labs |

## Ghidra
- Software reverse-engineering framework for disassembly, decompilation and binary analysis.
- Upstream: https://github.com/NationalSecurityAgency/ghidra
- Release 12.2. Official minimum: 4 GB RAM, 1 GB storage, JDK 25 64-bit; Windows 10 build 1809+, Linux and macOS.
- Main license Apache-2.0; review bundled component notices.
- Sources: [Release](https://github.com/NationalSecurityAgency/ghidra/releases/tag/Ghidra_12.2_build) · [Requirements](https://github.com/NationalSecurityAgency/ghidra/blob/master/GhidraDocs/GettingStarted.md) · [License](https://github.com/NationalSecurityAgency/ghidra/blob/master/LICENSE)

## JADX
- Static decompiler and viewer for Android DEX/APK code.
- Upstream: https://github.com/skylot/jadx
- Release 1.5.7 (2026-11-18), described as a security release with bundled JDK mitigation.
- Apache-2.0. Windows MSI and ZIP options include a bundled JRE.
- Sources: [Release](https://github.com/skylot/jadx/releases/tag/v1.5.7) · [Repository](https://github.com/skylot/jadx)

## Apktool
- Decodes APK resources and structure and can rebuild packages for authorized analysis or development.
- Upstream: https://github.com/iBotPeaches/Apktool
- Release 3.0.3 (2026-07-20), Apache-2.0. Java 8 minimum.
- Complementary to JADX: Apktool focuses on resources/manifest/package structure.
- Sources: [Release](https://github.com/iBotPeaches/Apktool/releases/tag/v3.0.3) · [Install guide](https://apktool.org/docs/install/) · [Repository](https://github.com/iBotPeaches/Apktool)

## Frida
- Dynamic instrumentation toolkit for observing application behavior at runtime.
- Upstream: https://github.com/frida/frida
- Release 17.32.3 (2026-12-23). CLI tools require Python 3.x and are available for Windows, macOS and GNU/Linux.
- GitHub API license metadata is NOASSERTION; inspect release/component notices before adoption or redistribution.
- Because instrumentation can affect live processes, restrict testing to owned applications, test builds or explicitly authorized scopes.
- Sources: [Release](https://github.com/frida/frida/releases/tag/17.32.3) · [Installation](https://frida.re/docs/installation/) · [Release notes](https://frida.re/news/releases/) · [Repository](https://github.com/frida/frida)

## Block decision
1. JADX first for static APK analysis.
2. Apktool as its resource/structure companion.
3. Ghidra later for native binaries and deeper analysis.
4. Frida remains under scope and licensing review; no installation until a controlled test purpose is defined.

No tools were installed, executed, audited, or copied into Chester Labs. Re-check versions and licenses before adoption.
