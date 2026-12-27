# Network Analysis and Diagnostics Notes

Review date: 2026-12-27. Documentation-only review; no packet capture or network tests performed.

| Tool | Version found | License | Platform / requirements | Chester Labs status |
|---|---|---|---|---|
| Wireshark | 5.0.1 (2026-12-16) | Mostly GPLv2-or-later; some components use compatible licenses | Windows x64/ARM64, macOS, Linux; Npcap for live capture on Windows | Priority for offline PCAP analysis |
| Nmap | 7.993 (2026-10-23) | Nmap Public Source License (NPSL) | Windows installer; Npcap required for some functions; Windows 11 supported | Authorized-scope inventory only |

## Wireshark
- Network protocol analyzer for inspecting packet captures.
- Official site: https://www.wireshark.org/
- Stable release 5.0.1, published 2026-12-16; 4.6.11 is also maintained.
- Mostly GPLv2-or-later. Review COPYING and notices for bundled components.
- Windows x64/ARM64, macOS and Linux are supported. Npcap is used for live capture on Windows; offline PCAP analysis does not require live capture.
- Initial Chester evaluation should use training PCAPs or owned, sanitized captures.
- Sources: [Release news](https://www.wireshark.org/news/20261216.html) · [Downloads](https://www.wireshark.org/download.html) · [Repository/license](https://github.com/wireshark/wireshark) · [Documentation](https://www.wireshark.org/docs/)

## Nmap
- Network inventory and service assessment tool. Use only against owned assets or systems covered by explicit authorization.
- Official site: https://nmap.org/
- Stable release 7.993; official archive lists the Windows installer on 2026-10-23.
- License: Nmap Public Source License (NPSL), based on GPLv2 but with additional terms and restrictions, including limits on embedding in proprietary products without an OEM license. Npcap is separately licensed.
- Windows 11, macOS, Linux and other platforms are supported. Windows installer includes Nmap and Zenmap; Npcap is required for some packet-related functionality.
- Sources: [Downloads](https://nmap.org/download) · [Release archive](https://nmap.org/dist/) · [NPSL](https://nmap.org/npsl/) · [Legal notices](https://nmap.org/book/man-legal.html) · [Repository](https://github.com/nmap/nmap)

## Block decision
1. Wireshark first, limited to offline PCAP analysis.
2. Nmap later, as a separate tool for an owned lab inventory with explicit scope controls.

No tools were installed, executed, or used to scan/capture networks. No third-party code was copied. Re-check licenses and releases before adoption.
