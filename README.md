# Kisara's Home Server

I'm an 18-year-old sixth form student who started building this home server when I was 14, using limited equipment and learning as I went. This repository is a beginner-friendly record of what I built, what I learned, and how you can do it too with your own hardware and a willingness to experiment.

A public build log for documenting this home NAS/server: what it is made from, how it is configured, and what I learned building and maintaining it. This repository is a starter template; replace the prompts below with details you have reviewed and are comfortable sharing.

> **Before publishing:** Never commit passwords, tokens, private keys, recovery codes, personal files, or unredacted configuration backups. Review screenshots and examples for public IPs, private hostnames, usernames, and other identifying details. Use placeholders in public examples.

## Overview

A home server built and expanded over time, primarily used for media streaming with Jellyfin, photo management with Immich, and file sync with Nextcloud.

I started with a low-budget, second-hand setup at age 14, then kept adding hardware and learning from each part of the build. The server has since grown into a home platform for media, photos, files, smart-home controls, and automation.

The goal of this project is to show that a useful home server does not need to start expensive. A used PC, a little storage, and room to learn can be enough to begin.

I used to pay for iCloud and Google Drive for storage. I now use my own server for the same kind of photo and file storage, with Immich for my photo and video library and Nextcloud for file sync, so I no longer pay for either subscription.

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

The NAS runs on an older desktop Dell OptiPlex; the exact model is not yet known.

The starting setup had 8 GB of RAM and 1 TB of storage or less. The memory was expanded to 16 GB by adding a RAM stick sourced from another old computer. The system uses TrueNAS SCALE and has 16 GB of memory for its current mix of apps.

For a beginner, a useful starting point is a compatible used PC with at least 8 GB of RAM. A budget under £100 may be possible for the starting computer, while storage, drives, and future upgrades add to the cost.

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

1. Find a compatible used PC and check its CPU, RAM, storage, and power requirements.
2. Start with enough RAM for your intended apps; 8 GB is a basic starting point, but 16 GB is a more comfortable target for the current setup.
3. Install TrueNAS SCALE and create a small, clearly labeled test configuration before storing important data.
4. Configure storage, networking, and remote access carefully, keeping private addresses and ports out of public documentation.
5. Add apps one at a time and test backups before relying on the server for important photos or files.

## Storage and data protection

<!-- Describe the storage layout, redundancy (if any), snapshots, and recovery process. Redundancy is not a backup. -->

## Backups and recovery

No separate backup is currently configured. The two 1 TB data drives are striped, so the pool has no drive-failure redundancy; failure of either drive can result in loss of the pool.

The first backup priority is photos and videos. Important photos and documents should keep another copy on a separate external drive or cloud service before the NAS is considered a safe long-term home for them.

## Security and remote access

Remote access is through Tailscale. Hostnames, URLs, IP addresses, and ports are intentionally omitted.

## Maintenance and monitoring

The server is checked and used most days. Future documentation should cover updates, health checks, storage alerts, app backups, and drive replacement.

## Lessons learned

- Start small and add only the hardware and apps needed for your immediate use case.
- Check RAM, storage, and power requirements before buying used hardware.
- 8 GB of RAM was enough only for a minimal setup; the current app collection benefits from at least 16 GB.
- A striped storage pool provides no drive-failure redundancy.
- Backups are separate from the server: a NAS is not a backup unless important data also exists elsewhere.
- This project began with limited equipment and has grown through testing, learning, and gradual improvements.

## Troubleshooting

<!-- Common issues and safe, reproducible steps to diagnose them. Redact logs before sharing. -->

## Photos and diagrams

![TrueNAS Apps list, captured 2026-12-17](assets/truenas-apps.png)

*The screenshot is cropped to omit account details, port information, and live resource metrics.*

![Homepage dashboard with network details removed](assets/homepage-dashboard.png)

*Public network details and live system metrics have been removed.*

## License

<!-- Choose a license if you want others to reuse this documentation or its examples. -->