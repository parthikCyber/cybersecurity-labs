## `$ cat overview.txt`

This was my first hands-on cybersecurity lab. I built an isolated environment using VirtualBox on Windows, with Kali Linux as the attacking machine and Metasploitable2 as the intentionally vulnerable target. The goal was to practice network scanning, service identification, and understand the real-world impact of an unauthenticated root shell.

| | |
|---|---|
| **Date** | December 2026 |
| **Environment** | Personal isolated lab (Windows + VirtualBox) |
| **Target** | Metasploitable2 |
| **Objective** | Identify exposed network services and assess the security impact of an unauthenticated root-access service |
| **Authorization** | Authorized testing on my own virtual machines |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat architecture.txt`

The lab uses a single isolated network that only the two lab machines can see. Neither machine was ever connected to my home network or the internet during testing.

```mermaid
flowchart LR
  subgraph HOSTONLY["VirtualBox · Host-only network"]
    K["Kali Linux<br/>(attacker)"] --- M["Metasploitable2<br/>192.168.56.101<br/>(target)"]
  end
  classDef node fill:#0D1117,stroke:#3EC6D6,stroke-width:1px,color:#F0F6FC
  class K,M node
  style HOSTONLY fill:transparent,stroke:#3EC6D6,stroke-dasharray:4 4,color:#3EC6D6
```

This configuration ensures the deliberately vulnerable machine can never be reached from outside the two VMs.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat lab_setup.txt`

### 1. Installing VirtualBox

I installed Oracle VirtualBox on my Windows laptop as the platform to run both virtual machines.

### 2. Setting up Kali Linux (attacker)

I downloaded the official pre-built Kali Linux VirtualBox image from kali.org and added it directly to VirtualBox using **Machine → Add**, since it ships as a ready-made virtual machine rather than an installable disc image.

| Setting | Configuration |
|---|---|
| Source | Official Kali VirtualBox image (kali.org) |
| Default credentials | `kali` / `kali` |
| Network adapter | Host-only Adapter |

### 3. Setting up Metasploitable2 (target)

I downloaded the Metasploitable2 disk image from SourceForge and created a new virtual machine around it manually, attaching the provided `.vmdk` disk file directly rather than creating a new blank disk.

| Setting | Configuration |
|---|---|
| OS type | Linux (Ubuntu, 32-bit) |
| Base memory | 1024 MB |
| Hard disk | Existing `Metasploitable.vmdk` file |
| Network adapter | Host-only Adapter (same as Kali) |

### 4. Network isolation

Both virtual machines were configured with a **Host-only Adapter** using the same VirtualBox host-only network (`VirtualBox Host-Only Ethernet Adapter`). This keeps the two machines able to talk to each other while remaining completely cut off from the internet and my real home network.

I confirmed connectivity between the two machines using `ping`, which returned **0% packet loss**.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat methodology.txt`

### 1. Network discovery

I identified the target's IP address from inside Metasploitable2, then verified connectivity from Kali.

| Action | Command | Result |
|---|---|---|
| Identify the target's IP | `ifconfig` (run on Metasploitable2) | `192.168.56.101` |
| Verify connectivity | `ping 192.168.56.101` (run on Kali) | 0% packet loss |

### 2. Service detection

I ran an Nmap scan from Kali against the target to identify open ports and the services running behind them.

```bash
nmap -sV 192.168.56.101
```

**Result:** The scan completed successfully in **13.06 seconds**, with no delays or troubleshooting required.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat scan_results.txt`

The scan identified a wide range of exposed network services:

| Port | Service | Security consideration |
|---|---|---|
| `21/tcp` | vsftpd 2.3.4 | Known to have a backdoored version in the wild |
| `22/tcp` | OpenSSH 4.7p1 | Old version, review for known vulnerabilities |
| `23/tcp` | Telnet | Unencrypted remote login protocol |
| `25/tcp` | Postfix smtpd | Exposed mail service |
| `53/tcp` | ISC BIND 9.4.2 | Exposed DNS service |
| `80/tcp` | Apache httpd 2.2.8 | Old web server version |
| `111/tcp` | rpcbind | Exposes RPC service mapping |
| `139/445/tcp` | Samba | File-sharing service, common attack target |
| `512-514/tcp` | exec / login / shell (r-services) | Legacy remote access services |
| `1099/tcp` | Java RMI | Can allow remote code execution if misconfigured |
| **`1524/tcp`** | **Bind shell** | **Unauthenticated root access** |
| `2049/tcp` | NFS | Exposed network file sharing |
| `2121/tcp` | ProFTPD 1.3.1 | Legacy FTP service |
| `3306/tcp` | MySQL | Exposed database service |
| `5432/tcp` | PostgreSQL | Exposed database service |
| `5900/tcp` | VNC | Remote desktop service |
| `6000/tcp` | X11 | Exposed graphical display service |
| `6667/tcp` | UnrealIRCd | IRC service requiring vulnerability review |
| `8009/tcp` | Apache JServ Protocol | Exposed application connector |
| `8180/tcp` | Apache Tomcat | Exposed application server |

