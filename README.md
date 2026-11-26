![Small business hardening lab](assets/banner.png)

<h1 align="center">Small Business Hardening Lab</h1>
<p align="center"><b>A fictional small business rebuilt from scratch on a single Hyper-V host: segmentation, NGFW, MFA VPN, tiered AD, backups and a SIEM, all tested.</b></p>

<p align="center">
<img src="https://img.shields.io/badge/Hyper--V-0078D4?style=for-the-badge&logo=windows&logoColor=white">
<img src="https://img.shields.io/badge/Sophos_Firewall-v22-1F3B73?style=for-the-badge">
<img src="https://img.shields.io/badge/Windows_Server-2022-0078D4?style=for-the-badge&logo=windows&logoColor=white">
<img src="https://img.shields.io/badge/Active_Directory-GPO_%7C_Tiering-2F6FBA?style=for-the-badge">
<img src="https://img.shields.io/badge/Wazuh-4.14-3B82F6?style=for-the-badge">
<img src="https://img.shields.io/badge/Zabbix-7.4-D40000?style=for-the-badge">
<img src="https://img.shields.io/badge/Veeam-B%26R_13_CE-00B336?style=for-the-badge">
</p>

> **Simulated scenario, personal portfolio.** The company is fictional. The lab, the configurations and the tests are my own work on my own equipment. Host names, addresses, domain, accounts and any other identifiers have been removed or blurred; machines are referred to by role only. See [NOTICE](NOTICE.md) for terms of use.

| 7 VMs | 6 zones | 30 firewall rules | 1 exposed service | Every control |
|:---:|:---:|:---:|:---:|:---:|
| one Hyper-V host | default deny | no "any" in an allow | MFA SSL VPN | tested |

## Contents

