# 02 – SAN / iSCSI (TrueNAS)

**Status:** 🔧 in progress (sessions 1–2 ✅, testing next)

## Goal

Provide block storage over iSCSI from TrueNAS and attach it to ESXi as a shared datastore on a dedicated storage network.

## Scope

- [x] Install TrueNAS and create a storage pool
- [x] Create a zvol and expose it as a LUN
- [x] Configure the iSCSI target (portal, IQN, initiator group)
- [x] Enable the software iSCSI adapter in ESXi and bind it to the storage VMkernel port
- [x] Discovery (dynamic / static) and rescan
- [x] Create a VMFS datastore on the LUN
- [ ] Move a virtual machine to the new datastore (Storage vMotion or migration with the VM powered off)
- [ ] Optional: CHAP authentication
- [ ] Optional: jumbo frames (MTU 9000) along the whole path

## Configuration

| Parameter | Value |
|---|---|
| TrueNAS version | TrueNAS Community Edition 25.10.8 |
| VM in Workstation | `TrueNAS01`: 2 vCPU, 8 GB RAM, Debian 12 guest type |
| Disks | `sda` 20 GiB – `boot-pool` · `sdb` 80 GiB – data pool |
| Management interface | `ens33` (VMnet2) – 10.10.10.20/24, web UI `http://10.10.10.20` |
| Storage interface | `ens34` (VMnet3) – 10.10.20.20/24 (iSCSI portal) |
| Pool | `tank` – 1 × stripe (single 80 GiB disk), 76.55 GiB usable |
| Zvol | `tank/esxi-lun0` – 50 GiB, thick (not sparse), LZ4 compression |
| Target address / portal | 10.10.20.20:3260 (portal group 1, storage network only) |
| Target IQN | `iqn.2005-10.org.freenas.ctl:esxi` |
| Extent | LUN 0 → `zvol/tank/esxi-lun0` |
| Initiator group | all initiators allowed, no CHAP (lab; CHAP planned in session 3) |
| Initiator IQN (ESXi) | `iqn.1998-01.com.vmware:esxi01:1788256844:65` (adapter `vmhba65`) |
| ESXi datastore | `iscsi-ds01` – VMFS6, 49.75 GB |
| ESXi RAM during this stage | 10 GB (reduced from 12 GB so ESXi and TrueNAS fit in host memory together) |

## Steps

1. Shut down ESXi and reduced its memory to 10 GB in Workstation.
2. Created the `TrueNAS01` VM (Debian 12 64-bit guest type, 2 vCPU, 8 GB RAM, 20 GB disk). Afterwards: NICs on VMnet2 and VMnet3 only, added the 80 GB data disk.
3. Installed TrueNAS on the 20 GB disk (`sda`), set the `truenas_admin` password, allowed EFI boot.
4. Console menu → *Configure network interfaces*: DHCP off, `ens33` = 10.10.10.20/24, `ens34` = 10.10.20.20/24. Applied the changes (test) and made them persistent. Verified with `ip -br a` in the Linux shell.
5. Logged in to the web UI at `http://10.10.10.20`. *Storage → Disks*: `sda` in `boot-pool`, `sdb` unassigned.
6. *Create Pool*: `tank`, data VDEV = stripe on `sdb`. Enabled the option for disks with non-unique serial numbers (VMware virtual disks report no serial).
7. *Datasets → tank → Add Zvol*: `esxi-lun0`, 50 GiB, not sparse.

### Session 2 – iSCSI target and ESXi

8. TrueNAS *Shares → iSCSI → Wizard*: target `esxi`, extent = device `tank/esxi-lun0`, portal listening on `10.10.20.20:3260` only (not on the management address), initiator group allowing all initiators. Started the iSCSI service and enabled it at boot.
9. ESXi *Storage → Adapters → Software iSCSI* → enabled. The software adapter appeared as `vmhba65` with its own initiator IQN.
10. *Network port bindings* → `vmk1` (port group `iSCSI`, 10.10.20.10), so iSCSI traffic uses only the storage network.
11. *Dynamic targets* → `10.10.20.20:3260`. After saving, ESXi asked the portal for its targets (SendTargets) and the target IQN appeared under *Static targets* automatically.
12. *Rescan* → *Devices*: **TrueNAS iSCSI Disk**, 50 GB, vendor TrueNAS.
13. Verified on TrueNAS: the target shows an iSCSI connection from the ESXi initiator IQN at 10.10.20.10.
14. *Storage → Datastores → New datastore* → *Create new VMFS datastore* → name `iscsi-ds01` → TrueNAS disk → *Use full disk*, VMFS 6 → *Finish* (confirmed erasing the empty LUN). Result: 49.75 GB datastore next to the local `datastore1`.

