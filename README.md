# CheckyKit
**Windows system monitoring and hardware diagnostics | Rust | early preview 0.7.0-alpha.3**

CheckyKit is an actively developed, local-first system toolkit. This preview offers two portable Windows x64 editions: Lite for everyday monitoring and Full for deeper, explicitly triggered hardware inspection. Both use a native Win32 interface with Russian and English localization and a tray indicator.

| Feature | Lite | Full |
|---|---|---|
| CPU/RAM load, processes, disks, network, tray | ✓ | ✓ |
| Windows event journal and resource alerts | ✓ | ✓ |
| Disk health where Windows supports it | ✓ | ✓ |
| User-reviewed old temporary file cleanup | ✓ | ✓ |
| Official driver support and Windows Update check | ✓ | ✓ |
| Detailed CPUID, CPU topology, SMBIOS and hardware inventory | — | ✓ |
| Extended GPU/display capability queries via installed vendor APIs | — | ✓ |
| Offline DDR4/DDR5 profile import; short opt-in benchmarks | — | ✓ |

## Getting started
Download a portable ZIP from Releases, extract it, and launch the corresponding EXE. No setup, driver installer, or external sensor bridge is included. Closing the Lite window leaves its tray monitor running; choose **Exit completely** to stop. Full is an on-demand tool and exits completely when its window is closed.

The app never needs elevation for its normal operation. It communicates with its own local dashboard over loopback, not a remote server. Explicit Windows Update checking and opening vendor support links can use the network. The loopback server is not a multi-user authentication boundary. Reports and journals are local; inspect them before sharing.

Cleanup is opt-in: it previews old allowlisted regular files in the current user's LocalAppData Temp folder, checks their paths and attributes again, and does not recurse into other directories. Deletion is permanent, so review the preview before confirming. Process actions and startup are opt-in.

## Build from source
Supported platform: Windows x64. No Linux download is provided. Rust (tested with 1.101.0), MSVC developer environment and Windows SDK resource compiler, or equivalent GNU toolchain.
```powershell
cargo test --locked
cargo test --locked --features full
cargo build --locked --release
Copy-Item target/release/nimbus-monitor.exe CheckyKit-Lite.exe
cargo build --locked --release --features full
Copy-Item target/release/nimbus-monitor.exe CheckyKit-Full.exe
```

The embedded local dashboard is retained for development; the Windows interface uses native Win32/GDI and does not require WebView2.

## Status and roadmap
An early preview, not a stable release or a claim of superiority over CPU-Z, GPU-Z, HWiNFO or AIDA64. Many fields depend on the specific hardware and Windows permissions; unavailable fields are never invented. Firmware memory data and offline SPD profiles are not active timings. Extended sensor bridge and protected acquisition are intentionally unavailable in this distribution. Installed SPD, live memory timings, independently measured effective CPU clocks and broader GPU support remain future work.

Planned: deeper hardware measurements with independently reviewed safe read-only providers, additional hardware validation, lower background resource use, UI polish, improved documentation and release packaging.

This is an original, AI-assisted portfolio project. Code and original assets are MIT licensed; third-party licenses and notices are retained separately. See THIRD_PARTY_NOTICES.md.

## По-русски
CheckyKit — развиваемая утилита мониторинга Windows: Lite для фонового наблюдения, Full для расширенной диагностики по запросу. Это ранняя публичная версия. Глубокие измерения таймингов, установленного SPD и частот, а также поддержка разных устройств ещё дорабатываются. Драйверы и внешний модуль датчиков не входят в релиз. Проект продолжает развиваться.

Storage reliability update: source tests cover missing and failed counters, over-limit endurance estimates, provider warning severity, and bilingual alert wording. A functionally identical private candidate passed 182 Lite and 230 Full host tests and both Windows x64 checks, then ran natively on one Windows system. Lite tray reopen and Full on-demand lifecycle were exercised; the Full GPU capability snapshot returned 169 of 185 capabilities, not 169 live sensor measurements. Actual installed SPD, active memory timings, independently measured effective CPU clocks and unavailable SATA wear remain limitations. Hardware support varies; these results do not establish parity or performance superiority.

Official release bundles are separate Windows x64 Lite and Full ZIPs; corresponding source is provided separately. The packaged GNU build uses Rust 1.101.0, size optimization, stripped output, thin LTO and two codegen units (environment profile overrides for resource-bounded linking).
