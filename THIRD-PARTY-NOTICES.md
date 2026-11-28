# Third-Party Notices — Gurupia AuraSuite

This repository distributes the following Gurupia products:

- **AuraSearch** — licensed under MIT.
- **AuraPowerTools / AuraTools Suite** — licensed under MIT.
- **AuraZip** — dual-licensed under **MIT OR Apache-2.0** (per its Cargo manifest). This repository distributes it under the MIT option.

The project-level license text is in [LICENSE](LICENSE).

## Bundled third-party components

Some release artifacts bundle or dynamically load third-party components. The complete,
per-component list for AuraZip (including 7-Zip / `7z.dll` LGPL-2.1 + unRAR restriction and
`sevenz-rust2` Apache-2.0) is maintained in:

- [AuraZip third-party notices](aurazip/THIRD-PARTY-NOTICES.md)

Key points:

| Component | Used by | License | Notes |
| :--- | :--- | :--- | :--- |
| 7-Zip (`7z.dll`) | AuraZip | GNU LGPL v2.1+ with unRAR restriction | Loaded unmodified as a DLL; source available at <https://www.7-zip.org/> |
| Windows / WebView2 APIs | AuraSearch | Microsoft terms | Provided by the OS, not redistributed |
| Rust crates & JS packages | all products | per-crate licenses | Enumerated in `Cargo.lock` / package manifests of each product |

If you redistribute any artifact, keep the corresponding notice files with it and comply with
each upstream license. For 7-Zip, the unRAR restriction means the RAR decompression code
must not be used to build a RAR-compatible compressor; this repository does not ship one.
