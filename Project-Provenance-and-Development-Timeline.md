# Project provenance and development timeline

This is the detailed engineering narrative for PocketOS. It is intended for people who want to understand where the project came from, what changed as it matured, and how to distinguish a released feature from an experiment or a work-in-progress.

PocketOS began as a launcher experiment on top of Onion OS. It has never been intended to replace Onion's emulators, saves, system settings, package management, or firmware. Its work has concentrated on launcher presentation, launch integration, install/recovery behavior, desktop setup tools, and release validation.

## How this history was assembled

The timeline uses three kinds of retained evidence:

| Evidence | What it can establish |
|---|---|
| Archived release ZIPs, READMEs, manifests, and SHA-256 files | What a particular packaged release claimed and contained |
| Retained source history and test/build scripts | The development work recorded in that source tree |
| Tagged public releases and issue/test summaries | What was published and later exercised on hardware |

The project does **not** treat an idea, a local tool, or an untagged commit as a public release. Equally, absent archive material is reported as a gap rather than guessed at. Raw personal SD-card logs are not published because they may contain local paths or device identifiers.

## Phase 1: launcher experiments

The oldest retained package is called **v27**. It used a horizontal carousel and submenus. It demonstrates that PocketOS began as an attempt to make Onion feel more like a purpose-built handheld interface, but it is not the design used today.

The first retained named release, **v1.0**, moved toward a compact vertical-list launcher. Its archived README records library browsing, genre browsing from existing Onion game-list data, Recents, Favorites, Apps, device/settings panels, themes, fonts, and screenshots. It also documents a historical control choice in which Right could select an entry. That choice was later removed from game-launch paths after it proved too easy to trigger games accidentally.

Read [Early release history](Early-Release-History) for the preserved v27/v1.0 details.

## Phase 2: first setup and launcher refinements

The retained workbench history records a burst of practical changes around the original v1.0 work. These records describe development activity; they are not presented as separate public releases unless a matching release package exists.

| Area of work | Recorded direction |
|---|---|
| Setup experience | Improved Onion detection, clearer instructions, update checking, and platform packaging for the installer. |
| Library interaction | Added Y-button favorite toggling and a star indicator; later added direct game options and corrected Browse system matching. |
| Apps coverage | Added entries for Onion tools that were missing from the custom launcher, such as Boot Logo, Advanced Menu, Filter, Green Mode, Guest Mode, and ROM Scripts. |
| Diagnostics | Added structured session logging, timestamps, crash-signal logging, state tracing, and bounded log rotation. |
| Desktop tooling | Unified ROM import and genre workflow, then revised the installer interface several times after review and runtime failures. |
| Distribution fixes | Addressed terminal relaunch behavior, paths containing spaces, Python shared-library packaging, and installer layout issues. |

This phase matters because it shows the project was not only changing colors and screens: it was repeatedly correcting handoff, packaging, and setup problems that affect whether a user can safely install and recover from a launcher change.

## Phase 3: v1.1 safety and reproducibility

**v1.1.0** is the first retained release with a formal reproducibility record. It was made as an overlay over the verified Onion 4.3.1-1 archive, recorded the expected runtime and toolchain, and included an installer/uninstaller designed to preserve unrelated Onion runtime customization.

The central design decision was *fail-open recovery*. If PocketOS cannot start, the runtime starts stock Onion `MainUI` instead for that boot. The temporary failure state lives in `/tmp`, so it does not become a permanent boot setting. This is why deleting the PocketOS binary or encountering a launcher failure should still leave a route back to Onion rather than affecting saves, emulators, or firmware.

v1.1 also recorded fixes for command quoting, Most Played resolution, oversized path handling, interruption-safe writes, cursor bounds, canceled theme previews, font cache refreshes, and screenshot allocation failure. Its build process rejected warnings, PIE executables, and binaries requiring an unsupported glibc version; it produced a deterministic archive, per-file manifest, ZIP integrity check, and external SHA-256 checksum.

The detailed facts and archived hashes are on [Early release history](Early-Release-History). The operational recovery model is on [Architecture and compatibility](Architecture-and-Compatibility).

## Phase 4: the v1.1-to-v1.2 transition

The retained archives contain v1.1.0 and v1.2.0, but no distinct packaged v1.1.x release between them. The retained workbench history does show the development path:

1. Library navigation was polished.
2. A Most Played view sorted by play time was added.
3. The source was synchronized into a sectioned home/menu model.
4. The v1.2 release presentation was refreshed, followed by appearance and theme refinements.

The absence of a separate package is important. The wiki does not make a fictional “v1.1.1” release history just to make the timeline look continuous.

## Phase 5: v1.2 launcher redesign and appearance work

**v1.2.0** reorganized the launcher around five main categories: Most Played, Browse, Library, Favorites, and Settings. It put Apps, device settings, information pages, and Sleep under Settings; separated shoulder-button category movement from paging; showed real library counts; shortened system names where appropriate; and added direct Favorite/options actions in Browse.

The retained source history after the v1.2 refresh records presentation work rather than a change in the core Onion relationship: the default moved toward warm off-white surfaces and atomic-purple accents; light and dark appearance modes were introduced; and theme accents were made more visibly distinct. The current user-facing theme/font choices are documented in [Themes and Fonts](Appearance).

v1.2 also introduced a reproducible host renderer. It assembles representative Onion-style data, renders the primary views, and rejects blank or duplicate results. This catches an entire class of presentation regressions before the software is put on an SD card.

## Phase 6: public tagged fixes after v1.2

The later tagged sequence focused on concrete reports and reproducible monitoring:

| Release | Why it matters |
|---|---|
| v1.2.1 | Removed Right D-pad game launch behavior. |
| v1.2.2 | Added bounded, opt-in, local-only health logging. |
| v1.2.3 | Added a timed PocketOS stress-test runner. |
| v1.2.4 | Added a separate stock-Onion baseline monitor. |
| v1.2.5 | Added paired PocketOS/Onion reporting using matching fields and sample intervals. |
| v1.2.6 | Corrected `/proc` parsing after early logs showed unavailable memory values. |
| v1.2.7 | Corrected the Terminal-to-launcher handoff for timed tests. |
| v1.2.8 | Keeps Onion awake only during a requested active stress run. |

The evidence, observed results, and limitations for these fixes are recorded in [Development and incident history](Development-and-Incident-History). In particular, the successful 29-minute-59-second PocketOS stress run is evidence against an obvious short-run steadily growing RSS pattern—not proof that every device, SD card, battery, or multi-day session is problem-free.

## What is intentionally outside PocketOS's scope

- Replacing Onion's emulators, save system, or package manager.
- Flashing the Miyoo firmware or bootloader.
- Claiming support for hardware that has not been tested and released as supported.
- Uploading telemetry or publishing unredacted device logs.
- Calling a one-off local test a general battery-life guarantee.

## What a careful reviewer can verify

1. Download a tagged release and check `manifest.sha256`.
2. Match the installed ZIP to its public tag, not to an untagged branch.
3. Review the runtime hook, installer, tests, and release workflow in the source.
4. Reproduce a timed launcher test and inspect the local report.
5. Use matching brightness, Wi-Fi state, volume, card, and duration for any PocketOS/stock-Onion comparison.
6. Report contrary evidence with a release tag and redacted logs.

This process is deliberately more useful than a claim that software can never fail: it gives users a way to inspect, reproduce, and challenge the project’s safety and stability claims.
