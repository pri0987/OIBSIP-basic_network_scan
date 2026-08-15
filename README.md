# Basic Network Scanning with Nmap

## 📌 Project Overview

This project demonstrates basic network scanning using **Nmap (Network Mapper)** on a local Windows machine.

The purpose of the project is to identify:

- Open network ports
- Services running on open ports
- Service versions
- Operating system information
- Potential security risks associated with exposed services

All scans were performed on a **local machine that I own**, following ethical and authorized security-testing practices.

---

## 🎯 Objective

The main objective of this project is to perform network reconnaissance using Nmap and analyze the security implications of the services discovered on the target machine.

The project includes:

1. Installing Nmap
2. Performing a basic port scan
3. Performing service and version detection
4. Performing operating system detection
5. Identifying all open ports
6. Analyzing the services running on those ports
7. Documenting potential security risks
8. Maintaining screenshots of the scan results

---

# 🔎 What is Nmap?

**Nmap (Network Mapper)** is a free and open-source network scanning and security auditing tool.

It is widely used by network administrators, cybersecurity professionals, and security researchers to discover devices and services on a network.

Nmap can be used to:

- Discover active hosts
- Identify open and closed ports
- Detect services running on ports
- Determine service versions
- Detect operating systems
- Perform security assessments
- Help administrators identify unnecessary exposed services

Nmap provides useful information about the network configuration of a system and can help administrators improve its security.

---

# 🌐 Why Network Scanning Matters

Network scanning is an important part of cybersecurity and system administration.

A computer may have several network services running in the background. Each open port represents a possible communication point and therefore contributes to the system's attack surface.

Network scanning helps security professionals:

- Identify unnecessary open ports
- Discover exposed services
- Detect potentially risky configurations
- Verify firewall configurations
- Identify outdated services
- Understand the network attack surface
- Improve overall system security

For example, if a database service such as MySQL is unnecessarily accessible from other devices, it could increase the risk of unauthorized access.

Regular scanning of systems that you are authorized to test helps administrators identify and reduce these risks.

---

# 🛠️ Tools and Technologies

| Tool | Purpose |
|------|---------|
| Nmap 7.99 | Network scanning and service detection |
| Windows 11 | Target operating system |
| Command Prompt | Executing Nmap commands |
| GitHub | Project documentation and storage |

---

# 💻 Nmap Installation

## Windows Installation

### Step 1: Download Nmap

Nmap was downloaded from the official Nmap website:

**Official Website:**  
https://nmap.org/

**Official Download Page:**  
https://nmap.org/download.html

### Step 2: Install Nmap

1. Download the Windows installer from the official Nmap website.
2. Run the downloaded installer.
3. Follow the installation wizard.
4. Keep the default installation options.
5. Allow the installation of **Npcap** when prompted.
6. Complete the installation.

### Step 3: Verify Installation

Open Command Prompt and run:

```bash
nmap --version
```

The installed Nmap version should be displayed.

The version used in this project was:

```text
Nmap 7.99
```

---

# 🎯 Target Information

The scans were performed on a local machine.

| Information | Value |
|------------|-------|
| Target IP | `192.168.1.4` |
| Hostname | `priyanshu-4114` |
| Operating System | Microsoft Windows 11 |
| Device Type | General Purpose |
| Nmap Version | 7.99 |

> **Note:** The target IP address shown above belongs to the local machine used for this educational project.

---

# 🔍 Scanning Commands

## 1. Basic Port Scan

The following command was used:

```bash
nmap 192.168.1.4
```

### Purpose

The basic scan identifies open TCP ports and the services commonly associated with those ports.

### Result

The scan identified four open ports:

```text
135/tcp   open   msrpc
139/tcp   open   netbios-ssn
445/tcp   open   microsoft-ds
3306/tcp  open   mysql
```

---

# 🔬 2. Service Version Detection

The following command was used:

```bash
nmap -sV 192.168.1.4
```

### Purpose

The `-sV` option attempts to identify the software and version associated with each open service.

### Result

```text
135/tcp   open   msrpc          Microsoft Windows RPC
139/tcp   open   netbios-ssn     Microsoft Windows NetBIOS
445/tcp   open   microsoft-ds    Microsoft Windows SMB
3306/tcp  open   mysql           MySQL (Unauthorized)
```

Nmap also identified the operating system as Windows.

---

# 🖥️ 3. Operating System Detection

The following command was used:

```bash
nmap -O 192.168.1.4
```

### Purpose

The `-O` option enables Nmap's operating-system detection functionality.

### Result

Nmap identified the target as:

```text
Running: Microsoft Windows 11

OS Details:
Microsoft Windows 11 24H2 - 25H2

Device Type:
General Purpose
```

---

# 📊 Open Port Summary

