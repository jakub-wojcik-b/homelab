# 04 – Commvault

**Status:** 🔧 in progress

## Goal

Install a Commvault trial, configure backups of a server in the lab, monitor jobs and verify data restores.

> Note: the free edition of ESXi has a limited API, so full-VM backup through the Virtual Server Agent may not work. In this lab I use the File System agent installed inside the virtual machine.

## Scope

- [ ] Virtual machine for the CommServe (Windows Server, sized per requirements)
- [ ] Install the CommServe and a MediaAgent
- [ ] Disk library
- [ ] Plan: schedule (RPO) and retention
- [ ] Install the File System agent on the AD server
- [ ] Subclient – select the data to protect
- [ ] First full backup, then incrementals
- [ ] Monitoring: Job Controller, reports, alerts
- [ ] Trigger a failure on purpose (e.g. client powered off) and analyze the failed job
- [ ] Restore test: deleted file → restore in place and to another location

## Configuration

| Parameter | Value |
|---|---|
| Commvault version | |
| CommServe | |
| MediaAgent | |
| Library | |
| Plan (schedule / retention) | |
| Protected data | |

## Steps

1.

## Screenshots

<!-- ![Description](../img/04-name.png) -->

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| | | |

## Takeaways

-
