# Kisara's Home Lab

I'm an 18-year-old sixth form student who started building this home server when I was 14, using limited equipment and learning as I went. This repository is a beginner-friendly record of what I built, what I learned, and how you can do it too with your own hardware and a willingness to experiment.

A public build log documenting what this home server is made from, how it is configured, and what I have learned building and maintaining it.

> **Before publishing:** Never commit passwords, tokens, private keys, recovery codes, personal files, or unredacted configuration backups. Review screenshots and examples for public IPs, private hostnames, usernames, and other identifying details. Use placeholders in public examples.

## Overview

A home server built and expanded over time, primarily used for media streaming with Jellyfin, photo management with Immich, and file sync with Nextcloud.

I started at 14 with an old PC and a small budget, mainly wanting to experiment. I built it up gradually, reusing parts from other computers and adding one service at a time. Tailscale was my first app; after that I added Home Assistant to control devices in one place, then Immich, Jellyfin, and Nextcloud.

The goal of this project is to show that a useful home server does not need to start expensive. A used PC, a little storage, and room to learn can be enough to begin.

I used to pay for iCloud and Google Drive. I exported and downloaded my photos from iCloud and Google Photos, uploaded them to Immich, and checked that my library was there before cancelling. I now use my own server for my photos and files, and no longer pay for either subscription. Immich is the service I use most, and moving my photo library is the part of the project I am most proud of.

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

The early setup had 8 GB of RAM and 1 TB of storage or less. With only 8 GB, I initially ran Tailscale; I later added a RAM stick from another old computer to reach 16 GB, which my current apps need. I also added a second 1 TB drive that came from another old computer.

For a beginner, I would start with a compatible used PC under £100 if possible and use what is already available. My own upgrades have mostly come from reused or free parts.

## Software and services

| Service | Purpose |
| --- | --- |
| Home Assistant | Home Assistant OS in a TrueNAS VM; tablet dashboard with device controls and energy/media views |
| Glances | System monitoring |
| Homepage | Home-server dashboard |
| Immich | Photo and video library; the service I use most |
| Jellyfin | Media server |
| n8n | Workflow automation |
| Nextcloud | Accessing TrueNAS files through a web interface instead of SMB, including remotely over Tailscale |
| Prowlarr | Indexer management |
| qBittorrent | BitTorrent client |
| Radarr | Movie library automation |
| Seerr | Media request management |
| Tailscale | Private remote access to server apps without opening ports to the public internet |

A single motion-triggered automation combines an audible alert with workstation protection. Sensor locations and exact trigger details are omitted from this public overview.

## Home Assistant dashboard

The Home Assistant sidebar showed these views and panels: Tablet, Map, Overview, Energy, Activity, History, Atlas, go2rtc, Media, PadSpan HA, Spatial Context, Tailscale, Terminal, and To-do lists. These are labels visible in the dashboard, not a verified list of configured integrations.
## Architecture

<!-- Add a simple diagram of the major components and data flow. Keep addresses, hostnames, and access details generic. -->

```text
[Clients] --> [Home network] --> [NAS / services] --> [Storage]
```

## Setup

1. Find a compatible used PC and check its CPU, RAM, storage, and power requirements.
2. Start with enough RAM for your intended apps; 8 GB is a basic starting point, but 16 GB is a more comfortable target for the current setup.
3. Download the [TrueNAS SCALE / Community Edition ISO](https://www.truenas.com/download/) and use it to install TrueNAS. Create a small, clearly labeled test configuration before storing important data.
4. For Home Assistant in a TrueNAS VM, use the official [Home Assistant OS KVM installation guide](https://www.home-assistant.io/installation/linux/) to download its VM image. It is a QCOW2 image, not an ISO.
5. Configure storage, networking, and remote access carefully, keeping private addresses and ports out of public documentation.
6. Add apps one at a time and test backups before relying on the server for important photos or files.

## Storage and data protection

The two 1 TB data drives are currently striped, so the pool has no drive-failure redundancy. I am researching adding more drives and moving to a redundant pool. Redundancy can help protect against a drive failure, but it does not replace a separate backup.

## Backups and recovery

No separate backup is currently configured. The two 1 TB data drives are striped, so the pool has no drive-failure redundancy; failure of either drive can result in loss of the pool.

The first backup priority is photos and videos. Important photos and documents should keep another copy on a separate external drive or cloud service before the NAS is considered a safe long-term home for them.

## Security and remote access

I use Tailscale to reach services such as Home Assistant and Nextcloud remotely without opening ports to the public internet. Hostnames, URLs, IP addresses, and ports are intentionally omitted.

## Maintenance and monitoring

I use the server's services most days. Future documentation can cover routine updates, drive health checks, storage alerts, app backups, and drive replacement as I build out a maintenance routine.

## Lessons learned

- Start small and add only the hardware and apps needed for your immediate use case.
- Use what you have and add apps one at a time to solve needs that matter to you.
- Check RAM, storage, and power requirements before buying used hardware. 8 GB of RAM was enough for my initial Tailscale-only setup; my current apps need at least 16 GB.
- Reusing a RAM stick and a hard drive from old computers helped me expand without buying every part new.
- I found the TrueNAS interface difficult to learn at first; YouTube tutorials helped me get comfortable with it. For apps, I learned through a mix of tutorials and experimenting.
- Exporting and downloading my existing iCloud and Google Photos library, then uploading it to Immich, went smoothly. I verified the library before cancelling the subscriptions.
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
