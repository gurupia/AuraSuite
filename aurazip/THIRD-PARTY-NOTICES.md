# AuraZip Third-Party Notices

AuraZip includes or uses the following third-party components.

## 7-Zip (7z.dll)

- **Component:** 7-Zip DLL (`7z.dll`) v26.05 (2026-10-21)
- **Author:** Igor Pavlov
- **License:** GNU LGPL v2.1 or later, with the unRAR restriction
- **Project:** https://www.7-zip.org/
- **Source:** https://www.7-zip.org/download.html
- **License text:** https://www.7-zip.org/license.txt

The unRAR restriction applies to the RAR decompression code:
the code cannot be used to develop a RAR-compatible compressor.
AuraZip uses 7z.dll for reading/extracting/creating archives and does **not**
implement or ship a RAR compressor/editor.

AuraZip dynamically loads the unmodified `7z.dll` distributed with 7-Zip.
For LGPL compliance, the corresponding 7-Zip source is available from the
official project link above.

## AuraZipShell.dll

- **Component:** Explorer context-menu shell extension
- **Project:** Gurupia AuraSearch / AuraZip
- **License:** MIT OR Apache-2.0 (project license)

## AuraZip application

- **Project:** Gurupia AuraSearch / AuraZip
- **License:** MIT OR Apache-2.0

If you redistribute AuraZip, keep this notice with the application and
comply with the 7-Zip license terms.
## sevenz-rust2

- **Component:** Pure-Rust 7z decoder (`sevenz-rust2`) used by AuraZip SFX stubs
- **License:** Apache-2.0
- **Project:** https://github.com/hasenbanck/sevenz-rust

## lz4_flex

- **Component:** Pure-Rust LZ4 frame codec (`lz4_flex`)
- **Copyright:** Copyright (c) 2020 Pascal Seitz
- **License:** MIT
- **Project:** https://github.com/PSeitz/lz4_flex

## zipmania-archive (aura-archive-engine base modules — modified)

- **Component:** Base ZIP/7z COM/EGG/ALZ backend structure inside `crates/aura-archive-engine` (`MIT OR Apache-2.0`)
- **Copyright:** Copyright (c) 2026 Kilho.net
- **License:** MIT OR Apache-2.0
- **Upstream:** https://github.com/newkilho/ZipMania
- **Modification Notice:** Derived base modules were substantially modified and extended by AuraZip / AuraSearch (`AuraZ`, `MultiTar`/`LZ4`, `ASAR`, `sevenzip_rust`, native `.7z` atomic editing/Undo, `ConflictEntry`, and `aura-archive-service`). Full license texts remain in `crates/aura-archive-engine/LICENSE-MIT` and `crates/aura-archive-engine/LICENSE-APACHE`.
