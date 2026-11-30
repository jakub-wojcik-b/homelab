# 01 – VMware ESXi

**Status:** 🔧 in progress

## Goal

Set up an ESXi 8 host, configure virtual networking and datastores, and learn the basics of managing virtual machines.

## Scope

- [x] Install ESXi 8.0 U3
- [x] Initial configuration in DCUI (management IP, DNS, hostname)
- [x] Log in through the Host Client
- [x] Local VMFS datastore
- [x] Networking: vSwitch, port groups for LAN and storage, a dedicated VMkernel port for iSCSI
- [ ] Windows Server 2022 virtual machine + VMware Tools
- [ ] Ubuntu Server virtual machine
- [ ] Thin vs thick provisioned disks – compare datastore usage
- [ ] Snapshot before a change, revert, delete the snapshot
- [ ] Template / clone of a virtual machine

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

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| Custom network (VMnet2) not selectable in the New VM wizard | The wizard only offers bridged / NAT / host-only (VMnet1) | Pick host-only, then change to *Custom: VMnet2* in VM settings |
| No *Hard Disk* option in *Customize Hardware* during VM creation | The first disk is created only after *Finish* | Add the second disk in VM settings after the VM exists |

## Takeaways

- ESXi needs hardware virtualization exposed to the VM (VT-x/EPT) when running nested in Workstation.
- Keep the system disk and the datastore disk separate, so the datastore can be managed independently of the hypervisor install.
- `vmk0` is the host's own management interface; the *VM Network* port group on the same vSwitch is for virtual machines only.
- The browser warns about the certificate because ESXi uses a self-signed one; in production it would be replaced with a certificate from the company CA.
- Storage traffic gets its own physical NIC, its own vSwitch and its own VMkernel port, so iSCSI never competes with management or VM traffic.
- `vmk1` has no services enabled: it only needs an IP on the storage network; the iSCSI adapter will be bound to it in stage 2.
