# Validation and release process

PocketOS releases are built as small, checkable packages. Automated checks reduce common packaging and integration mistakes, but they do not replace testing on a real Miyoo Mini Plus.

## What the historical release process checks

The archived PocketOS release process checked the following before writing a release archive:

| Check | What it protects against |
|---|---|
| Exact Onion runtime baseline hash | Patching an unknown runtime layout |
| Pinned Miyoo Mini toolchain | An accidental host or incompatible build environment |
| Shell syntax check | A broken runtime hook |
| Launcher, installer, runtime, and packaging tests | Regression in recovery and install behavior |
| File manifest generation and verification | Missing or unexpectedly changed release files |
| ZIP integrity test | A corrupt downloadable archive |
| External SHA-256 checksum | Independent archive verification |

The v1.2.0 archive also added a reproducible host-side interface renderer. It builds representative Onion-style data, renders all five primary screens, and rejects blank or duplicate output. This is a presentation smoke test; it is not a substitute for device testing.

## Testing levels

PocketOS uses three useful kinds of evidence:

| Level | Example | What it can show | What it cannot show |
|---|---|---|---|
| Automated | Runtime hook, installer, path handling, release-package checks | A known regression did not reappear in the tested source | Hardware behavior, SD-card quality, or battery life |
| Host rendering | All five primary launcher views render with representative data | A view is not blank and the screens differ | Exact handheld performance or readability |
| Device run | A timed launcher stress test and local health report | A particular device/run did not crash or show an obvious memory trend | Lifetime stability or results on every device |

Use the language carefully: a passed test is evidence for the behavior it exercised, not a blanket promise that no future problem is possible.

## Reproducing a release check

After downloading a release ZIP, extract it and run:

```sh
sha256sum -c manifest.sha256
```

Then install only after the check succeeds. Keep the release tag with any bug report; it connects the installed files to a specific public source revision.

For real-device monitoring and the reproducible stress-test procedure, use [Health monitoring](Health-Monitoring). The recorded 30-minute PocketOS run and its limits are described in [Development and incident history](Development-and-Incident-History).

## Release evidence and privacy

Release manifests and checksums are safe to publish. Raw SD-card diagnostic logs are different: they can include a device serial number or local file path. PocketOS therefore documents redacted summaries and public tagged fixes rather than posting unreviewed personal logs.

When reporting a result, include:

1. PocketOS release tag and Onion version.
2. Miyoo model and test duration.
3. The exact test command and whether the test completed.
4. Redacted diagnostics, if relevant.

## Future improvements that are not claimed as shipped

Archived design notes propose more hardening: a machine-readable environment contract, visible renderer-check skip reporting, per-release evidence records, an installer dry-run/audit mode, and a compatibility matrix. These are useful ideas, but they are **not presented as current release features** until they are implemented, connected to the release flow, and tested.
