# Changelog

## 0.7.0-alpha.4 — RAM provenance and process I/O correctness

- Keep WMI configured speed and raw Speed fields separate without guessing units; show module identity, type and widths. Full gates SMBIOS memory speed units and extended fields by table version, preserving unavailable configured values.
- Require two successful consecutive Windows process transfer counter samples and an exact creation identity; first samples, failed access, resets and reused identities stay unavailable. Distinguish genuine zero from unknown, show sample interval and cached status.
- Query process transfer counters only in the existing on-demand Processes refresh; no new background timer, driver, privileged access or physical-disk attribution claim.
- Validate exact selected process identity and query its executable path through the same limited-query handle. Task Manager opens the general tool; no automatic termination.
- Tested on a functionally identical private candidate: 191 Lite / 239 Full locked host tests, both Windows x64 checks, seven dashboard fixture checks, native RAM provenance and controlled 256 KiB read/write transfer fixtures on one Windows system. Wrong process identity rejected; both editions exited cleanly. Actual installed SPD/live memory timings/effective clock and broad hardware support remain incomplete. No competitor or performance superiority claim.
- Separate portable Windows x64 Lite and Full downloads, source and checksums; no Linux build or installer.

## 0.7.0-alpha.3 — storage health reliability

- Show a wear estimate only when the relevant Windows reliability or native NVMe query reports a usable value; missing counters are unavailable, not zero. HDDs do not get an SSD wear estimate.
- Preserve reported wear above 100% and display estimated remaining endurance as zero, not negative.
- Distinguish Windows storage Warning from critical health warnings, and describe storage health rather than fictitious system load in the overview, tray and journal.
- Lite remains a resident tray monitor; Full closes completely on normal window close. No new driver, extra polling or background service.
- Native Windows validation on one hardware configuration: both editions start and exit cleanly; supported and unsupported storage readings were distinguished; Full inventory and GPU capability snapshot were exercised. Deep hardware coverage remains incomplete.
- Portable Windows x64 only. No Linux build or installer.

## 0.7.0-alpha.2 — initial public preview

- Native Lite and Full Windows editions, tray monitor and system overview.
- Full provides deeper CPU/GPU/firmware and hardware inspection plus offline SPD profile decoding.
- External sensor bridge, driver setup and protected hardware access excluded.
- Planned: independent runtime hardware validation, safe deeper measurements and UI refinement.
- Header: centered single-line identity and action controls, separate adaptive navigation row with consistent active pill and no underline. Both languages retained.
