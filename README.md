<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/ccnvr-logo-dark.png">
    <img src="assets/brand/ccnvr-logo.png" alt="CCNVR" width="120">
  </picture>
  <br>
  CCNVR
</h1>

<p align="center">
  <strong>Lightweight, self-hosted NVR for ONVIF / RTSP / RTMP / GB28181 cameras.</strong><br>
  Live view · recording · playback · PTZ · WebRTC / FLV · H.265
</p>

<p align="center">
  <a href="https://ccnvr.com">Website</a> ·
  <a href="https://demo.ccnvr.com">Live demo</a> ·
  <a href="https://ccnvr.com/docs/getting-started">Docs</a> ·
  <a href="https://github.com/ccnvr/ccnvr/releases/latest">Releases</a> ·
  <a href="https://github.com/ccnvr/ccnvr/issues">Issues</a>
</p>

<p align="center">
  <a href="https://github.com/ccnvr/ccnvr/releases/latest"><img src="https://img.shields.io/github/v/release/ccnvr/ccnvr?style=flat-square&label=release&color=0b7bd6" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-proprietary-6b7280?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Docker%20%7C%20fnOS-0b7bd6?style=flat-square" alt="Platforms">
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

---

CCNVR is a self-hosted network video recorder for small and mid-size deployments. One package contains the server, web console, media server and a static ffmpeg — no plugin, cloud account or external media server.

This repository distributes releases only; CCNVR is proprietary and the source is not published.

![CCNVR architecture](assets/architecture_en.png)

## Live demo

| URL | Username | Password |
| --- | --- | --- |
| <https://demo.ccnvr.com> | `ccnvr_user` | `ccnvr_user` |

Shared instance — please don't change the password or delete devices.Some features are hidden; you can install them yourself.

## Features

| | |
| --- | --- |
| **Ingest** | RTSP, ONVIF, RTMP push, GB28181 |
| **Web playback** | WebRTC, HTTP-FLV, WS-FLV — no plugin, sub-second latency |
| **Recording** | Continuous / event plans, weekly schedules, per-plan retention |
| **Playback** | Timeline, download, storage cleanup |
| **PTZ** | ONVIF and GB28181 |
| **Codec** | H.264 / H.265, including in-browser H.265 |
| **Alarms & events** | GB28181 alarms, AI events, snapshots, webhook |
| **Access control** | Users, roles, per-channel permissions |
| **Deployment** | Windows, Linux, Docker, native Feiniu fnOS (x86_64) |

## Screenshots

**Live view** — video, stream info and playback URLs in one screen.

![Live view](assets/screenshots/live.jpg)

| **Devices** | **Playback** |
| --- | --- |
| ![Devices](assets/screenshots/device.jpg) | ![Playback](assets/screenshots/record.jpg) |
| Live thumbnails and recording status | Timeline playback, date picker and clip download |

## Quick start

The first visit opens the setup wizard: language, network, product name and admin password. Default account is `admin` / `admin`; the default password cannot be kept.

### Windows

1. Download `ccnvr-windows-amd64-<version>.zip` from [Releases](https://github.com/ccnvr/ccnvr/releases/latest) and extract it.
2. Run **`start.bat`** and allow the firewall prompt.
3. Open <http://localhost:16188>. Stop with **`stop.bat`**.

### Linux

```bash
tar -xzf ccnvr-linux-amd64-*.tar.gz
cd ccnvr-linux-amd64
./start.sh                 # background start, prints the access URLs
sudo ./start.sh service    # optional: systemd, start on boot
```

Stop with `./stop.sh`. All default ports are above 1024, so `./start.sh` does not need root.

### Docker

Production deployments (Linux) use host networking and a single `/data` volume:

```bash
docker run -d --name ccnvr --restart unless-stopped \
  --network host \
  -e TZ=Asia/Shanghai \
  -e CCNVR_SIP_HOST=<lan-or-public-ip> \
  -e CCNVR_MEDIA_SDPIP=<lan-or-public-ip> \
  -v ccnvr-data:/data \
  -v /srv/ccnvr/records:/data/records \
  ccnvr/ccnvr:latest
```

- `/data` holds the config, database, machine ID, license and logs — always mount it.
- The container runs as a non-root user; set `PUID` / `PGID` to match your storage ownership.
- Host networking keeps GB28181 RTP, SIP and ONVIF discovery working; block 16198 (internal media API) in the firewall.
- Without host networking, publish 16188/tcp, 15060/tcp+udp, 31100-31200/tcp+udp. ONVIF discovery and WebRTC work best with host networking.
- Upgrades are image upgrades: stop the container, back up `/data`, pull the new tag, start it again.

### Feiniu fnOS (x86_64)

CCNVR v1.2.59 introduced a native fnOS app. The package includes CCAI video analysis and runs without Docker.

1. Select **fnOS** on the [download page](https://ccnvr.com/down) and download `ccnvr-v<version>-x86.fpk`.
2. On the fnOS desktop, open **App Center → Manual installation** and upload the `.fpk` file.
3. Open **CCNVR** from the fnOS desktop to launch the first-run setup wizard.

Use **App Center** to start and stop CCNVR. To upgrade, download the new `.fpk` and install it through **App Center**. In-app self-upgrade is disabled for the native package.

[Full fnOS installation guide](https://ccnvr.com/docs/getting-started#fnos-deployment)

## Ports

| Port | Purpose |
| --- | --- |
| 16188 | Web console and API — **required** |
| 15060 | GB28181 SIP — TCP + UDP |
| 31100–31200 | GB28181 media — TCP + UDP |
| 25540 / 19350 / 31300 | Optional RTSP / RTMP / WebRTC — off by default |
| 16198 | Internal media API — **never expose** |

On a cloud server, open these in the security group as well as the host firewall.

## Support

| | |
| --- | --- |
| Bugs and feature requests | [GitHub Issues](https://github.com/ccnvr/ccnvr/issues) |
| Licensing and OEM | [Contact page](https://ccnvr.com/docs/contact) |
| Security | [Private advisory](https://github.com/ccnvr/ccnvr/security/advisories/new) — not a public issue |

You can also reach us directly by scanning a QR code:

| WeChat | WhatsApp |
| --- | --- |
| ![WeChat](assets/wechat.png) | ![WhatsApp](assets/whatsapp.png) |

---

<p align="center">
  <sub>© 2026 CCNVR. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
</p>
