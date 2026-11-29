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

![Network Architecture](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/network-architecture-1.png)


### Practical Lab Environment

- Attacker Machine: Kali Linux
- Target Machine: Windows 7
- Target IP: `192.168.132.132`

## 4. Phase 1: Network Discovery

Find which devises exist on the network & which ports are open 

Command used : nmap 192.168.2.0/24 to discover and identify active devices on the network


## 5. Phase 2: Vulnerability Discovery Using Nmap NSE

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


Important Note
--------------

- Check whether the windows-7 machine has a know security weakness 
  
- Command : nmap --script smb-vuln-* -p 445 192.168.2.18 
     - asks Nmap to run matching SMB vulnerability scripts against the target's port 445.
       
     - SMB (Server Message Block) : is a protocol that windows used for sharing files & resources over a network 
       
    - Port 445 : default TCP port used for **Server Message Block (SMB)** direct-hosted traffic
       
    - smb-vuln-ms17-010 ---> a reference number for a Microsoft security notice & it is Microsoft's security bulletin describing several vulnerabilities affecting SMB.
      
         - MS = Microsoft.
         - 17 = 2017-----> the year the bulletin was published.
         - 010 = The bulletin's identifying number.


- NSE : Nmap Scripting Engine & it is a script that used to check what services a computer runs or whether it has a security weaknesses  

Open TCP Ports
--------------------------
- Port : 135 
    - Service : MS RPC 
    - What it is used for : associated with Microsoft remote procedure calls (RPC)

- Port : 139 
     - Service : NetBIOS-SSN 
     - What it is used for : associated with NetBIOS session service 
       (Legacy Windows network services)

- Port : 445 
     - Service : SMB
     - What it is used for : used by SMB file-sharing services (Windows file and resource sharing)

- Port : 3389 
     - Services : RDP
     - What is used for : used by Remote Desktop Protocol (RDP) 

Phase-2.1 : Alternative Vulnerability Discovery Using Metasploit
------------------------------------------------------------------------------------------------------------
- Command : 
	msfconsole
	use auxiliary/scanner/smb/smb_ms17_010
	set RHOSTS 192.168.2.18
	run

- Explain 
     - Auxiliary : it is supporting tool & it is a category containing supporting security modules.
         - Scanner : one type of module in that category.
           
     - RHOSTS 192.168.2.18 :  
        - tells the scanner which computer to check
        - RHOSTS : means the remote target host 
           

Important Note
---------------------------
- LHOST = Local Host ---> Identifies the local address for a callback connection, when required

Nmap (NSE) VS Metasploit (Auxiliary)
------------------------------------
![Nmap vs Metasploit](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/nmap-vs-metasploit-2.png)



## 6. Phase 3: Exploitation

How could the vulnerability I discovered during Phase 4, “Vulnerability Discovery,” be exploited to gain unauthorized access?

The lab involved:
- Selecting the appropriate exploit module.
- Configuring the target IP address.
- Configuring the local host address.
- Setting up a Reverse TCP payload.
- Testing the exploit in the isolated lab environment.

## 7. Phase 4: Post-Exploitation

What attacker may be able to do after gaining access

Further activities included:
- Verifying the active session.
- Inspecting network connections using `netstat`.
- Testing a different listening port.
- Displaying and accessing Metasploit sessions.
- Observing established TCP connections.

Scenario: Bypassing Firewall Restrictions Using a Reverse TCP Connection
 ------------------------------------------------------------------------
 ![Firewall Concept](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/reverse-tcp-concept-1.png)

Firewall Setup
------------------------
- A company has multiple employees and computers protected by a firewall. The firewall allows outbound connections initiated by internal devices and permits their corresponding responses, but blocks unsolicited inbound connections initiated from outside the company's network.

Example: A Normal Connection
-----------------------------------------------------
- When an employee accesses a website, their computer sends an outbound request through the firewall. The firewall allows the request to pass and permits the website's response because it is associated with the original request.

The Attacker's Challenge
------------------------------------------
- An attacker wants to gain unauthorized access to the company's internal network. However, they cannot directly initiate a connection to an internal computer because the firewall blocks unsolicited inbound connections.

The Reverse TCP Technique
----------------------------------------------
- To understand how an attacker might attempt to overcome this restriction, consider a technique known as a **Reverse TCP Connection**.

- In this scenario, the attacker attempts to get a computer inside the company's network to initiate a TCP connection to the attacker's external machine. Because the connection is initiated from inside the network, the firewall may allow it as an outbound connection, depending on its security rules.

How the Connection Works
---------------------------------------------
- Once the TCP connection is established, the firewall may allow traffic in both directions because the connection is tracked as an established session. This could potentially enable the attacker to communicate with the internal computer through the existing connection.

Potential Impact
----------------------------
- If the attacker successfully exploits a vulnerability or obtains unauthorized command execution on the internal computer, the connection could potentially be used to gain further access to the company's network.

Important Note
----------------------------
 - A reverse TCP connection does not automatically bypass a firewall or grant access to an internal network. Its success depends on the firewall's outbound rules, connection-tracking behavior, endpoint security controls, and whether the attacker can execute code on the internal device.

