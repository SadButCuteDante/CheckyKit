# Third-party notices

CheckyKit original project code and assets are under MIT. Dependencies remain under their own licenses. No external sensor bridge, kernel driver or driver installer is distributed or launched.

## Rust dependencies (locked Windows x64 versions)

- ascii 1.1.0: Apache-2.0 OR MIT — https://github.com/tomprogrammer/rust-ascii
- chunked_transfer 1.6.0: MIT OR Apache-2.0 — https://tangled.org/rwell.org/rust-chunked-transfer
- httpdate 1.0.4: MIT OR Apache-2.0 — https://github.com/pyfisch/httpdate
- itoa 1.0.19: MIT OR Apache-2.0 — https://github.com/dtolnay/itoa
- libc 0.2.192: MIT OR Apache-2.0 — https://github.com/rust-lang/libc
- log 0.4.35: MIT OR Apache-2.0 — https://github.com/rust-lang/log
- memchr 2.8.4: Unlicense OR MIT — https://github.com/BurntSushi/memchr
- ntapi 0.4.3: Apache-2.0 OR MIT — https://github.com/MSxDOS/ntapi
- proc-macro2 1.0.113: MIT OR Apache-2.0 — https://github.com/dtolnay/proc-macro2
- quote 1.0.47: MIT OR Apache-2.0 — https://github.com/dtolnay/quote
- serde 1.0.230: MIT OR Apache-2.0 — https://github.com/serde-rs/serde
- serde_core 1.0.230: MIT OR Apache-2.0 — https://github.com/serde-rs/serde
- serde_derive 1.0.230: MIT OR Apache-2.0 — https://github.com/serde-rs/serde
- serde_json 1.0.157: MIT OR Apache-2.0 — https://github.com/serde-rs/json
- syn 2.0.119: MIT OR Apache-2.0 — https://github.com/dtolnay/syn
- syn 3.0.12: MIT OR Apache-2.0 — https://github.com/dtolnay/syn
- sysinfo 0.33.1: MIT — https://github.com/GuillaumeGomez/sysinfo
- tiny_http 0.12.2: MIT OR Apache-2.0 — https://github.com/tiny-http/tiny-http
- unicode-ident 1.0.27: (MIT OR Apache-2.0) AND Unicode-3.0 — https://github.com/dtolnay/unicode-ident
- winapi 0.3.9: MIT/Apache-2.0 — https://github.com/retep998/winapi-rs
- winapi-x86_64-pc-windows-gnu 0.4.0: MIT/Apache-2.0 — https://github.com/retep998/winapi-rs
- windows 0.57.0: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows-core 0.57.0: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows-implement 0.57.0: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows-interface 0.57.0: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows-result 0.1.2: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows-sys 0.59.0: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows-targets 0.52.6: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- windows_x86_64_gnu 0.52.6: MIT OR Apache-2.0 — https://github.com/microsoft/windows-rs
- zmij 1.0.23: MIT — https://github.com/dtolnay/zmij

## GPU runtime capability queries (Vulkan / OpenCL)
See licenses/vendor/Khronos/NOTICE.md and LICENSE.txt for pinned public Khronos API declaration provenance and Apache-2.0 terms. No Vulkan loader, OpenCL DLL, ICD driver, SDK binary, or GPU driver is distributed. The app only queries already installed trusted system runtime libraries from an explicit bounded isolated process.

## AMD ADLX experimental native read-only snapshot
The optional AMD platform provider is based on official ADLX SDK 2.0.0.125
public MIT declarations. See licenses/vendor/ADLX for the exact license and
source provenance. The trusted system-installed AMD ADLX runtime is queried
in a separate bounded process only when a genuine AMD GPU is detected.
No AMD driver or SDK binaries are distributed. Runtime on AMD hardware is
not yet validated; no universal AMD support claim.

