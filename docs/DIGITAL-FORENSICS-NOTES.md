# Digital Forensics Tool Notes

Review date: 2026-12-27. Documentation-only review of upstream public sources. No tools were installed or executed.

| Tool | Release found | License | Platform / key requirement | Chester Labs status |
|---|---|---|---|---|
| Autopsy | 4.23.1 (2026-05-07) | Apache-2.0 for Autopsy; bundled libraries may have separate licenses | Windows x64 MSI; Linux/macOS ZIP. Official docs recommend 16 GB RAM minimum | Defer on the current 8 GB laptop |
| The Sleuth Kit | 4.15.0 (2026-04-15) | Component-level licensing; distro metadata lists CPL-1.0, GPL-2.0-or-later, IPL-1.0 | C/C++ CLI toolkit; Windows and Unix-like platforms | Priority candidate for controlled CLI evaluation |
| Volatility 3 | 2.28.2 (2026-09-17) | Volatility Software License (VSL) 1.0 | Python >=3.8; universal wheel; memory analysis depends on plugins and symbols | Priority candidate for isolated Python lab |

## Autopsy
- Purpose: graphical digital-forensics platform built around The Sleuth Kit and other tools.
- Upstream: https://github.com/sleuthkit/autopsy
- Windows x64 release asset is about 1.29 GB. Published SHA-256: `f0f368e10cf615a805c85248356673a00c88a5e19c3b632859a1c98569ae03b6`.
- Official installation documentation recommends at least 16 GB RAM. The current Chester laptop has 8 GB, so defer installation.
- License statement in project README: Apache-2.0 for Autopsy itself; bundled components may differ.
- Sources: [Release](https://github.com/sleuthkit/autopsy/releases/tag/autopsy-4.23.1) · [System requirements](https://sleuthkit.org/autopsy/docs/user-docs/4.23.0/installation_page.html) · [Downloads](https://www.autopsy.com/download/) · [README](https://github.com/sleuthkit/autopsy/blob/develop/README.txt)

## The Sleuth Kit (TSK)
- Purpose: CLI tools and library for examining disk images, volumes, file systems and metadata.
- Upstream: https://github.com/sleuthkit/sleuthkit
- Release found: 4.15.0 (2026-04-15).
- License is component-dependent; distribution package metadata lists CPL-1.0, GPL-2.0-or-later and IPL-1.0. Review the exact release's notices before redistribution.
- Build dependencies vary by platform and configuration; may include a C/C++ toolchain, Autoconf/Automake/Libtool, SQLite, zlib, OpenSSL, libewf and AFFLIB.
- Sources: [Release](https://github.com/sleuthkit/sleuthkit/releases/tag/sleuthkit-4.15.0) · [Official downloads](https://www.sleuthkit.org/sleuthkit/download.php) · [Package metadata](https://archlinux.org/packages/extra/x86_64/sleuthkit/)

## Volatility 3
- Purpose: framework for extracting artifacts from volatile memory (RAM) samples.
- Upstream: https://github.com/volatilityfoundation/volatility3
- Release found: 2.28.2 (2026-09-17).
- Requires Python >=3.8. Base dependency includes `pefile`; optional `full` extras include YARA, Capstone, PyCryptodome, LeechCore bindings and Pillow.
- License: VSL 1.0. It includes copyleft obligations for additions and software designed to execute Volatility and parse its results. Review before building or distributing wrappers.
- Platform coverage depends on plugins and symbol availability for the target OS.
- Sources: [Release](https://github.com/volatilityfoundation/volatility3/releases/tag/v2.28.2) · [README](https://github.com/volatilityfoundation/volatility3/blob/develop/README.md) · [Dependencies](https://github.com/volatilityfoundation/volatility3/blob/develop/pyproject.toml) · [VSL 1.0](https://www.volatilityfoundation.org/license/vsl-v1.0) · [PyPI](https://pypi.org/project/volatility3/)

## Scope and verification
- This is not a security audit, installation record, or compatibility test.
- No upstream source code was copied into this repository.
- No local GPG signature or downloaded-file hash was verified.
- Re-check versions and licensing before adoption.
- Use only owned or explicitly authorized evidence. Preserve originals and work on verified copies.
