# 02 – SAN / iSCSI (TrueNAS)

**Status:** ✅ done (optional: CHAP, jumbo frames)

## Goal

Provide block storage over iSCSI from TrueNAS and attach it to ESXi as a shared datastore on a dedicated storage network.

## Scope

- [x] Install TrueNAS and create a storage pool
- [x] Create a zvol and expose it as a LUN
- [x] Configure the iSCSI target (portal, IQN, initiator group)
- [x] Enable the software iSCSI adapter in ESXi and bind it to the storage VMkernel port
- [x] Discovery (dynamic / static) and rescan
- [x] Create a VMFS datastore on the LUN
- [x] Move a virtual machine to the new datastore (cold migration without vCenter)
- [x] Storage failure test (APD): cut the storage path and observe ESXi and the VM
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

### Session 3 – moving a VM to the iSCSI datastore

The ESXi Host Client has no *Migrate* button (migration and Storage vMotion are vCenter features), so I did a cold migration by hand:

15. Shut down `SRV-LINUX` from the guest OS and **unregistered** it (the VM disappears from the inventory, its files stay on the datastore).
16. *Datastore browser* → `datastore1` → folder `SRV-LINUX` → **Move** to `iscsi-ds01` (about 2.5 minutes over iSCSI).
17. On `iscsi-ds01`: selected `SRV-LINUX.vmx` → **Register VM**.
18. Power on → answered **I moved it** (keeps the VM's UUID and MAC address; *I copied it* would generate new ones, as in the clone in stage 1).
19. SSH to 10.10.10.12 works, hostname `srv-linux` – the VM kept its identity. *Summary* → Hard disk 1 backing `[iscsi-ds01] SRV-LINUX/SRV-LINUX.vmdk`.
20. The CD/DVD drive still pointed to the installer ISO on `[datastore1]`. Ejected it inside the guest (`sudo eject /dev/sr0`) and disconnected the drive in ESXi.
21. Compared space usage on both layers: ESXi reports 22.08 GB used on `iscsi-ds01`, TrueNAS reports 2.42 GiB written to the zvol (LZ4 compression 1.41×).

### Session 3 – storage failure test (All Paths Down)

Boot order after a full shutdown: **TrueNAS first, then ESXi, then the VM** – storage must be up before the host scans for LUNs.

22. In `SRV-LINUX` started a loop that writes the time to disk every second: `while true; do date | tee -a ~/apd-test.log; sync; sleep 1; done`.
23. In Workstation disconnected the TrueNAS storage NIC (VMnet3) – the equivalent of pulling the cable from the array.
24. Waited about 3.5 minutes (longer than the 140-second APD timeout), then reconnected the NIC.

Timeline (local time, from ESXi host events and the guest log):

| Time | Where | What happened |
|---|---|---|
| 00:02:21 | guest | last write before the outage – the loop freezes, no error, SSH stays open |
| 00:02:30 | ESXi | *Lost access to volume … (iscsi-ds01) due to connectivity issues* |
| 00:02:55 | ESXi | *Lost connectivity to storage device … Path vmhba65:C0:T0:L0 is down* → device **entered All Paths Down** |
| 00:02–00:06 | Host Client | *Storage → Devices* keeps loading – storage views wait for a LUN that does not answer |
| 00:05:15 | ESXi | **APD Timeout** after 140 s – new non-VM I/O is now fast-failed |
| 00:05:18 | guest kernel | `task sync blocked for more than 169 seconds` (hung-task warning) |
| 00:05:56 | ESXi | path active again, device exited APD, *Successfully restored access to volume* |
| 00:05:57 | guest | the loop continues on its own – gap of **3 min 36 s**, no reboot, no file-system errors |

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

### Session 3

Unregister and *Move Datastore File* – both completed:

![Move tasks](../img/02-esxi-move-tasks.png)

Power-on question after the move – *I moved it*:

![Moved or copied](../img/02-esxi-vm-moved-question.png)

SSH after the move – same hostname and IP, then ejecting the ISO inside the guest:

![SSH after the move](../img/02-srv-linux-ssh-after-move.png)

`SRV-LINUX` running from `[iscsi-ds01]`, CD/DVD disconnected:

![VM on the iSCSI datastore](../img/02-esxi-vm-on-iscsi.png)

The same VM seen from TrueNAS – 2.42 GiB written, 1.41× compression:

![Zvol after the move](../img/02-truenas-zvol-after-move.png)

During the outage – *Storage → Devices* never finishes loading:

![Devices view hangs during APD](../img/02-apd-esxi-devices-hang.png)

ESXi host events – lost access, APD, APD timeout after 140 s, restored access:

![APD events](../img/02-apd-esxi-events.png)

Inside the guest – the write loop stops at 23:02:21 UTC and continues at 23:05:57 UTC:

![Gap in the guest log](../img/02-apd-guest-gap.png)

Guest kernel log – hung-task warning, nothing worse:

![dmesg in the guest](../img/02-apd-guest-dmesg.png)

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| No *Hard Disk* option in *Customize Hardware* during VM creation | Same Workstation wizard behaviour as in stage 1 | Add the data disk in VM settings after *Finish* |
| Three NICs on the VM (an extra one on VMnet1) | Added two new adapters instead of changing the default one | Removed the host-only (VMnet1) adapter – only VMnet2 and VMnet3 remain, so interface names map clearly to networks |
| Console menu does not show the web UI address after the network change | The menu header is not redrawn after the dialog | Checked the real state with `ip -br a` in the Linux shell |
| The TrueNAS disk shows *Normal, Degraded* in ESXi | Only one path to the LUN (one VMkernel port, one portal) – no path redundancy | Expected in the lab; in production: two VMkernel ports on two NICs/switches and multipathing (Round Robin) |
| Disk uses the full 20 GB on `iscsi-ds01` after the move (before: ~3.5 GB thin) | *Move* in the datastore browser copies the file as-is, empty blocks included | Correct tools keep the disk thin: Storage vMotion with a disk-format choice (vCenter) or `vmkfstools -i <src>.vmdk -d thin <dst>.vmdk` |
| *Disconnect* of the CD/DVD fails – "the guest has locked the CD-ROM door" | The ISO was still mounted inside Ubuntu | `sudo eject /dev/sr0` in the guest first, then disconnect in ESXi |
| *Register VM* failed: "identifier already exists" | Clicked *Register VM* twice – the first click had already worked | Nothing to fix |
| Pool wizard shows no disks (*No disks available*) | VMware virtual disks have no serial number; TrueNAS hides disks with non-unique serials | Allow non-unique serialed disks in the wizard (proper fix: `disk.EnableUUID = "TRUE"` in the VM's advanced configuration) |

## Takeaways

- ZFS terms: **pool** (all capacity) → **vdev** (how disks are combined: stripe / mirror / RAIDZ) → **dataset** (file system, shared over SMB/NFS = NAS) or **zvol** (block device, shared over iSCSI = SAN). The same box can be both a NAS and a SAN.
- A single-disk stripe has no redundancy – fine for a lab; in production I would use mirrors or RAIDZ2.
- The zvol is thick (not sparse) on purpose: thin provisioning already happens in VMware, and thin on both layers can silently run the array out of space.
- iSCSI chain: **zvol → extent (LUN) → target (IQN) → portal (IP:3260)** on the storage side; **software adapter → port binding → discovery → rescan → device → VMFS datastore** on the ESXi side.
- Dynamic discovery = ask the portal for its targets (SendTargets); static = enter the target by hand. Dynamic fills in the static list automatically.
- Port binding plus a portal on the storage address keeps storage traffic off the management/LAN network.
- VMFS is a clustered file system – several ESXi hosts can use the same LUN at once (per-file locking), which is what vMotion and HA rely on.
- **Cold migration without vCenter:** shut down → unregister → move files → register → *I moved it*. *Moved* keeps the VM identity (UUID, MAC); *copied* creates a new one.
- **"How much space does this VM use?" depends on the layer:** guest (`df`), hypervisor (datastore) or array (pool). Here VMFS says 22 GB, ZFS says 2.4 GiB, because zero blocks and compression cost nothing on ZFS. Both layers need monitoring.
- A CD/DVD with an ISO from a local datastore ties the VM to one host – in a cluster it blocks vMotion/HA. Disconnect installation media after installing.
- **APD vs PDL:** APD = all paths lost, the host does not know if they come back, so it keeps retrying; PDL = the array reports the LUN is gone for good. In the test the VM froze on disk I/O and resumed by itself when the path returned – even after the 140 s APD timeout, because the timeout fast-fails new non-VM I/O, not the VM's own I/O.
- In a cluster, vSphere HA *VM Component Protection* decides what to do with VMs on an APD/PDL datastore (e.g. restart them on a host that still sees the storage). A single host can only wait.
- A single storage path is a single point of failure – the reason for two NICs, two switches and multipathing in production.
- Network changes on an appliance are applied in a test mode first and rolled back automatically unless confirmed – protection against locking yourself out (switches and firewalls do the same).