## Windows display inventory and NVIDIA DisplayPort information
See licenses/vendor/Display/NOTICE.md for Windows public DisplayConfig/EDID
and NVIDIA NVAPI public interface provenance. The trusted system NVIDIA DLL
is queried on supported active display paths only, as an explicit scan.
No SDK or display driver binary redistributed. Connector/EDID/actual color
and DP link state are distinguished, unsupported values remain unknown.

## Full-only, internal SPD profile decoder (public preview)
- [spdr 0.1.2](https://crates.io/crates/spdr) — Apache-2.0,
  [source](https://github.com/The-Open-Memory-Initiative-OMI/spdr),
  git 8ea52ac7c64c4f8b4453c9c02316e9f759116a6d. Exact crate archive SHA256
  985a257c25c16ba04343aa901a9687c1dd03059419eeccf1191f0356c58d7af6.
  The source-only subset under vendor/spdr preserves all library source
  unmodified and includes its license. Only its manifest was adjusted
  to remove upstream test entries/dev dependencies (those upstream tests
  are not vendored). The sanitized public test fixture is attributed in
  tests/fixtures/README.md. License: vendor/spdr/LICENSE and
  licenses/rust/spdr-0.1.2/LICENSE.
- BlackSharp HAWK/Memory research remains separate, unshipped and disabled;
  no binaries, driver access, installation, or runtime dependency added.

## Full-only NVIDIA GPU information snapshot (public preview)
The source adapts public NVAPI function IDs and x64 C ABI layouts from
NVIDIA's MIT-licensed headers, with the exact notice retained in
licenses/vendor/Display/NOTICE.md. Reviewed immutable upstream commit
51e5aae4bc40c3ccd3fb7d4dfd94256e7bfc496e:
- https://github.com/NVIDIA/nvapi/blob/51e5aae4bc40c3ccd3fb7d4dfd94256e7bfc496e/nvapi.h
- https://github.com/NVIDIA/nvapi/blob/51e5aae4bc40c3ccd3fb7d4dfd94256e7bfc496e/nvapi_interface.h
- https://github.com/NVIDIA/nvapi/blob/51e5aae4bc40c3ccd3fb7d4dfd94256e7bfc496e/nvapi_lite_common.h
No vendor DLL, SDK binary, headers or driver redistributed. Only documented
getters from the installed System32 NVAPI library; no separate dependency.

## Hardware reference data (public preview)
Independent collection of public factual manufacturer model names, numerical
specifications and non-unique PCI identity codes, with attribution/source
URLs embedded in the dataset. This code does not copy proprietary
competitor databases or distribute web pages, graphics, logos, documentation
or driver binaries. Product trademarks identify the relevant hardware,
not affiliation. Source details in src/reference_catalog.rs. Review data accuracy and scope before release.

## Intel Level Zero Sysman optional read-only provider
MIT public API definitions from Intel Level Zero v1.22-r1.22.20. See
licenses/vendor/LevelZero/LICENSE.txt and NOTICE.md. No proprietary
Intel IGCL component is added; uses an already installed system loader.

### NVIDIA NVENC public interface declarations

The optional Full capability-only NVENC provider derives ABI declarations,
GUID/enum facts and the interface version layout from NVIDIA-authored
`nvEncodeAPI.h`, MIT license (2010–2024 NVIDIA Corporation) at the
n12.2.72.0 and n13.0.19.0 tags of FFmpeg/nv-codec-headers. Full license
text is preserved in src/gpu_nvenc.rs; source tags are identified above.
No NVIDIA SDK header binary, installer, driver or proprietary DLL is
redistributed; only the already-installed System32 NVENC DLL may be opened
during explicit Full capability discovery. Actual Windows hardware
compatibility is not yet validated.

### D3D12 Video encoding capability declarations

Full's bounded video encoding feature query uses public Microsoft WinSDK
`d3d12video.h` ABI declarations (ID3D12VideoDevice3 and selected
CheckFeatureSupport structs/enums). Public Windows SDK definitions are used. No Windows SDK runtime,
proprietary encoder or driver binaries are bundled.
