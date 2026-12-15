# 03 – Active Directory

**Status:** 🔧 in progress (session 1 ✅ – domain controller)

## Goal

Build an Active Directory domain with core network services and manage a workstation through Group Policy.

## Scope

- [x] Windows Server 2022 with a static IP address
- [x] AD DS role and promotion to a domain controller (`homelab.internal`)
- [ ] DNS: forward zone ✅ (created by the promotion), reverse lookup zone
- [ ] DHCP: scope, options (gateway, DNS), authorization in AD
- [ ] OU structure, users and groups
- [ ] Join a Windows client to the domain
- [ ] GPO: e.g. mapped network drive, wallpaper, password policy
- [ ] Verify policies on the client (`gpupdate /force`, `gpresult /r`)

## Configuration

| Parameter | Value |
|---|---|
| Domain controller | `DC01` – Windows Server 2022 Standard (evaluation), on `datastore1` |
| IP / gateway | 10.10.10.11/24, gateway 10.10.10.1 |
| DNS client on DC01 | 10.10.10.11 (own address) first, 127.0.0.1 second |
| Domain / forest | `homelab.internal` (new forest), NetBIOS `HOMELAB` |
| Functional level | Windows Server 2016 (the highest level available on Server 2022) |
| DC roles | DNS server, Global Catalog, all FSMO roles (single DC) |
| Time zone | Central European Standard Time (UTC+01:00) |
| DHCP scope | *(session 2)* |
| GPOs created | *(session 4)* |

## Steps

### Session 1 – domain controller

1. Started only ESXi (DC01 lives on the local `datastore1`, so TrueNAS was not needed) and powered on `DC01`.
2. Noticed *"Windows License is expired"* on the desktop. `slmgr /dlv` → *License Status: Notification*, `0xC004F009 (grace time expired)`, rearm count 6. An evaluation edition must be activated online within 10 days; the lab has no internet access.
3. `slmgr /rearm` + restart → *Initial grace period*, 10 days, rearm count 5. On an offline server each rearm gives another 10 days, not 180 – enough for the lab (see the [runbook](../docs/runbook-startup-shutdown.md)).
4. Static IP in `ncpa.cpl`: 10.10.10.11/24, gateway 10.10.10.1, DNS 10.10.10.11 (the DC will be its own DNS server).
5. `Rename-Computer -NewName DC01 -Restart` – the name must be final **before** the promotion.
6. Time: the VM was in UTC and its clock was about 8 hours off. `Set-TimeZone -Id "Central European Standard Time"`, then `Set-Date`. Kerberos rejects logons when clocks differ by more than 5 minutes.
7. Snapshot `pre-AD` (without memory) in the Host Client – a rollback point before the promotion.
8. `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` → *Success: True*.
9. Server Manager → *Promote this server to a domain controller*: new forest `homelab.internal`, NetBIOS `HOMELAB`, DNS server and Global Catalog, DSRM password set (stored in a password manager, not in this repo). The DNS delegation warning is expected – there is no parent zone. The server restarted on its own.
10. Logged in as `HOMELAB\Administrator` and verified the domain:
    - `Get-ADDomain` → `homelab.internal`, `Windows2016Domain`, PDC emulator `DC01.homelab.internal`
    - `Get-ADDomainController` → `DC01`, 10.10.10.11, Global Catalog `True`
    - `Resolve-DnsName _ldap._tcp.dc._msdcs.homelab.internal -Type SRV` → `dc01.homelab.internal`, port 389 – the record clients use to find a domain controller
    - `ipconfig /all` → *Primary DNS Suffix* `homelab.internal`
    - `dcdiag /q` → two expected errors right after the promotion (see the problems table)
11. The promotion wizard had set the DNS client to loopback only (`127.0.0.1`). Changed it to the recommended order – own IP first, loopback second: `Set-DnsClientServerAddress -InterfaceAlias Ethernet0 -ServerAddresses 10.10.10.11,127.0.0.1`, then `ipconfig /registerdns`.

## Screenshots

Evaluation license expired (no internet activation in an isolated lab):

![License expired](../img/03-dc01-license-expired.png)

After `slmgr /rearm` – initial grace period, 10 days, 5 rearms left:

![After rearm](../img/03-dc01-license-rearm.png)

Hostname and static IP before the promotion:

![IP and hostname](../img/03-dc01-ip-hostname.png)

Time zone fixed – the clock was about 8 hours off:

![Time zone](../img/03-dc01-time-zone.png)

Snapshot `pre-AD`:

![Snapshot pre-AD](../img/03-dc01-snapshot-pre-ad.png)

AD DS role installed:

![AD DS role](../img/03-dc01-adds-role.png)

Promotion wizard – review options:

![Review options](../img/03-dc01-promotion-review.png)

Domain and domain controller:

![Get-ADDomain](../img/03-ad-get-addomain.png)

![Get-ADDomainController](../img/03-ad-get-addc.png)

SRV record that clients use to find the DC:

![SRV record](../img/03-ad-srv-record.png)

`dcdiag /q` right after the promotion:

![dcdiag](../img/03-ad-dcdiag.png)

DNS client settings after the fix – own IP before loopback:

![ipconfig after](../img/03-dc01-ipconfig-after.png)

Active Directory Users and Computers – the new domain with its default containers:

![ADUC](../img/03-ad-aduc.png)

## Problems and solutions

| Problem | Cause | Solution |
|---|---|---|
| *Windows License is expired*; the server would shut down every hour | Evaluation editions must be activated online within 10 days; the lab network has no internet | `slmgr /rearm` + restart (10 more days, 5 rearms left). In a company: KMS, phone activation or a proper license key |
| Clock about 8 hours off, time zone UTC | Default time zone after installation; the guest clock was wrong | `Set-TimeZone` + `Set-Date` before the promotion; check the ESXi host clock too (VMware Tools syncs the guest time at boot) |
| `Resolve-DnsName` → *DNS name does not exist* | Typos: `dc_msdc`, then `_msdc` instead of `dc._msdcs` | Correct name `_ldap._tcp.dc._msdcs.homelab.internal` (*msdcs* = Microsoft Domain Controllers) |
| `dcdiag` – *DFSREvent* failed | Warnings logged while SYSVOL was being shared for the first time | Expected on a brand-new DC; the test reads the last 24 hours of the log – re-check later |
| `dcdiag` – *SystemLog* failed, event 5774 | Netlogon tried to register DNS records during the restart, before the DNS server was ready | Records were registered afterwards (SRV lookup works); `ipconfig /registerdns`; re-check after 24 hours |
| DNS client set to loopback only after the promotion | Default behaviour of the promotion wizard | Own IP first, `127.0.0.1` second (Microsoft recommendation; with more DCs: a partner DC first) |

## Takeaways

- **Before** promoting a server to a DC: final hostname, static IP, correct time zone and clock. Renaming a DC later is possible but painful.
- AD depends on DNS: clients find domain controllers through SRV records in `_msdcs`. No working DNS = no domain join and no logons.
- Kerberos tolerates a 5-minute clock difference. Time hierarchy in a domain: clients → DC, PDC emulator → external NTP source.
- `.internal` is reserved for private networks; `.local` conflicts with mDNS. Best practice in a company: a subdomain of a domain you own (e.g. `ad.company.com`).
- Snapshots of domain controllers are fine as a lab rollback point, but in production reverting a DC snapshot with more than one DC risks a USN rollback – DCs are restored from AD-aware backups.
- Licensing is part of infrastructure work: an offline server needs a planned activation method.
