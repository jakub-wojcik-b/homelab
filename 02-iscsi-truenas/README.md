# 02 – SAN / iSCSI (TrueNAS)

**Status:** 🔧 in progress

## Goal

Provide block storage over iSCSI from TrueNAS and attach it to ESXi as a shared datastore on a dedicated storage network.

## Scope

- [ ] Install TrueNAS and create a storage pool
- [ ] Create a zvol and expose it as a LUN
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
| TrueNAS version | |
| Target address / portal | |
| Target IQN | |
| Initiator IQN (ESXi) | |
| LUN size | |
| Storage network | |

## Steps

1.

## Screenshots

<!-- ![Description](../img/02-name.png) -->

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| | | |

## Takeaways

-
