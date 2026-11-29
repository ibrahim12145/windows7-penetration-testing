# Windows 7 Penetration Testing – Practical Documentation

## 1. Introduction

This documentation describes a practical penetration testing lab targeting a Windows 7 machine using Kali Linux.

The project focuses on network discovery, vulnerability assessment, MS17-010 vulnerability verification, exploitation, and post-exploitation.

## 2. Promiscuous Mode

Promiscuous Mode allows a network interface to accept network frames that reach it, even if they are addressed to another device.

## 3. Network Architecture

### Initial Network Blueprint

| Machine | IP Address |
|---|---|
| Windows 7 | 192.168.2.18 |
| Kali Linux | 192.168.2.17 |
| Network | 192.168.2.0/24 |

### Practical Lab Environment

- Attacker Machine: Kali Linux
- Target Machine: Windows 7
- Target IP: `192.168.132.132`

## 4. Phase 1: Network Discovery

The first phase focuses on discovering active devices and identifying reachable machines on the network.

**Tools Used:**
- Nmap
- Ping

The network discovery process helps identify active hosts before performing further security assessments.

## 5. Phase 2: Vulnerability Discovery

### 5.1 Nmap Scanning

Nmap was used to identify open ports and services running on the target Windows 7 machine.

### 5.2 Identified Open Ports

| Port | Service | Description |
|---|---|---|
| 135 | MS RPC | Microsoft Remote Procedure Call |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 445 | SMB | Windows file and resource sharing |

### 5.3 SMB Vulnerability Assessment

The assessment focused on the MS17-010 vulnerability affecting Microsoft SMBv1.

Nmap NSE scripts were used to check the target for potential SMB vulnerabilities.

### 5.4 Metasploit Auxiliary Scanner

Metasploit was also used to perform TCP port scanning and verify the MS17-010 vulnerability.

## 6. Phase 3: Exploitation

After identifying MS17-010 as the vulnerability under investigation, the corresponding Metasploit exploit module was selected.

The lab involved:
- Selecting the appropriate exploit module.
- Configuring the target IP address.
- Configuring the local host address.
- Setting up a Reverse TCP payload.
- Testing the exploit in the isolated lab environment.

## 7. Phase 4: Post-Exploitation

After successful exploitation, access to the Windows 7 target was verified through Meterpreter.

Further activities included:
- Verifying the active session.
- Inspecting network connections using `netstat`.
- Testing a different listening port.
- Displaying and accessing Metasploit sessions.
- Observing established TCP connections.

## 8. Reverse TCP Connection

A Reverse TCP connection is a connection initiated by the target machine toward the external machine.

In this lab, the concept was explored to understand how outbound connections may be permitted by firewall rules even when unsolicited inbound connections are blocked.

A Reverse TCP connection does not automatically bypass every firewall. Its success depends on network policies and endpoint security controls.

## 9. Results

The practical lab demonstrated:

- Network discovery using Nmap.
- Identification of open TCP ports.
- SMB vulnerability assessment.
- MS17-010 vulnerability investigation.
- Metasploit-based exploitation in a controlled environment.
- Meterpreter session verification.
- Network connection inspection.

## 10. Conclusion

This project provided practical experience with network scanning, vulnerability assessment, exploitation, and post-exploitation using Kali Linux and Metasploit.

It also demonstrated the importance of understanding SMB security, network connections, and firewall behavior.

## 11. Disclaimer

This project is intended strictly for educational purposes and authorized security testing in a controlled lab environment.

Never scan or exploit systems without explicit authorization.
