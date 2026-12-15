# Third-Party Notices - Gurupia AuraSuite

> Auto-generated from workspace `Cargo.lock` (`x86_64-pc-windows-msvc`) and `aurasearch/package-lock.json`.
> Regenerate with `scripts/generate_suite_third_party_notices.ps1` whenever dependencies change.

This repository distributes the following Gurupia products:

- **AuraSearch** - licensed under MIT.
- **AuraPowerTools / AuraTools Suite** - AuraPowerTools is licensed under MIT; the 14 Native Tools are dual-licensed under **MIT OR Apache-2.0** in their manifests. This repository distributes the suite under the MIT option.
- **AuraZip** - dual-licensed under **MIT OR Apache-2.0** (per its Cargo manifest). This repository distributes it under the MIT option.
- **AuraCopy** - dual-licensed under **MIT OR Apache-2.0** (per its Cargo manifest). This repository distributes it under the MIT option.
- **AuraConvert** - dual-licensed under **MIT OR Apache-2.0** (per its Cargo manifest). This repository distributes it under the MIT option.

The project-level license text is in [LICENSE](LICENSE).

AuraPowerTools, AuraCopy, AuraConvert and AuraTools Suite release bundles include this notice as `THIRD-PARTY-NOTICES.txt` alongside `LICENSE`. Releases published before this packaging change are legacy and may not contain these files.

## Bundled Third-Party Components

Some release artifacts bundle or dynamically load third-party native components. The detailed per-component notice for AuraSearch, AuraZip and AuraConvert (including 7-Zip / `7z.dll` LGPL-2.1 + unRAR restriction and `sevenz-rust2` Apache-2.0) is maintained at:

- <https://github.com/gurupia/AuraSuite/blob/main/aurazip/THIRD-PARTY-NOTICES.md>

| Component | Used by | License | Notes |
| :--- | :--- | :--- | :--- |
| 7-Zip (`7z.dll`) | AuraSearch, AuraZip, AuraConvert | GNU LGPL v2.1+ with unRAR restriction | Loaded unmodified as a DLL; bundled beside the EXE in portable packages; source available at <https://www.7-zip.org/> |
| Windows / WebView2 APIs | AuraSearch, AuraZip | Microsoft terms | Provided by the OS, not redistributed |
| Slint UI Toolkit | AuraPowerTools / AuraTools Suite | GPL-3.0-only OR Slint Royalty-free 2.0 OR Slint Software 3.0 (distributed under Slint Royalty-free 2.0) | Compiled into the native UI; the About screen displays the AboutSlint attribution widget |

## Dependency License Summary

- **Rust external crates (Windows x64)**: 687
- **Frontend npm packages (AuraSearch)**: 183

