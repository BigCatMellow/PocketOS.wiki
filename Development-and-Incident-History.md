# Development and incident history

This is a redacted engineering timeline for PocketOS. It records problems found during development, the evidence used to investigate them, the tagged fix, and the remaining limits. It is here so users can evaluate the project on its process rather than on promises.

Raw SD-card debug logs are **not** published because they can contain device serial numbers and local paths. The event summaries below are derived from those logs and from the public tagged source. Redacted logs can be shared with a bug report when useful.

## Release history

| Version | Public change |
|---|---|
| v1.1.0 | First archived PocketOS release: based on Onion 4.3.1-1; added fail-open stock-MainUI fallback, atomic writes for settings and launch commands, path-length rejection, installer/uninstall recovery, and launcher/packaging/checksum tests. |
| [v1.2.0](https://github.com/BigCatMellow/PocketOS/releases/tag/v1.2.0) | Rebuilt the launcher around the five-category handheld layout; added real library counts, direct Browse favorite/options actions, shoulder-button navigation separation, and representative-data renderer checks. |
| [v1.2.1](https://github.com/BigCatMellow/PocketOS/commit/b1af95abf1f954f20253e6b6511aab8bcd42311f) | Fixed the Right D-pad so it no longer launches games. |
| [v1.2.2](https://github.com/BigCatMellow/PocketOS/commit/2b74dd0c601b687e9b7efeec8e98ed7721f9f353) | Added bounded, opt-in local health monitoring. |
| [v1.2.3](https://github.com/BigCatMellow/PocketOS/commit/de7b326ff4d8ffd74ee915f0bb53410e7956443a) | Added the PocketOS automated stress-test runner. |
| [v1.2.4](https://github.com/BigCatMellow/PocketOS/commit/b795aa420b83f0ae19bef7cd837d3b6ba9cdf362) | Added a separate stock-Onion baseline monitor. |
| [v1.2.5](https://github.com/BigCatMellow/PocketOS/commit/538d050f0adf190d99d72cf53803f0e89bf28052) | Added paired PocketOS/Onion comparison logs and reporting. |
| [v1.2.6](https://github.com/BigCatMellow/PocketOS/commit/d882b26570b03c9d2786d7958ede88e2dd95a83b) | Fixed health-memory parsing. |
| [v1.2.7](https://github.com/BigCatMellow/PocketOS/commit/d3694fe42c54b1d570a5189106f7db5190d18a84) | Fixed the stress-test handoff after Terminal closes. |
| [v1.2.8](https://github.com/BigCatMellow/PocketOS/commit/fec526bf40bfe363c3a07f6a8cdc384decf8f9fd) | Keeps Onion awake for a requested stress test, then removes the temporary keep-awake flag. |

The v1.1.0 and v1.2.0 entries were recovered from archived source, manifests, build scripts, and release changelogs—not reconstructed from memory. The v1.2.0 archive identifies its Onion 4.3.1-1 input and pinned build toolchain; its release script verifies the stock runtime baseline, runs its test suite, verifies a per-file manifest, and tests the final ZIP.

For the complete retained evidence from the early carousel prototype through v1.2, including the fact that no separately packaged v1.1.x archive was found between v1.1.0 and v1.2.0, see [Early release history](Early-Release-History).

The archives also contain a full copy of upstream Onion source and documentation. That upstream material is useful context, but it is not represented here as PocketOS-authored work. PocketOS-specific historical facts are limited to its overlay, installer/runtime integration, tests, release artifacts, and design notes.

For the retained real-device evidence behind the “would it boot?” and SD-card questions—including the difference between normal launcher exits, Onion’s idle timeout, and host-observed FAT/reader failures—see [Observed device and storage incidents](Observed-Device-and-Storage-Incidents).

## Incidents found during testing

### 1. Health samples initially had unavailable memory values

**Evidence:** early `pocketos_health.csv` sessions recorded `rss_kb=-1` and `mem_available_kb=-1`.

**Cause:** the `/proc` parser stopped when it encountered a non-numeric line before `VmRSS` or `MemAvailable`.

**Fix:** v1.2.6 parses `/proc` one line at a time and ignores non-numeric lines. A regression test checks for this behavior.

**Result:** later samples recorded real values, for example RSS from 7,464 KB to 9,708 KB during startup/cache work.

### 2. Starting the stress test inside Terminal conflicted with the display

**Evidence:** the debug log showed that a second PocketOS process was launched while Terminal still owned the screen. The process was later terminated instead of completing the requested run.

**Fix:** v1.2.7 changed the runner to queue the test, then start PocketOS through Onion's normal launcher only after Terminal closes. The runtime patch has an automated test for that handoff.

**Result:** the launcher starts visibly and the test can run outside Terminal.

### 3. Onion's five-minute idle timer stopped an active test

**Evidence:** a valid stress session ended normally after about six minutes while Onion's `hibernate` setting was five minutes. PocketOS was still changing screens, but Onion's outer power monitor had seen no real button presses.

**Fix:** v1.2.8 creates `/tmp/stay_awake` only while the requested stress run is active and removes it when the launcher exits.

**Result:** a later v1.2.8 session completed its full requested duration.

### 4. Full automated PocketOS memory run

**Evidence:** a 30-minute request ran for **29 minutes 59 seconds** and exited normally.

| Measurement | Result |
|---|---:|
| RSS at start | 7,464 KB |
| Early cache peak | 9,708 KB |
| RSS at end | 8,892 KB |
| Available memory | 75,320–78,176 KB |

The RSS value rose during initial loading and cache work, then ended below its peak. That is not a steadily rising leak pattern. It is one run, so it should be treated as a reproducible starting point—not proof of lifetime stability.

## What is still not proven

- A 30-minute run does not prove multi-day memory or battery behavior. Longer repeated runs are needed.
- The stock-Onion comparison run was short and did not record usable battery data, so no battery-life claim should be made from it.
- PocketOS is currently tested and supported on the Miyoo Mini Plus only.
- SD-card/reader failures are separate from launcher behavior. Always safely eject an SD card and retain a backup.

## Reproduce the current test

1. Install a tagged release and verify its `manifest.sha256`.
2. In Onion Terminal, run:

   ```sh
   sh /mnt/SDCARD/pocketos-stress-test.sh 30
   ```

3. Press **MENU** once to leave Terminal. PocketOS starts the queued test and returns to Onion when the duration ends.
4. On a computer, run:

   ```sh
   python3 pocketos-health-report.py /path/to/your/SD-card
   ```

Include the PocketOS release tag, device model, Onion version, exact duration, and redacted logs when reporting a different result.
