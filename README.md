# Kisara's Home Server

A public build log for documenting this home NAS/server: what it is made from, how it is configured, and what I learned building and maintaining it. This repository is a starter template; replace the prompts below with details you have reviewed and are comfortable sharing.

> **Before publishing:** Never commit passwords, tokens, private keys, recovery codes, personal files, or unredacted configuration backups. Review screenshots and examples for public IPs, private hostnames, usernames, and other identifying details. Use placeholders in public examples.

## Overview

A home server built and expanded over time, primarily used for media streaming with Jellyfin, photo management with Immich, and file sync with Nextcloud.

## At a glance

| Area | Details |
| --- | --- |
| NAS platform / OS | TrueNAS SCALE 27.0.1 |
| CPU / memory | Intel Core i5-3470 @ 3.20 GHz; 16 GB RAM (Glances reports 15.5 GiB visible) |
| Storage | 2 × 1 TB drives configured as a stripe (no drive-failure redundancy); separate 256 GB SSD for the TrueNAS SCALE system |
| Network | <!-- general topology only; do not publish public IPs or sensitive details --> |
| Power / cooling | <!-- optional --> |

## Initial observations

The Glances dashboard was checked on 2026-12-17 and reports:

- 4 CPU cores visible to the monitored environment
- 15.5 GiB total memory visible to the monitored environment
- Intel GPU monitoring detected
- Glances 5.0.0

These are dashboard observations, not confirmed physical specifications; the monitored system may be a container or virtual machine. Hostname, IP address, port, process details, and live usage readings are intentionally omitted.
## Hardware

The NAS runs on an older Dell OptiPlex; the exact model is not yet known.

## Software and services

| Service | Purpose | Notes |
| --- | --- | --- |
| Glances | System monitoring | Running when checked in TrueNAS Apps (2026-12-17) |
| Homepage | Home-server dashboard | Running when checked in TrueNAS Apps (2026-12-17) |
| Immich | Photo and video library | Running when checked in TrueNAS Apps (2026-12-17) |
| Jellyfin | Media server | Running when checked in TrueNAS Apps (2026-12-17) |
| n8n | Workflow automation | Running when checked in TrueNAS Apps (2026-12-17) |
| Nextcloud | File sync and collaboration | Running when checked in TrueNAS Apps (2026-12-17) |
| Prowlarr | Indexer management | Running when checked in TrueNAS Apps (2026-12-17) |
| qBittorrent | BitTorrent client | Running when checked in TrueNAS Apps (2026-12-17) |
| Radarr | Movie library automation | Running when checked in TrueNAS Apps (2026-12-17) |
| Seerr | Media request management | Running when checked in TrueNAS Apps (2026-12-17) |

## Architecture

<!-- Add a simple diagram of the major components and data flow. Keep addresses, hostnames, and access details generic. -->

```text
[Clients] --> [Home network] --> [NAS / services] --> [Storage]
```

## Setup

1. <!-- Prepare hardware and install the operating system. -->
2. <!-- Configure storage and networking. -->
3. <!-- Install and configure services using sanitized examples. -->
4. <!-- Verify backups and recovery before relying on the system. -->

## Storage and data protection

<!-- Describe the storage layout, redundancy (if any), snapshots, and recovery process. Redundancy is not a backup. -->

## Backups and recovery

No separate backup is currently configured. The two 1 TB data drives are striped, so the pool has no drive-failure redundancy; failure of either drive can result in loss of the pool. Keep another copy of important data on a separate device or service before treating this NAS as its only home.

## Security and remote access

Remote access is through a private VPN or tailnet; the specific product is not yet confirmed. Hostnames, URLs, IP addresses, and ports are intentionally omitted.

## Maintenance and monitoring

<!-- Updates, health checks, alerts, drive replacement, and routine maintenance. -->

## Lessons learned

<!-- What worked, what did not, and what you would change next time. -->

## Troubleshooting

<!-- Common issues and safe, reproducible steps to diagnose them. Redact logs before sharing. -->

## Photos and diagrams

<!-- Add reviewed images with identifying details removed. -->

## License

<!-- Choose a license if you want others to reuse this documentation or its examples. -->