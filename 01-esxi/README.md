# 01 – VMware ESXi

**Status:** ✅ done

## Goal

Set up an ESXi 8 host, configure virtual networking and datastores, and learn the basics of managing virtual machines.

## Scope

- [x] Install ESXi 8.0 U3
- [x] Initial configuration in DCUI (management IP, DNS, hostname)
- [x] Log in through the Host Client
- [x] Local VMFS datastore
- [x] Networking: vSwitch, port groups for LAN and storage, a dedicated VMkernel port for iSCSI
- [x] Windows Server 2022 virtual machine + VMware Tools
- [x] Ubuntu Server virtual machine
- [x] Thin vs thick provisioned disks – compare datastore usage
- [x] Snapshot before a change, revert, delete the snapshot
- [x] Template / clone of a virtual machine (manual clone – no vCenter)

## Configuration

| Parameter | Value |
|---|---|
| ESXi version | 8.0 Update 3e, build 24677879 (image profile `ESXi-8.0U3e-24677879-standard`, 60-day evaluation mode) |
| VM in Workstation | `ESXi01`: 4 vCPU (1 socket × 4 cores), *Virtualize Intel VT-x/EPT* enabled, 12 GB RAM |
| Disks | 40 GB – ESXi system disk · 120 GB – future VMFS datastore (both thin) |
| NICs | vmnic0 → VMnet2 (LAN / management) · vmnic1 → VMnet3 (storage) |
| Management address | `vmk0` 10.10.10.10/24, gateway 10.10.10.1, DNS 10.10.10.1, hostname `esxi01`, IPv6 disabled |
| Datastore | `datastore1` – VMFS6, 119.75 GB, on the 120 GB disk |
| vSwitch0 | uplink vmnic0 · port groups *Management Network* (`vmk0`) and *VM Network* |
| vSwitch1 | uplink vmnic1 · port group *iSCSI* (`vmk1` 10.10.20.10/24, no services enabled) |
| ISO library | `[datastore1] ISO/` – Windows Server 2022 Evaluation, Ubuntu Server 26.04.1 |

## Steps

1. Created the `ESXi01` VM in Workstation (Custom wizard, guest OS: VMware ESXi 8).
2. After the wizard: switched the first NIC to VMnet2, added a second NIC on VMnet3, enabled VT-x/EPT pass-through, added the 120 GB disk.
3. Booted the ESXi installer, accepted the EULA, selected the **40 GB** disk as the install target, set the root password, installed.
4. Clicked *I Finished Installing* in Workstation to disconnect the ISO before rebooting.
5. DCUI (F2) → *Configure Management Network*: vmnic0 only, static IPv4 10.10.10.10/24, gateway and DNS 10.10.10.1, hostname `esxi01`, VLAN not set. Applied and restarted the management network.
6. Logged in to the Host Client at `https://10.10.10.10` as `root` (self-signed certificate warning is expected), opted out of CEIP.
7. *Storage → New datastore*: VMFS6 datastore `datastore1` on the 120 GB device (`mpx.vmhba0:C0:T1:L0`), full disk.
8. *Networking → Virtual switches*: added `vSwitch1` with uplink `vmnic1`.
9. *Networking → VMkernel NICs*: added `vmk1` on a new *iSCSI* port group on `vSwitch1`, static IPv4 10.10.20.10/24, no services (not management, not vMotion).
10. *Datastore browser*: created an `ISO` folder and uploaded the Windows Server and Ubuntu installation ISOs.
11. *Create / Register VM*: `DC01` – Windows Server 2022 (64-bit), 2 vCPU, 4 GB RAM, 40 GB thin disk, *VM Network*, ISO from `[datastore1] ISO/`. VBS left disabled (nested lab). Defaults chosen by ESXi for this guest OS: VMXNET 3 NIC and VMware Paravirtual SCSI controller.
12. Installed *Windows Server 2022 Standard Evaluation (Desktop Experience)* from the web console (a key press is needed for *Press any key to boot from CD*; *Send Ctrl+Alt+Delete* from the console menu to log in).
13. *Actions → Guest OS → Install VMware Tools*, ran `setup64.exe` (Typical) inside Windows, rebooted. Host Client reports VMware Tools 12.5.1 installed and running.
14. `SRV-LINUX` – Ubuntu Server 26.04.1, 1 vCPU, 2 GB RAM, 20 GB thin disk, static IP 10.10.10.12/24 set in the installer, OpenSSH server selected. `open-vm-tools` is included in Ubuntu Server.
15. Verified the network config written by the installer (`/etc/netplan/00-installer-config.yaml`, interface `ens34` matched by MAC) and the live state with `ip a`.
16. Connected from the Windows host over SSH (`ssh <user>@10.10.10.12`) – the path Windows → VMnet2 → vmnic0 → vSwitch0 → *VM Network* → `SRV-LINUX` works.
17. **Snapshot exercise on `SRV-LINUX`:** created `~/test.txt`, took snapshot `przed-zmiana` (without memory, with quiescing), checked the new delta disk (`SRV-LINUX-000001.vmdk`) and `.vmsn` in the datastore browser, then "broke" the VM (deleted the file, overwrote `/etc/motd`).
18. Restored the snapshot from *Manage snapshots*. Because memory was not included, the VM came back powered off; after power-on the file was back and `/etc/motd` was clean. Deleted the snapshot – the delta was consolidated into the base disk.
19. **Manual clone** (free ESXi has no *Clone*): powered off `SRV-LINUX`, copied `SRV-LINUX.vmdk` and `SRV-LINUX.vmx` to a new `SRV-LINUX-CLONE` folder, *Register an existing virtual machine*, renamed it, answered *I copied it* at first power-on (new UUID and MAC).
20. Clone boots with **no IPv4 address**: netplan matches the NIC by the old MAC address. Fixed it inside the guest: new MAC and 10.10.10.13/24 in netplan, `hostnamectl set-hostname srv-linux-clone` + `/etc/hosts`, regenerated SSH host keys (`dpkg-reconfigure openssh-server`) and `/etc/machine-id`, rebooted.
21. Both servers reachable from the host: `10.10.10.12` → `srv-linux`, `10.10.10.13` → `srv-linux-clone` (with its own SSH host key).