![Portscan Selection](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/reverse-tcp-concept-2.png)
 

lab
---
- Windows-7-IP : 192.168.132.132

![Windows IP Configuration](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/windows-ip-config-5.png)

Scan 
----
- Scan using Nmap 
- Scan using Metasploit

- In Kali Linux, I used the ping command to check whether the Windows machine was reachable and responding to ICMP echo requests.
![Ping Connectivity](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/ping-connectivity-6.png)


Phase 2: Vulnerability Discovery Using Nmap NSE
-----------------------------------------------

Scan using Nmap 
-----------------------------
- I performed a network scan using Nmap to identify open ports and discover services running on the target Windows 7 machine

![Nmap SMB Scan](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/nmap-smb-vulnerability-7.png)

Scan using Metasploit
---------------------
- First i run the Metasploit with command : msfconsole

![Metasploit Startup](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/metasploit-startup-8.png)


- The available auxiliary modules that contain PortScan are listed below. In this lab, I will use the 
  ( auxiliary/scanner/portscan/tcp ) module to scan TCP ports on the target Windows 7 machine.
![Portscan Search](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/portscan-module-search-9.png)


- I will select the ( auxiliary/scanner/portscan/tcp ) module using its corresponding number 
  (5) from the available module list.
![Portscan Selection](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/portscan-module-selection-10.png)


- To display the available options for the TCP port scanner in Metasploit, use the following command: auxiliary/scanner/portscan/tcp
![Portscan Options](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/portscan-options-11.png)


- I will set RHOST to the target Windows 7 machine’s IP address (192.168.132.132) and configure the port range from 1 to 500 to scan the first 500 ports and reduce the scanning time.
![Target Configuration](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/target-configuration-12.png)
![Port Range](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/port-range-configuration-13.png)


- Before running Metasploit, I configured the Windows Firewall to allow traffic through specific ports required for the test.
![Windows Firewall](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/windows-firewall-rules-14.png)


- I ran the Metasploit & i discovered three open ports on the target Windows 7 machine: 135, 139, and 445 are open
![Open Ports](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/open-ports-results-15.png)


Phase-3 : MS17-010 Vulnerability Assessment
--------------------------------------------
- I searched for specific vulnerabilities affecting the target Windows 7 machine and identified MS17-010, a critical security vulnerability affecting Microsoft Windows SMBv1
![MS17-010 Module Search](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/ms17-010-module-search-16.png)

- I selected option 24 to load the MS17-010 auxiliary module in Metasploit and set RHOSTS to the target Windows 7 machine’s IP address: 192.168.132.132.
![Scanner Configuration](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/ms17-010-scanner-configuration-17.png)


- I ran the MS17-010 auxiliary scanner in Metasploit to verify whether the target Windows 7 machine ( 192.168.132.132 ) was vulnerable to the MS17-010 security vulnerability
![Vulnerability Result](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/ms17-010-vulnerability-result-18.png)


Phase-4 : Exploitation
----------------------

- Then i search the exploit for this vulnerability
![Exploit Search](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/ms17-010-exploit-search-19.png)


- I selected option (0) to choose the MS17-010 exploit. The exploit attempts to deliver a payload to the target Windows machine, which can establish a reverse TCP connection if successful.
  
- To configure the reverse TCP connection, I set ( LHOST ) to the Kali Linux machine’s IP address so the target can connect back to the attacker’s machine.

- I set RHOST to the target Windows 7 machine’s IP address (192.168.132.132)

![Exploit Configuration](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/exploit-module-configuration-20.png)
![Exploit Target](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/exploit-target-configuration-21.png)


Phase-5: Post Exploitation
--------------------------
- The exploit was successful, and I verified access to the target Windows 7 machine through Meterpreter. This indicates that the exploitation phase was successful and that I can proceed to the next phase : **Post-Exploitation** = the step after the gaining access

![Meterpreter Session](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/meterpreter-session-22.png)

- To verify the network connections on the Windows machine, I opened CMD and executed the ( netstat -n ) command. This command displays active network connections and their local and remote IP addresses and port numbers
![Windows Netstat](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/windows-netstat-23.png)


- I set LPORT to 100 and ran the Metasploit exploit again. Metasploit reported that **Session 2** had opened. To verify the connection & I ran netstat -n on the Windows machine and observed established connections involving ports ( 49158 and 100 )

![Reverse TCP Port](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/reverse-tcp-port-configuration-24.png)

![Second Meterpreter Session](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/second-meterpreter-session-25.png)

![Windows Netstat Connections](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/Windows%20Netstat%20Connections-26.png)


- To display the sessions & to access a specific session
![Metasploit Sessions](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/Metasploit%20Sessions-27.png)

- Then i will display the network connection for the windows-7 with the command (netstat)
![Meterpreter Netstat](https://raw.githubusercontent.com/ibrahim12145/windows7-penetration-testing/main/Screenshots/Meterpreter%20Netstat-28.png)
  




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
