# Chester Labs Compatibility and Dependency Matrix

Date: 2026-12-27. Documentation-only planning baseline. No installation or local compatibility tests were performed.

## Reference environments

| Environment | Known configuration | Planning implication |
|---|---|---|
| Windows laptop | Windows 11 Pro, Intel Core i5-10210U, 8 GB RAM, 256 GB SSD, no Docker | Main lightweight analysis workstation |
| Android phone | Motorola Edge 50 Fusion, Android 16, 12 GB RAM, 512 GB, Termux, Python 3.14.8 aarch64 | Auxiliary ARM64 environment; desktop/x64 compatibility must not be assumed |
| Future Linux lab | Not provisioned; distro, CPU, RAM and storage unknown | Future target for Linux-first services |

Legend: **Suitable on paper** means published requirements appear to fit but no local test exists. **Conditional** means runtime, architecture, sample size or configuration matters. **Defer** means poor fit for the current device. **Unconfirmed** means no adequate compatibility evidence.

## Compatibility

| Tool | Windows laptop | Android / Termux | Future Linux | Direction |
|---|---|---|---|---|
| YARA | Suitable on paper; small Windows x64 release | Unconfirmed for Termux/ARM64 | Suitable on paper | First lightweight test |
| JADX | Suitable; Windows package with bundled JRE | Unconfirmed; Java/GUI assumptions | Suitable with official bundle | Static APK analysis |
| Apktool | Conditional; Java 8+ | Conditional/unconfirmed | Suitable; Java 8+ | JADX companion |
| The Sleuth Kit | Conditional; verify official Windows package | Unconfirmed | Suitable | CLI forensic candidate |
| Volatility 3 | Conditional; isolated Python environment; large dumps need resources | Conditional; Python exists but ARM64 dependencies untested | Suitable with isolated Python | Forensic lab candidate |
| Ghidra | Conditional; JDK 25 x64; 8 GB limits large workloads | Unconfirmed for GUI/ARM64 | Conditional; JDK 25 and sufficient resources | Later stage |
| Autopsy | Defer; official docs recommend 16 GB RAM | Not a practical target | Conditional; plan for 16 GB+ | Wait for suitable host |
| Wazuh | Not suitable as central server; central stack requires Linux | Not a supported central-server target | Conditional; 64-bit Linux, reference all-in-one 4 vCPU/8 GB RAM and substantial storage | Defer |
| Velociraptor | Conditional; Windows AMD64 builds exist | Unconfirmed for this Android model | Linux builds exist | Owned endpoint lab only |
| Zeek | Defer; Windows support is experimental | Unconfirmed | Suitable; Linux preferred | Defer to Linux |
| Wireshark | Suitable for offline PCAP; Npcap needed for live capture on Windows | Unconfirmed as desktop replacement | Suitable | Offline PCAP first |
| Nmap | Conditional; Windows supported; Npcap for some functions | Unconfirmed for Termux | Suitable | Authorized inventory only |
| Frida | Conditional; instrumentation depends on target and permissions | Unconfirmed for this phone | Conditional | No test until scope is defined |

## Shared dependencies

| Component | Related tools | Policy |
|---|---|---|
| Python 3 | Volatility 3, Frida CLI, optional YARA bindings | Separate virtual environments and pinned versions. Termux Python 3.14.8 does not prove all dependencies work. |
| Java | JADX, Apktool, Ghidra | Avoid one forced global runtime. JADX can bundle JRE; Apktool needs Java 8+; Ghidra 12.2 needs JDK 25. |
| Npcap | Wireshark and Nmap on Windows | Shared capture dependency. Offline PCAP review does not require live capture. Review license and permissions first. |
| The Sleuth Kit | Autopsy | Autopsy bundles TSK components. Do not replace internal components without version checks. |
| C/C++ toolchain | Source builds for TSK, YARA, Zeek | Do not install preemptively; prefer official releases. |
| Linux 64-bit + storage | Wazuh central, Zeek and some forensic workflows | Future lab; size according to endpoint count, evidence/PCAP volume and retention. |

## Suggested evaluation order

1. YARA on Windows with benign test rules.
2. JADX on an owned or open-source sample APK.
3. Apktool on the same APK for resource/structure comparison.
4. Wireshark offline with a training PCAP, no live capture.
5. The Sleuth Kit on a practice disk image, preserving the original.
6. Volatility 3 in its own Python virtual environment with a small lab memory sample.
7. Ghidra after confirming JDK 25 and available memory.
8. Frida, Velociraptor and Nmap only after explicit scope and authorization review.
9. Wazuh, Zeek and Autopsy after suitable infrastructure exists.

## Chester architecture guidance and controls

- Keep Windows as a lightweight static-analysis and offline-review station.
- Treat Android as an auxiliary ARM64 device, not a universal host.
- Reserve Linux-first services for a future dedicated lab.
- Share only compatible runtimes; isolate Python environments and Java versions where needed.
- Preserve original evidence, hash working copies, and record source/tool/version for every test.
- No third-party endpoint agents, device instrumentation or network capture without explicit authorization.
- No credentials, cookies, tokens or private data in repositories.
- All tests remain **planned**, not executed.

Open items: actual free disk space, exact Windows build, installed Java/Python runtimes, Termux ARM64 package availability, future Linux specifications, and representative sample sizes.

This matrix is not a compatibility certification or installation record.
