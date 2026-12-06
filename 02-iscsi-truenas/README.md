# 02 – SAN / iSCSI (TrueNAS)

**Status:** 🔧 in progress

## Goal

Provide block storage over iSCSI from TrueNAS and attach it to ESXi as a shared datastore on a dedicated storage network.

## Scope

- [x] Install TrueNAS and create a storage pool
- [x] Create a zvol and expose it as a LUN *(zvol created; LUN in session 2)*
- [ ] Configure the iSCSI target (portal, IQN, initiator group)
- [ ] Enable the software iSCSI adapter in ESXi and bind it to the storage VMkernel port
- [ ] Discovery (dynamic / static) and rescan
- [ ] Create a VMFS datastore on the LUN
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
| Target address / portal | 10.10.20.20:3260 *(session 2)* |
| Target IQN | *(session 2)* |
| Initiator IQN (ESXi) | *(session 2)* |
| ESXi RAM during this stage | 10 GB (reduced from 12 GB so ESXi and TrueNAS fit in host memory together) |

## Steps

1. Shut down ESXi and reduced its memory to 10 GB in Workstation.
2. Created the `TrueNAS01` VM (Debian 12 64-bit guest type, 2 vCPU, 8 GB RAM, 20 GB disk). Afterwards: NICs on VMnet2 and VMnet3 only, added the 80 GB data disk.
3. Installed TrueNAS on the 20 GB disk (`sda`), set the `truenas_admin` password, allowed EFI boot.
4. Console menu → *Configure network interfaces*: DHCP off, `ens33` = 10.10.10.20/24, `ens34` = 10.10.20.20/24. Applied the changes (test) and made them persistent. Verified with `ip -br a` in the Linux shell.
5. Logged in to the web UI at `http://10.10.10.20`. *Storage → Disks*: `sda` in `boot-pool`, `sdb` unassigned.
6. *Create Pool*: `tank`, data VDEV = stripe on `sdb`. Enabled the option for disks with non-unique serial numbers (VMware virtual disks report no serial).
7. *Datasets → tank → Add Zvol*: `esxi-lun0`, 50 GiB, not sparse.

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

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| No *Hard Disk* option in *Customize Hardware* during VM creation | Same Workstation wizard behaviour as in stage 1 | Add the data disk in VM settings after *Finish* |
| Three NICs on the VM (an extra one on VMnet1) | Added two new adapters instead of changing the default one | Removed the host-only (VMnet1) adapter – only VMnet2 and VMnet3 remain, so interface names map clearly to networks |
| Console menu does not show the web UI address after the network change | The menu header is not redrawn after the dialog | Checked the real state with `ip -br a` in the Linux shell |
| Pool wizard shows no disks (*No disks available*) | VMware virtual disks have no serial number; TrueNAS hides disks with non-unique serials | Allow non-unique serialed disks in the wizard (proper fix: `disk.EnableUUID = "TRUE"` in the VM's advanced configuration) |

## Takeaways

- ZFS terms: **pool** (all capacity) → **vdev** (how disks are combined: stripe / mirror / RAIDZ) → **dataset** (file system, shared over SMB/NFS = NAS) or **zvol** (block device, shared over iSCSI = SAN). The same box can be both a NAS and a SAN.
- A single-disk stripe has no redundancy – fine for a lab; in production I would use mirrors or RAIDZ2.
- The zvol is thick (not sparse) on purpose: thin provisioning already happens in VMware, and thin on both layers can silently run the array out of space.
- Network changes on an appliance are applied in a test mode first and rolled back automatically unless confirmed – protection against locking yourself out (switches and firewalls do the same).
