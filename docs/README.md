# Project Documentation

This directory contains practical investigations,
security findings, screenshot evidence and technical
reports from the Network Traffic Analysis Lab.

## Documentation Index

| No. | Investigation | Documentation |
|---|---|---|
| 01 | Lab Environment Setup | [View](01-lab-setup.md) |
| 02 | DNS Traffic Analysis | [View](02-dns-analysis.md) |
| 03 | TCP and UDP Analysis | [View](03-tcp-udp-analysis.md) |
| 04 | TLS Traffic Analysis | [View](04-tls-analysis.md) |
| 05 | Nmap Network Scanning | [View](05-nmap-analysis.md) |
| 06 | PowerShell Investigation | [View](06-powershell-analysis.md) |
| 07 | Security Investigation Report | [View](07-security-investigation-report.md) |
| 08 | Windows Firewall Analysis | [View](08-firewall-analysis.md) |
| 09 | Port Scan Detection | [View](09-port-scan-detection.md) |

## Additional Documentation

| Document | Purpose |
|---|---|
| [Commands Reference](commands-reference.md) | Security commands and Wireshark filters |
| [Findings and Observations](findings-and-observations.md) | Consolidated security findings |
| [Wireshark Analysis](wireshark-analysis.md) | Detailed packet analysis overview |

## Tools Used

- Wireshark
- Nmap
- Windows PowerShell
- Windows Defender Firewall
- MITRE ATT&CK Framework

## Key Security Findings

- Potential DNS software version disclosure.
- TCP retransmissions.
- Identification of listening TCP ports.
- Windows process and digital signature investigation.
- Disabled firewall traffic logging.
- Manual detection of authorized TCP port scanning.
- Correlation of four open ports using Nmap and Wireshark.

No malicious activity was confirmed within the
investigation scope.

## Screenshot Evidence

Supporting screenshots are available in the
[screenshots directory](screenshots/).

## Final Investigation Report

[Read the complete security investigation report](07-security-investigation-report.md)

## Project Status

Completed within the defined lab scope.

## Ethical Disclaimer

All activities were performed on authorized personal
systems and networks for educational purposes only.

[Return to Main Project](../README.md)
