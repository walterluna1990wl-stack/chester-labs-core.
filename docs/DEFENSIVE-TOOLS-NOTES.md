# Defensive Detection and Response Tool Notes

Review date: 2026-12-27. Documentation-only review; no installation or execution performed.

| Tool | Release found | License | Platform / key requirements | Chester Labs status |
|---|---|---|---|---|
| Wazuh | 5.0.0 (2026-12-15) | Mixed: GPLv2 for most code, AGPLv3 for engine, selected shared libraries dual-licensed | Central stack requires 64-bit Linux; all-in-one reference starts at 4 vCPU, 8 GB RAM and substantial storage | Defer central deployment |
| Velociraptor | 0.77.6 (2026-12-22) | AGPLv3-or-later | Windows AMD64/ARM64, Linux, macOS and other builds | Controlled single-endpoint lab only |
| YARA | 4.6.0 (2026-10-27) | BSD-3-Clause | Windows x64 release ZIP; also Linux/macOS and source builds | Best lightweight first candidate |
| Zeek | 9.0.2 (2026-12-02) | BSD; third-party notices also apply | Primarily Linux/macOS packages; Windows support is experimental | Defer to Linux lab |

## Wazuh
- XDR/SIEM-style platform with endpoint agents and central manager, indexer and dashboard.
- Upstream: https://github.com/wazuh/wazuh
- Release: 5.0.0.
- Licensing is mixed: Wazuh Engine is AGPLv3-or-later; selected shared libraries are GPLv2-only OR AGPLv3-or-later; most remaining code is GPLv2 subject to stated exceptions.
- Official all-in-one guidance: 4 vCPU, 8 GB RAM for 1–25 agents, with about 120 GB storage for 90 days in the documented reference scenario. Central components run on supported 64-bit Linux.
- Sources: [Release](https://github.com/wazuh/wazuh/releases/tag/v5.0.0) · [License](https://github.com/wazuh/wazuh/blob/main/LICENSE) · [Quickstart requirements](https://documentation.wazuh.com/current/quickstart.html) · [Architecture](https://documentation.wazuh.com/current/getting-started/architecture.html)

## Velociraptor
- DFIR platform for endpoint artifact collection and analysis.
- Upstream: https://github.com/Velocidex/velociraptor
- Release: 0.77.6 (2026-12-22); official downloads publish per-artifact hashes and signatures. Windows AMD64 MSI SHA-256: `7487b94a488d4a193e170de19f7cba3a12ade3255319eb5c187abf0a04166e75`.
- License: AGPLv3-or-later.
- Because remote collection and query capabilities can access sensitive endpoint data, initial evaluation must remain limited to a personally owned lab endpoint and read-only artifacts.
- Sources: [Downloads and hashes](https://docs.velociraptor.app/downloads/) · [Release](https://github.com/Velocidex/velociraptor/releases/tag/v0.77.6) · [License](https://github.com/Velocidex/velociraptor/blob/master/LICENSE)

## YARA
- Pattern-matching engine for identifying and classifying files or samples using rules.
- Upstream: https://github.com/VirusTotal/yara
- Release: 4.6.0 (2026-10-27); Windows x64 ZIP about 2.2 MB.
- License: BSD-3-Clause.
- A good first local candidate because it is lightweight and can be evaluated against a controlled benign test corpus.
- Sources: [Release](https://github.com/VirusTotal/yara/releases/tag/v4.6.0) · [Repository and license](https://github.com/VirusTotal/yara) · [Documentation](https://yara.readthedocs.io/)

## Zeek
- Network traffic analysis framework that produces structured activity logs.
- Upstream: https://github.com/zeek/zeek
- Release: 9.0.2 (2026-12-02).
- License: BSD; retain and review bundled third-party notices.
- Official installation guidance focuses on Linux packages, macOS package managers and BSD ports. Windows support is experimental; source builds require a C++20 toolchain, CMake, Bison and Flex.
- Use only authorized network captures or lab PCAPs.
- Sources: [Release](https://github.com/zeek/zeek/releases/tag/v9.0.2) · [Installation](https://docs.zeek.org/en/current/install.html) · [Windows build notes](https://docs.zeek.org/en/v9.0.2/building-from-source.html) · [License](https://github.com/zeek/zeek)

## Block decision
1. YARA: first lightweight evaluation candidate.
2. Velociraptor: later, with a single owned endpoint and explicit scope.
3. Wazuh: defer central deployment until a Linux host and storage are available.
4. Zeek: defer to a Linux lab because Windows support is experimental.

No tools were downloaded, installed, executed, or audited. Re-check versions and licenses before adoption.
