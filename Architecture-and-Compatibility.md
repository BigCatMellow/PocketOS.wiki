# Architecture and compatibility

PocketOS is a **launcher layer for Onion OS**, not a replacement operating system. It changes the screen you use to choose games; Onion continues to provide the emulator configuration, game folders, saves, Apps, device settings, and the underlying game-launch behavior.

This separation is intentional. It keeps PocketOS small and means that a launcher problem should not put a user's saves or their normal Onion menu at risk.

## What runs where

| Part | Responsible software |
|---|---|
| PocketOS five-section interface, themes, fonts, Favorites presentation, library presentation | PocketOS |
| Emulators, game launch configuration, save files, Apps, package management, device settings | Onion OS |
| Device firmware and bootloader | Neither PocketOS nor Onion's launcher hook changes these |

PocketOS was initially built against Onion **4.3.1-1**. The archived release manifest records the exact upstream archive hash, stock runtime hash, and a pinned Miyoo Mini build toolchain. That is a compatibility record, not a claim that every Onion version or every Miyoo model is automatically supported.

## How startup stays recoverable

During installation, PocketOS adds a small managed launcher block to Onion's runtime script. Before doing so, the installer creates this backup on the SD card:

```text
.tmp_update/runtime.sh.before-pocketos
```

The hook is *fail-open*:

1. It tries to start PocketOS.
2. If PocketOS is missing or exits with an error, it records that failure.
3. It starts Onion's normal `MainUI` for the rest of that boot instead.
4. The temporary failure marker is under `/tmp`, so a reboot clears it.

Uninstall removes only the managed launcher block and restores the original Onion launch block. It is designed to leave unrelated runtime customizations alone.

PocketOS does not flash firmware, modify the bootloader, rewrite ROM folders, or alter save files.

## Compatibility boundaries

- **Supported device:** Miyoo Mini Plus.
- **Prerequisite:** Onion OS must already be installed and booted successfully.
- **Release matching:** install the GitHub release ZIP that matches its tag and verify its `manifest.sha256` file.
- **Custom Onion runtimes:** a launcher hook depends on the shape of Onion's runtime script. An unexpected or heavily modified runtime may be rejected rather than patched blindly.
- **Other hardware:** do not treat a successful experiment on another Miyoo device as supported compatibility.

## Why PocketOS does not own game launching

PocketOS deliberately follows Onion's emulator and ROM-path rules instead of inventing a second launcher format. Historical fixes included matching Onion's ROM command quoting and rejecting paths that are too long rather than silently truncating them. This reduces the chance that the launcher presents a game differently from the system that actually runs it.

For everyday usage, see [Controls](Controls), [Your Game Library](Your-Game-Library), and [Troubleshooting](Troubleshooting). For the release and recovery evidence behind this design, see [Safety, logs, and release notes](Safety-and-Release-Notes).
