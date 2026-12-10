# Homelab – server infrastructure

A private test environment where I learn virtualization, block storage (SAN/iSCSI), directory services and backup systems hands-on. Work in progress since November 2026.

**Author:** Jakub Wójcik · IT support and infrastructure maintenance

> 🇬🇧 **Note on language:** I'm Polish, and I write this documentation in English on purpose, to practice technical English, since most vendor documentation, knowledge bases and error messages are in English.

---

## Goal

Recreate a typical small-company infrastructure at a small scale:

- virtualization on **VMware ESXi 8**
- shared block storage over **iSCSI** (TrueNAS)
- **Active Directory** domain with DNS, DHCP and Group Policy
- backup and restore with **Commvault** (trial version)

## Status

| Stage | Description | Status |
|---|---|---|
| [01 – ESXi](01-esxi/) | ESXi host, virtual networking, virtual machines, snapshots | ✅ done |
| [02 – iSCSI / TrueNAS](02-iscsi-truenas/) | iSCSI target, LUN as an ESXi datastore, VM migration, storage failure test | ✅ done |
| [03 – Active Directory](03-active-directory/) | Domain, DNS, DHCP, GPO | 🔧 in progress |
| [04 – Commvault](04-commvault/) | Backup, schedule, retention, restore test | 🔧 in progress |

Legend: ✅ done · 🔧 in progress · 🔲 planned

The detailed step-by-step plan is in [PLAN.md](PLAN.md).

## Hardware and software

| Component | Details |
|---|---|
| Machine | ASUS TUF Dash F15, Intel i7-11370H (4C/8T), 24 GB RAM, 512 GB NVMe SSD |
| Platform | VMware Workstation Pro 26H1u1 (nested ESXi) |
| Hypervisor | VMware ESXi 8.0.3, build 24677879 (60-day evaluation) |
| Storage | TrueNAS Community Edition 25.10.8 |
| Operating systems | Windows Server 2022 (evaluation), Ubuntu Server 26.04.1 LTS |
| Backup | Commvault _[version]_ (30-day trial) |

## Diagram

```
                 ┌───────────────────────────── ESXi 8 ─────────────────────────────┐
  LAN / mgmt     │  [DC01 – Windows Server: AD, DNS, DHCP]   [CV01 – Commvault]     │
  ───────────────┤  [SRV-LINUX – Ubuntu]                     [Windows 10 client]    │
                 │                                                                   │
  storage net    │  VMkernel iSCSI ───────────────┐                                  │
  ───────────────┴────────────────────────────────┼──────────────────────────────────┘
                                                   │
                                        [TrueNAS – iSCSI target, LUN]
```

_The diagram will be updated as the lab grows._

## Addressing

| Network | Range | Purpose |
|---|---|---|
| LAN | 10.10.10.0/24 (VMnet2) | management, virtual machines |
| Storage | 10.10.20.0/24 (VMnet3) | iSCSI traffic only |

## Lessons learned

_Updated after each stage: the most interesting problems and how I solved them._

-
