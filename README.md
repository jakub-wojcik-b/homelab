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

```mermaid
flowchart LR
    host["Windows laptop<br/>VMware Workstation<br/>10.10.10.1"]

    subgraph LAN["LAN / management – VMnet2 – 10.10.10.0/24"]
        esxi["ESXi 8 – esxi01<br/>vmk0 10.10.10.10"]
        nasmgmt["TrueNAS web UI<br/>10.10.10.20"]
    end

    subgraph VMs["Virtual machines on esxi01"]
        srv["SRV-LINUX – Ubuntu<br/>10.10.10.12"]
        clone["SRV-LINUX-CLONE<br/>10.10.10.13"]
        dc["DC01 – Windows Server<br/>AD DS + DNS, homelab.internal<br/>10.10.10.11"]
        cv["Commvault (stage 4)"]
    end

    subgraph STOR["Storage – VMnet3 – 10.10.20.0/24"]
        vmk1["ESXi vmk1<br/>10.10.20.10"]
        nas["TrueNAS iSCSI portal<br/>10.10.20.20:3260"]
    end

    host --- esxi
    host --- nasmgmt
    esxi --- srv
    esxi --- clone
    esxi --- dc
    esxi -.- cv
    esxi --- vmk1
    vmk1 -- "iSCSI, LUN 0 → datastore iscsi-ds01" --- nas
```

Solid lines: built and working. Dotted lines: planned stages.

## Addressing

| Network | Range | Purpose |
|---|---|---|
| LAN | 10.10.10.0/24 (VMnet2, host-only, no DHCP) | management, virtual machines |
| Storage | 10.10.20.0/24 (VMnet3, host-only, no DHCP) | iSCSI traffic only |

| Host | LAN | Storage |
|---|---|---|
| Windows laptop (VMnet2 adapter) | 10.10.10.1 | – |
| `esxi01` | 10.10.10.10 (vmk0) | 10.10.20.10 (vmk1, iSCSI port binding) |
| `DC01` (domain controller, `homelab.internal`) | 10.10.10.11 | – |
| `SRV-LINUX` | 10.10.10.12 | – |
| `SRV-LINUX-CLONE` | 10.10.10.13 | – |
| `TrueNAS01` | 10.10.10.20 (web UI) | 10.10.20.20 (iSCSI portal) |

Start and stop order: see the [runbook](docs/runbook-startup-shutdown.md).

## Lessons learned

_Updated after each stage. Details and screenshots are in each stage's README._

**Stage 1 – ESXi**
- A VM is just files (`.vmx`, `.vmdk`, `.nvram`, logs). Cloning by copying files is easy; the hard part is the guest identity – IP, hostname, SSH host keys, `machine-id` (on Windows: SID → `sysprep`).
- A clone came up with no IP because netplan matched the NIC by its old MAC address. Answering *I copied it* gives the VM a new MAC – the guest config has to follow.
- A snapshot is not a backup: it is a delta file that grows and depends on the base disk. Take it, test, then delete (consolidate) it.
- No DHCP on the lab network means APIPA (169.254.x.x) – a classic first clue when a machine "has no network".

**Stage 2 – SAN / iSCSI**
- iSCSI chain: zvol → extent (LUN) → target (IQN) → portal on the storage side; software adapter → port binding → discovery → rescan → VMFS datastore on the ESXi side.
- VMware virtual disks have no serial number, so TrueNAS hid them in the pool wizard (`disk.EnableUUID = TRUE` fixes it).
- "How much space does this VM use?" depends on the layer: VMFS reported 22 GB, ZFS 2.4 GiB (zero blocks and compression). Both layers need monitoring.
- Storage failure test: with all paths down the VM did not crash – its disk I/O froze for 3 min 36 s and resumed by itself when the path came back. ESXi logged APD, then the APD timeout after 140 s.
- One storage path is a single point of failure – in production: two NICs, two switches, multipathing.