| License Expression | Package Count |
| :--- | ---: |
| `MIT OR Apache-2.0` | 316 |
| `MIT` | 293 |
| `Apache-2.0 OR MIT` | 83 |
| `Unicode-3.0` | 27 |
| `Apache-2.0` | 20 |
| `MIT/Apache-2.0` | 18 |
| `ISC` | 16 |
| `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | 13 |
| `BSD-3-Clause` | 12 |
| `Unlicense OR MIT` | 9 |
| `MIT OR Apache-2.0 OR Zlib` | 6 |
| `MPL-2.0` | 5 |

## Rust Crates (687)

<details>
<summary>Expand full Rust crate inventory (687 crates)</summary>

| Crate | Version | License | Repository |
| :--- | :--- | :--- | :--- |
| `accesskit` | `0.24.1` | `MIT OR Apache-2.0` | https://github.com/AccessKit/accesskit |
| `accesskit_consumer` | `0.38.0` | `MIT OR Apache-2.0` | https://github.com/AccessKit/accesskit |
| `accesskit_windows` | `0.34.0` | `MIT OR Apache-2.0` | https://github.com/AccessKit/accesskit |
| `accesskit_winit` | `0.33.2` | `Apache-2.0` | https://github.com/AccessKit/accesskit |
| `adler2` | `2.0.1` | `0BSD OR MIT OR Apache-2.0` | https://github.com/oyvindln/adler2 |
| `aead` | `0.6.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `aes` | `0.9.3` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-ciphers |
| `aes-gcm` | `0.11.1` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/AEADs |
| `ahash` | `0.7.8` | `MIT OR Apache-2.0` | https://github.com/tkaitchuck/ahash |
| `aho-corasick` | `1.1.5` | `Unlicense OR MIT` | https://github.com/BurntSushi/aho-corasick |
| `alloc-no-stdlib` | `3.0.0` | `BSD-3-Clause` | https://github.com/dropbox/rust-alloc-no-stdlib |
| `alloc-stdlib` | `0.3.0` | `BSD-3-Clause` | https://github.com/dropbox/rust-alloc-no-stdlib |
| `allocator-api2` | `0.2.21` | `MIT OR Apache-2.0` | https://github.com/zakarumych/allocator-api2 |
| `annotate-snippets` | `0.12.18` | `MIT OR Apache-2.0` | https://github.com/rust-lang/annotate-snippets-rs |
| `anstyle` | `1.0.14` | `MIT OR Apache-2.0` | https://github.com/rust-cli/anstyle.git |
| `anyhow` | `1.0.104` | `MIT OR Apache-2.0` | https://github.com/dtolnay/anyhow |
| `arboard` | `3.7.0` | `MIT OR Apache-2.0` | https://github.com/1Password/arboard |
| `arc-swap` | `1.9.5` | `MIT OR Apache-2.0` | https://github.com/vorner/arc-swap |
| `argon2` | `0.6.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/password-hashes |
| `arrayref` | `0.3.9` | `BSD-2-Clause` | https://github.com/droundy/arrayref |
| `arrayvec` | `0.7.8` | `MIT OR Apache-2.0` | https://github.com/bluss/arrayvec |
| `ash` | `0.38.0+1.3.281` | `MIT OR Apache-2.0` | https://github.com/ash-rs/ash |
| `async-trait` | `0.1.92` | `MIT OR Apache-2.0` | https://github.com/dtolnay/async-trait |
| `atoi_simd` | `0.18.1` | `MIT OR Apache-2.0` | https://github.com/RoDmitry/atoi_simd |
| `atomic-waker` | `1.1.2` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/atomic-waker |
| `auto-launch` | `0.5.0` | `MIT` | https://github.com/zzzgydi/auto-launch.git |
| `autocfg` | `1.5.1` | `Apache-2.0 OR MIT` | https://github.com/cuviper/autocfg |
| `aws-lc-rs` | `1.19.0` | `ISC AND (Apache-2.0 OR ISC)` | https://github.com/aws/aws-lc-rs |
| `aws-lc-sys` | `0.47.0` | `ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0)` | https://github.com/aws/aws-lc-rs |
| `axum` | `0.7.9` | `MIT` | https://github.com/tokio-rs/axum |
| `axum-core` | `0.4.5` | `MIT` | https://github.com/tokio-rs/axum |
| `axum-server` | `0.7.3` | `MIT` | https://github.com/programatik29/axum-server |
| `base64` | `0.22.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64` | `0.23.1` | `MIT OR Apache-2.0` | https://github.com/marshallpierce/rust-base64 |
| `base64ct` | `1.8.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats |
| `bcdec_rs` | `0.2.0` | `MIT` | https://github.com/ScanMountGoat/image_dds |
| `bincode` | `2.0.1` | `MIT` | https://github.com/bincode-org/bincode |
| `bindgen` | `0.72.1` | `BSD-3-Clause` | https://github.com/rust-lang/rust-bindgen |
| `bit-set` | `0.10.0` | `Apache-2.0 OR MIT` | https://github.com/contain-rs/bit-set |
| `bit-set` | `0.8.0` | `Apache-2.0 OR MIT` | https://github.com/contain-rs/bit-set |
| `bit-vec` | `0.8.0` | `Apache-2.0 OR MIT` | https://github.com/contain-rs/bit-vec |
| `bit-vec` | `0.9.1` | `Apache-2.0 OR MIT` | https://github.com/contain-rs/bit-vec |
| `bitflags` | `1.3.2` | `MIT/Apache-2.0` | https://github.com/bitflags/bitflags |
| `bitflags` | `2.13.2` | `MIT OR Apache-2.0` | https://github.com/bitflags/bitflags |
| `bitstream-io` | `4.10.0` | `MIT/Apache-2.0` | https://github.com/tuffy/bitstream-io |
| `bitvec` | `1.1.1` | `MIT` | https://github.com/bitvecto-rs/bitvec |
| `blake2` | `0.11.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `blake3` | `1.8.7` | `CC0-1.0 OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception` | https://github.com/BLAKE3-team/BLAKE3 |
| `block-buffer` | `0.10.4` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `block-buffer` | `0.12.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `block-padding` | `0.4.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `borsh` | `1.8.1` | `MIT OR Apache-2.0` | https://github.com/near/borsh-rs |
| `brotli` | `9.0.0` | `BSD-3-Clause AND MIT` | https://github.com/dropbox/rust-brotli |
| `brotli-decompressor` | `6.0.1` | `BSD-3-Clause/MIT` | https://github.com/dropbox/rust-brotli-decompressor |
| `bs58` | `0.5.1` | `MIT/Apache-2.0` | https://github.com/Nullus157/bs58-rs |
| `bumpalo` | `3.20.3` | `MIT OR Apache-2.0` | https://github.com/fitzgen/bumpalo |
| `by_address` | `1.2.1` | `MIT OR Apache-2.0` | https://github.com/mbrubeck/by_address |
| `bytecheck` | `0.6.12` | `MIT` | https://github.com/djkoloski/bytecheck |
| `bytecheck_derive` | `0.6.12` | `MIT` | https://github.com/djkoloski/bytecheck |
| `bytemuck` | `1.25.2` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/bytemuck |
| `bytemuck_derive` | `1.12.1` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/bytemuck |
| `byteorder` | `1.5.0` | `Unlicense OR MIT` | https://github.com/BurntSushi/byteorder |
| `byteorder-lite` | `0.1.0` | `Unlicense OR MIT` | https://github.com/image-rs/byteorder-lite |
| `bytes` | `1.12.1` | `MIT` | https://github.com/tokio-rs/bytes |
| `bzip2` | `0.6.1` | `MIT OR Apache-2.0` | https://github.com/trifectatechfoundation/bzip2-rs |
| `calamine` | `0.39.0` | `MIT` | https://github.com/tafia/calamine |
| `camino` | `1.2.6` | `MIT OR Apache-2.0` | https://github.com/camino-rs/camino |
| `cargo_metadata` | `0.19.2` | `MIT` | https://github.com/oli-obk/cargo_metadata |
| `cargo_toml` | `1.0.1` | `Apache-2.0 OR MIT` | https://gitlab.com/lib.rs/cargo_toml |
| `cargo-platform` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cargo |
| `cbc` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-modes |
| `cc` | `1.5.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cc-rs |
| `cexpr` | `0.6.0` | `Apache-2.0/MIT` | https://github.com/jethrogb/rust-cexpr |
| `cfb` | `0.14.0` | `MIT` | https://github.com/mdsteele/rust-cfb |
| `cfb` | `0.16.0` | `MIT` | https://github.com/mdsteele/rust-cfb |
| `cfg_aliases` | `0.2.2` | `MIT` | https://github.com/katharostech/cfg_aliases |
| `cfg-if` | `1.0.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cfg-if |
| `chacha20` | `0.10.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/stream-ciphers |
| `chacha20poly1305` | `0.11.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/AEADs |
| `chrono` | `0.4.45` | `MIT OR Apache-2.0` | https://github.com/chronotope/chrono |
| `cipher` | `0.5.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `clang-sys` | `1.9.1` | `Apache-2.0` | https://github.com/KyleMayes/clang-sys |
| `clipboard-win` | `5.4.3` | `BSL-1.0` | https://github.com/DoumanAsh/clipboard-win |
| `clru` | `0.6.3` | `MIT` | https://github.com/marmeladema/clru-rs |
| `cmake` | `0.1.58` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cmake-rs |
| `cmov` | `0.5.4` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `codepage` | `0.1.3` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/codepage |
| `codespan-reporting` | `0.13.1` | `Apache-2.0` | https://github.com/brendanzab/codespan |
| `color_quant` | `1.1.0` | `MIT` | https://github.com/image-rs/color_quant.git |
| `const-field-offset` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/slint-ui/slint |
| `const-field-offset-macro` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/slint-ui/slint |
| `const-oid` | `0.10.1` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats |
| `constant_time_eq` | `0.4.2` | `CC0-1.0 OR MIT-0 OR Apache-2.0` | https://github.com/cesarb/constant_time_eq |
| `constant_time_eq` | `0.6.2` | `CC0-1.0 OR MIT-0 OR Apache-2.0` | https://codeberg.org/cesarb/constant_time_eq |
| `convert_case` | `0.10.0` | `MIT` | https://github.com/rutrum/convert-case |
| `cookie` | `0.18.3` | `MIT OR Apache-2.0` | https://github.com/SergioBenitez/cookie-rs |
| `core_detect` | `1.0.0` | `MIT/Apache-2.0` | https://github.com/thomcc/core_detect |
| `countme` | `3.0.1` | `MIT OR Apache-2.0` | https://github.com/matklad/countme |
| `cpubits` | `0.1.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `cpufeatures` | `0.2.17` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `cpufeatures` | `0.3.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `crc32fast` | `1.5.2` | `MIT OR Apache-2.0` | https://github.com/srijs/rust-crc32fast |
| `critical-section` | `1.2.0` | `MIT OR Apache-2.0` | https://github.com/rust-embedded/critical-section |
| `crossbeam` | `0.8.5` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-channel` | `0.5.17` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-deque` | `0.8.8` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-epoch` | `0.9.21` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-queue` | `0.3.14` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crossbeam-utils` | `0.8.23` | `MIT OR Apache-2.0` | https://github.com/crossbeam-rs/crossbeam |
| `crypto-common` | `0.1.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `crypto-common` | `0.2.2` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `cssparser` | `0.37.0` | `MPL-2.0` | https://github.com/servo/rust-cssparser |
| `cssparser-macros` | `0.7.1` | `MPL-2.0` | https://github.com/servo/rust-cssparser |
| `ctor` | `1.0.13` | `Apache-2.0 OR MIT` | https://github.com/mmastrac/linktime |
| `ctr` | `0.10.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/block-modes |
| `ctutils` | `0.4.8` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `cursor-icon` | `1.2.0` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/rust-windowing/cursor-icon |
| `darling` | `0.24.1` | `MIT` | https://github.com/TedDriggs/darling |
| `darling_core` | `0.24.1` | `MIT` | https://github.com/TedDriggs/darling |
| `darling_macro` | `0.24.1` | `MIT` | https://github.com/TedDriggs/darling |
| `data-url` | `0.3.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `ddsfile` | `0.5.2` | `MIT` | https://github.com/SiegeEngine/ddsfile |
| `debug_unsafe` | `0.1.4` | `MIT OR Apache-2.0` | https://github.com/RoDmitry/debug_unsafe |
| `deflate64` | `0.1.12` | `MIT` | https://github.com/anatawa12/deflate64-rs |
| `defmt` | `1.1.1` | `MIT OR Apache-2.0` | https://github.com/knurling-rs/defmt |
| `defmt-macros` | `1.1.1` | `MIT OR Apache-2.0` | https://github.com/knurling-rs/defmt |
| `defmt-parser` | `1.0.0` | `MIT OR Apache-2.0` | https://github.com/knurling-rs/defmt |
| `deranged` | `0.5.8` | `MIT OR Apache-2.0` | https://github.com/jhpratt/deranged |
| `derive_more` | `2.1.1` | `MIT` | https://github.com/JelteF/derive_more |
| `derive_more-impl` | `2.1.1` | `MIT` | https://github.com/JelteF/derive_more |
| `digest` | `0.10.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `digest` | `0.11.3` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `dirs` | `7.0.0` | `MIT OR Apache-2.0` | https://codeberg.org/dirs/dirs-rs |
| `dirs-sys` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/dirs-dev/dirs-sys-rs |
| `displaydoc` | `0.2.7` | `MIT OR Apache-2.0` | https://github.com/yaahc/displaydoc |
| `document-features` | `0.2.12` | `MIT OR Apache-2.0` | https://github.com/slint-ui/document-features |
| `dom_query` | `0.28.0` | `MIT` | https://github.com/niklak/dom_query |
| `dpi` | `0.1.2` | `Apache-2.0 AND MIT` | https://github.com/rust-windowing/winit |
| `drag` | `2.1.1` | `Apache-2.0 OR MIT` | - |
| `dtoa` | `1.0.11` | `MIT OR Apache-2.0` | https://github.com/dtolnay/dtoa |
| `dtoa-short` | `0.3.5` | `MPL-2.0` | https://github.com/upsuper/dtoa-short |
| `dunce` | `1.0.5` | `CC0-1.0 OR MIT-0 OR Apache-2.0` | https://gitlab.com/kornelski/dunce |
| `dyn-clone` | `1.0.20` | `MIT OR Apache-2.0` | https://github.com/dtolnay/dyn-clone |
| `either` | `1.18.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/either |
| `embed-resource` | `2.5.2` | `MIT` | https://github.com/nabijaczleweli/rust-embed-resource |
| `embed-resource` | `3.0.11` | `MIT` | https://github.com/nabijaczleweli/rust-embed-resource |
| `encoding_rs` | `0.8.44` | `(Apache-2.0 OR MIT) AND BSD-3-Clause` | https://github.com/hsivonen/encoding_rs |
| `enum-primitive-derive` | `0.2.2` | `MIT` | https://gitlab.com/cardoe/enum-primitive-derive.git |
| `equivalent` | `1.0.2` | `Apache-2.0 OR MIT` | https://github.com/indexmap-rs/equivalent |
| `erased-serde` | `0.4.10` | `MIT OR Apache-2.0` | https://github.com/dtolnay/erased-serde |
| `error-code` | `3.4.0` | `BSL-1.0` | https://github.com/DoumanAsh/error-code |
| `euclid` | `0.22.14` | `MIT OR Apache-2.0` | https://github.com/servo/euclid |
| `fast-float2` | `0.2.4` | `MIT OR Apache-2.0` | https://github.com/Alexhuszagh/fast-float-rust |
| `fastrand` | `2.5.0` | `Apache-2.0 OR MIT` | https://github.com/smol-rs/fastrand |
| `fax` | `0.2.7` | `MIT` | https://github.com/pdf-rs/fax |
| `fdeflate` | `0.3.7` | `MIT OR Apache-2.0` | https://github.com/image-rs/fdeflate |
| `femtovg` | `0.27.0` | `MIT OR Apache-2.0` | https://github.com/femtovg/femtovg |
| `field-offset` | `0.3.6` | `MIT OR Apache-2.0` | https://github.com/Diggsey/rust-field-offset |
| `filetime` | `0.2.29` | `MIT/Apache-2.0` | https://github.com/alexcrichton/filetime |
| `find-msvc-tools` | `0.1.14` | `MIT OR Apache-2.0` | https://github.com/rust-lang/cc-rs |
| `fixed_decimal` | `0.7.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `flate2` | `1.1.10` | `MIT OR Apache-2.0` | https://github.com/rust-lang/flate2-rs |
| `float-cmp` | `0.9.0` | `MIT` | https://github.com/mikedilger/float-cmp |
| `fnv` | `1.0.7` | `Apache-2.0 / MIT` | https://github.com/servo/rust-fnv |
| `foldhash` | `0.2.0` | `Zlib` | https://github.com/orlp/foldhash |
| `font-types` | `0.12.7` | `MIT OR Apache-2.0` | https://github.com/googlefonts/fontations |
| `fontdb` | `0.24.0` | `MIT` | https://github.com/RazrFalcon/fontdb |
| `fontique` | `0.11.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/parley |
| `form_urlencoded` | `1.2.3` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `fs_extra` | `1.3.0` | `MIT` | https://github.com/webdesus/fs_extra |
| `fs-err` | `3.3.2` | `MIT OR Apache-2.0` | https://github.com/andrewhickman/fs-err |
| `funty` | `2.0.0` | `MIT` | https://github.com/myrrlyn/funty |
| `futures-channel` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-core` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-io` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-macro` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-sink` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-task` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `futures-util` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/futures-rs |
| `generic-array` | `0.14.7` | `MIT` | https://github.com/fizyk20/generic-array.git |
| `getrandom` | `0.2.17` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `getrandom` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `getrandom` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/rust-random/getrandom |
| `ghash` | `0.6.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/universal-hashes |
| `gif` | `0.14.2` | `MIT OR Apache-2.0` | https://github.com/image-rs/image-gif |
| `gl_generator` | `0.14.0` | `Apache-2.0` | https://github.com/brendanzab/gl-rs/ |
| `glob` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/rust-lang/glob |
| `global-hotkey` | `0.8.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/global-hotkey |
| `glow` | `0.18.0` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/grovesNL/glow |
| `glutin` | `0.32.3` | `Apache-2.0` | https://github.com/rust-windowing/glutin |
| `glutin_egl_sys` | `0.7.1` | `Apache-2.0` | https://github.com/rust-windowing/glutin |
| `glutin_wgl_sys` | `0.6.1` | `Apache-2.0` | https://github.com/rust-windowing/glutin |
| `glutin-winit` | `0.5.0` | `MIT` | https://github.com/rust-windowing/glutin |
| `gpu-allocator` | `0.28.0` | `MIT OR Apache-2.0` | https://github.com/Traverse-Research/gpu-allocator |
| `grid` | `1.0.1` | `MIT` | https://github.com/becheran/grid |
| `h2` | `0.4.20` | `MIT` | https://github.com/hyperium/h2 |
| `half` | `2.7.1` | `MIT OR Apache-2.0` | https://github.com/VoidStarKat/half-rs |
| `harfrust` | `0.12.0` | `MIT` | https://github.com/harfbuzz/harfrust |
| `hashbrown` | `0.12.3` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.14.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.16.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `hashbrown` | `0.17.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/hashbrown |
| `heck` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/withoutboats/heck |
| `hex` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/KokaKiwi/rust-hex |
| `hmac` | `0.13.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/MACs |
| `html5ever` | `0.39.0` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `htmlparser` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/jdrouet/htmlparser.git |
| `http` | `1.5.0` | `MIT OR Apache-2.0` | https://github.com/hyperium/http |
| `http-body` | `1.1.0` | `MIT` | https://github.com/hyperium/http-body |
| `http-body-util` | `0.1.5` | `MIT` | https://github.com/hyperium/http-body |
| `http-range` | `0.1.5` | `MIT` | https://github.com/bancek/rust-http-range.git |
| `httparse` | `1.10.1` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/httparse |
| `httpdate` | `1.0.3` | `MIT OR Apache-2.0` | https://github.com/pyfisch/httpdate |
| `hybrid-array` | `0.4.15` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hybrid-array |
| `hyper` | `1.11.1` | `MIT` | https://github.com/hyperium/hyper |
| `hyper-rustls` | `0.27.10` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/hyper-rustls |
| `hyper-util` | `0.1.21` | `MIT` | https://github.com/hyperium/hyper-util |
| `i-slint-backend-selector` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-backend-testing` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-backend-winit` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-common` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-compiler` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-core` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-core-macros` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-renderer-femtovg` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-renderer-skia` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `i-slint-renderer-software` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `ico` | `0.5.0` | `MIT` | https://github.com/mdsteele/rust-ico |
| `icu_collections` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_decimal` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_decimal_data` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_locale_core` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_locale_fallback` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_locale_fallback_data` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_normalizer` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_normalizer_data` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_plurals` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_plurals_data` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_properties` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_properties_data` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_provider` | `2.3.1` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_segmenter` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `icu_segmenter_data` | `2.3.0` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `ident_case` | `1.0.1` | `MIT/Apache-2.0` | https://github.com/TedDriggs/ident_case |
| `idna` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url/ |
| `idna_adapter` | `1.2.2` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/idna_adapter |
| `image` | `0.25.10` | `MIT OR Apache-2.0` | https://github.com/image-rs/image |
| `image_dds` | `0.7.2` | `MIT` | https://github.com/ScanMountGoat/image_dds |
| `image-webp` | `0.2.4` | `MIT OR Apache-2.0` | https://github.com/image-rs/image-webp |
| `imagesize` | `0.15.0` | `MIT` | https://github.com/Roughsketch/imagesize |
| `imgref` | `1.12.3` | `CC0-1.0 OR Apache-2.0` | https://github.com/kornelski/imgref |
| `indexmap` | `1.9.3` | `Apache-2.0 OR MIT` | https://github.com/bluss/indexmap |
| `indexmap` | `2.14.2` | `Apache-2.0 OR MIT` | https://github.com/indexmap-rs/indexmap |
| `infer` | `0.22.0` | `MIT` | https://github.com/bojand/infer |
| `inout` | `0.2.5` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/utils |
| `instant` | `0.1.13` | `BSD-3-Clause` | https://github.com/sebcrozet/instant |
| `intel_tex_2` | `0.4.0` | `MIT/Apache-2.0` | https://github.com/Traverse-Research/intel-tex-rs-2 |
| `ipnet` | `2.12.2` | `MIT OR Apache-2.0` | https://github.com/krisprice/ipnet |
| `ispc_rt` | `2.0.4` | `MIT` | https://github.com/Twinklebear/ispc-rs |
| `itertools` | `0.13.0` | `MIT OR Apache-2.0` | https://github.com/rust-itertools/itertools |
| `itertools` | `0.15.0` | `MIT OR Apache-2.0` | https://github.com/rust-itertools/itertools |
| `itoa` | `1.0.18` | `MIT OR Apache-2.0` | https://github.com/dtolnay/itoa |
| `jiff` | `0.2.37` | `Unlicense OR MIT` | https://github.com/BurntSushi/jiff |
| `jiff-core` | `0.1.1` | `Unlicense OR MIT` | https://github.com/BurntSushi/jiff |
| `jiff-tzdb` | `0.1.8` | `Unlicense OR MIT` | https://github.com/BurntSushi/jiff |
| `jiff-tzdb-platform` | `0.1.3` | `Unlicense OR MIT` | https://github.com/BurntSushi/jiff |
| `jobserver` | `0.1.35` | `MIT OR Apache-2.0` | https://github.com/rust-lang/jobserver-rs |
| `json-patch` | `4.2.0` | `MIT/Apache-2.0` | https://github.com/idubrov/json-patch |
| `jsonptr` | `0.7.1` | `MIT OR Apache-2.0` | https://github.com/chanced/jsonptr |
| `jwalk` | `0.8.1` | `MIT` | https://github.com/byron/jwalk |
| `kamadak-exif` | `0.5.5` | `BSD-2-Clause` | https://github.com/kamadak/exif-rs |
| `keyboard-types` | `0.7.0` | `MIT OR Apache-2.0` | https://github.com/pyfisch/keyboard-types |
| `keyboard-types` | `0.8.3` | `MIT OR Apache-2.0` | https://github.com/rust-windowing/keyboard-types |
| `khronos_api` | `3.1.0` | `Apache-2.0` | https://github.com/brendanzab/gl-rs/ |
| `kurbo` | `0.13.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/kurbo |
| `lazy_static` | `1.5.0` | `MIT OR Apache-2.0` | https://github.com/rust-lang-nursery/lazy-static.rs |
| `libbz2-rs-sys` | `0.2.5` | `bzip2-1.0.6` | https://github.com/trifectatechfoundation/libbzip2-rs |
| `libc` | `0.2.189` | `MIT OR Apache-2.0` | https://github.com/rust-lang/libc |
| `libloading` | `0.8.9` | `ISC` | https://github.com/nagisa/rust_libloading/ |
| `libm` | `0.2.16` | `MIT` | https://github.com/rust-lang/compiler-builtins |
| `libmimalloc-sys` | `0.1.49` | `MIT` | https://github.com/purpleprotocol/mimalloc_rust/tree/master/libmimalloc-sys |
| `linebender_resource_handle` | `0.1.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/raw_resource_handle |
| `litemap` | `0.8.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `litrs` | `1.0.1` | `MIT OR Apache-2.0` | https://github.com/LukasKalbertodt/litrs |
| `lock_api` | `0.4.14` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `log` | `0.4.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/log |
| `lru` | `0.7.8` | `MIT` | https://github.com/jeromefroe/lru-rs.git |
| `lru-slab` | `0.1.3` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/Ralith/lru-slab |
| `lyon_algorithms` | `1.0.22` | `MIT OR Apache-2.0` | https://github.com/nical/lyon |
| `lyon_extra` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/nical/lyon |
| `lyon_geom` | `1.0.20` | `MIT OR Apache-2.0` | https://github.com/nical/lyon |
| `lyon_path` | `1.0.19` | `MIT OR Apache-2.0` | https://github.com/nical/lyon |
| `lz4_flex` | `0.14.2` | `MIT` | https://github.com/pseitz/lz4_flex |
| `lzma-rust2` | `0.23.0` | `Apache-2.0` | https://github.com/hasenbanck/lzma-rust2/ |
| `lzma-rust2` | `0.25.0` | `Apache-2.0` | https://github.com/hasenbanck/lzma-rust2/ |
| `lzma-sys` | `0.1.20` | `MIT/Apache-2.0` | https://github.com/alexcrichton/xz2-rs |
| `markup5ever` | `0.39.0` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `matchers` | `0.2.0` | `MIT` | https://github.com/hawkw/matchers |
| `matchit` | `0.7.3` | `MIT AND BSD-3-Clause` | https://github.com/ibraheemdev/matchit |
| `md-5` | `0.10.6` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `memchr` | `2.8.3` | `Unlicense OR MIT` | https://github.com/BurntSushi/memchr |
| `memmap2` | `0.9.12` | `MIT OR Apache-2.0` | https://github.com/RazrFalcon/memmap2-rs |
| `memoffset` | `0.9.1` | `MIT` | https://github.com/Gilnaa/memoffset |
| `mimalloc` | `0.1.52` | `MIT` | https://github.com/purpleprotocol/mimalloc_rust |
| `mime` | `0.3.17` | `MIT OR Apache-2.0` | https://github.com/hyperium/mime |
| `minimal-lexical` | `0.2.1` | `MIT/Apache-2.0` | https://github.com/Alexhuszagh/minimal-lexical |
| `miniz_oxide` | `0.8.9` | `MIT OR Zlib OR Apache-2.0` | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| `miniz_oxide` | `0.9.1` | `MIT OR Zlib OR Apache-2.0` | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| `mio` | `1.2.3` | `MIT` | https://github.com/tokio-rs/mio |
| `moxcms` | `0.8.1` | `BSD-3-Clause OR Apache-2.0` | https://github.com/awxkee/moxcms.git |
| `muda` | `0.19.3` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/muda |
| `muda` | `0.20.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/muda |
| `multiversion_no_op` | `1.0.0` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/multiversion_no_op |
| `mutate_once` | `0.1.2` | `BSD-2-Clause` | https://github.com/kamadak/mutate_once-rs |
| `naga` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `naga-types` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `natord` | `1.0.9` | `MIT` | https://github.com/lifthrasiir/rust-natord |
| `new_debug_unreachable` | `1.0.6` | `MIT` | https://github.com/mbrubeck/rust-debug-unreachable |
| `no_std_io2` | `0.9.4` | `Apache-2.0 OR MIT` | https://github.com/wcampbell0x2a/no-std-io2 |
| `nom` | `7.1.3` | `MIT` | https://github.com/Geal/nom |
| `nu-ansi-term` | `0.50.3` | `MIT` | https://github.com/nushell/nu-ansi-term |
| `num_cpus` | `1.17.0` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/num_cpus |
| `num_enum` | `0.7.6` | `BSD-3-Clause OR MIT OR Apache-2.0` | https://github.com/illicitonion/num_enum |
| `num_enum_derive` | `0.7.6` | `BSD-3-Clause OR MIT OR Apache-2.0` | https://github.com/illicitonion/num_enum |
| `num-conv` | `0.2.2` | `MIT OR Apache-2.0` | https://github.com/jhpratt/num-conv |
| `num-traits` | `0.2.19` | `MIT OR Apache-2.0` | https://github.com/rust-num/num-traits |
| `once_cell` | `1.21.4` | `MIT OR Apache-2.0` | https://github.com/matklad/once_cell |
| `open` | `5.4.4` | `MIT` | https://github.com/Byron/open-rs |
| `option-ext` | `0.2.0` | `MPL-2.0` | https://github.com/soc/option-ext.git |
| `ordered-float` | `5.5.1` | `MIT` | https://github.com/reem/rust-ordered-float |
| `parking_lot` | `0.11.2` | `Apache-2.0/MIT` | https://github.com/Amanieu/parking_lot |
| `parking_lot` | `0.12.5` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `parking_lot_core` | `0.8.6` | `Apache-2.0/MIT` | https://github.com/Amanieu/parking_lot |
| `parking_lot_core` | `0.9.12` | `MIT OR Apache-2.0` | https://github.com/Amanieu/parking_lot |
| `parlance` | `0.1.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/parley |
| `parley` | `0.11.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/parley |
| `parley_data` | `0.11.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/parley |
| `password-hash` | `0.6.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `pbkdf2` | `0.13.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/password-hashes |
| `pem` | `3.0.6` | `MIT` | https://github.com/jcreekmore/pem-rs.git |
| `percent-encoding` | `2.3.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url/ |
| `phc` | `0.6.1` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/formats |
| `phf` | `0.13.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_codegen` | `0.13.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_generator` | `0.13.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_macros` | `0.13.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `phf_shared` | `0.13.1` | `MIT` | https://github.com/rust-phf/rust-phf |
| `pico-args` | `0.5.0` | `MIT` | https://github.com/RazrFalcon/pico-args |
| `pin-project` | `1.1.13` | `Apache-2.0 OR MIT` | https://github.com/taiki-e/pin-project |
| `pin-project-internal` | `1.1.13` | `Apache-2.0 OR MIT` | https://github.com/taiki-e/pin-project |
| `pin-project-lite` | `0.2.17` | `Apache-2.0 OR MIT` | https://github.com/taiki-e/pin-project-lite |
| `pin-utils` | `0.1.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/pin-utils |
| `pin-weak` | `1.1.0` | `MIT` | https://github.com/sixtyfpsui/pin-weak |
| `pkg-config` | `0.3.34` | `MIT OR Apache-2.0` | https://github.com/rust-lang/pkg-config-rs |
| `plist` | `1.10.1` | `MIT` | https://github.com/ebarnard/rust-plist/ |
| `png` | `0.17.16` | `MIT OR Apache-2.0` | https://github.com/image-rs/image-png |
| `png` | `0.18.1` | `MIT OR Apache-2.0` | https://github.com/image-rs/image-png |
| `poly1305` | `0.9.1` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/universal-hashes |
| `polycool` | `0.4.0` | `MIT OR Apache-2.0` | https://github.com/linebender/kurbo |
| `polyval` | `0.7.3` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/universal-hashes |
| `portable-atomic` | `1.15.0` | `Apache-2.0 OR MIT` | https://github.com/taiki-e/portable-atomic |
| `potential_utf` | `0.1.6` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `powerfmt` | `0.2.0` | `MIT OR Apache-2.0` | https://github.com/jhpratt/powerfmt |
| `ppmd-rust` | `1.5.2` | `CC0-1.0 OR MIT-0` | https://github.com/hasenbanck/ppmd-rust |
| `precomputed-hash` | `0.1.1` | `MIT` | https://github.com/emilio/precomputed-hash |
| `presser` | `0.3.1` | `MIT OR Apache-2.0` | https://github.com/EmbarkStudios/presser |
| `prettyplease` | `0.2.37` | `MIT OR Apache-2.0` | https://github.com/dtolnay/prettyplease |
| `proc-macro-crate` | `3.5.0` | `MIT OR Apache-2.0` | https://github.com/bkchr/proc-macro-crate |
| `proc-macro2` | `1.0.107` | `MIT OR Apache-2.0` | https://github.com/dtolnay/proc-macro2 |
| `profiling` | `1.0.18` | `MIT OR Apache-2.0` | https://github.com/aclysma/profiling |
| `ptr_meta` | `0.1.4` | `MIT` | https://github.com/djkoloski/ptr_meta |
| `ptr_meta_derive` | `0.1.4` | `MIT` | https://github.com/djkoloski/ptr_meta |
| `pulldown-cmark` | `0.13.6` | `MIT` | https://github.com/raphlinus/pulldown-cmark |
| `pxfm` | `0.1.30` | `BSD-3-Clause OR Apache-2.0` | https://github.com/awxkee/pxfm |
| `qrcode` | `0.14.1` | `MIT OR Apache-2.0` | https://github.com/kennytm/qrcode-rust |
| `quick-error` | `2.0.1` | `MIT/Apache-2.0` | http://github.com/tailhook/quick-error |
| `quick-xml` | `0.42.0` | `MIT` | https://github.com/tafia/quick-xml |
| `quinn` | `0.11.12` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quinn-proto` | `0.11.19` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quinn-udp` | `0.5.16` | `MIT OR Apache-2.0` | https://github.com/quinn-rs/quinn |
| `quote` | `1.0.47` | `MIT OR Apache-2.0` | https://github.com/dtolnay/quote |
| `radium` | `0.7.0` | `MIT` | https://github.com/bitvecto-rs/radium |
| `rand` | `0.10.3` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand |
| `rand_core` | `0.10.1` | `MIT OR Apache-2.0` | https://github.com/rust-random/rand_core |
| `rand_pcg` | `0.10.2` | `MIT OR Apache-2.0` | https://github.com/rust-random/rngs |
| `range-alloc` | `0.1.5` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/range-alloc |
| `raw-window-handle` | `0.6.2` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/rust-windowing/raw-window-handle |
| `rawzip` | `0.5.3` | `MIT` | https://github.com/nickbabcock/rawzip |
| `rayon` | `1.12.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/rayon |
| `rayon-core` | `1.13.0` | `MIT OR Apache-2.0` | https://github.com/rayon-rs/rayon |
| `rcgen` | `0.13.2` | `MIT OR Apache-2.0` | https://github.com/rustls/rcgen |
| `read-fonts` | `0.41.0` | `MIT OR Apache-2.0` | https://github.com/googlefonts/fontations |
| `reed-solomon-erasure` | `6.0.0` | `MIT` | https://github.com/darrenldl/reed-solomon-erasure |
| `ref-cast` | `1.0.27` | `MIT OR Apache-2.0` | https://github.com/dtolnay/ref-cast |
| `ref-cast-impl` | `1.0.27` | `MIT OR Apache-2.0` | https://github.com/dtolnay/ref-cast |
| `regex` | `1.13.1` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `regex-automata` | `0.4.18` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `regex-syntax` | `0.8.11` | `MIT OR Apache-2.0` | https://github.com/rust-lang/regex |
| `rend` | `0.4.2` | `MIT` | https://github.com/djkoloski/rend |
| `renderdoc-sys` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/ebkalderon/renderdoc-rs |
| `reqwest` | `0.12.28` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/reqwest |
| `resvg` | `0.48.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/resvg |
| `rfd` | `0.16.0` | `MIT` | https://github.com/PolyMeilex/rfd |
| `rgb` | `0.8.53` | `MIT` | https://github.com/kornelski/rust-rgb |
| `ring` | `0.17.14` | `Apache-2.0 AND ISC` | https://github.com/briansmith/ring |
| `rkyv` | `0.7.46` | `MIT` | https://github.com/rkyv/rkyv |
| `rkyv_derive` | `0.7.46` | `MIT` | https://github.com/rkyv/rkyv |
| `rowan` | `0.17.0` | `MIT OR Apache-2.0` | https://github.com/rust-analyzer/rowan |
| `roxmltree` | `0.21.2` | `MIT OR Apache-2.0` | https://github.com/RazrFalcon/roxmltree |
| `rspolib` | `0.1.2` | `MIT` | https://github.com/mondeja/rspolib |
| `rustc_version` | `0.4.1` | `MIT OR Apache-2.0` | https://github.com/djc/rustc-version-rs |
| `rustc-hash` | `1.1.0` | `Apache-2.0/MIT` | https://github.com/rust-lang-nursery/rustc-hash |
| `rustc-hash` | `2.1.3` | `Apache-2.0 OR MIT` | https://github.com/rust-lang/rustc-hash |
| `rustls` | `0.23.46` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/rustls |
| `rustls-pemfile` | `2.2.0` | `Apache-2.0 OR ISC OR MIT` | https://github.com/rustls/pemfile |
| `rustls-pki-types` | `1.13.2` | `MIT OR Apache-2.0` | https://github.com/rustls/pki-types |
| `rustls-webpki` | `0.103.17` | `ISC` | https://github.com/rustls/webpki |
| `rustversion` | `1.0.23` | `MIT OR Apache-2.0` | https://github.com/dtolnay/rustversion |
| `ryu` | `1.0.23` | `Apache-2.0 OR BSL-1.0` | https://github.com/dtolnay/ryu |
| `same-file` | `1.0.6` | `Unlicense/MIT` | https://github.com/BurntSushi/same-file |
| `schemars` | `0.8.22` | `MIT` | https://github.com/GREsau/schemars |
| `schemars` | `0.9.0` | `MIT` | https://github.com/GREsau/schemars |
| `schemars` | `1.2.2` | `MIT` | https://github.com/GREsau/schemars |
| `schemars_derive` | `0.8.22` | `MIT` | https://github.com/GREsau/schemars |
| `scoped-tls-hkt` | `0.1.5` | `MIT/Apache-2.0` | https://github.com/Diggsey/scoped-tls-hkt |
| `scopeguard` | `1.2.0` | `MIT OR Apache-2.0` | https://github.com/bluss/scopeguard |
| `seahash` | `4.1.0` | `MIT` | https://gitlab.redox-os.org/redox-os/seahash |
| `selectors` | `0.38.0` | `MPL-2.0` | https://github.com/servo/stylo |
| `semver` | `1.0.28` | `MIT OR Apache-2.0` | https://github.com/dtolnay/semver |
| `serde` | `1.0.229` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_core` | `1.0.229` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_derive` | `1.0.229` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_derive_internals` | `0.29.1` | `MIT OR Apache-2.0` | https://github.com/serde-rs/serde |
| `serde_json` | `1.0.157` | `MIT OR Apache-2.0` | https://github.com/serde-rs/json |
| `serde_path_to_error` | `0.1.20` | `MIT OR Apache-2.0` | https://github.com/dtolnay/path-to-error |
| `serde_repr` | `0.1.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/serde-repr |
| `serde_spanned` | `0.6.9` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `serde_spanned` | `1.1.1` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `serde_urlencoded` | `0.7.1` | `MIT/Apache-2.0` | https://github.com/nox/serde_urlencoded |
| `serde_with` | `3.24.0` | `MIT OR Apache-2.0` | https://github.com/jonasbb/serde_with/ |
| `serde_with_macros` | `3.24.0` | `MIT OR Apache-2.0` | https://github.com/jonasbb/serde_with/ |
| `serde-untagged` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/dtolnay/serde-untagged |
| `serialize-to-javascript` | `0.1.2` | `MIT OR Apache-2.0` | https://github.com/chippers/serialize-to-javascript |
| `serialize-to-javascript-impl` | `0.1.2` | `MIT OR Apache-2.0` | https://github.com/chippers/serialize-to-javascript |
| `servo_arc` | `0.4.3` | `MIT OR Apache-2.0` | https://github.com/servo/stylo |
| `sevenz-rust2` | `0.24.2` | `Apache-2.0` | https://github.com/hasenbanck/sevenz-rust |
| `sha1` | `0.10.7` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sha1` | `0.11.0` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sha2` | `0.10.9` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sha2` | `0.11.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/hashes |
| `sharded-slab` | `0.1.7` | `MIT` | https://github.com/hawkw/sharded-slab |
| `shlex` | `1.3.0` | `MIT OR Apache-2.0` | https://github.com/comex/rust-shlex |
| `shlex` | `2.0.1` | `MIT OR Apache-2.0` | https://github.com/comex/rust-shlex |
| `simd-adler32` | `0.3.10` | `MIT` | https://github.com/mcountryman/simd-adler32 |
| `simdutf8` | `0.1.5` | `MIT OR Apache-2.0` | https://github.com/rusticstuff/simdutf8 |
| `simplecss` | `0.2.2` | `Apache-2.0 OR MIT` | https://github.com/linebender/simplecss |
| `siphasher` | `1.0.4` | `MIT OR Apache-2.0` | https://github.com/jedisct1/rust-siphash |
| `skia-bindings` | `0.153.3` | `MIT` | https://github.com/rust-skia/rust-skia |
| `skia-safe` | `0.153.3` | `MIT` | https://github.com/rust-skia/rust-skia |
| `skrifa` | `0.44.0` | `MIT OR Apache-2.0` | https://github.com/googlefonts/fontations |
| `slab` | `0.4.12` | `MIT` | https://github.com/tokio-rs/slab |
| `slint` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `slint-build` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `slint-macros` | `1.18.1` | `GPL-3.0-only OR LicenseRef-Slint-Royalty-free-2.0 OR LicenseRef-Slint-Software-3.0` | https://github.com/slint-ui/slint |
| `slotmap` | `1.1.1` | `Zlib` | https://github.com/orlp/slotmap |
| `smallvec` | `1.16.2` | `MIT OR Apache-2.0` | https://github.com/servo/rust-smallvec |
| `smol_str` | `0.2.2` | `MIT OR Apache-2.0` | https://github.com/rust-analyzer/smol_str |
| `smol_str` | `0.3.7` | `MIT OR Apache-2.0` | https://github.com/rust-lang/rust-analyzer/tree/master/lib/smol_str |
| `snafu` | `0.8.9` | `MIT OR Apache-2.0` | https://github.com/shepmaster/snafu |
| `snafu-derive` | `0.8.9` | `MIT OR Apache-2.0` | https://github.com/shepmaster/snafu |
| `socket2` | `0.6.5` | `MIT OR Apache-2.0` | https://github.com/rust-lang/socket2 |
| `softbuffer` | `0.4.8` | `MIT OR Apache-2.0` | https://github.com/rust-windowing/softbuffer |
| `spin` | `0.9.9` | `MIT` | https://github.com/mvdnes/spin-rs.git |
| `spin_on` | `0.1.1` | `Apache-2.0 OR MIT` | - |
| `spirv` | `0.4.0+sdk-1.4.341.0` | `Apache-2.0` | https://github.com/gfx-rs/rspirv |
| `stable_deref_trait` | `1.2.1` | `MIT OR Apache-2.0` | https://github.com/storyyeller/stable_deref_trait |
| `static_assertions` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/nvzqz/static-assertions-rs |
| `strict-num` | `0.1.1` | `MIT` | https://github.com/RazrFalcon/strict-num |
| `string_cache` | `0.9.0` | `MIT OR Apache-2.0` | https://github.com/servo/string-cache |
| `string_cache_codegen` | `0.6.1` | `MIT OR Apache-2.0` | https://github.com/servo/string-cache |
| `strsim` | `0.11.1` | `MIT` | https://github.com/rapidfuzz/strsim-rs |
| `strum` | `0.26.3` | `MIT` | https://github.com/Peternator7/strum |
| `strum` | `0.28.0` | `MIT` | https://github.com/Peternator7/strum |
| `strum_macros` | `0.26.4` | `MIT` | https://github.com/Peternator7/strum |
| `strum_macros` | `0.28.0` | `MIT` | https://github.com/Peternator7/strum |
| `subtle` | `2.6.1` | `BSD-3-Clause` | https://github.com/dalek-cryptography/subtle |
| `svgtypes` | `0.16.2` | `Apache-2.0 OR MIT` | https://github.com/linebender/svgtypes |
| `swash` | `0.2.10` | `Apache-2.0 OR MIT` | https://github.com/dfrg/swash |
| `symlink` | `0.1.0` | `MIT/Apache-2.0` | https://gitlab.com/chris-morgan/symlink |
| `syn` | `1.0.109` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `syn` | `2.0.119` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `syn` | `3.0.6` | `MIT OR Apache-2.0` | https://github.com/dtolnay/syn |
| `sync_wrapper` | `1.0.2` | `Apache-2.0` | https://github.com/Actyx/sync_wrapper |
| `synstructure` | `0.14.0` | `MIT` | https://github.com/mystor/synstructure |
| `sys-locale` | `0.3.2` | `MIT OR Apache-2.0` | https://github.com/1Password/sys-locale |
| `taffy` | `0.10.1` | `MIT` | https://github.com/DioxusLabs/taffy |
| `tao` | `0.37.1` | `Apache-2.0` | https://github.com/tauri-apps/tao |
| `tap` | `1.0.1` | `MIT` | https://github.com/myrrlyn/tap |
| `tar` | `0.4.46` | `MIT OR Apache-2.0` | https://github.com/composefs/tar-rs |
| `tauri` | `2.12.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-build` | `2.7.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-codegen` | `2.7.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-macros` | `2.7.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-plugin` | `2.7.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-plugin-autostart` | `2.6.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-plugin-dialog` | `2.8.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-plugin-drag` | `2.1.1` | `Apache-2.0 OR MIT` | - |
| `tauri-plugin-fs` | `2.6.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-plugin-global-shortcut` | `2.4.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-plugin-opener` | `2.6.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-plugin-single-instance` | `2.5.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/plugins-workspace |
| `tauri-runtime` | `2.12.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-runtime-wry` | `2.12.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-utils` | `2.10.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri |
| `tauri-winres` | `0.1.1` | `MIT` | https://github.com/tauri-apps/winres |
| `tauri-winres` | `0.3.6` | `MIT` | https://github.com/tauri-apps/winres |
| `tempfile` | `3.27.0` | `MIT OR Apache-2.0` | https://github.com/Stebalien/tempfile |
| `tendril` | `0.5.1` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `text-size` | `1.1.1` | `MIT OR Apache-2.0` | https://github.com/rust-analyzer/text-size |
| `thiserror` | `1.0.69` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thiserror` | `2.0.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thiserror-impl` | `1.0.69` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thiserror-impl` | `2.0.21` | `MIT OR Apache-2.0` | https://github.com/dtolnay/thiserror |
| `thread_local` | `1.1.10` | `MIT OR Apache-2.0` | https://github.com/Amanieu/thread_local-rs |
| `tiff` | `0.11.3` | `MIT` | https://github.com/image-rs/image-tiff |
| `time` | `0.3.55` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `time-core` | `0.1.9` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `time-macros` | `0.2.32` | `MIT OR Apache-2.0` | https://github.com/time-rs/time |
| `tiny-skia` | `0.12.0` | `BSD-3-Clause` | https://github.com/linebender/tiny-skia |
| `tiny-skia-path` | `0.12.0` | `BSD-3-Clause` | https://github.com/linebender/tiny-skia/tree/master/path |
| `tinystr` | `0.8.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `tinyvec` | `1.13.3` | `Zlib OR Apache-2.0 OR MIT` | https://github.com/Lokathor/tinyvec |
| `tokio` | `1.54.1` | `MIT` | https://github.com/tokio-rs/tokio |
| `tokio-macros` | `2.7.2` | `MIT` | https://github.com/tokio-rs/tokio |
| `tokio-rustls` | `0.26.6` | `MIT OR Apache-2.0` | https://github.com/rustls/tokio-rustls |
| `tokio-util` | `0.7.19` | `MIT` | https://github.com/tokio-rs/tokio |
| `toml` | `0.7.8` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml` | `0.8.2` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml` | `1.1.6+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_datetime` | `0.6.3` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_datetime` | `1.1.1+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_edit` | `0.19.15` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_edit` | `0.20.2` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_edit` | `0.25.15+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_parser` | `1.1.3+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `toml_writer` | `1.1.2+spec-1.1.0` | `MIT OR Apache-2.0` | https://github.com/toml-rs/toml |
| `tower` | `0.5.3` | `MIT` | https://github.com/tower-rs/tower |
| `tower-http` | `0.5.2` | `MIT` | https://github.com/tower-rs/tower-http |
| `tower-http` | `0.6.11` | `MIT` | https://github.com/tower-rs/tower-http |
| `tower-layer` | `0.3.3` | `MIT` | https://github.com/tower-rs/tower |
| `tower-service` | `0.3.3` | `MIT` | https://github.com/tower-rs/tower |
| `tracing` | `0.1.44` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-appender` | `0.2.5` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-attributes` | `0.1.31` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-core` | `0.1.36` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-log` | `0.2.0` | `MIT` | https://github.com/tokio-rs/tracing |
| `tracing-subscriber` | `0.3.23` | `MIT` | https://github.com/tokio-rs/tracing |
| `tray-icon` | `0.25.1` | `MIT OR Apache-2.0` | https://github.com/tauri-apps/tray-icon |
| `try-lock` | `0.2.5` | `MIT` | https://github.com/seanmonstar/try-lock |
| `twox-hash` | `2.1.5` | `MIT` | https://github.com/shepmaster/twox-hash |
| `typed-index-collections` | `3.5.0` | `MIT OR Apache-2.0` | https://github.com/zheland/typed-index-collections |
| `typed-path` | `0.13.0` | `MIT OR Apache-2.0` | https://github.com/chipsenkbeil/typed-path |
| `typeid` | `1.0.3` | `MIT OR Apache-2.0` | https://github.com/dtolnay/typeid |
| `typenum` | `1.20.1` | `MIT OR Apache-2.0` | https://github.com/paholg/typenum |
| `unicase` | `2.10.0` | `MIT OR Apache-2.0` | https://github.com/seanmonstar/unicase |
| `unicode-bidi` | `0.3.18` | `MIT OR Apache-2.0` | https://github.com/servo/unicode-bidi |
| `unicode-ident` | `1.0.26` | `(MIT OR Apache-2.0) AND Unicode-3.0` | https://github.com/dtolnay/unicode-ident |
| `unicode-linebreak` | `0.1.5` | `Apache-2.0` | https://github.com/axelf4/unicode-linebreak |
| `unicode-script` | `0.5.9` | `MIT OR Apache-2.0` | https://github.com/unicode-rs/unicode-script |
| `unicode-segmentation` | `1.13.3` | `MIT OR Apache-2.0` | https://github.com/unicode-rs/unicode-segmentation |
| `unicode-vo` | `0.1.0` | `MIT/Apache-2.0` | https://github.com/RazrFalcon/unicode-vo |
| `unicode-width` | `0.2.3` | `MIT OR Apache-2.0` | https://github.com/unicode-rs/unicode-width |
| `unicode-xid` | `0.2.6` | `MIT OR Apache-2.0` | https://github.com/unicode-rs/unicode-xid |
| `universal-hash` | `0.6.1` | `MIT OR Apache-2.0` | https://github.com/RustCrypto/traits |
| `untrusted` | `0.9.0` | `ISC` | https://github.com/briansmith/untrusted |
| `unty` | `0.0.4` | `MIT OR Apache-2.0` | https://github.com/bincode-org/unty |
| `ureq` | `2.12.1` | `MIT OR Apache-2.0` | https://github.com/algesten/ureq |
| `url` | `2.5.9` | `MIT OR Apache-2.0` | https://github.com/servo/rust-url |
| `urlpattern` | `0.6.0` | `MIT` | https://github.com/denoland/rust-urlpattern |
| `usvg` | `0.48.1` | `Apache-2.0 OR MIT` | https://github.com/linebender/resvg |
| `utf8_iter` | `1.0.4` | `Apache-2.0 OR MIT` | https://github.com/hsivonen/utf8_iter |
| `uuid` | `1.26.1` | `Apache-2.0 OR MIT` | https://github.com/uuid-rs/uuid |
| `version_check` | `0.9.5` | `MIT/Apache-2.0` | https://github.com/SergioBenitez/version_check |
| `vswhom` | `0.1.0` | `MIT` | https://github.com/nabijaczleweli/vswhom.rs |
| `vswhom-sys` | `0.1.3` | `MIT` | https://github.com/nabijaczleweli/vswhom-sys.rs |
| `vtable` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/slint-ui/slint |
| `vtable-macro` | `0.5.0` | `MIT OR Apache-2.0` | https://github.com/slint-ui/slint |
| `walkdir` | `2.5.0` | `Unlicense/MIT` | https://github.com/BurntSushi/walkdir |
| `want` | `0.3.1` | `MIT` | https://github.com/seanmonstar/want |
| `web_atoms` | `0.2.6` | `MIT OR Apache-2.0` | https://github.com/servo/html5ever |
| `web-time` | `1.1.0` | `MIT OR Apache-2.0` | https://github.com/daxpedda/web-time |
| `webbrowser` | `1.2.7` | `MIT OR Apache-2.0` | https://github.com/amodm/webbrowser-rs |
| `webpki-roots` | `0.26.11` | `CDLA-Permissive-2.0` | https://github.com/rustls/webpki-roots |
| `webpki-roots` | `1.0.12` | `CDLA-Permissive-2.0` | https://github.com/rustls/webpki-roots |
| `webview2-com` | `0.39.1` | `MIT` | https://github.com/wravery/webview2-rs |
| `webview2-com-macros` | `0.8.1` | `MIT` | https://github.com/wravery/webview2-rs |
| `webview2-com-sys` | `0.39.1` | `MIT` | https://github.com/wravery/webview2-rs |
| `weezl` | `0.1.12` | `MIT OR Apache-2.0` | https://github.com/image-rs/weezl |
| `wgpu` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `wgpu-core` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `wgpu-core-deps-windows-linux-android` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `wgpu-hal` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `wgpu-naga-bridge` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `wgpu-types` | `30.0.2` | `MIT OR Apache-2.0` | https://github.com/gfx-rs/wgpu |
| `winapi` | `0.3.9` | `MIT/Apache-2.0` | https://github.com/retep998/winapi-rs |
| `winapi-util` | `0.1.11` | `Unlicense OR MIT` | https://github.com/BurntSushi/winapi-util |
| `window-vibrancy` | `0.8.1` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/tauri-plugin-vibrancy |
| `windows` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows` | `0.58.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows` | `0.61.3` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows` | `0.62.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows_x86_64_msvc` | `0.48.5` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows_x86_64_msvc` | `0.52.6` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows_x86_64_msvc` | `0.53.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-collections` | `0.2.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-collections` | `0.3.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-core` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-core` | `0.58.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-core` | `0.61.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-core` | `0.62.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-future` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-future` | `0.3.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-implement` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-implement` | `0.58.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-implement` | `0.60.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-interface` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-interface` | `0.58.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-interface` | `0.59.3` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-link` | `0.1.3` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-link` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-numerics` | `0.2.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-numerics` | `0.3.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-result` | `0.2.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-result` | `0.3.4` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-result` | `0.4.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-strings` | `0.1.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-strings` | `0.4.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-strings` | `0.5.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.48.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.52.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.59.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.60.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-sys` | `0.61.2` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-targets` | `0.48.5` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-targets` | `0.52.6` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-targets` | `0.53.5` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-threading` | `0.1.0` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-threading` | `0.2.1` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `windows-version` | `0.1.7` | `MIT OR Apache-2.0` | https://github.com/microsoft/windows-rs |
| `winit` | `0.30.13` | `Apache-2.0` | https://github.com/rust-windowing/winit |
| `winnow` | `0.5.40` | `MIT` | https://github.com/winnow-rs/winnow |
| `winnow` | `1.0.4` | `MIT` | https://github.com/winnow-rs/winnow |
| `winreg` | `0.10.1` | `MIT` | https://github.com/gentoo90/winreg-rs |
| `winreg` | `0.52.0` | `MIT` | https://github.com/gentoo90/winreg-rs |
| `winreg` | `0.55.0` | `MIT` | https://github.com/gentoo90/winreg-rs |
| `winresource` | `0.1.34` | `MIT` | https://github.com/BenjaminRi/winresource |
| `writeable` | `0.6.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `wry` | `0.57.0` | `Apache-2.0 OR MIT` | https://github.com/tauri-apps/wry |
| `wyz` | `0.5.1` | `MIT` | https://github.com/myrrlyn/wyz |
| `xml-rs` | `0.8.29` | `MIT` | https://github.com/kornelski/xml-rs |
| `xmlwriter` | `0.1.0` | `MIT` | https://github.com/RazrFalcon/xmlwriter |
| `xz2` | `0.1.7` | `MIT/Apache-2.0` | https://github.com/alexcrichton/xz2-rs |
| `yasna` | `0.5.2` | `MIT OR Apache-2.0` | https://github.com/qnighy/yasna.rs |
| `yazi` | `0.2.2` | `Apache-2.0 OR MIT` | https://github.com/dfrg/yazi |
| `yoke` | `0.8.3` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `yoke-derive` | `0.8.4` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zeno` | `0.3.3` | `Apache-2.0 OR MIT` | https://github.com/dfrg/zeno |
| `zerocopy` | `0.8.59` | `BSD-2-Clause OR Apache-2.0 OR MIT` | https://github.com/google/zerocopy |
| `zerocopy-derive` | `0.8.59` | `BSD-2-Clause OR Apache-2.0 OR MIT` | https://github.com/google/zerocopy |
| `zerofrom` | `0.1.8` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerofrom-derive` | `0.1.8` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zeroize` | `1.9.1` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `zeroize_derive` | `1.5.0` | `Apache-2.0 OR MIT` | https://github.com/RustCrypto/utils |
| `zerotrie` | `0.2.5` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerovec` | `0.11.8` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zerovec-derive` | `0.11.6` | `Unicode-3.0` | https://github.com/unicode-org/icu4x |
| `zip` | `9.9.0` | `MIT` | https://github.com/zip-rs/zip2 |
| `zlib-rs` | `0.6.8` | `Zlib` | https://github.com/trifectatechfoundation/zlib-rs |
| `zmij` | `1.0.23` | `MIT` | https://github.com/dtolnay/zmij |
| `zopfli` | `0.8.3` | `Apache-2.0` | https://github.com/zopfli-rs/zopfli |
| `zstd` | `0.13.6` | `BSD-3-Clause` | https://github.com/gyscos/zstd-rs |
| `zstd` | `0.14.5` | `BSD-3-Clause` | https://github.com/gyscos/zstd-rs |
| `zstd-safe` | `7.4.2` | `BSD-3-Clause` | https://github.com/gyscos/zstd-rs |
| `zstd-safe` | `8.4.0` | `BSD-3-Clause` | https://github.com/gyscos/zstd-rs |
| `zstd-sys` | `2.2.0+zstd.1.6.0` | `BSD-3-Clause AND BSD-2-Clause` | https://github.com/gyscos/zstd-rs |
| `zune-core` | `0.5.3` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/etemesi254/zune-image |
| `zune-jpeg` | `0.5.15` | `MIT OR Apache-2.0 OR Zlib` | https://github.com/etemesi254/zune-image/tree/dev/crates/zune-jpeg |

</details>

## Frontend npm Packages (183)

<details>
<summary>Expand full npm package inventory (183 packages)</summary>

| Package | Version | License |
| :--- | :--- | :--- |
| `@babel/code-frame` | `7.29.7` | `MIT` |
| `@babel/compat-data` | `7.29.7` | `MIT` |
| `@babel/core` | `7.29.7` | `MIT` |
| `@babel/generator` | `7.29.8` | `MIT` |
| `@babel/helper-compilation-targets` | `7.29.7` | `MIT` |
| `@babel/helper-globals` | `7.29.7` | `MIT` |
| `@babel/helper-module-imports` | `7.29.7` | `MIT` |
| `@babel/helper-module-transforms` | `7.29.7` | `MIT` |
| `@babel/helper-plugin-utils` | `7.29.7` | `MIT` |
| `@babel/helper-string-parser` | `7.29.7` | `MIT` |
| `@babel/helper-validator-identifier` | `7.29.7` | `MIT` |
| `@babel/helper-validator-option` | `7.29.7` | `MIT` |
| `@babel/helpers` | `7.29.7` | `MIT` |
| `@babel/parser` | `7.29.9` | `MIT` |
| `@babel/plugin-transform-react-jsx-self` | `7.29.7` | `MIT` |
| `@babel/plugin-transform-react-jsx-source` | `7.29.7` | `MIT` |
| `@babel/template` | `7.29.7` | `MIT` |
| `@babel/traverse` | `7.29.8` | `MIT` |
| `@babel/types` | `7.29.8` | `MIT` |
| `@crabnebula/tauri-plugin-drag` | `2.1.0` | `Unspecified` |
| `@esbuild/aix-ppc64` | `0.28.2` | `MIT` |
| `@esbuild/android-arm` | `0.28.2` | `MIT` |
| `@esbuild/android-arm64` | `0.28.2` | `MIT` |
| `@esbuild/android-x64` | `0.28.2` | `MIT` |
| `@esbuild/darwin-arm64` | `0.28.2` | `MIT` |
| `@esbuild/darwin-x64` | `0.28.2` | `MIT` |
| `@esbuild/freebsd-arm64` | `0.28.2` | `MIT` |
| `@esbuild/freebsd-x64` | `0.28.2` | `MIT` |
| `@esbuild/linux-arm` | `0.28.2` | `MIT` |
| `@esbuild/linux-arm64` | `0.28.2` | `MIT` |
| `@esbuild/linux-ia32` | `0.28.2` | `MIT` |
| `@esbuild/linux-loong64` | `0.28.2` | `MIT` |
| `@esbuild/linux-mips64el` | `0.28.2` | `MIT` |
| `@esbuild/linux-ppc64` | `0.28.2` | `MIT` |
| `@esbuild/linux-riscv64` | `0.28.2` | `MIT` |
| `@esbuild/linux-s390x` | `0.28.2` | `MIT` |
| `@esbuild/linux-x64` | `0.28.2` | `MIT` |
| `@esbuild/netbsd-arm64` | `0.28.2` | `MIT` |
| `@esbuild/netbsd-x64` | `0.28.2` | `MIT` |
| `@esbuild/openbsd-arm64` | `0.28.2` | `MIT` |
| `@esbuild/openbsd-x64` | `0.28.2` | `MIT` |
| `@esbuild/openharmony-arm64` | `0.28.2` | `MIT` |
| `@esbuild/sunos-x64` | `0.28.2` | `MIT` |
| `@esbuild/win32-arm64` | `0.28.2` | `MIT` |
| `@esbuild/win32-ia32` | `0.28.2` | `MIT` |
| `@esbuild/win32-x64` | `0.28.2` | `MIT` |
| `@jridgewell/gen-mapping` | `0.3.13` | `MIT` |
| `@jridgewell/remapping` | `2.3.5` | `MIT` |
| `@jridgewell/resolve-uri` | `3.1.2` | `MIT` |
| `@jridgewell/sourcemap-codec` | `1.6.0` | `MIT` |
| `@jridgewell/trace-mapping` | `0.3.31` | `MIT` |
| `@napi-rs/canvas` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-android-arm64` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-darwin-arm64` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-darwin-x64` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-linux-arm-gnueabihf` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-linux-arm64-gnu` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-linux-arm64-musl` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-linux-riscv64-gnu` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-linux-x64-gnu` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-linux-x64-musl` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-win32-arm64-msvc` | `1.0.9` | `MIT` |
| `@napi-rs/canvas-win32-x64-msvc` | `1.0.9` | `MIT` |
| `@napi-rs/lzma-linux-x64-gnu` | `1.5.1` | `MIT` |
| `@rolldown/pluginutils` | `1.0.0-beta.27` | `MIT` |
| `@rollup/rollup-android-arm-eabi` | `4.63.5` | `MIT` |
| `@rollup/rollup-android-arm64` | `4.63.5` | `MIT` |
| `@rollup/rollup-darwin-arm64` | `4.63.5` | `MIT` |
| `@rollup/rollup-darwin-x64` | `4.63.5` | `MIT` |
| `@rollup/rollup-freebsd-arm64` | `4.63.5` | `MIT` |
| `@rollup/rollup-freebsd-x64` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-arm-gnueabihf` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-arm-musleabihf` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-arm64-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-arm64-musl` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-loong64-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-loong64-musl` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-ppc64-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-ppc64-musl` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-riscv64-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-riscv64-musl` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-s390x-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-x64-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-linux-x64-musl` | `4.63.5` | `MIT` |
| `@rollup/rollup-openbsd-x64` | `4.63.5` | `MIT` |
| `@rollup/rollup-openharmony-arm64` | `4.63.5` | `MIT` |
| `@rollup/rollup-win32-arm64-msvc` | `4.63.5` | `MIT` |
| `@rollup/rollup-win32-ia32-msvc` | `4.63.5` | `MIT` |
| `@rollup/rollup-win32-x64-gnu` | `4.63.5` | `MIT` |
| `@rollup/rollup-win32-x64-msvc` | `4.63.5` | `MIT` |
| `@tanstack/react-virtual` | `3.14.13` | `MIT` |
| `@tanstack/virtual-core` | `3.17.11` | `MIT` |
| `@tauri-apps/api` | `2.12.0` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-darwin-arm64` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-darwin-x64` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-linux-arm-gnueabihf` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-linux-arm64-gnu` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-linux-arm64-musl` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-linux-riscv64-gnu` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-linux-x64-gnu` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-linux-x64-musl` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-win32-arm64-msvc` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-win32-ia32-msvc` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/cli-win32-x64-msvc` | `2.12.1` | `Apache-2.0 OR MIT` |
| `@tauri-apps/plugin-dialog` | `2.8.0` | `MIT OR Apache-2.0` |
| `@tauri-apps/plugin-opener` | `2.6.0` | `MIT OR Apache-2.0` |
| `@types/babel__core` | `7.20.5` | `MIT` |
| `@types/babel__generator` | `7.27.0` | `MIT` |
| `@types/babel__template` | `7.4.4` | `MIT` |
| `@types/babel__traverse` | `7.28.0` | `MIT` |
| `@types/estree` | `1.0.9` | `MIT` |
| `@types/node` | `26.6.4` | `MIT` |
| `@types/qrcode` | `1.5.6` | `MIT` |
| `@types/react` | `19.3.0` | `MIT` |
| `@types/react-dom` | `19.3.0` | `MIT` |
| `@vitejs/plugin-react` | `4.7.0` | `MIT` |
| `ansi-regex` | `5.0.1` | `MIT` |
| `ansi-styles` | `4.3.0` | `MIT` |
| `baseline-browser-mapping` | `2.11.25` | `Apache-2.0` |
| `browserslist` | `4.29.1` | `MIT` |
| `camelcase` | `5.3.1` | `MIT` |
| `caniuse-lite` | `1.0.30001812` | `CC-BY-4.0` |
| `cliui` | `6.0.0` | `ISC` |
| `color-convert` | `2.0.1` | `MIT` |
| `color-name` | `1.1.4` | `MIT` |
| `convert-source-map` | `2.0.0` | `MIT` |
| `csstype` | `3.2.3` | `MIT` |
| `debug` | `4.4.3` | `MIT` |
| `decamelize` | `1.2.0` | `MIT` |
| `dijkstrajs` | `1.0.3` | `MIT` |
| `electron-to-chromium` | `1.5.438` | `ISC` |
| `emoji-regex` | `8.0.0` | `MIT` |
| `esbuild` | `0.28.2` | `MIT` |
| `escalade` | `3.2.0` | `MIT` |
| `fdir` | `6.5.0` | `MIT` |
| `find-up` | `4.1.0` | `MIT` |
| `fsevents` | `2.3.3` | `MIT` |
| `gensync` | `1.0.0-beta.2` | `MIT` |
| `get-caller-file` | `2.0.5` | `ISC` |
| `is-fullwidth-code-point` | `3.0.0` | `MIT` |
| `js-tokens` | `4.0.0` | `MIT` |
| `jsesc` | `3.1.0` | `MIT` |
| `json5` | `2.2.3` | `MIT` |
| `locate-path` | `5.0.0` | `MIT` |
| `lru-cache` | `5.1.1` | `ISC` |
| `lucide-react` | `0.562.0` | `ISC` |
| `ms` | `2.1.3` | `MIT` |
| `nanoid` | `3.3.19` | `MIT` |
| `node-releases` | `2.0.57` | `MIT` |
| `p-limit` | `2.3.0` | `MIT` |
| `p-locate` | `4.1.0` | `MIT` |
| `p-try` | `2.2.0` | `MIT` |
| `path-exists` | `4.0.0` | `MIT` |
| `pdfjs-dist` | `6.3.289` | `Apache-2.0` |
| `picocolors` | `1.1.1` | `ISC` |
| `picomatch` | `4.0.7` | `MIT` |
| `pngjs` | `5.0.0` | `MIT` |
| `postcss` | `8.5.28` | `MIT` |
| `qrcode` | `1.5.4` | `MIT` |
| `react` | `19.3.0` | `MIT` |
| `react-dom` | `19.3.0` | `MIT` |
| `react-refresh` | `0.17.0` | `MIT` |
| `require-directory` | `2.1.1` | `MIT` |
| `require-main-filename` | `2.0.0` | `ISC` |
| `rollup` | `4.63.5` | `MIT` |
| `scheduler` | `0.28.0` | `MIT` |
| `semver` | `6.3.1` | `ISC` |
| `set-blocking` | `2.0.0` | `ISC` |
| `source-map-js` | `1.2.2` | `BSD-3-Clause` |
| `string-width` | `4.2.3` | `MIT` |
| `strip-ansi` | `6.0.1` | `MIT` |
| `tinyglobby` | `0.2.17` | `MIT` |
| `typescript` | `5.8.3` | `Apache-2.0` |
| `undici-types` | `8.9.0` | `MIT` |
| `update-browserslist-db` | `1.3.3` | `MIT` |
| `vite` | `7.3.8` | `MIT` |
| `which-module` | `2.0.1` | `ISC` |
| `wrap-ansi` | `6.2.0` | `MIT` |
| `y18n` | `4.0.3` | `ISC` |
| `yallist` | `3.1.1` | `ISC` |
| `yargs` | `15.4.1` | `MIT` |
| `yargs-parser` | `18.1.3` | `ISC` |

</details>
