# Kisara's Home Server

I'm an 18-year-old sixth form student who started building this home server when I was 14, using limited equipment and learning as I went. This repository is a beginner-friendly record of what I built, what I learned, and how you can do it too with your own hardware and a willingness to experiment.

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
| Network | Ethernet; remote access via Tailscale (no addresses or ports published) |
| Power / cooling | Standard cooling fan; power details not confirmed |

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

| Service | Purpose |
| --- | --- |
| Home Assistant | Home Assistant OS in a TrueNAS VM; tablet dashboard with device controls and energy/media views |
| Glances | System monitoring |
| Homepage | Home-server dashboard |
| Immich | Photo and video library |
| Jellyfin | Media server |
| n8n | Workflow automation |
| Nextcloud | File sync and collaboration |
| Prowlarr | Indexer management |
| qBittorrent | BitTorrent client |
| Radarr | Movie library automation |
| Seerr | Media request management |

A single motion-triggered automation combines an audible alert with workstation protection. Sensor locations and exact trigger details are omitted from this public overview.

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

Remote access is through Tailscale. Hostnames, URLs, IP addresses, and ports are intentionally omitted.

## Maintenance and monitoring

<!-- Updates, health checks, alerts, drive replacement, and routine maintenance. -->

## Lessons learned

<!-- What worked, what did not, and what you would change next time. -->

## Troubleshooting

<!-- Common issues and safe, reproducible steps to diagnose them. Redact logs before sharing. -->

## Photos and diagrams

![TrueNAS Apps list, captured 2026-12-17](assets/truenas-apps.png)

*The screenshot is cropped to omit account details, port information, and live resource metrics.*

![Homepage dashboard with network details removed](assets/homepage-dashboard.png)

*Public network details and live system metrics have been removed.*

## License

<!-- Choose a license if you want others to reuse this documentation or its examples. -->