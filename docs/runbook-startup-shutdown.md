# Runbook – starting and stopping the lab

The order matters: virtual machines live on the iSCSI datastore, so the storage must be up before the host looks for its LUNs. Same rule as in a server room after a power cut: network → storage → hosts → infrastructure services → applications. Shutting down goes in reverse.

## Start

1. **VMware Workstation** on the laptop (VMnet2 and VMnet3 exist, host-only, no DHCP).
2. **`TrueNAS01`** – wait until the console menu shows the web UI address (about 1–2 minutes).
   - Check: `http://10.10.10.20` opens, *Shares → iSCSI* service is running.
3. **ESXi `esxi01`** – wait for the DCUI screen with 10.10.10.10.
   - Check: Host Client → *Storage → Datastores* → `iscsi-ds01` is listed and has free space.
   - If it is missing (ESXi was faster than TrueNAS): *Storage → Adapters → Rescan*.
4. **Virtual machines** in the Host Client – only the ones needed for the session (RAM: ESXi has 10 GB).
   - Check: `ssh <user>@10.10.10.12` for `SRV-LINUX`.

## Stop

1. Virtual machines: *Guest OS → Shut down* (not *Power off*) – a clean shutdown removes the `.vswp` files and `.lck` locks.
2. ESXi: *Host → Shut down* (or enter maintenance mode first).
3. `TrueNAS01`: *Power → Shut down* in the web UI.
4. Close Workstation.

## Recurring maintenance

- **Windows Server evaluation (`DC01`):** the lab has no internet, so online activation is impossible and each `slmgr /rearm` gives 10 days. About every 9 days: `slmgr /dlv` (check *Time remaining*), then `slmgr /rearm` and restart. 5 rearms left after 15 Dec 2026.
- **ESXi evaluation:** 60 days from installation (end of November 2026).
- **Time:** after a host restart, check that `DC01` shows the correct time (Kerberos allows a 5-minute difference).

## What happens if the order is wrong

| Mistake | Effect | Fix |
|---|---|---|
| ESXi started before TrueNAS | `iscsi-ds01` not mounted, VMs on it cannot start | start TrueNAS, then *Rescan* on the iSCSI adapter |
| TrueNAS stopped while VMs are running | All Paths Down: VM disk I/O freezes (tested in [stage 2](../02-iscsi-truenas/README.md)) | bring TrueNAS back; the VMs resume by themselves |
| Laptop shut down with ESXi running | leftover `.vswp` files, possible unclean guest file systems | shut down in the order above |
