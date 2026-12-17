<div align="center">

# ⚡ SwiftNet — Lightweight On-Premise Network Monitoring & Operations Platform

**All-in-one SNMP monitoring, LLDP auto-topology, endpoint port location, zero-login path tracing, rack visualization, wireless AC/AP management & audited Web SSH.**

[🌐 Official Website](https://swiftnet.gsytld.com/en.html) · [🚀 Live Online Demo](https://swiftnet.gsytld.com/demo/) · [📦 Downloads](https://swiftnet.gsytld.com/download.html) · [📖 中文说明](./README.md)

![Version](https://img.shields.io/badge/Release-v0.2.0-2563eb?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-0ea5e9?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-100%25%20Offline%20On--Premise-10b981?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary-64748b?style=flat-square)

</div>

---

> **Note**: This repository is the official **binary release, documentation, and issue tracker** for SwiftNet (**source code is not published here**). Download ready-to-run portable builds from [Releases](../../releases) or the [Official Download Center](https://swiftnet.gsytld.com/download.html).

---

## ✨ Highlights

- **Zero-Hassle Offline Deployment**: Portable Windows (`.zip`) and Linux x86_64 (`.tar.gz`) builds — no Docker, no external database setup, no cloud dependency. Works cleanly in air-gapped networks.
- **Multi-Vendor Device Support**: Huawei, H3C, Cisco, Ruijie, Hillstone Firewalls, and standard SNMP v2c/v3 devices — automatic recognition of models, CPU/RAM, interface throughput/errors, and optical transceiver vendor/model/Rx-Tx power.
- **Interactive LLDP Auto-Topology**: Automatically discovers switch/firewall/AP links with live traffic animation and layered layouts.
- **Instant Endpoint Location**: Enter an IP or MAC address to pinpoint the exact access switch and physical port via ARP + FDB snapshots.
- **Zero-Login Path Tracing**: Trace source IP → destination IP + TCP/UDP port across L2/L3 routing tables and firewall security policies.
- **Wireless AC/AP & Whitelist Management**: Monitor AP health, online client trends, SSID breakdown, and whitelist remarks/offline durations.
- **Complete NetOps Toolkit**: Audited multi-tab Web SSH terminal with session recording, scheduled config backups & line-level diff, rack U-slot management, IPAM subnet tracking, WAN/leased-line ICMP SLA monitoring, and live wallboards.

---

## 🚀 Live Online Demo

Explore a live read-only instance with continuously replayed sanitized data (no login required):

👉 **[https://swiftnet.gsytld.com/demo/](https://swiftnet.gsytld.com/demo/)**

---

## 📸 Screenshots

| Overview & Top Interfaces | Auto Network Topology |
| :---: | :---: |
| ![Dashboard](./assets/01-dashboard.png) | ![Topology](./assets/02-topology.png) |

| Endpoint Port Location | Wireless AC/AP Management |
| :---: | :---: |
| ![Locate](./assets/06-locate.png) | ![Wireless](./assets/05-wireless.png) |

---

## 📦 Download & Quick Start (v0.2.0)

| Platform | Package | Size | SHA256 |
| :--- | :--- | :---: | :--- |
| **Windows x64** (Portable) | `SwiftNet-v0.2.0-win64.zip` | 28.97 MB | `ef1f482b3ae3199f75783e5cde9ae46ec5328c1f04988520280c5d9b667f7dfd` |
| **Linux x86_64** (Offline) | `SwiftNet-v0.2.0-linux-x64.tar.gz` | 48.94 MB | `ffc62f189395b496edc2b0bbfe396facf641a20bdfa52097c42179ba024e22b8` |

- **Windows**: Extract and double-click `启动SwiftNet.bat`, then open `http://127.0.0.1:8010/`.
- **Linux**: Extract and run `./start.sh`, then open `http://<server-ip>:8010/`.
- **Default credentials**: `admin` / `admin@123`.

---

## 💬 Feedback & License

- Feature requests, bug reports, and new vendor/model SNMP adaptation requests are welcome in [Issues](../../issues).
- Perpetual offline licensing details: [https://swiftnet.gsytld.com/buy.html](https://swiftnet.gsytld.com/buy.html)
- See [LICENSE](./LICENSE) for proprietary software licensing terms.

---

## ⭐ Star History

<a href="https://www.star-history.com/#JonsonKwok/SwiftNet&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=JonsonKwok/SwiftNet&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=JonsonKwok/SwiftNet&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=JonsonKwok/SwiftNet&type=Date" />
 </picture>
</a>