## Screenshots

VM hardware in Workstation – two disks, NICs on VMnet2 and VMnet3 only:

![TrueNAS VM hardware](../img/02-truenas-vm-hardware.png)

Network interfaces configured in the console:

![Console interfaces](../img/02-truenas-interfaces.png)

Verification with `ip -br a`:

![ip -br a](../img/02-truenas-console.png)

Web UI dashboard (`ens33` 10.10.10.20):

![Dashboard](../img/02-truenas-dashboard.png)

Disks – the 20 GiB system disk in `boot-pool`, the 80 GiB disk free for data:

![Disks](../img/02-truenas-disks.png)

Pool wizard – 1 × stripe, 80 GiB:

![Pool wizard](../img/02-truenas-pool-wizard.png)

Pool `tank` online and healthy:

![Pool tank](../img/02-truenas-pool.png)

Zvol `tank/esxi-lun0` – 50 GiB, thick provisioned:

![Zvol](../img/02-truenas-zvol.png)

### Session 2

Portal listening on the storage address only:

![iSCSI portal](../img/02-truenas-iscsi-portal.png)

ESXi software iSCSI adapter – port binding to `vmk1`, dynamic target, static target discovered automatically:

![Software iSCSI adapter](../img/02-esxi-iscsi-adapter.png)

After the rescan – the 50 GB TrueNAS disk in *Devices*:

![TrueNAS LUN in ESXi](../img/02-esxi-iscsi-device.png)

Target details in TrueNAS – extent LUN 0 and the connection from 10.10.20.10:

![Target and connection](../img/02-truenas-iscsi-target.png)

New VMFS6 datastore `iscsi-ds01`:

![Datastore iscsi-ds01](../img/02-esxi-iscsi-datastore.png)

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| No *Hard Disk* option in *Customize Hardware* during VM creation | Same Workstation wizard behaviour as in stage 1 | Add the data disk in VM settings after *Finish* |
| Three NICs on the VM (an extra one on VMnet1) | Added two new adapters instead of changing the default one | Removed the host-only (VMnet1) adapter – only VMnet2 and VMnet3 remain, so interface names map clearly to networks |
| Console menu does not show the web UI address after the network change | The menu header is not redrawn after the dialog | Checked the real state with `ip -br a` in the Linux shell |
| The TrueNAS disk shows *Normal, Degraded* in ESXi | Only one path to the LUN (one VMkernel port, one portal) – no path redundancy | Expected in the lab; in production: two VMkernel ports on two NICs/switches and multipathing (Round Robin) |
| Pool wizard shows no disks (*No disks available*) | VMware virtual disks have no serial number; TrueNAS hides disks with non-unique serials | Allow non-unique serialed disks in the wizard (proper fix: `disk.EnableUUID = "TRUE"` in the VM's advanced configuration) |

## Takeaways

- ZFS terms: **pool** (all capacity) → **vdev** (how disks are combined: stripe / mirror / RAIDZ) → **dataset** (file system, shared over SMB/NFS = NAS) or **zvol** (block device, shared over iSCSI = SAN). The same box can be both a NAS and a SAN.
- A single-disk stripe has no redundancy – fine for a lab; in production I would use mirrors or RAIDZ2.
- The zvol is thick (not sparse) on purpose: thin provisioning already happens in VMware, and thin on both layers can silently run the array out of space.
- iSCSI chain: **zvol → extent (LUN) → target (IQN) → portal (IP:3260)** on the storage side; **software adapter → port binding → discovery → rescan → device → VMFS datastore** on the ESXi side.
- Dynamic discovery = ask the portal for its targets (SendTargets); static = enter the target by hand. Dynamic fills in the static list automatically.
- Port binding plus a portal on the storage address keeps storage traffic off the management/LAN network.
- VMFS is a clustered file system – several ESXi hosts can use the same LUN at once (per-file locking), which is what vMotion and HA rely on.
- Network changes on an appliance are applied in a test mode first and rolled back automatically unless confirmed – protection against locking yourself out (switches and firewalls do the same).