## Screenshots

VM hardware in Workstation:

![ESXi01 VM hardware](../img/01-esxi-vm-hardware.png)

Installer boot – ESXi detects the i7-11370H and 12 GiB of RAM:

![ESXi installer boot](../img/01-esxi-boot.png)

Selecting the 40 GB disk for the installation (the 120 GB disk stays free for the datastore):

![Disk selection](../img/01-esxi-disk-select.png)

Installation complete:

![Installation complete](../img/01-esxi-install-complete.png)

DCUI after the network configuration – static management address:

![DCUI with static IP](../img/01-esxi-dcui.png)

Host Client – host summary (no datastore yet, `vmk0` on 10.10.10.10):

![Host Client summary](../img/01-esxi-host-client.png)

VMFS6 datastore created on the 120 GB disk:

![datastore1](../img/01-esxi-datastore.png)

VMkernel NICs – `vmk0` for management on the LAN, `vmk1` on the storage network for iSCSI:

![VMkernel NICs](../img/01-esxi-vmkernel.png)

ISO library on the datastore:

![Datastore browser](../img/01-esxi-datastore-browser.png)

`DC01` – settings before creating the VM (VMXNET 3, VMware Paravirtual SCSI):

![DC01 settings](../img/01-esxi-dc01-settings.png)

`DC01` running Windows Server 2022 with VMware Tools installed and running:

![DC01 summary](../img/01-esxi-dc01-summary.png)

`SRV-LINUX` – settings for the Ubuntu Server VM:

![SRV-LINUX settings](../img/01-esxi-srv-linux-settings.png)

Thin provisioning in practice – the 40 GB disk of `DC01` uses only 9.54 GB on the datastore:

![Thin disk](../img/01-esxi-thin-disk.png)

`SRV-LINUX` – netplan configuration written by the Ubuntu installer:

![netplan](../img/01-esxi-ubuntu-netplan.png)

`ip a` – `ens34` up with 10.10.10.12/24:

![ip a](../img/01-esxi-ubuntu-ip.png)

SSH session from the Windows host to `SRV-LINUX`:

![SSH from the host](../img/01-esxi-ubuntu-ssh.png)

### Snapshots

Taking a snapshot without memory, with guest quiescing:

![Take snapshot](../img/01-esxi-snapshot-take.png)

Delta disk (`-000001.vmdk`) and snapshot state (`.vmsn`) in the VM folder:

![Snapshot files](../img/01-esxi-snapshot-files.png)

Snapshot manager before the restore:

![Snapshot manager](../img/01-esxi-snapshot-manager.png)

After the restore – the deleted file is back:

![Restored](../img/01-esxi-snapshot-reverted.png)

### Manual clone

First power-on of the registered copy – *I moved it* / *I copied it*:

