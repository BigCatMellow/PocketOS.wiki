# Safety, logs, and release notes

PocketOS is an open-source launcher that runs on top of Onion OS. It is currently supported on the **Miyoo Mini Plus** only. Back up your SD card before installing any custom launcher.

This page documents what PocketOS changes, where it records diagnostics, and the test evidence behind each release. It is evidence you can inspect—not a promise that software, SD cards, or hardware can never fail.

## What PocketOS does and does not change

- It replaces Onion's launcher screen; it continues to use Onion's existing emulators, game folders, saves, and Apps.
- The installer keeps an Onion runtime backup at `.tmp_update/runtime.sh.before-pocketos` before it patches the launcher hook.
- If PocketOS exits with an error, the hook records the failure and starts Onion's stock MainUI for that boot.
- PocketOS does **not** flash the device firmware or bootloader.
- The supported installation target is the Miyoo Mini Plus. Other Miyoo models are not currently a supported claim.

## Diagnostics on the SD card

All PocketOS diagnostics are in `.tmp_update/logs`.

| File | What it is for | Privacy note |
|---|---|---|
| `pocketos_health.csv` | Optional once-per-minute launcher RSS memory, available memory, battery, brightness, and screen state. It also records launch and exit. | Does not record game names or ROM paths. |
| `pocketos_debug.log` | Startup, launcher state changes, and errors used for troubleshooting. | Review before sharing: it may include device identifiers and local file paths. Redact those first. |
| `pocketos_runtime.log` | Written when PocketOS fails and Onion's stock MainUI is used as the fallback. | Usually safe, but still review before posting. |
| `onion_comparison_health.csv` | Optional stock-Onion comparison samples. | Does not record game names. |

The PocketOS debug and health logs are capped at 512 KB and rotate instead of growing without limit. Health monitoring is local only; it does not upload telemetry.

## How to create a report

For normal PocketOS use:

```sh
python3 pocketos-health-report.py /path/to/your/SD-card
```

For a paired PocketOS and stock-Onion comparison:

```sh
python3 pocketos-health-report.py --compare /path/to/your/SD-card
```

See [Health monitoring](Health-Monitoring) for the test steps. A single run can show a crash or an obvious memory problem; repeated runs under matching conditions are needed for a meaningful battery or stability comparison.

## Published test evidence

The first PocketOS automated stress run on a Miyoo Mini Plus completed normally after **29 minutes 59 seconds**. It continually changed launcher views, lists, fonts, and theme previews without launching games or saving appearance settings.

| Measurement | Result |
|---|---:|
| RSS at start | 7,464 KB |
| Early cache peak | 9,708 KB |
| RSS at end | 8,892 KB |
| Available system memory | 75,320–78,176 KB |

That trace shows initial cache growth followed by a lower ending RSS value; it is **not evidence of a steadily increasing memory leak**. It is only one 30-minute test, not a guarantee of long-term behavior or battery life. The short stock-Onion run was not long enough, and did not return battery data, so it is not a valid battery comparison.

## Verifying a release

Every GitHub release ZIP includes `manifest.sha256`, listing SHA-256 hashes for the files in that archive. After downloading a release, extract it and run:

```sh
sha256sum -c manifest.sha256
```

The release workflow also checks the ZIP before publishing it. If you review the source, use the tagged release that matches the ZIP version—not an untagged development branch.

## Recent changes

| Version | Change |
|---|---|
| v1.1.0 | Added fail-open stock-Onion fallback, atomic launcher/settings writes, path-length validation, installer/uninstall recovery, and release checks. |
| v1.2.0 | Introduced the five-section handheld launcher, central Settings category, real library counts, and renderer checks. |
| v1.2.1 | Right on the D-pad no longer launches games. |
| v1.2.2 | Added bounded, opt-in local health monitoring. |
| v1.2.3 | Added the PocketOS automated stress-test runner. |
| v1.2.4 | Added a separate stock-Onion baseline monitor. |
| v1.2.5 | Added paired PocketOS/Onion comparison logs and reporting. |
| v1.2.6 | Fixed `/proc` memory parsing so health logs record real RSS and available-memory values. |
| v1.2.7 | Fixed the stress-test handoff: Terminal closes before PocketOS starts. |
| v1.2.8 | Keeps Onion awake only while the requested stress test is running, then removes that temporary safeguard. |

For the observed problems, evidence, fixes, and retest results behind those entries, read [Development and incident history](Development-and-Incident-History).

## Reporting a problem

Open an issue with:

1. Miyoo model, Onion version, and PocketOS release tag.
2. What you did and what you expected.
3. Whether stock Onion still boots.
4. Redacted `pocketos_debug.log`, `pocketos_runtime.log`, and/or `pocketos_health.csv` if relevant.

Do not post device serial numbers, Wi-Fi details, or personal file paths.
