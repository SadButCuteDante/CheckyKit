# CheckyKit
**Windows system monitoring and hardware diagnostics | Rust | early preview 0.7.0-alpha.4**

CheckyKit is an actively developed, local-first system toolkit. This preview offers two portable Windows x64 editions: Lite for everyday monitoring and Full for deeper, explicitly triggered hardware inspection. Both use a native Win32 interface with Russian and English localization and a tray indicator.

| Feature | Lite | Full |
|---|---|---|
| CPU/RAM load, processes, disks, network, tray | ✓ | ✓ |
| On-demand process read/write transfer rates and exact-identity file location | ✓ | ✓ |
| RAM module inventory with source-labeled speed fields | ✓ | ✓ |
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

Cleanup is opt-in: it previews old allowlisted regular files in the current user's LocalAppData Temp folder, checks their paths and attributes again, and does not recurse into other directories. Deletion is permanent, so review the preview before confirming. Process actions and startup are opt-in. File location validates the selected process's exact creation identity; Task Manager opens the standard Windows tool (no automatic process termination).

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

## What changed in alpha.4

- Process read/write rates use Windows process transfer counters only while the Processes view requests a refresh. Two successful consecutive samples for the same exact process identity are required; first, failed, reset and unknown samples are unavailable, while a genuine observed zero remains zero. The interval is reported, and cached samples are marked. These are all read/write transfers, not physical-disk-only traffic. No new background timer or driver.
- File location uses an exact process creation token and the same verified query handle for the path. Reused or inaccessible identities are rejected; Task Manager remains a general launch action.
- Lite presents RAM module identity, type, capacity and widths from WMI; its configured and Speed fields remain separate raw provider values without claiming measured units. Full uses SMBIOS Type 17, with units and extended fields gated by the declared SMBIOS version. A rated value does not substitute for a missing configured value. Firmware values, installed SPD and live timing measurements are distinct.
- A functionally identical development candidate passed 191 Lite / 239 Full locked host tests, both Windows x64 checks, and seven embedded-dashboard fixtures. On one Windows system both editions were started and exited cleanly; controlled 256 KiB read/write fixtures returned matching transfer deltas within interval rounding and rejected a wrong process identity without opening an external window. The RAM data path was separately verified against WMI and SMBIOS on that system. No broad hardware, performance or competitor claim follows from these limited checks.

В alpha.4 исправлены ложные всплески I/O при первом замере, повторение устаревших счётчиков и проверка идентификатора процесса при открытии файла. Уточнены источники и единицы сведений об оперативной памяти. Скорость по счётчикам Windows не равна нагрузке физического диска; неизвестные значения обозначаются явно. Установленный SPD, живые тайминги и независимо измеренные эффективные частоты пока не подтверждены.

Official release bundles are separate Windows x64 Lite and Full ZIPs; corresponding source is provided separately. The packaged GNU build uses Rust 1.101.0, size optimization, stripped output, thin LTO and two codegen units (environment profile overrides for resource-bounded linking).