![Moved or copied](../img/01-esxi-clone-question.png)

The clone has a new MAC address and no IPv4 address – netplan still points at the old MAC:

![Clone without IP](../img/01-esxi-clone-no-ip.png)

After the fix – two separate servers reachable over SSH:

![Clone fixed](../img/01-esxi-clone-fixed.png)

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| Custom network (VMnet2) not selectable in the New VM wizard | The wizard only offers bridged / NAT / host-only (VMnet1) | Pick host-only, then change to *Custom: VMnet2* in VM settings |
| No *Hard Disk* option in *Customize Hardware* during VM creation | The first disk is created only after *Finish* | Add the second disk in VM settings after the VM exists |
| `DC01` shows no IP address in Host Client | No DHCP on the lab network (by design) and no static IP yet | Static IP will be set when promoting the domain controller (stage 3) |
| `ssh` from `DC01` to `SRV-LINUX` fails with *Unknown error* | `DC01` has only an APIPA address (169.254.x.x) – no DHCP on the lab network | Test from the Windows host instead; give `DC01` a static IP in stage 3 |
| *Login incorrect* on the Ubuntu console | A typo in the username chosen during installation (the password was correct) | Check `/home` for the real username; recovery mode (GRUB → *Advanced options* → *recovery mode* → root shell → `passwd`) if the password is really lost |
| Cloned VM has no IPv4 address | *I copied it* gives the clone a new MAC, but netplan matches the NIC by the original MAC | Update the MAC (or drop the `match` section) and set a new IP in netplan |
| Clone is a 1:1 copy: same hostname, SSH host keys and `machine-id` as the original | Cloning copies the whole disk, including identity data | Change the hostname, regenerate SSH host keys and `machine-id` (the Linux equivalent of *sysprep*; in production: templates with cloud-init) |
| `sed: can't read etc/hosts` | Relative path (missing leading `/`) | Use the absolute path `/etc/hosts` |
| `root` cannot log in on Ubuntu | The root account is locked by default on Ubuntu | Administer as a normal user with `sudo` |
| Ubuntu installer waits a long time on the mirror test, apt updates and `openssh-server` | The lab network has no internet access; every repository request waits for a timeout | Continue without the mirror; packages come from the ISO. Skip updates when offline |

## Takeaways

- ESXi needs hardware virtualization exposed to the VM (VT-x/EPT) when running nested in Workstation.
- Keep the system disk and the datastore disk separate, so the datastore can be managed independently of the hypervisor install.
- `vmk0` is the host's own management interface; the *VM Network* port group on the same vSwitch is for virtual machines only.
- The browser warns about the certificate because ESXi uses a self-signed one; in production it would be replaced with a certificate from the company CA.
- Storage traffic gets its own physical NIC, its own vSwitch and its own VMkernel port, so iSCSI never competes with management or VM traffic.
- `vmk1` has no services enabled: it only needs an IP on the storage network; the iSCSI adapter will be bound to it in stage 2.
- Thin provisioning: a 40 GB virtual disk occupies only what the guest has written (9.54 GB after a fresh Windows install). Overcommitting the datastore this way needs monitoring.
- A running VM's folder shows how ESXi works: `.vmx` (config), `.vmdk` (disk), `.vswp` (swap file sized to the VM's RAM, removed at power-off), `.vmx.lck` (lock that prevents a second host from starting the same VM), `vmware.log` (first place to look when troubleshooting).
- The VMXNET 3 adapter needs the driver from VMware Tools, so a fresh Windows guest has no working network until Tools is installed.
- An address from 169.254.0.0/16 (APIPA) means the machine did not get an address from DHCP – a classic first clue when troubleshooting "no network".
- UEFI has two boot layers: the firmware boot manager (which device to boot) and the OS bootloader (GRUB: which kernel and mode). Access to the console means access to the system, so hypervisor consoles must be protected.
- A snapshot is not a backup: it is a delta file on the same datastore that keeps growing. Use it short-term (e.g. before an update) and delete it afterwards; *Delete* consolidates the changes into the base disk, *Restore* discards them.
- Snapshot without memory → after a restore the VM is powered off; with memory → it resumes exactly where it was. Quiescing (needs VMware Tools) flushes the guest's buffers for a consistent disk state.
- A VM is just files: copying `.vmx` + `.vmdk` and registering the `.vmx` is enough to clone it. The hard part is the guest identity – hostname, IP, SSH keys, machine ID (Windows: SID → `sysprep`).
