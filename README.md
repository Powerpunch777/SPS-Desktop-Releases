# SPS Desktop Releases

> The first Core installer must omit Default Memory, Team Workplane, and internal Discovery/Builder. Publication is subject to the signed release gates below. The entries under Current release record describe published history.

SPS is Redon's local-first Desktop workspace for teams building AI-assisted projects with control over their project sources and tools. This repository's attached GitHub Releases are the official stable installer and automatic-update channel for SPS Desktop.

## Current release record

As of November 12, 2026, `v0.4.85` is the latest non-withdrawn official release listed here. `v0.4.86` was withdrawn after provenance and signing review; its installer is retained for investigation and its `latest.yml` was removed. The current source development candidate `0.4.137` is not a stable installer.

Check the [Releases page](https://github.com/Powerpunch777/SPS-Desktop-Releases/releases) for the current supported build and assets. A stable Windows update release is produced as one signed build and may include:

- `SPS-Desktop-Setup-<version>.exe`
- `SPS-Desktop-Setup-<version>.exe.blockmap`
- `latest.yml` update metadata
- `sps-release-manifest.json` and version-matched optional runtime packs

The release pipeline generates the update metadata and hashes from the fixed build. Do not mirror individual files or edit metadata by hand.

## Release channel boundaries

Stable releases must come from fixed SPS Source, Core, SDK, and extension revisions, pass the release gates, and have a valid Windows Authenticode signature. A Preview build or its installation evidence does not qualify a stable release.

Installation-test builds are published separately in [SPS Desktop Preview](https://github.com/Powerpunch777/SPS-Desktop-Preview/releases). Do not upload credentials, certificates, private workspaces, invitations, logs, or customer files to release discussions. For product access and feedback, visit the [SPS product page](https://redongames.com/sps/).
