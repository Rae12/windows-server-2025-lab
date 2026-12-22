# 💾 SYSADMIN.EXE | Lab Evidence

![Platform](https://img.shields.io/badge/PLATFORM-Windows_Server_2025-008080?style=flat-square)
![Environment](https://img.shields.io/badge/ENVIRONMENT-WinLab-000080?style=flat-square)
![Evidence](https://img.shields.io/badge/FORMAT-Diagrams_%2B_Videos-C0C0C0?style=flat-square)

```diff
C:\SYSADMIN> load evidence.exe
+ [ OK ] Architecture diagrams loaded
+ [ OK ] Video reference index loaded
  SELECT A LAB_
```

These diagrams describe the intended configurations and workflows in my Windows Server 2025 **simulated WinLab** exercises. Each scenario starts from its own predefined state. The diagrams are conceptual, not screenshots or proof of a single live network. Video links come from the project README; playback and results have not been independently checked.

## 🌐 01–05 | Network & identity overview

```mermaid
flowchart TB
  R["Router / default gateway"]
  N["Lab network · 192.168.1.0/24<br/>DHCP scenario"]
  C["CLIENT01"]
  D["DC01 · Windows Server 2025"]
  AD["AD DS · contoso.local"]
  DNS["DNS"]
  DHCP["DHCP scope / reservation"]
  R --- N
  N --- C
  N --- D
  D --- AD
  D --- DNS
  D --- DHCP
  C -. "DNS queries / DHCP requests" .-> D
  classDef retro fill:#006e72,color:#fff,stroke:#003a3c,stroke-width:2px
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class R,N,C retro
  class D,AD,DNS,DHCP server
```

**Verify:** Server name and static IP; domain configuration; client lease, DNS and gateway. This combines related lab concepts for illustration rather than asserting all services ran simultaneously.

## 👥 02–03 | Active Directory structure

```mermaid
flowchart TD
  F["Forest: contoso.local"]
  DC["DC01 · Domain controller"]
  OU["Organizational unit"]
  U["Domain user accounts"]
  G["Security group"]
  RS["Authorized resources"]
  F --> DC
  DC --> OU
  OU --> U
  OU --> G
  U -. "Membership" .-> G
  G -->|"Permissions"| RS
  classDef retro fill:#006e72,color:#fff,stroke:#003a3c
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class F,DC server
  class OU,U,G,RS retro
```

**Verify:** OU location, user account properties and group membership; show the actual domain controller and domain in the video.

## 🔎 04 | DNS resolution

```mermaid
flowchart LR
  C["Client"]
  D["DC01 · DNS"]
  F["Forward lookup<br/>A record: name to IPv4"]
  R["Reverse lookup<br/>PTR: IP to name"]
  U["Configured forwarder"]
  C -->|"Query"| D
  D --> F
  D --> R
  D -. "External query if needed" .-> U
  D -->|"Response"| C
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class D server
```

**Verify:** Configured A and PTR records, reverse zone, forwarder and a successful lookup.

## 📡 05 | DHCP address assignment

```mermaid
sequenceDiagram
  participant C as CLIENT01
  participant D as DC01 DHCP
  C->>D: Discover
  D-->>C: Offer
  C->>D: Request
  D-->>C: Acknowledge
  Note over C,D: Lease, subnet mask, gateway and DNS options
  Note over D: Reservation associates a client identifier with an address
```

**Verify:** Scope range and options, reservation and a client lease matching the expected configuration.

## 💽 06 / 12 / 17 / 18 | Storage & secure file sharing

```mermaid
flowchart TB
  subgraph Standard["Traditional storage · Labs 06, 12, 17"]
    D["Disk"] --> V["Formatted volume"]
    V --> A["Drive letter or NTFS mount point"]
    V --> S["SMB share"]
    G["Security group"] --> P["Share and file permissions"]
    P --> S
    S --> C["Authorized client"]
  end
  subgraph Pool["Storage Spaces · Lab 18"]
    D1["Physical disk"] --> SP["Storage pool"]
    D2["Physical disk"] --> SP
    SP --> VD["Virtual disk · selected resiliency"]
    VD --> V2["Formatted volume"]
    HS["Hot spare (if configured)"] -.-> SP
  end
  classDef retro fill:#006e72,color:#fff,stroke:#003a3c
  class S,SP,VD retro
```

**Verify:** Volume and filesystem, access paths, shares and effective permissions. For Lab 12, capture SMB encryption and access-based enumeration settings. For Lab 18, capture actual pool, resiliency and provisioning settings. A resilient disk layout is not a backup.

## 🕸️ 07 | IIS web hosting

```mermaid
flowchart LR
  B["Client browser"]
  W["IIS web server"]
  S1["Internal website"]
  S2["Reporting website"]
  T["TLS certificate / HTTPS binding"]
  B -->|"HTTP or HTTPS"| W
  W --> S1
  W --> S2
  T --> W
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class W server
```

**Verify:** IIS sites, bindings and a successful browser request using the configured hostname and protocol.

## 🚨 09 / 14 | Troubleshooting workflow

```mermaid
flowchart TD
  A["Reported issue"] --> B["Check symptoms and scope"]
  B --> C{"Service or performance?"}
  C -->|"Service"| E["Services / Event Viewer"]
  C -->|"Performance"| T["Task Manager · CPU / memory"]
  E --> I["Identify likely cause"]
  T --> I
  I --> R["Apply targeted resolution"]
  R --> V{"Retest"}
  V -->|"Still failing"| B
  V -->|"Expected result"| X["Document outcome"]
  classDef retro fill:#006e72,color:#fff,stroke:#003a3c
  class R,X retro
```

**Verify:** Show the initial symptom, relevant log or process, resolution and final retest. Do not invent event IDs or resource usage percentages.

## 🛡️ 11 | Firewall traffic control

```mermaid
flowchart LR
  C["Remote client"] --> F["Windows Defender Firewall"]
  F -->|"Allow authorized RDP traffic"| R["Remote Desktop service"]
  F -->|"Block Telnet traffic as configured"| B["Blocked connection"]
  F --> L["Firewall log"]
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class F server
```

**Verify:** Actual rule direction, profile, port, protocol, action and connection retest; keep any remote administration restricted to an authorized lab network.

## 📋 13 / 16 | Group Policy & mapped drives

```mermaid
flowchart TD
  D["Active Directory"]
  G["Group Policy Object"]
  O["Target domain / OU"]
  U["Target user or computer"]
  P["Applied settings"]
  M["Group Policy Preferences · drive mapping"]
  S["SMB file share"]
  D --> G
  G -->|"Linked at appropriate scope"| O
  O --> U
  G --> P
  G --> M
  M -->|"Targeted mapping"| U
  U -->|"Access subject to permissions"| S
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class D,G server
```

**Verify:** GPO link and scope, resulting policy, mapped drives and actual share access. A drive mapping does not grant permissions by itself. Domain account password policy has different scope requirements from a user desktop GPO.

## 🖥️ 15 | Hyper-V architecture

```mermaid
flowchart TB
  H["HV01 · Hyper-V host"]
  V["Virtual switch"]
  VM["SRV01 · Windows Server 2025 VM"]
  C["Checkpoint"]
  N["Lab network (depending on switch type)"]
  H --> VM
  H --> V
  VM --> V
  V -.-> N
  VM --> C
  classDef server fill:#000080,color:#fff,stroke:#6464ba
  class H,VM server
```

**Verify:** VM settings, virtual switch attachment, checkpoint and guest connectivity; distinguish checkpoints from independent backups.

---

## 📸 Evidence capture index

For each lab, capture two or three frames from the original video: the relevant configuration, then the verified result. These are recommended captures, not evidence files that already exist.

| Lab | Capture configuration | Capture verification | Video |
|---|---|---|---|
| 01 | Local Server settings | Hostname and static IP | [Watch](https://youtu.be/vPAynYcMQx8) |
| 02–03 | AD DS, OUs and security groups | Domain, user and group membership | [Watch](https://youtu.be/aY2dg-FjdcA) |
| 04 | DNS zones and records | Forward and reverse lookup | [Watch](https://youtu.be/rZlVcVsqUi0) |
| 05 | DHCP scope, options, reservation | CLIENT01 lease and network settings | [Watch](https://youtu.be/h_aW5NANtng) |
| 06 | Disk and shared folder configuration | Volume status and share access | [Watch](https://youtu.be/JSnrvZuFmHE) |
| 07 | IIS sites and bindings | Browser loading configured site | [Watch](https://youtu.be/6GPHgHuxWhw) |
| 09 | Relevant events and service state | Service running and printing retest | [Watch](https://youtu.be/lO2NbRm71ps) |
| 11 | Firewall rules | Authorized connectivity and logging | [Watch](https://youtu.be/G3TagNZ3-4E) |
| 12 | Volumes, SMB share properties | Encryption, ABE and access check | [Watch](https://youtu.be/8eOXwKqyN10) |
| 13 | GPO configuration and links | Resulting settings and policy scope | [Watch](https://youtu.be/9KXPsYPGe8w) |
| 14 | Task Manager before changes | Process state and resource usage after | [Watch](https://youtu.be/pSpIMWEPtxc) |
| 15 | VM and virtual switch settings | Guest connectivity and checkpoint | [Watch](https://youtu.be/pp5SnHBojPg) |
| 16 | Drive Map preference and targeting | Mapped drives at sign-in | [Watch](https://youtu.be/qEGyXKVF7cw) |
| 17 | Disk Management access paths | Accessible drive and mount folder | [Watch](https://youtu.be/JQ4_hGEngbY) |
| 18 | Storage pool and virtual disk settings | Volume health and resiliency settings | [Watch](https://youtu.be/bSOEvgapYec) |

## 🧪 Verification notes for real Windows practice

These commands are examples for a real Windows environment. Use only the tools supported by WinLab when working in the simulator. Record actual observed output rather than expected results.

| Area | Example verification |
|---|---|
| Server identity/network | `hostname`, `ipconfig /all` |
| Active Directory | `Get-ADDomain`, `Get-ADGroupMember` (specify group) |
| DNS | `nslookup` for configured name and IP |
| DHCP | DHCP lease view and `ipconfig /all` on client |
| File shares | `Get-SmbShare`, `Get-SmbShareAccess` (specify share) |
| Services | `Get-Service Spooler`, Event Viewer |
| Group Policy | `gpresult /r` on target system |
| Mapped drives | `net use` |
| Hyper-V | `Get-VM`, `Get-VMSwitch` |
| Storage | `Get-Volume`, `Get-StoragePool`, `Get-VirtualDisk` |

## 📁 Add your own evidence

Suggested folder structure:

```text
windows-server-2025-lab/
├── README.md
├── diagrams/
│   └── SYSADMIN-LAB-EVIDENCE.md
└── labs/
    ├── 01-server-configuration/
    │   ├── README.md
    │   └── screenshots/
    ├── 02-03-active-directory/
    │   ├── README.md
    │   └── screenshots/
    └── ... 
```

Use this short structure in each lab README:

- **Objective:** What I configured or investigated.
- **Actions:** Two or three key steps I actually performed.
- **Verification:** What I observed when retesting.
- **Evidence:** Original before/after screenshots and video link.
- **Takeaway:** One thing I learned.

Only add a screenshot link after uploading the corresponding file. Review screenshots and recordings for passwords, keys, tokens, real customer data, and personal information before publishing.

---

`C:\SYSADMIN> exit` · 💾 END OF EVIDENCE INDEX
