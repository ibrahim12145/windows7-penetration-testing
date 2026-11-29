# Windows 7 Penetration Testing Lab

Practical Windows 7 penetration testing using Kali Linux, Nmap, and Metasploit, focusing on network discovery, MS17-010 vulnerability assessment, exploitation, and post-exploitation.

## 📌 Project Overview

This project demonstrates a practical penetration testing lab targeting a Windows 7 machine from Kali Linux.

The lab covers the main stages of a penetration testing workflow, starting with network discovery and vulnerability scanning, followed by exploitation and post-exploitation activities.

## 🎯 Objectives

- Discover active devices on the network.
- Identify open ports and running services.
- Detect potential SMB vulnerabilities.
- Investigate the MS17-010 vulnerability.
- Perform exploitation in a controlled lab environment.
- Establish and verify a Reverse TCP connection.
- Explore post-exploitation activities using Meterpreter.

## 🖥️ Lab Environment

| Component              | Details     |
| ---------------------- | ----------- |
| Attacker Machine       | Kali Linux  |
| Target Machine         | Windows 7   |
| Network Scanning       | Nmap        |
| Exploitation Framework | Metasploit  |
| Target Vulnerability   | MS17-010    |
| Connection Type        | Reverse TCP |

### Network Architecture

The initial network blueprint used:

- Windows 7: `192.168.2.18`
- Kali Linux: `192.168.2.17`
- Network: `192.168.2.0/24`

The practical lab also used a Windows 7 target with the IP address:

`192.168.132.132`

## 🛠️ Tools Used

- **Kali Linux:** Attacker operating system.
- **Nmap:** Network discovery and vulnerability scanning.
- **Nmap NSE:** Vulnerability detection scripts.
- **Metasploit Framework:** Port scanning, vulnerability verification, and exploitation.
- **Meterpreter:** Post-exploitation access and interaction.

## 🔍 Methodology

### Phase 1: Network Discovery

- Discover active devices on the network.
- Identify reachable hosts using Nmap.
- Perform initial connectivity testing using Ping.

### Phase 2: Vulnerability Discovery

- Scan the target for open TCP ports.
- Identify running services.
- Investigate SMB services running on port 445.
- Use Nmap NSE scripts to check for MS17-010.
- Use Metasploit auxiliary modules to scan ports and verify the vulnerability.

**Identified Open Ports:**

| Port | Service     |
| ---- | ----------- |
| 135  | MS RPC      |
| 139  | NetBIOS-SSN |
| 445  | SMB         |

### Phase 3: Exploitation

- Search for the MS17-010 vulnerability.
- Select the corresponding Metasploit exploit module.
- Configure the target and local host addresses.
- Configure the Reverse TCP payload.
- Execute the exploit in the controlled lab environment.

### Phase 4: Post-Exploitation

- Verify successful access through Meterpreter.
- Inspect active network connections using `netstat`.
- Configure and test a different listening port.
- Display and access active Metasploit sessions.
- Verify established TCP connections.

## 🔄 Reverse TCP Connection

The lab demonstrates how a Reverse TCP connection works.

Instead of an external machine initiating a direct connection to an internal target, the target initiates an outbound connection to the attacker's machine.

The connection may be permitted by a firewall depending on its outbound rules and connection-tracking behavior.

**Note:** A Reverse TCP connection does not automatically bypass every firewall or grant unauthorized access.

## 📚 Key Concepts Learned

- Network Discovery
- TCP Port Scanning
- SMB Protocol
- Nmap Scripting Engine (NSE)
- MS17-010 Vulnerability
- Metasploit Auxiliary Modules
- Exploitation
- Reverse TCP Connections
- Meterpreter Sessions
- Post-Exploitation

## 👨‍💻 Author

**Ibrahim Elsaeed Elmenshawy**
