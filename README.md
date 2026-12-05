# Network Traffic Analysis & Security Monitoring Lab

![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-blue)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-green)
![PowerShell](https://img.shields.io/badge/PowerShell-Security%20Analysis-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity-red)

## Project Overview

A hands-on cybersecurity lab focused on network traffic analysis, network reconnaissance, Windows security investigation and preliminary threat assessment.

This project demonstrates foundational technical and investigative skills relevant to entry-level SOC Analyst and Security Analyst roles.

## Project Objectives

- Capture and investigate network traffic.
- Analyze DNS, TCP, UDP and TLS protocols.
- Discover active hosts and exposed network services.
- Identify processes associated with listening ports.
- Verify executable digital signatures.
- Document security findings and recommendations.

## Tools and Technologies

| Tool | Application |
|---|---|
| Wireshark | Packet capture and protocol analysis |
| Nmap | Host discovery and service identification |
| PowerShell | Network and process investigation |
| Windows Defender Firewall | Firewall configuration review (planned) |

## Lab Environment

- Operating System: Microsoft Windows
- Network: Authorized personal network
- Environment: Controlled learning lab
- Investigation Approach: Manual security analysis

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

### 6. Security Investigation Report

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
    E --> F[Security Assessment]
    F --> G[Investigation Report]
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

No malicious activity was confirmed within the scope of the investigation.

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

## Technical Skills Demonstrated

- Network traffic analysis
- TCP/IP networking
- DNS protocol investigation
- TLS handshake analysis
- Network reconnaissance
- Port and service identification
- Windows process investigation
- Digital signature verification
- Security evidence collection
- Preliminary risk assessment
- Technical report writing

## SOC Analyst Relevance

This project provides practical exposure to:

- Network security investigations
- Analysis of potentially unusual network activity
- Correlation of network and host-level information
- Security evidence interpretation
- Investigation documentation
- Security recommendations

## Security Recommendations

- Restrict unnecessary network services.
- Maintain updated software and operating systems.
- Monitor unusual DNS requests.
- Regularly review listening ports.
- Investigate unknown processes.
- Maintain appropriate firewall configurations.

## Investigation Limitations

- Analysis was limited to an authorized local lab.
- Continuous security monitoring was not performed.
- Vulnerability exploitation was not performed.
- A valid digital signature does not guarantee safety.
- Absence of confirmed malicious activity does not establish complete system security.

## Future Enhancements

- Windows Firewall configuration investigation
- Port scan detection using Wireshark
- Suspicious DNS traffic investigation
- SIEM integration using Splunk
- Security alert triage and incident response

## Project Status

Core network traffic and Windows process investigations completed. Additional security monitoring and detection capabilities are planned.

## Ethical Disclaimer

All activities were conducted on authorized systems and networks for educational and cybersecurity training purposes only.
