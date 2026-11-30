# 01 – VMware ESXi

**Status:** 🔧 in progress

## Goal

Set up an ESXi 8 host, configure virtual networking and datastores, and learn the basics of managing virtual machines.

## Scope

- [x] Install ESXi 8.0 U3
- [ ] Initial configuration in DCUI (management IP, DNS, hostname)
- [ ] Log in through the Host Client
- [ ] Local VMFS datastore
- [ ] Networking: vSwitch, port groups for LAN and storage, a dedicated VMkernel port for iSCSI
- [ ] Windows Server 2022 virtual machine + VMware Tools
- [ ] Ubuntu Server virtual machine
- [ ] Thin vs thick provisioned disks – compare datastore usage
- [ ] Snapshot before a change, revert, delete the snapshot
- [ ] Template / clone of a virtual machine

## Configuration

| Parameter | Value |
|---|---|
| ESXi version | 8.0.3, build 24677879 (60-day evaluation mode) |
| VM in Workstation | `ESXi01`: 4 vCPU (1 socket × 4 cores), *Virtualize Intel VT-x/EPT* enabled, 12 GB RAM |
| Disks | 40 GB – ESXi system disk · 120 GB – future VMFS datastore (both thin) |
| NICs | vmnic0 → VMnet2 (LAN / management) · vmnic1 → VMnet3 (storage) |
| Management address | 10.10.10.10/24 *(planned)* |
| vSwitches / port groups | *(to do)* |

## Steps

1. Created the `ESXi01` VM in Workstation (Custom wizard, guest OS: VMware ESXi 8).
2. After the wizard: switched the first NIC to VMnet2, added a second NIC on VMnet3, enabled VT-x/EPT pass-through, added the 120 GB disk.
3. Booted the ESXi installer, accepted the EULA, selected the **40 GB** disk as the install target, set the root password, installed.
4. Clicked *I Finished Installing* in Workstation to disconnect the ISO before rebooting.

## Screenshots

VM hardware in Workstation:

![ESXi01 VM hardware](../img/01-esxi-vm-hardware.png)

Installer boot – ESXi detects the i7-11370H and 12 GiB of RAM:

![ESXi installer boot](../img/01-esxi-boot.png)

Selecting the 40 GB disk for the installation (the 120 GB disk stays free for the datastore):

![Disk selection](../img/01-esxi-disk-select.png)

Installation complete:

![Installation complete](../img/01-esxi-install-complete.png)

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| Custom network (VMnet2) not selectable in the New VM wizard | The wizard only offers bridged / NAT / host-only (VMnet1) | Pick host-only, then change to *Custom: VMnet2* in VM settings |
| No *Hard Disk* option in *Customize Hardware* during VM creation | The first disk is created only after *Finish* | Add the second disk in VM settings after the VM exists |

## Takeaways

- ESXi needs hardware virtualization exposed to the VM (VT-x/EPT) when running nested in Workstation.
- Keep the system disk and the datastore disk separate, so the datastore can be managed independently of the hypervisor install.
