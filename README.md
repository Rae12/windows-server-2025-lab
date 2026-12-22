<div align="center">

<img src="assets/retro-computer.svg" alt="Retro SYSADMIN.EXE computer banner" width="720">

# 💾 SYSADMIN.EXE
### `WINDOWS SERVER 2025 // LAB PORTFOLIO`

![Windows Server](https://img.shields.io/badge/Windows_Server-2025-008080?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-000080?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-Terminal-012456?style=for-the-badge&logo=powershell&logoColor=white)
![WinLab](https://img.shields.io/badge/Environment-WinLab-C0C0C0?style=for-the-badge&labelColor=404040)
![Status](https://img.shields.io/badge/Status-In_Progress-008000?style=for-the-badge)


```diff
Microsoft(R) Systems Administrator
Version 2025.12.09

C:\SYSADMIN> portfolio.exe

Initializing system...

+ [ OK ] Windows Server 2025
+ [ OK ] Active Directory Services
+ [ OK ] Network Administration
+ [ OK ] Troubleshooting Tools

System ready.

C:\SYSADMIN> _
```
</div>

---

## 👾 About this project

I'm an IT professional transitioning into Systems Administration. This portfolio documents my Windows Server 2025 practice using WinLab, a simulated environment for enterprise administration and troubleshooting.

## 🖥️ Lab environment

| Component | Configuration |
|---|---|
| Platform | WinLab — simulated Windows Server 2025 |
| Server | `DC01` |
| Domain | `contoso.local` |
| Client | `CLIENT01` |
| Network | `192.168.1.0/24` (DHCP scenario) |
| Hyper-V scenario | `HV01` / `SRV01` |

> Each lab starts from its own predefined state. These scenarios do not represent one continuously deployed production network.

## 📂 Lab directory

| ID | Lab | Level | Focus |
|---|---|---|---|
| 01 | [Initial server configuration](labs/01-server-configuration/README.md) | Beginner | Hostname, static IP |
| 02 | [Install AD DS and create a forest](labs/02-03-active-directory/README.md) | Beginner | Domain controller, DNS |
| 03 | [OUs, users and groups](labs/02-03-active-directory/README.md) | Beginner | Identity management |
| 04 | [DNS records and a reverse zone](labs/04-dns/README.md) | Intermediate | DNS records, forwarding |
| 05 | [DHCP scope, options and reservation](labs/05-dhcp/README.md) | Intermediate | IP allocation |
| 06 | [Disks, volumes and file shares](labs/06-file-shares/README.md) | Intermediate | Disk and share management |
| 07 | [Web Server (IIS)](labs/07-iis/README.md) | Intermediate | HTTP, HTTPS, site hosting |
| 09 | [Services and Event Viewer](labs/09-event-viewer/README.md) | Beginner | Service troubleshooting, logs |
| 11 | [Windows Defender Firewall](labs/11-firewall/README.md) | Intermediate | RDP, firewall rules, logging |
| 12 | [File server with Server Manager](labs/12-file-server/README.md) | Intermediate | ReFS, SMB encryption, access-based enumeration |
| 13 | [Group Policy](labs/13-group-policy/README.md) | Intermediate | Password policies, GPOs, backups |
| 14 | [Processes and Task Manager](labs/14-task-manager/README.md) | Intermediate | CPU, memory, startup troubleshooting |
| 15 | [Hyper-V](labs/15-hyper-v/README.md) | Intermediate | Virtual machines, switches, checkpoints |
| 16 | [Mapped drives with Group Policy Preferences](labs/16-mapped-drives/README.md) | Intermediate | Drive mapping, policy verification |
| 17 | [Drive letters and mount points](labs/17-mount-points/README.md) | Intermediate | NTFS mount points, access paths |
| 18 | [Storage Spaces](labs/18-storage-spaces/README.md) | Intermediate | Storage pools, resiliency, hot spare |

## 📼 VIDEO ARCHIVES

> `SYSADMIN.EXE // TECHNICAL DEMONSTRATION SERIES`

```diff
C:\SYSADMIN> load videos.exe
+ [ OK ] Video archive loaded
  SELECT A LAB TO BEGIN PLAYBACK_
```

| Lab | Demonstration | Playback |
|---|---|---|
| 01 | [Initial Server Configuration](labs/01-server-configuration/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/vPAynYcMQx8) |
| 02–03 | [Active Directory, Users & Groups](labs/02-03-active-directory/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/aY2dg-FjdcA) |
| 04 | [DNS Configuration](labs/04-dns/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/rZlVcVsqUi0) |
| 05 | [DHCP Configuration](labs/05-dhcp/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/h_aW5NANtng) |
| 06 | [Disks, Volumes & File Shares](labs/06-file-shares/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/JSnrvZuFmHE) |
| 07 | [IIS Web Server](labs/07-iis/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/6GPHgHuxWhw) |
| 09 | [Services & Event Viewer](labs/09-event-viewer/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/lO2NbRm71ps) |
| 11 | [Windows Defender Firewall](labs/11-firewall/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/G3TagNZ3-4E) |
| 12 | [File Server Administration](labs/12-file-server/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/8eOXwKqyN10) |
| 13 | [Group Policy](labs/13-group-policy/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/9KXPsYPGe8w) |
| 14 | [Processes & Task Manager](labs/14-task-manager/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/pSpIMWEPtxc) |
| 15 | [Hyper-V](labs/15-hyper-v/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/pp5SnHBojPg) |
| 16 | [Mapped Drives](labs/16-mapped-drives/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/qEGyXKVF7cw) |
| 17 | [Drive Letters & Mount Points](labs/17-mount-points/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/JQ4_hGEngbY) |
| 18 | [Storage Spaces](labs/18-storage-spaces/README.md) | [![Watch](https://img.shields.io/badge/PLAY-VIDEO-008080?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/bSOEvgapYec) |



## 🕹️ Progress tracker

![Progress](https://img.shields.io/badge/Progress-Reached_Lab_18-008080?style=flat-square)

- [x] Reached Lab 18 in WinLab
- [x] Document and verify completed labs
- [x] Work through Group Policy and virtualization scenarios
- [x] Complete remaining storage and drive management scenarios

## 🛠️ Skills being developed

`Windows Server` · `Active Directory` · `DNS` · `DHCP` · `Group Policy` · `IIS` · `Hyper-V` · `SMB` · `NTFS` · `ReFS` · `Firewall` · `Event Viewer`

## 📸 Lab evidence

[![Lab Evidence](https://img.shields.io/badge/VIEW-LAB_EVIDENCE-008080?style=for-the-badge)](diagrams/SYSADMIN-LAB-EVIDENCE.md)

Explore 10 conceptual infrastructure diagrams, a screenshot capture index and verification guidance. Individual lab pages contain video demonstrations, thumbnail artwork and screenshot checklists. Original configuration screenshots and written verification results are pending.

## 💿 Repository layout

```text
windows-server-2025-lab/
├── README.md
├── assets/        # Retro banner and video thumbnails
├── labs/          # 15 lab pages and screenshot folders
├── diagrams/      # Infrastructure diagrams and evidence guide
└── lab-state/     # Reserved for sanitized WinLab exports
```

## 🎮 Mission objective

Build practical infrastructure administration skills and prepare for a Junior Systems Administrator role through realistic lab scenarios.

---

<div align="center">

`C:\SYSADMIN> exit`  
**💾 SAVE COMPLETE // KEEP LEARNING**

</div>
