# Lab plan

A step-by-step plan for building the lab: four stages, 3–4 evenings each (2–3 hours per session).

**Routine for every session:** 10 min of theory → hands-on work → 10 min of notes in the stage README → commit.

---

## Host and resources

- **Machine:** ASUS TUF Dash F15, Intel i7-11370H (4C/8T), 24 GB RAM, 512 GB NVMe SSD
- **Platform:** VMware Workstation Pro with nested ESXi
- About 18 GB of RAM is available for the lab (the rest is left for Windows), so stages run one at a time, not all at once.

| Stage | Running | RAM |
|---|---|---|
| 1 – ESXi | ESXi (Windows Server 4 GB + Ubuntu 2 GB inside) | ESXi: 12 GB |
| 2 – iSCSI | ESXi (small test VM) + TrueNAS | ESXi: 10 GB, TrueNAS: 8 GB |
| 3 – AD | ESXi (DC 4 GB + Windows client 4 GB), TrueNAS off | ESXi: 14 GB |
| 4 – Commvault | ESXi (DC only, 3 GB) + Commvault VM | ESXi: 7–8 GB, Commvault: 10 GB |

All virtual disks are thin provisioned. The domain controller stays on the local datastore, so TrueNAS doesn't have to run during stages 3 and 4.

---

## Stage 0 – Preparation ✅

- [x] Check that virtualization (Intel VT-x) is enabled in BIOS
- [x] Disable the Windows hypervisor so nested ESXi can run:
  - [x] Core isolation → Memory integrity: off
  - [x] Windows features: Hyper-V, Virtual Machine Platform, Windows Hypervisor Platform, WSL: off (Windows 11 Home – no full Hyper-V)
  - [x] `bcdedit /set hypervisorlaunchtype off` + reboot
  - Verified in `msinfo32`: virtualization-based security is off, VT-x and SLAT are available to Workstation:

    ![msinfo32 – host ready](img/00-host-ready.png)

- [x] Broadcom account → download VMware Workstation Pro and ESXi 8.0 U3e
  - [x] Broadcom account created, Workstation Pro 26H1u1 downloaded
  - [x] ESXi ISO
- [x] Download ISOs: Windows Server 2022 (Evaluation), Ubuntu Server, TrueNAS Community Edition (25.10.8)
  - [ ] Windows 10/11 (needed in stage 3)
- [x] Virtual Network Editor:
  - [x] VMnet2 – lab LAN `10.10.10.0/24`, host-only, DHCP **off**
  - [x] VMnet3 – storage `10.10.20.0/24`, host-only, DHCP **off**

    ![Virtual Network Editor – VMnet2 and VMnet3](img/00-vmnet.png)

- [x] Fill in the hardware and addressing tables in the main README

## Stage 1 – VMware ESXi ✅

**Session 1 – Installation**
- [x] Workstation VM: 4 vCPU, 12 GB RAM, *Virtualize Intel VT-x/EPT* enabled, NICs on VMnet2 + VMnet3, 40 GB system disk + 120 GB datastore disk
- [x] Install ESXi, set static IP `10.10.10.10`, DNS and hostname in DCUI
- [x] Log in to the Host Client

**Session 2 – Storage and networking**
- [x] VMFS datastore on the second disk
- [x] `vSwitch0`: management + "VM Network" port group
- [x] `vSwitch1` on the second NIC with VMkernel port `vmk1` = `10.10.20.10` for iSCSI
- [x] Upload ISOs to the datastore

**Session 3 – Virtual machines**
- [x] Windows Server 2022 VM (4 GB RAM, thin disk) + VMware Tools
- [x] Ubuntu Server VM (2 GB RAM)
- [x] Compare actual datastore usage of thin vs thick disks

**Session 4 – Snapshots and VM files**
- [x] Take a snapshot, break something, revert, delete the snapshot
- [x] Inspect VM files in the Datastore Browser (`.vmx`, `.vmdk`, delta files during a snapshot)
- [x] Clone a VM manually: copy its folder and use *Register VM* (no vCenter templates in free ESXi)

## Stage 2 – SAN / iSCSI

**Session 1 – TrueNAS**
- [x] Workstation VM: 2 vCPU, 8 GB RAM, 20 GB system disk + 80 GB data disk, NICs on VMnet2 + VMnet3
- [x] Install, management IP `10.10.10.20`, storage IP `10.10.20.20`
- [x] Create a pool and a 50 GB zvol

**Session 2 – iSCSI target and ESXi**
- [x] TrueNAS iSCSI wizard: portal on `10.10.20.20`, target, extent = zvol, note the IQN
- [x] ESXi: enable the software iSCSI adapter, port binding to `vmk1`
- [x] Dynamic discovery `10.10.20.20`, rescan
- [x] VMFS datastore on the new LUN

**Session 3 – Testing**
- [x] VM on the iSCSI datastore (moved `SRV-LINUX` – cold migration without vCenter)
- [x] Cut the storage path (TrueNAS VMnet3 NIC disconnected for 3.5 min) and observe the VM and datastore (APD), then bring it back
- [ ] Optional: CHAP, MTU 9000 end-to-end

## Stage 3 – Active Directory

**Session 1 – Domain controller**
- [x] Windows Server: static IP `10.10.10.11`, hostname `DC01`
- [x] AD DS role, promote to domain `homelab.internal` (`.internal` instead of `.local`, which conflicts with mDNS)
- [x] Verify: `Get-ADDomain`, SRV records, `dcdiag`
- [ ] Add a reverse lookup zone (moved to session 2)

**Session 2 – DHCP**
- [ ] DHCP role, scope `10.10.10.100–150`, options (gateway, DNS = `10.10.10.11`), authorize in AD
- [ ] DHCP serves the lab network (VMnet2) only – never a real network

**Session 3 – OUs, users, client**
- [ ] OU structure, users and groups
- [ ] Windows client gets an address from DHCP, join it to the domain, log in as a domain user

**Session 4 – Group Policy**
- [ ] 2–3 GPOs: mapped network drive, wallpaper, password policy
- [ ] Verify on the client: `gpupdate /force`, `gpresult /r`

## Stage 4 – Commvault

The trial lasts 30 days, so this stage is done in one go.

**Session 1 – Installation**
- [ ] Download the installer from store.commvault.com
- [ ] Workstation VM: Windows Server, 4 vCPU, 10 GB RAM, 100 GB disk, VMnet2, IP `10.10.10.30`, joined to the domain
- [ ] Install CommServe + MediaAgent on the same VM

**Session 2 – Configuration**
- [ ] Disk library
- [ ] Plan: daily backup, 14-day retention
- [ ] File System agent on `DC01`, subclient with a test folder
- [ ] First full backup

**Session 3 – Monitoring and failures**
- [ ] Add files, run an incremental backup
- [ ] Cause a failure on purpose (power off `DC01` during a job or fill the library)
- [ ] Find the cause in Job Controller and logs, rerun the job
- [ ] Review reports; optional e-mail alert for failed jobs

**Session 4 – Restore**
- [ ] Delete a file and restore it in place
- [ ] Restore it out of place (to another folder)
- [ ] Document the whole scenario in the stage README

## Wrap-up

- [ ] Set all stage statuses to ✅
- [ ] Update the diagram and *Lessons learned* in the main README
- [ ] Optional: re-enable Hyper-V (`bcdedit /set hypervisorlaunchtype auto`)
