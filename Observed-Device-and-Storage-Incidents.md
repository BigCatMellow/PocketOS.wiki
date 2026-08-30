# Observed device and storage incidents

This page summarizes the retained diagnostics from a real Miyoo Mini Plus / SD-card test campaign. It is deliberately specific about what the logs prove, what they suggest, and what remains unknown. It does not publish raw logs because they can contain local ROM paths or device identifiers.

## Short version

The retained evidence shows **three separate classes of event**:

1. A few PocketOS monitoring/test issues that were identified and fixed in tagged releases.
2. Onion's idle power timer turning off an unattended baseline run; this is a power-policy event, not a PocketOS crash.
3. Repeated SD-card/reader disconnects and FAT filesystem warnings on the host computer. This is a storage-path problem and is not evidence that PocketOS flashed or damaged the Miyoo.

No retained PocketOS debug log from this campaign contains a segmentation fault, fatal startup error, or a recorded launcher crash. The logs instead show complete startup followed by lines such as “PocketOS exiting normally.” That does not prove the launcher can never fail; it means the available logs do not support a claim that it caused the observed card mount failures.

## Confirmed observations

| Observation | Evidence | Interpretation |
|---|---|---|
| PocketOS starts normally | Retained debug sessions completed system/game/font/theme loading in roughly 0.8 seconds and entered the main loop. | The captured sessions did not fail during startup. |
| PocketOS exits normally when opening an App | Debug logs record normal exits from the Apps path and the runtime then starts the requested App/MainUI path. | Normal launcher handoff, not a crash record. |
| Early health records contained `-1` memory values | The preserved pre-v1.2.6 health CSV has `rss_kb=-1` and `mem_available_kb=-1`. | A telemetry parser issue, fixed in v1.2.6; it did not establish a memory leak. |
| A Terminal-started stress run initially did not complete | Runtime/debug evidence showed the launcher process handoff conflicted with Terminal ownership. | Fixed in v1.2.7 by queuing the run and starting it after Terminal closes. |
| An unattended Onion baseline stopped after about six minutes | The baseline CSV contains about six minute samples; Onion’s configured idle behavior was five minutes. | Idle power timeout, not a launcher crash. The monitor now uses a temporary keep-awake flag for matched unattended baseline runs. |
| The stock Onion monitor sometimes returned `-1` for battery | Samples have valid memory values but unavailable battery values. | The tested hardware/kernel did not expose battery capacity at either supported sysfs path; this is missing telemetry, not measured battery drain. |
| The card repeatedly became unavailable to the host | Kernel records repeatedly report the removable device capacity changing from its normal size to zero. | The computer lost the storage device connection. |
| The filesystem was repeatedly marked unclean | On each reconnect, the host FAT driver reported that the volume was not properly unmounted and advised a filesystem check. | Existing damage/unclean removal must be repaired and the card/reader treated as unreliable until proven otherwise. |

## Storage incident detail

During the test campaign, the host kernel recorded a repeated sequence:

1. The SD card appeared at its normal capacity.
2. The host reported a capacity change to zero (the storage device disappeared).
3. On reconnect, the FAT driver reported that the volume was not properly unmounted and that some data might be corrupt.
4. The card was mounted read-only with `errors=remount-ro` after further trouble.

This pattern is consistent with an unreliable card, adapter, reader, cable/USB connection, or an already-damaged FAT filesystem. It does **not** identify one component with certainty, and it does not demonstrate that PocketOS caused the failure. PocketOS operates on files on the SD card; it does not flash the bootloader or firmware.

### What should happen before further release testing

1. Copy the card’s contents to a known-good backup while it is readable.
2. Use a different, reputable SD reader/adapter.
3. Run a non-destructive filesystem check first; repair only after a backup exists.
4. If the warning or disconnect repeats with a second reader, replace the card.
5. Do not use a card that repeatedly remounts read-only as evidence for or against launcher stability.

## Older Onion package-install warning

The retained `install.log` contains an older Onion package-install sequence in which `onion.pak` was initially present, then unavailable while a later extraction step expected it. The installer itself warned that the build could report completion even though that extraction had failed.

This is evidence of an incomplete **Onion package/update** operation from an earlier point in the card’s history. It is not a PocketOS launcher log and should not be attributed to PocketOS. A separate shared-key initialization message also appears in that log; graphics initialization continued after it, so the retained record does not establish it as a fatal boot error.

## What did not boot, and what the evidence says

| Reported symptom | Available evidence | Best conclusion |
|---|---|---|
| “The Onion test turned itself off” | Baseline samples stop after the expected idle window; no PocketOS crash entry accompanies it. | Onion idle power policy stopped an unattended run. |
| “The SD card stopped working / became read-only” | Host capacity-loss and FAT unclean-mount records recur across reconnects. | Storage connection/filesystem problem; hardware component not yet isolated. |
| “PocketOS did not return after an App/test” | Some runtime lines say a temporary command file was absent after a normal App handoff. | The available entries are normal “no queued command” paths; they are not a recorded PocketOS fatal error. |
| Historical `pocketOS.failed-*` binary copies exist | Backup filenames exist, but no matching retained failure log or incident report explains them. | Unknown historical context. The wiki does not infer a cause from a filename. |

## Evidence boundaries

- A normal exit in a retained log is not proof that every future run will be normal.
- A filesystem warning is not proof that the card itself, rather than the reader, is at fault.
- Missing battery telemetry means no battery-life conclusion can be drawn from that run.
- Raw paths, serial-like identifiers, and personal game data are intentionally omitted from this page.

For launcher-specific fixes and their retests, see [Development and incident history](Development-and-Incident-History). For the architecture that preserves stock Onion fallback and avoids firmware changes, see [Architecture and compatibility](Architecture-and-Compatibility). For the test protocol and its limits, see [Health monitoring](Health-Monitoring).
