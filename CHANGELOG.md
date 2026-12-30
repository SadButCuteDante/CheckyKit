# Changelog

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