Nmap also reported Unix/Linux OS information through service detection.

**The presence of an open port does not automatically confirm a vulnerability.** For this lab, I selected port `1524/tcp` for deeper analysis, since Nmap's own service detection flagged it directly as `Metasploitable root shell`.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat vulnerability_analysis.txt`

### Unauthenticated bind shell

A bind shell is a service that listens on a network port and hands over a command-line shell to anyone who connects to it, with no login step. In Metasploitable2, this is intentionally exposed for training purposes.

| | |
|---|---|
| **Port** | 1524/TCP |
| **Service** | Bind shell |
| **Vulnerability** | Missing authentication |
| **Access level** | Root (highest privilege level on the system) |
| **Security impact** | Critical |

### Procedure

I connected to the exposed service using Netcat, a tool that opens a raw connection to a specific port:

```bash
nc 192.168.56.101 1524
```

The connection produced no banner or prompt, but a working shell was present underneath. I verified this by running:

```bash
whoami
```

**Output:**

```text
root
```

I then inspected the local user accounts:

```bash
cat /etc/passwd
```

The file listed every account on the system, including:

| Account | Observation |
|---|---|
| `root` | Administrative account, UID 0 |
| `msfadmin` | Regular user account, UID 1000 |
| `user` | Additional test account |

Each account's password field showed `x`, meaning the actual password hash is stored separately in `/etc/shadow`. I deliberately did not access `/etc/shadow`, since it was not necessary to demonstrate the vulnerability.

### Security impact

No exploit code, credentials, or special tooling were required — a single Netcat connection was enough to gain full administrative access. An attacker with network access to this service could compromise all three pillars of the CIA triad:

| Security principle | Potential impact |
|---|---|
| Confidentiality | Unauthorized access to sensitive information |
| Integrity | Unauthorized modification of files and configurations |
| Availability | Disruption of services or system operations |

These are theoretical consequences based on the access level obtained. No destructive actions were performed, and the target system was not modified.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat defensive_considerations.txt`

The following are theoretical defensive measures based on the identified vulnerability. They were not implemented or tested during this lab.

### Prevention and mitigation

- Remove unauthorized or unnecessary bind shells.
- Disable unnecessary network services entirely.
- Restrict network access to sensitive ports using firewall rules.
- Apply network segmentation to isolate critical or legacy systems.
- Apply the principle of least privilege to all running services.
- Require authentication for any remote access service.
- Perform regular vulnerability assessments and patch management.
- Maintain an inventory of authorized services and open ports.

### Detection and monitoring

| Indicator | What a security analyst could investigate |
|---|---|
| Unexpected listening port | Possible unauthorized network service |
| Unexpected TCP connection | Possible unauthorized remote access |
| Network-facing shell running as root | Suspicious process with elevated privileges |
| Unusual command execution | Possible unauthorized system activity |
| Changes to sensitive files | Possible compromise of system integrity |

These are possible detection opportunities, not alerts that were actually observed during this lab.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat lessons_learned.txt`

- How to build an isolated virtual lab using VirtualBox on Windows, including correctly attaching an existing disk image rather than creating a new blank one.
- The importance of network isolation (host-only networking) when working with intentionally vulnerable machines.
- How to identify open ports, running services, and service versions using Nmap.
- How to use Netcat to connect directly to an exposed network service.
- How to verify user privileges and inspect local accounts in Linux.
- The purpose and difference between `/etc/passwd` and `/etc/shadow`.
- The difference between an exposed service and a confirmed, exploitable vulnerability.
- The security risk posed by unauthenticated services running with root privileges.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:3EC6D6,100:0D1117&height=2" width="100%" alt="">

## `$ cat conclusion.txt`

This lab gave me practical, hands-on experience in building an isolated test environment, scanning a target system, and demonstrating the real-world impact of an exposed, unauthenticated service.

The main takeaway was that a critical vulnerability does not require a complex attack chain. A single misconfigured, unauthenticated service running with root privileges was enough to fully compromise the target machine with one command.

