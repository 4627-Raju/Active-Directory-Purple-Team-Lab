# Active-Directory-Purple-Team-Lab
A local Purple Team lab using VMware, Active Directory, Metasploit, and a SIEM for attack emulation and SOC detection.
# Active Directory & SIEM: Purple Team Home Lab

## 🎯 Objective
The purpose of this project is to build an isolated, on-premises enterprise network to simulate cyber attacks and practice SOC (Security Operations Center) detection workflows. By acting as both the adversary (Red Team) and the defender (Blue Team), this lab demonstrates hands-on experience with Vulnerability Management, threat hunting, and log analysis.

## 🏗️ Architecture & Network Topology
The lab is hosted locally using VMware, completely isolated on a NAT Network to prevent traffic leakage. 

* **Hypervisor:** VMware Workstation
* **Network Setup:** NAT Network (`192.168.x.x`)
* **Virtual Machines:**
  * **Windows Server 2022 (Domain Controller):** Hosts Active Directory and DNS (`cyberlab.local`).
  * **Windows 10 (Victim Client):** Domain-joined workstation.
  * **Kali Linux (Attacker):** Used for enumeration and exploitation.
  * **SIEM Server ([Splunk or Wazuh]):** Ingests and analyzes logs from the Windows environment.

[Drop your Architecture Diagram Image Here]

## 🛠️ Tools & Technologies Used
* **Offensive:** Kali Linux, Nmap, Metasploit Framework, Hydra.
* **Defensive:** [Splunk / Wazuh], Sysmon, Active Directory, Windows Event Viewer.
* **Protocols Analyzed:** RDP, SMB, HTTP, DNS, ICMP.

## ⚔️ Phase 1: The Attack (Red Team)
In this phase, I utilized Kali Linux to compromise the domain-joined Windows 10 machine. 
1. **Enumeration:** Ran Nmap scans to identify open ports and services.
2. **Exploitation:** Utilized Metasploit to [mention the specific exploit used, e.g., exploit an SMB vulnerability or execute a credential brute-force].
3. **Post-Exploitation:** Successfully established a reverse shell (Meterpreter) on the target machine.

*(Screenshot: Nmap scan results)*
*(Screenshot: Metasploit terminal showing successful Meterpreter session)*

## 🛡️ Phase 2: The Detection (Blue Team)
After successfully exploiting the target, I pivoted to the SIEM dashboard to track the attacker's footprints.
1. **Log Ingestion:** Configured the Windows machines to forward Sysmon and Windows Security logs to the SIEM.
2. **Threat Hunting:** Filtered logs to identify the exact IP address of the Kali machine and the timestamp of the attack.
3. **Alert Generation:** Built a custom dashboard and detection rule to flag [e.g., Event ID 4625 for failed logons or specific Sysmon process creation IDs].

*(Screenshot: SIEM dashboard showing the attack logs)*
*(Screenshot: Custom alert triggered by the malicious activity)*

## 💡 Key Takeaways
* Gained practical experience configuring and managing Active Directory.
* Understood how exploits look from a network and host logging perspective.
* Bridged the gap between running automated exploits and writing defensive SIEM alerts.
