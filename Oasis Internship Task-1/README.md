## 01. PROJECT OVERVIEW

Network reconnaissance is a core phase of cybersecurity assessment that focuses on verifying host reachability, enumerating open ports, identifying running services and versions, and observing operating system responses.

This task demonstrates practical network scanning and enumeration using **Nmap 7.99** on **Kali Linux** (`kali@kali`) against target host `192.168.11.1`, saving normal scan reports to `task1_results.txt`.

---

## 02. OBJECTIVES

- Verify host reachability and network latency on `192.168.11.1`.
- Identify open TCP ports (`135/tcp`, `139/tcp`, `445/tcp`) and filtered ports (`997` ports with `no-response`).
- Perform operating system fingerprinting (`-O`) and service/version detection (`-sV`).
- Export scan reports in normal format (`-oN`) to `task1_results.txt` and verify their contents.

---

## 03. LAB ENVIRONMENT

| Component | Configuration |
|---|---|
| Operating System | Kali Linux (`kali@kali`) |
| Network Scanning Tool | Nmap `7.99` |
| Target Host | `192.168.11.1` |
| Virtualization / Network Clue | VMware / VMware Player virtual NAT device |
| Output Reports | `task1_results.txt`|

### Network Topology

```text
                Kali Linux (kali@kali)
                  Nmap 7.99 Scanner
                         |
                         v
                    192.168.11.1
                (task1_results.txt)

```
## 04. TOOLS & TECHNOLOGIES
| Technology | Application |
|---|---|
| **Kali Linux** | Command-line environment for running network scans |
| **Nmap 7.99** | OS detection (-O), service/version detection (-sV), and report output (-oN) |
| **VMware** | Virtualized network / NAT environment |
| **Linux CLI (ls, cat)** | Listing generated report files and inspecting saved scan output |
## 05. IMPLEMENTATION & METHODOLOGY
### PHASE 01 — OS Detection (-O)
```bash
nmap -O 192.168.11.1

```
 * **Target:** 192.168.11.1 (latency: 0.0028s)
 * **Duration:** 14.30 seconds
### PHASE 02 — Service & Version Detection (-sV)
```bash
nmap -sV 192.168.11.1

```
 * **Target:** 192.168.11.1 (latency: 0.0018s)
 * **Duration:** 26.31 seconds
### PHASE 03 — Combined Scan & Output to task1_results.txt
```bash
sudo nmap -sV -O -oN task1_results.txt 192.168.11.1

```
 * **Target:** 192.168.11.1 (latency: 0.0012s)
 * **Duration:** 166.83 seconds
 * **Saved File:** task1_results.txt

### PHASE 04 — Inspecting Saved Reports
```bash
ls
cat task1_results.txt

```
### Command Flag Breakdown
| Flag | Purpose |
|---|---|
| sudo | Runs privileged scans such as -sV -O |
| -sV | Detects services and version numbers on open ports |
| -O | Performs operating system fingerprinting |
| -oN <file> | Saves normal human-readable Nmap output to a text file |
## 06. TECHNICAL FINDINGS
### Observed Ports & Services (192.168.11.1)
| Port | State | Service | Version / Details |
|---|---|---|---|
| 135/tcp | open | msrpc | Microsoft Windows RPC |
| 139/tcp | open | netbios-ssn | Microsoft Windows netbios-ssn |
| 445/tcp | open | microsoft-ds | Microsoft Windows microsoft-ds |
 * **Filtered Ports:** 997 filtered TCP ports (no-response).
 * **OS & Service Fingerprinting:** Service info reported OS: Windows; CPE: cpe:/o:microsoft:windows, with OS guesses including Microsoft Windows XP SP3, Microsoft Windows 7 / Server 2012, Linux 3.2 / 4.4, and VMware Player virtual NAT device (~89%–90%).
 * **OS Scan Warning:** Nmap noted that OS scan results may be unreliable when no closed port is found alongside open ports (no-response from filtered ports).
## 07. SECURITY ANALYSIS
### 1. Exposed Windows RPC, NetBIOS, and SMB Ports (135, 139, 445)
Ports 135, 139, and 445 correspond to Windows RPC, NetBIOS session service, and SMB/directory services. Leaving these ports reachable increases exposure to enumeration and SMB/RPC-related attacks if not properly restricted.
### 2. Filtered Ports & OS Detection Caveats
Because 997 ports returned no-response (filtered) rather than closed-port responses, Nmap's OS fingerprinting had less packet variety to work with, making -sV service/CPE identification especially helpful alongside -O.
### Recommended Security Practices
 * Restrict access to ports 135, 139, and 445 to trusted hosts/subnets using firewall rules.
 * Disable legacy or unnecessary services where not needed.
 * Periodically audit exposed ports and review saved scan logs.
## 08. PROJECT STRUCTURE
```text
OIBSIP/
│
├── README.md
│
└── Network-Scanning/
    ├── README.md
    ├── task1_results.txt

```
## 09. KEY LEARNINGS
 * Running Nmap 7.98 scans (-O, -sV, and -sV -O -oN) against 192.168.11.1.
 * Identifying open Windows ports (135/tcp, 139/tcp, 445/tcp) vs. 997 filtered (no-response) ports.
 * Saving and inspecting normal scan reports (task1_results.txt and task2_results.txt).
## 10. CONCLUSION
This reconnaissance exercise used **Nmap 7.99** on **Kali Linux** to scan 192.168.11.1, enumerating open msrpc (135/tcp), netbios-ssn (139/tcp), and microsoft-ds (445/tcp) services alongside 997 filtered ports and exporting results to task1_results.txt and task2_results.txt.
## ETHICAL USE DISCLAIMER
All scanning activities were performed in a controlled lab environment for educational purposes only. Only scan systems and networks you own or have explicit authorization to test.
<p align="center">
<b>OASIS INFOBYTE | CYBERSECURITY INTERNSHIP</b>


<i>Explore. Analyse. Secure.</i>
</p>
```

```
