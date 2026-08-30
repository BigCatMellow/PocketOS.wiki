# Early release history: v27, v1.0, v1.1, and v1.2

This page records the early PocketOS material that still exists in local project archives. It separates **archived evidence** from assumptions: an archive, release README, manifest, checksum, or source-history entry is evidence; a gap in those materials is not filled in from memory.

## Before semantic versioning: v27

An archived package named **PocketOS v27** describes an experimental horizontal icon-carousel launcher for Onion. It used left/right carousel movement and per-item submenus. Its own README called it a Miyoo Mini/Mini+ build and described Onion 4.2-or-later as its prerequisite.

That package is preserved as an early interface experiment. It should not be read as the current support policy: current PocketOS documentation supports the Miyoo Mini Plus only, and current releases use the later list-first interface and recovery model.

## v1.0: first archived named release

The archived **v1.0** README describes PocketOS as a vertical-list launcher skin over Onion for the Miyoo Mini Plus. It retained Onion underneath and exposed Home, Library, genre browsing, Recents, Favorites, Apps, and Settings.

The v1.0 archive documents these user-facing capabilities:

- Theme and font selection (the archive described 37 themes).
- Device settings and an Onion-app launcher.
- Browse-by-genre using existing `miyoogamelist.xml` data.
- UI screenshots using the L1 + L2 + R1 + R2 combination.
- Device/About information panels.

The historical controls document said Right could select an item. That behavior was later removed from game-launch paths because it was too easy to launch a game unintentionally; modern PocketOS requires **A** to launch.

## v1.1: safety and reproducibility pass

The v1.1.0 archive is the first preserved release with a formal manifest, a separate installer/uninstaller, release checksums, and a detailed changelog. It was built as a downstream overlay on the verified Onion **4.3.1-1** source archive.

Its manifest records:

| Input | Archived value |
|---|---|
| Onion source archive SHA-256 | `5f80c6676532a199de37e932e87c6a41c518e072f31d326b125424e2bbf50517` |
| Stock Onion runtime SHA-256 | `a8d77dcd316bc2a323b1e015aaf4b7682d2fed677af9cdadbc00e48881425d6e` |
| PocketOS v1.1 release ZIP SHA-256 | `0f39c0486f61f3e30038a3900d479c02a7ffa01fd990ff475257cc35efb3769c` |
| Build toolchain | Pinned Miyoo Mini container image, recorded in the manifest |

### What v1.1 changed

| Area | Recorded work |
|---|---|
| Recovery | Added a fail-open launcher: if PocketOS is missing or fails, stock Onion `MainUI` starts for that boot. |
| Install/uninstall | Added a standalone installer that targets a separately mounted SD card, saves the original runtime launch block, and restores only the managed block during uninstall. |
| Game launch correctness | Resolved Most Played entries through Onion emulator configuration and matched Onion's ROM-path quoting rules. |
| Safer failure behavior | Rejects paths that are too long rather than silently truncating emulator, ROM, game, or save paths. |
| Interrupted writes | Made Favorites, launch commands, themes, and font settings atomic where partial writes could leave broken state. |
| Interface fixes | Corrected Favorites cursor bounds, theme cancellation, font-cache invalidation, and screenshot allocation-failure handling. |
| Build/release checks | Treated compiler warnings as errors; rejected PIE binaries and binaries requiring glibc newer than 2.17; added ABI, launcher, installer, packaging, checksum, and release tests. |

The v1.1 build script also generated deterministic archive timestamps, a per-file `manifest.sha256`, ZIP integrity validation, and an external archive checksum. These facts are the basis for the current [architecture and compatibility](Architecture-and-Compatibility) and [validation](Validation-and-Release-Process) documentation.

## What happened between v1.1 and v1.2?

The inspected archive set contains a v1.1.0 package and a v1.2.0 package, but **no separately packaged or tagged v1.1.x release between them**. We therefore do not invent intermediate public version numbers or claims.

The later workbench source history does show iterative development leading into the v1.2 interface: library-navigation polishing, a Most Played view sorted by play activity, installer work, missing Onion-app entries, Favorites improvements, Browse/game-options fixes, UI logging, and theme/appearance refinements. Those commits are evidence of development activity, but unless they correspond to a published tagged package they are not described as user-installable releases.

## v1.2: launcher redesign

The v1.2.0 archive rebuilt the primary launcher around five top-level categories: **Most Played, Browse, Library, Favorites, and Settings**. It moved Apps, full device settings, device information, PocketOS information, and Sleep into Settings; reserved L1/R1 for category switching and L2/R2 for paging; added real library counts; and added direct Browse favorites/options actions.

It also added a reproducible host renderer with representative Onion-style data and checks that each of the five primary screens is nonblank and distinct.

For subsequent tagged releases and real-device incidents, read [Development and incident history](Development-and-Incident-History).