1. [Scenario](#1-scenario)
2. [Lab topology](#2-lab-topology)
3. [Implemented controls](#3-implemented-controls)
4. [Configuration evidence](#4-configuration-evidence)
5. [Verification results](#5-verification-results)
6. [Incidents and lessons learned](#6-incidents-and-lessons-learned)
7. [Pending for production](#7-pending-for-production)
8. [Technologies](#8-technologies)

## 1. Scenario

A small business is hit by ransomware. No single mistake explains it; several common ones stack up. The lab rebuilds the environment so that each one is closed by a specific control:

| Common weakness | Control implemented in the lab |
| --- | --- |
| Remote access exposed to the Internet | Everything inbound from the WAN dropped; remote access only via SSL VPN + TOTP |
| Flat network | Six zones, default deny between them |
| Every user a local admin | Restricted groups by GPO + three-tier admin accounts |
| Data on desktops, removable media allowed | Removable storage blocked; central file server with per-department ACLs |
| Weak passwords | Strong password policy, stricter policy for admins, MFA on the VPN |
| Backups reachable from user PCs | Isolated BACKUP zone, off-host secondary copy, tested restores |
| Nobody watching | IPS on allow rules, logging everywhere, event forwarding + SIEM |

## 2. Lab topology

One laptop running Windows 11 Pro with Hyper-V. There is no physical switch, so **five private vSwitches replace VLANs** and each one ends on its own firewall interface: no traffic between zones can bypass the firewall. A second machine outside the lab hosts the SIEM and the secondary backup copy, so evidence and backups survive if the lab is encrypted.

![Lab network: six zones behind one firewall](assets/network-zones.png)

| Role | Software | Zone |
| --- | --- | --- |
| Firewall | Sophos Firewall v22: NGFW, SSL VPN, DNS | all (one interface per zone) |
| Domain controller | Windows Server 2022: AD DS, DNS | SERVERS |
| File server | Windows Server 2022 + event collector | SERVERS |
| Monitoring | Zabbix 7.4 appliance | SERVERS |
| Backup server | Veeam B&R 13.1 CE + Windows Server Backup repository | BACKUP |
| User PC | Windows 10 22H2 | LAN |
| Admin PC (PAW) | Windows 10 22H2 | MANAGEMENT |
| Off-host machine | Wazuh 4.14 on Docker + secondary backup repository | outside the lab |

![Fig. 1. Hyper-V Manager: the seven lab VMs running (firewall, DC, file server, monitoring, backup, user PC, admin PC)](screenshots/01-hyperv-vms.png)

*Fig. 1. Hyper-V Manager: the seven lab VMs running (firewall, DC, file server, monitoring, backup, user PC, admin PC)*


| Zone | Firewall services answering | Policy |
| --- | --- | --- |
| LAN | DNS | Web out (IPS + filter + TLS inspection), AD to DC, SMB to file server |
| WAN | **SSL VPN only** | Everything else dropped |
| SERVERS | DNS | Internet for updates only; backups to BACKUP |
| MANAGEMENT | Admin console, DNS | Only zone that administers anything |
| GUESTS | DNS | Internet web only; internal denied |
| BACKUP | DNS | Accepts backup traffic from servers only |
| VPN | DNS | Remote work: DC + file server; admin VPN: PAW only |

## 3. Implemented controls

- [x] **Segmentation:** 6 zones, default deny, reject internally / drop from the Internet
- [x] **NGFW:** 30 ordered rules built on named objects, IPS per segment, web policy, HTTPS inspection with QUIC blocked, centralised DNS
- [x] **Remote access:** SSL VPN, AD authentication through an unprivileged bind account, mandatory TOTP, split tunnel per AD group
- [x] **Active Directory:** dedicated OU tree, AGDLP, password GPO + admin password policy, protocol hardening (no LLMNR/mDNS/SMBv1, SMB signing, NTLMv2 only)
- [x] **Tiering:** separate tier 0/1/2 admin accounts, Protected Users, cross-tier logon denied by GPO, PAW
- [x] **Workstations:** no local admins, removable storage blocked, screen lock, Defender PUA, PowerShell logging
- [x] **File server:** per-department shares, ACLs with protected roots, access-based enumeration, SMB encryption
- [x] **Monitoring:** Zabbix with agents and an alert test
- [x] **Logging:** Windows Event Forwarding → Wazuh SIEM on a separate machine
- [x] **Backups:** Windows Server Backup + Veeam CE, isolated repository, off-host copy, file and AD-object restores

## 4. Configuration evidence

### 4.1 Hyper-V and segmentation

| Fig. 2 | Fig. 3 |
| --- | --- |
| ![Fig. 2](screenshots/02-vswitches.png) | ![Fig. 3](screenshots/03-firewall-interfaces.png) |
| *Virtual switches: one external (WAN) and five private, one per zone* | *Firewall interfaces: one port per zone* |

The firewall's own services were cut to the minimum per zone. On the WAN only the SSL VPN answers: ping and the web VPN portal (a login page exposed to brute force and to portal vulnerabilities) were removed.

![Fig. 4. Device access: admin console only from MANAGEMENT, no SSH, the WAN answers the SSL VPN only](screenshots/04-device-access.png)

*Fig. 4. Device access: admin console only from MANAGEMENT, no SSH, the WAN answers the SSL VPN only*


![Fig. 5. From the Internet, the VPN portal and ping to the firewall no longer answer](screenshots/05-wan-closed.png)

*Fig. 5. From the Internet, the VPN portal and ping to the firewall no longer answer*


### 4.2 Firewall rule base

Rules never use loose addresses: hosts and networks are named objects. First match wins, every rule logs, and no allow rule uses "any".

| Block | Rules | Action |
| --- | --- | --- |
| Priority denies | Banned countries, guests to internal networks, external DNS | Reject |
| Domain services | Backup, LAN and PAW to the DC (AD services only) | Accept |
| Security tooling | Collector and PAW to the off-host SIEM; backup copy to the off-host repository | Accept |
| File access | LAN to file server (SMB); event forwarding to the collector | Accept |
| Administration | PAW to LAN, servers and backup (admin protocols) | Accept |
| Monitoring | Zabbix to agents and agents to Zabbix | Accept |
| Backups | Servers to backup server and back (backup protocols, IPS off on this trusted flow) | Accept |
| Internet | LAN and guests (web, IPS, filter); servers and PAW (updates only) | Accept |
| Zone denies | LAN, SERVERS, MANAGEMENT, BACKUP to any | Reject |
| Inbound | WAN to any | Drop |
| VPN | Remote-work group to DC + file server; admin group to PAW | Accept |
| Default | Any to any | Drop |

![Fig. 6. Top of the rule base: priority denies, domain services, off-host security and file access](screenshots/06-rules-top.png)

*Fig. 6. Top of the rule base: priority denies, domain services, off-host security and file access*


### 4.3 IPS, web policy and HTTPS inspection

An IPS policy per segment, stricter for workstations. LAN egress is decrypted with exclusions, **QUIC is blocked** so browsers cannot bypass inspection, and the firewall CA is deployed by GPO.

| Fig. 7 | Fig. 8 |
| --- | --- |
| ![Fig. 7](screenshots/07-lan-internet-rule.png) | ![Fig. 8](screenshots/08-policy-test.png) |
| *LAN to Internet rule: web policy, proxy, HTTPS decryption and QUIC blocked* | *Policy test: the rule accepts the connection, the web policy blocks the gambling category* |


### 4.4 Segmentation tests

![Fig. 9. LAN to Internet: accepted by the LAN-to-Internet rule](screenshots/09-test-lan-internet.png)

*Fig. 9. LAN to Internet: accepted by the LAN-to-Internet rule*


| Fig. 10 | Fig. 11 |
| --- | --- |
| ![Fig. 10](screenshots/10-test-lan-backup-denied.png) | ![Fig. 11](screenshots/11-test-lan-rdp-blocked.png) |
| *LAN to backup server over SMB: rejected. Ransomware on a PC cannot reach the backups* | *From the LAN, RDP to the domain controller: blocked. Administration only from MANAGEMENT* |


### 4.5 SSL VPN with MFA

Exposed remote desktop replaced by the firewall's SSL VPN: AD authentication through an unprivileged bind account, mandatory TOTP, and a **split tunnel per AD group** (remote workers reach only the DC and the file server; admins reach only the PAW). AES-256-GCM and an idle timeout.

| Fig. 12 | Fig. 13 |
| --- | --- |
| ![Fig. 12](screenshots/12-vpn-global.png) | ![Fig. 13](screenshots/13-vpn-split.png) |
| *SSL VPN global settings: address pool, internal DNS, AES-256-GCM* | *SSL VPN policies: none uses the tunnel as default gateway (split tunnel)* |


| Fig. 14 | Fig. 15 |
| --- | --- |
| ![Fig. 14](screenshots/14-vpn-mfa.png) | ![Fig. 15](screenshots/15-vpn-tunnel-up.png) |
| *TOTP is mandatory for both VPN groups* | *Tunnel up: only two host routes are pushed to the client (split tunnel)* |


![Fig. 16. From the VPN: SMB to the file server allowed, RDP denied, user LAN unreachable](screenshots/16-vpn-tests.png)

*Fig. 16. From the VPN: SMB to the file server allowed, RDP denied, user LAN unreachable*

**Issue found in review:** adding one user by hand to a VPN policy made the firewall auto-create an *any → any* rule that overrode the group rule. The split tunnel hid it, because it limited the client routes, not what the firewall allowed. The permissive policies were deleted and the retest confirms only file and AD services pass.

![Fig. 17. VPN rules after the fix: only remote work and admin, then drop-all](screenshots/17-vpn-rules-fixed.png)

*Fig. 17. VPN rules after the fix: only remote work and admin, then drop-all*


### 4.6 Active Directory, GPOs and tiering

Dedicated root OU, default containers redirected, AGDLP everywhere, AD Recycle Bin on. GPOs are linked per OU **and** filtered by WMI, so a workstation policy never lands on a server moved by mistake.

| GPO | Settings |
| --- | --- |
| Passwords (domain) | Length, complexity, history, account lockout |
| Admin password policy | Longer passwords, stricter lockout |
| Network protocols | No LLMNR/mDNS, no SMBv1, SMB signing required, NTLMv2 only, no anonymous enumeration |
| Removable storage | All removable storage denied |
| Workstation hardening | Firewall on all profiles, no autorun, screen lock, Defender PUA, PowerShell logging |
| Local admins | Restricted groups: domain admins + tier admin group |
| Server auditing | Script-block logging, command line in process creation events, larger Security log |

One admin account per tier; GPOs deny local and RDP logon to the other tiers, so a privileged credential never sits in memory on a lower-tier machine (the condition for Mimikatz-style credential theft).

| Machine | Account | Result |
| --- | --- | --- |
| File server | Domain administrator (tier 0) | ❌ Rejected |
| Domain controller | Tier 1 | ❌ Rejected |
| Domain controller | Tier 0 | ✅ Accepted |
| User PC | Tier 1 over RDP | ❌ Rejected |
| User PC | Tier 2 | ✅ Accepted |

![Fig. 18. The file server rejects the domain administrator (tier 0)](screenshots/18-tier-fs-rejects-t0.png)

*Fig. 18. The file server rejects the domain administrator (tier 0)*


| Fig. 19 | Fig. 20 |
| --- | --- |
| ![Fig. 19](screenshots/19-tier-dc-rejects-t1.png) | ![Fig. 20](screenshots/20-tier-pc-rejects-t1.png) |
| *The domain controller rejects the tier-1 account* | *The user PC rejects the tier-1 account over RDP* |


### 4.7 Workstations

| Fig. 21 | Fig. 22 |
| --- | --- |
| ![Fig. 21](screenshots/21-local-admin-before.png) | ![Fig. 22](screenshots/22-local-admin-after.png) |
| *Before: the local user is a member of local Administrators* | *After the GPO: only the domain and tier admin groups remain* |


### 4.8 File server and permissions

One share per department, plus a shared area that some departments can only read. NTFS without inheritance, protected department roots (users work inside but cannot delete or rename the folder), access-based enumeration, SMB 3 encryption required, offline cache off.

| Fig. 23 | Fig. 24 |
| --- | --- |
| ![Fig. 23](screenshots/23-share-access-test.png) | ![Fig. 24](screenshots/24-share-access-denied.png) |
| *A department user writes to their own share, can only read a shared read-only area and cannot open another department* | *Access denied to another department's share* |


### 4.9 Monitoring with Zabbix

Official appliance, agents on the DC and the file server, port open only to the Zabbix server. **Test:** stopping the agent raised a problem within minutes and it auto-resolved on restart.

![Fig. 25. Monitoring: both Windows servers and the monitoring server with agents available](screenshots/25-zabbix-hosts.png)

*Fig. 25. Monitoring: both Windows servers and the monitoring server with agents available*


| Fig. 26 | Fig. 27 |
| --- | --- |
| ![Fig. 26](screenshots/26-zabbix-problem.png) | ![Fig. 27](screenshots/27-zabbix-resolved.png) |
| *Problem raised when the file server agent is stopped* | *Problem auto-resolved when the service comes back* |


### 4.10 Windows Event Forwarding

Source-initiated subscription over WinRM/Kerberos, configured by GPO. Collected events include failed logons and lockouts (4625, 4740, 4771, 4776), privileged logons (4672), process creation (4688), account and group changes (4720–4756), log clearing and audit policy changes (1102, 4719, 104), new services (7045), PowerShell script blocks (4104) and Defender detections (1116, 1117).

| Fig. 28 | Fig. 29 |
| --- | --- |
| ![Fig. 28](screenshots/28-wec-subscription.png) | ![Fig. 29](screenshots/29-wec-4625.png) |
| *Event forwarding: the four domain machines active on the subscription, no errors* | *Failed logons (4625/4771) from two machines centralised on the collector* |


### 4.11 Backups and restores

**Windows Server Backup:** each server writes with its computer account into its own folder on an encrypted SMB share in the BACKUP zone; the DC backs up critical volumes and system state.

| Fig. 30 | Fig. 31 |
| --- | --- |
| ![Fig. 30](screenshots/30-wsb-dc-backup.png) | ![Fig. 31](screenshots/31-wsb-restore.png) |
| *Full domain controller backup completed* | *File restore: 1 file recovered, 0 errors* |

**Veeam B&R 13.1 Community Edition:** daily policy for the DC and the file server, application-aware processing, immediate copy to an off-host repository. Restores tested: a deleted file back to its original location, and a deleted AD user reanimated with the same SID and groups.

![Fig. 32. Repositories: primary in the BACKUP zone, secondary on the off-host machine](screenshots/32-veeam-repos.png)

*Fig. 32. Repositories: primary in the BACKUP zone, secondary on the off-host machine*


![Fig. 33. Backup sessions: daily policy, file restore and secondary copy, all successful](screenshots/33-veeam-sessions.png)

*Fig. 33. Backup sessions: daily policy, file restore and secondary copy, all successful*


| Fig. 34 | Fig. 35 |
| --- | --- |
| ![Fig. 34](screenshots/34-veeam-ad-restore.png) | ![Fig. 35](screenshots/35-ad-user-back.png) |
| *AD object restore: 1 object restored* | *User back, enabled, with original creation date and groups (AD Recycle Bin on)* |


### 4.12 Wazuh SIEM

Wazuh 4.14 (single-node Docker) on the off-host machine. One agent on the event collector reads ForwardedEvents and covers all domain machines. **Test:** brute force and password spraying from the user PC.

| Rule | Description | Level |
| --- | --- | :---: |
| 60122 | Logon failure, bad password | 5 |
| 60115 | Account locked out | 9 |
| 60204 | Multiple logon failures (brute force) | 10 |
| 4728 / 4732 | Added to Domain Admins / Administrators | 12 |

![Fig. 36. SIEM: the agent on the event collector is active](screenshots/36-wazuh-agent.png)

*Fig. 36. SIEM: the agent on the event collector is active*


![Fig. 37. Authentication failures and the lockout alert, mapped to PCI DSS requirements](screenshots/37-wazuh-auth-failures.png)

*Fig. 37. Authentication failures and the lockout alert, mapped to PCI DSS requirements*


![Fig. 38. Rule 60204, level 10 (brute force) among the individual logon failures](screenshots/38-wazuh-bruteforce.png)

*Fig. 38. Rule 60204, level 10 (brute force) among the individual logon failures*


![Fig. 39. Level-12 alerts: additions to Domain Admins (4728) and local Administrators (4732)](screenshots/39-wazuh-level12.png)

*Fig. 39. Level-12 alerts: additions to Domain Admins (4728) and local Administrators (4732)*


## 5. Verification results

| Test | Expected | Result |
| --- | --- | :---: |
| Guests → internal networks | Blocked | ✅ |
| LAN → backup server (SMB) | Blocked | ✅ |
| LAN → DC over RDP | Blocked | ✅ |
| MANAGEMENT → DC over RDP | Allowed | ✅ |
| WAN: VPN portal and ping | No answer | ✅ |
| VPN: SMB / RDP to file server | Allowed / blocked | ✅ |
| VPN client routes | Only two host routes | ✅ |
| Cross-tier logons | Denied | ✅ |
| Department user on another department's share | Denied | ✅ |
| Zabbix agent stopped | Alert + auto-resolve | ✅ |
| Failed logon on any machine | Event on collector in seconds | ✅ |
| Brute force | SIEM level-10 alert | ✅ |
| File and AD object restore | 0 errors, same SID | ✅ |

## 6. Incidents and lessons learned

| Incident | Cause | Fix / lesson |
| --- | --- | --- |
| Two VMs would not boot | Automatic checkpoints filled the disk; merges fail on compressed folders | Merge + disable automatic checkpoints; disk alerts |
| VPN allowed any → any | Auto-rule created by adding a user by hand | Review every automatic rule |
| Installer DVD "access denied" | Removable-storage GPO also blocks virtual DVDs | Temporary, scoped exception; the hardening worked |
| Backup installer crashed | Unpatched server | Patch first; a real finding |
| Large DC backup cut | IPS inspecting SMB to BACKUP | IPS off on that single trusted flow |
| Remote agent push failed | Remote service management blocked | Pre-installed agents, normal in segmented networks |
| Backup account locked repeatedly | Wrong saved credentials tripped the admin lockout policy | One clean credential; the lockout policy worked |

> Hardening you never test is just a hypothesis.

## 7. Pending for production

| Area | Still to build |
| --- | --- |
| Redundancy | Second host, switches, firewall HA, UPS, dual ISP |
| Backups | Immutable and off-site copies |
| Workstations | BitLocker, LAPS, AppLocker/WDAC |
| Logging | Sysmon, dedicated collector, SIEM on its own server with alerting |
| Identity | LDAPS, MFA on the firewall console, authentication policy silos |

## 8. Technologies

`Hyper-V` · `Sophos Firewall v22` · `Windows Server 2022` · `Active Directory / GPO` · `Windows 10` · `Zabbix 7.4` · `Windows Event Forwarding` · `Wazuh 4.14` · `Docker` · `Veeam B&R 13 CE` · `Windows Server Backup` · `PowerShell`

---

**Francisco Fernández Moral** · Máster en Ciberseguridad, IMMUNE Technology Institute · [LinkedIn](https://www.linkedin.com/in/francisco-f-6956073b7/)

<sub>Personal portfolio project. The institution mentioned above is referenced only as the place where I studied; it does not certify or endorse this work. © Francisco Fernández Moral. All rights reserved. See <a href="NOTICE.md">NOTICE</a>.</sub>
