# Gondosystems

**English** | [Português](https://github.com/gondosystems/gondosystems/blob/main/README.pt.md)

Ground control software for drones — built on Qt 6, QML, and MAVLink.

A cross-platform ground control station (GCS) for MAVLink-compatible and
custom airframes. One codebase targets Android, iOS, and desktop.

## Wildlife monitoring & conservation

A core use case for this GCS is conservation field operations in the
Zambezi:

- **Anti-poaching patrols** — waypoint patrol grids over high-risk areas
- **Aerial game counts** — lawnmower transect surveys for population estimates
- **Waterhole & pan monitoring** — scheduled observation flights in dry season
- **Radio-collared animal tracking** — guided flight toward beacon coordinates
- **Rapid response** — manual FPV investigation of ranger reports

Field realities drive the design: offline map tiles (no cell coverage in the
bush), MAVLink over long-range radio modems, thermal-capable video pipeline,
and tlog flight logging for post-mission reporting.

## Projects

| Project | Description | Status |
|---------|-------------|--------|
| **gondosystems-gcs** | Qt 6 / QML ground control station: FPV HUD, virtual sticks, mission planning, telemetry, protocol-adapter architecture (MAVLink first) | In development |

## Open source we build on

- [mavlink/mavlink](https://github.com/mavlink/mavlink) — the protocol
- [ArduPilot/ardupilot](https://github.com/ArduPilot/ardupilot) — flight stack + SITL simulator
- [mavlink/qgroundcontrol](https://github.com/mavlink/qgroundcontrol) — reference GCS architecture
- [qt](https://www.qt.io) — Qt 6 / QtQuick / QtLocation

## Stack

Qt 6 · QML · C++17 · CMake/Ninja · MAVLink (common + ardupilotmega) · GStreamer

## Contributing

Open an issue or discussion on any repo. The GCS is currently in early
development — the mock-adapter architecture makes it possible to build and
test the full UI without hardware.