| Port | Protocol | Service | Status |
|------|----------|---------|--------|
| 135 | TCP | MSRPC | Open |
| 139 | TCP | NetBIOS-SSN | Open |
| 445 | TCP | Microsoft-DS / SMB | Open |
| 3306 | TCP | MySQL | Open |

A total of **4 open TCP ports** were identified.

---

# 🔐 Security Analysis

## Port 135 — MSRPC

### What does it do?

Port 135 is commonly associated with **Microsoft Remote Procedure Call (RPC)**.

RPC allows Windows applications and services to communicate with one another and is used by various Windows administrative and networking functions.

### Security Risk

If RPC services are accessible from untrusted networks, they can increase the attack surface of a Windows system. Vulnerabilities in RPC-related services have historically been exploited by attackers.

### Recommendation

- Keep Windows security updates installed.
- Use Windows Firewall.
- Restrict access to trusted networks.
- Avoid exposing RPC services directly to the public Internet.

---

## Port 139 — NetBIOS-SSN

### What does it do?

Port 139 is associated with the **NetBIOS Session Service**.

It can support Windows network communication and file/printer sharing, particularly in older Windows networking environments.

### Security Risk

An exposed NetBIOS service may provide information about the system and network environment. Misconfigured file-sharing services can also expose resources to unauthorized users.

### Recommendation

- Disable NetBIOS when it is not required.
- Restrict access to trusted devices.
- Use Windows Firewall.
- Review Windows file-sharing settings.

---

## Port 445 — Microsoft-DS / SMB

### What does it do?

Port 445 is commonly used by **SMB (Server Message Block)** for Windows file and printer sharing.

### Security Risk

SMB is an important Windows networking service but has historically been targeted by malware and attackers. Vulnerable or incorrectly configured SMB services can expose systems to significant security risks.

### Recommendation

- Keep Windows fully updated.
- Disable **SMBv1** if it is not required.
- Restrict SMB access to trusted networks.
- Use firewall rules to control access to port 445.
- Avoid exposing SMB directly to the Internet.

---

## Port 3306 — MySQL

### What does it do?

Port 3306 is the default TCP port commonly used by the **MySQL database server**.

Applications can use this port to communicate with a MySQL database.

### Security Risk

If MySQL is accessible from untrusted systems, attackers may attempt unauthorized authentication or exploit vulnerabilities in the database software.

A database server may also contain sensitive application information.

### Recommendation

- Restrict MySQL access to trusted hosts.
- Use strong database passwords.
- Keep MySQL updated.
- Avoid exposing port 3306 directly to the Internet.
- Use firewall rules to control database access.

---

# 📸 Screenshots

Screenshots of the Nmap scans are included in the `screenshots` directory.

```text
screenshots/
│
├── basic_scan.png
├── service_scan.png
└── os_detection.png
```

### Screenshot 1 — Basic Scan

Command:

```bash
nmap 192.168.1.4
```

This screenshot shows the four open ports discovered during the basic scan.

### Screenshot 2 — Service Version Scan

Command:

```bash
nmap -sV 192.168.1.4
```

This screenshot shows the services and versions detected by Nmap.

### Screenshot 3 — OS Detection

Command:

```bash
nmap -O 192.168.1.4
```

This screenshot shows the operating-system detection results.

---

# 📄 Project Files

The repository contains the following files:

```text
Basic-Network-Scanning-with-Nmap/
│
├── README.md
├── nmap_scan_results.txt
│
└── screenshots/
    ├── basic_scan.png
    ├── service_scan.png
    └── os_detection.png
```

---

# ⚖️ Ethical Use Guidelines

Nmap is a powerful cybersecurity tool and should only be used responsibly.

### Always:

- Scan systems that you own.
- Obtain explicit permission before scanning someone else's system.
- Use a local virtual machine or lab environment for cybersecurity practice.
- Follow your organization's security-testing policies.
- Use scanning results for legitimate security and administrative purposes.

### Never:

- Scan external systems without permission.
- Scan websites or servers simply because they are publicly accessible.
- Attempt to gain unauthorized access to discovered services.
- Use scan results to attack or compromise systems.
- Perform unauthorized scanning of production networks.

Unauthorized network scanning may violate organizational policies and applicable laws.

For this project, the scan was performed against a **local machine under my control for educational purposes**.

---

# 📚 References

### Nmap Official Website

https://nmap.org/

### Nmap Official Documentation

https://nmap.org/docs.html

### Nmap Download Page

https://nmap.org/download.html


# 📝 Conclusion

This project demonstrates how Nmap can be used to perform a basic security assessment of a local Windows machine.

The scan identified four open TCP ports: **135, 139, 445, and 3306**. Service detection provided additional information about the services running on these ports, while OS detection identified the target as Microsoft Windows 11.

The results demonstrate the importance of understanding which network services are exposed and ensuring that unnecessary services are restricted or disabled.

Network scanning is an important cybersecurity practice when performed responsibly and with proper authorization.