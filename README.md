# Network Traffic Analysis & Security Monitoring Lab

![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-blue)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-green)
![PowerShell](https://img.shields.io/badge/PowerShell-Security%20Analysis-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Project Overview

A hands-on cybersecurity lab focused on network traffic analysis, network reconnaissance, Windows endpoint investigation, firewall security assessment and port scan detection.

This project demonstrates practical technical and investigative skills relevant to entry-level SOC Analyst and Security Analyst roles.

## Project Highlights

- Analyzed DNS, TCP, UDP and TLS network traffic.
- Identified six open TCP ports in an initial localhost scan.
- Investigated Windows processes and digital signatures.
- Reviewed three Windows Firewall profiles.
- Identified disabled firewall traffic logging.
- Performed an authorized scan of 1,000 TCP ports.
- Correlated four open ports using Nmap and Wireshark.
- Mapped port scanning behavior to MITRE ATT&CK T1046.
- Prepared a comprehensive security investigation report.

## Tools and Technologies

| Tool | Application |
|---|---|
| Wireshark | Packet capture and protocol analysis |
| Nmap | Host discovery and port scanning |
| PowerShell | Network and endpoint investigation |
| Windows Defender Firewall | Firewall policy and logging assessment |
| MITRE ATT&CK | Security technique mapping |
| GitHub | Documentation and evidence management |

## Lab Environment

- Operating System: Microsoft Windows
- Network: Authorized personal network
- Environment: Controlled learning lab
- Interfaces: Local network and loopback
- Investigation Approach: Manual security analysis

## Project Objectives

- Capture and investigate network traffic.
- Analyze DNS, TCP, UDP and TLS protocols.
- Discover active hosts and listening services.
- Identify processes associated with listening ports.
- Verify executable digital signatures.
- Investigate firewall policies and logging.
- Detect TCP port scanning patterns.
- Correlate evidence across security tools.
- Document security findings and recommendations.

## Practical Investigations

### 1. DNS Traffic Analysis

- Analyzed DNS queries and responses.
- Examined A, AAAA and TXT records.
- Investigated version.bind DNS queries.
- Identified potential DNS software version disclosure.

### 2. TCP and UDP Analysis

- Analyzed the TCP three-way handshake.
- Examined SYN, SYN-ACK and ACK packets.
- Investigated TCP retransmissions.
- Compared TCP and UDP communication.

### 3. TLS Traffic Analysis

- Examined Client Hello and Server Hello messages.
- Identified Server Name Indication (SNI).
- Examined advertised cipher suites.
- Observed encrypted application traffic.

### 4. Nmap Network Scanning

- Performed authorized network host discovery.
- Identified open TCP ports.
- Investigated network services.
- Examined reported DNS software version information.

### 5. Windows PowerShell Investigation

- Identified listening TCP ports.
- Correlated ports with process IDs.
- Investigated the VMware authentication process.
- Identified the executable location.
- Verified the executable's digital signature.

### 6. Windows Firewall Analysis

- Investigated Domain, Private and Public profiles.
- Verified effective firewall policies.
- Examined a sample of 15 inbound allow rules.
- Investigated firewall logging configurations.
- Identified a security monitoring visibility gap.

### 7. Port Scan Detection

- Captured localhost traffic using Wireshark.
- Generated authorized TCP scanning traffic.
- Analyzed SYN, SYN-ACK and RST packets.
- Identified vertical port scanning patterns.
- Correlated Nmap and Wireshark results.
- Mapped scanning behavior to MITRE ATT&CK T1046.

### 8. Security Investigation Report

- Consolidated practical investigation findings.
- Performed preliminary risk assessment.
- Documented security recommendations.
- Identified investigation limitations.

## Investigation Workflow

```mermaid
flowchart TD
    A[Lab Environment] --> B[Packet Capture]
    B --> C[Protocol Analysis]
    C --> D[Network Scanning]
    D --> E[Process Investigation]
    E --> F[Firewall Assessment]
    F --> G[Port Scan Detection]
    G --> H[Evidence Correlation]
    H --> I[Security Assessment]
    I --> J[Investigation Report]
```

## Key Security Findings

| Finding | Preliminary Assessment |
|---|---|
| DNS software version disclosure | Potential information disclosure |
| TCP retransmissions | Possible network communication issue |
| Open TCP ports | Potential attack surface |
| TLS communication | Encrypted network communication |
| VMware authentication process | Preliminary legitimacy indicators |
| Valid digital signature | Supports process legitimacy |
| Firewall enabled | Positive security control |
| Default inbound blocking | Positive security control |
| Firewall logging disabled | Monitoring visibility gap |
| Inbound firewall rules | Requires further review |
| Port scanning activity | Authorized lab simulation |

No malicious activity was confirmed within the scope of the investigation.

## Featured Investigation: Port Scan Detection

An authorized TCP connect scan was performed against localhost and analyzed using Wireshark.

### Scan Results

| Metric | Result |
|---|---|
| Target | 127.0.0.1 |
| Ports Scanned | 1000 |
| Open Ports | 4 |
| Closed Ports | 995 |
| Filtered Ports | 1 |
| Scan Duration | 1 second |
| Open Ports Corroborated | 4 out of 4 |

### Nmap Scan Evidence

![Nmap Results](docs/screenshots/port-scan-nmap-results.png)

### SYN Packet Detection

![SYN Detection](docs/screenshots/port-scan-syn-detection.png)

### RST Packet Analysis

![RST Detection](docs/screenshots/port-scan-rst-detection.png)

### Open Port Identification

![Open Ports](docs/screenshots/port-scan-open-ports.png)

### Evidence Correlation

| Port | Nmap Result | Wireshark Response |
|---|---|---|
| 135 | Open | SYN-ACK |
| 445 | Open | SYN-ACK |
| 902 | Open | SYN-ACK |
| 912 | Open | SYN-ACK |

All four open ports reported by Nmap were corroborated through Wireshark packet analysis.

The observed activity was consistent with vertical port scanning within an authorized lab environment.

## Featured Investigation: Windows Firewall

| Profile | Enabled | Inbound | Outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

### Effective Firewall Policy

![Firewall Policy](docs/screenshots/firewall-effective-policy.png)

### Firewall Logging Investigation

![Firewall Logging](docs/screenshots/firewall-logging-status.png)

Allowed and dropped traffic logging was disabled across all three profiles.

This represents a potential monitoring visibility gap rather than evidence of malicious activity.

## MITRE ATT&CK Mapping

| Parameter | Details |
|---|---|
| Tactic | Discovery |
| Technique | Network Service Discovery |
| Technique ID | T1046 |
| Detection Method | Manual packet analysis |
| Classification | Authorized lab simulation |

Reference: [MITRE ATT&CK T1046](https://attack.mitre.org/techniques/T1046/)

## Project Documentation

| No. | Investigation | Documentation |
|---|---|---|
| 01 | Lab Environment Setup | [View](docs/01-lab-setup.md) |
| 02 | DNS Traffic Analysis | [View](docs/02-dns-analysis.md) |
| 03 | TCP and UDP Analysis | [View](docs/03-tcp-udp-analysis.md) |
| 04 | TLS Traffic Analysis | [View](docs/04-tls-analysis.md) |
| 05 | Nmap Network Scanning | [View](docs/05-nmap-analysis.md) |
| 06 | PowerShell Security Analysis | [View](docs/06-powershell-analysis.md) |
| 07 | Security Investigation Report | [View](docs/07-security-investigation-report.md) |
| 08 | Windows Firewall Analysis | [View](docs/08-firewall-analysis.md) |
| 09 | Port Scan Detection | [View](docs/09-port-scan-detection.md) |

## Final Security Investigation Report

The final report contains detailed investigation findings, preliminary risk assessments, supporting evidence, security recommendations and investigation limitations.

[Read the Complete Investigation Report](docs/07-security-investigation-report.md)

## Technical Skills Demonstrated

- Network traffic analysis
- TCP/IP networking
- DNS protocol investigation
- TLS handshake analysis
- Wireshark display filtering
- Network reconnaissance
- Port and service identification
- Windows endpoint investigation
- Digital signature verification
- Windows Firewall analysis
- Security logging assessment
- Port scan detection
- Security evidence correlation
- MITRE ATT&CK mapping
- Preliminary risk assessment
- Technical report writing

## SOC Analyst Relevance

This project provides practical exposure to:

- Network security investigations
- Identification of unusual network activity
- Manual threat detection
- Endpoint and network evidence correlation
- Security configuration assessment
- Identification of monitoring gaps
- Security evidence interpretation
- Investigation documentation

## Repository Structure

```text
network-traffic-analysis-wireshark/
├── README.md
└── docs/
    ├── README.md
    ├── 01-lab-setup.md
    ├── 02-dns-analysis.md
    ├── 03-tcp-udp-analysis.md
    ├── 04-tls-analysis.md
    ├── 05-nmap-analysis.md
    ├── 06-powershell-analysis.md
    ├── 07-security-investigation-report.md
    ├── 08-firewall-analysis.md
    ├── 09-port-scan-detection.md
    └── screenshots/
```

## Security Recommendations

- Restrict unnecessary network services.
- Maintain updated software and operating systems.
- Monitor unusual DNS requests.
- Regularly review listening ports.
- Investigate unknown processes.
- Review unnecessary inbound firewall rules.
- Enable appropriate firewall traffic logging.
- Investigate unexpected port scanning activity.
- Correlate endpoint and network security evidence.

## Investigation Limitations

- Analysis was limited to an authorized local lab.
- Continuous security monitoring was not performed.
- Vulnerability exploitation was not performed.
- External network exposure was not assessed.
- Detailed firewall rule restrictions were not verified.
- No automated SIEM detection rules were implemented.
- A valid digital signature does not guarantee safety.
- Absence of confirmed malicious activity does not establish complete system security.

## Future Enhancements

- SIEM integration using Splunk.
- Automated port scan detection.
- Windows Event Log analysis.
- Suspicious DNS traffic investigation.
- Security alert triage.
- Incident response simulations.

## Project Status

Completed within the defined lab scope.

All planned network traffic analysis, endpoint investigation, firewall assessment, manual port scan detection and security documentation activities have been completed.

## Ethical Disclaimer

All activities were conducted on authorized systems and networks for educational and cybersecurity training purposes only.

Screenshots were cropped or redacted where necessary to protect private information.
