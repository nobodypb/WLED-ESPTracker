# WLED with ESPTracker

This repository hosts firmware updates for the ESPTracker build of
[WLED](https://github.com/WLED/WLED). It is an independent distribution.
Only published [releases](https://github.com/nobodypb/WLED-ESPTracker/releases)
are available for installation.

## Compatibility

Use the OTA binary only on a device already running the same ESPTracker
profile. Check `/json/info` before updating.

| Field | Required value |
| --- | --- |
| `repo` | `nobodypb/WLED-ESPTracker` |
| `release` | `ESPTracker-S3_4M_none` |

This profile targets ESP32-S3 with a 4 MiB partition layout, two 1.5 MiB
application slots and no PSRAM. Back up the WLED configuration and presets
before updating. The application binary is unsuitable for initial
provisioning or changing the partition layout.

## Versions

The release notes identify the upstream WLED version. The final number
in the channel version is ten times the upstream patch number plus the
ESPTracker revision. For example, channel 16.0.10 corresponds to WLED
16.0.1 with revision 0. Check the downloaded binary against SHA256SUMS.

WLED is copyright Christian Schwinne and individual WLED contributors.
See the [upstream licence](https://github.com/WLED/WLED/blob/main/LICENSE).
