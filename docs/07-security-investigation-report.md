# 07 - Network Security Investigation Report

## 1. Executive Summary

A network security investigation was conducted in a
controlled lab environment using Wireshark, Nmap,
Windows PowerShell and Windows Defender Firewall.

The investigation focused on DNS communication,
TCP connections, TLS encryption, listening services,
Windows process identification, firewall configurations
and port scan detection.

Key findings included:

- DNS software version disclosure.
- TCP retransmissions.
- Six open TCP ports in an earlier localhost scan.
- Preliminary verification of a VMware process.
- Enabled Windows Firewall protection.
- Disabled firewall traffic logging.
- Successful detection of authorized TCP port scanning.
- Correlation of four open ports using Nmap and Wireshark.

No malicious activity was confirmed within the
scope of this investigation.

## 2. Investigation Details

| Parameter | Details |
|---|---|
| Investigation Type | Network Security Analysis |
| Environment | Authorized Local Lab |
| Operating System | Windows |
| Tools | Wireshark, Nmap, PowerShell, Windows Defender Firewall |
| Investigation Method | Manual Security Analysis |
| Investigation Status | Completed |
| Final Assessment | No Confirmed Malicious Activity |

## 3. Investigation Objectives

- Analyze network traffic and communication protocols.
- Identify active hosts and open ports.
- Investigate DNS information disclosure.
- Examine TCP and TLS communication.
- Identify processes associated with listening ports.
- Perform preliminary process legitimacy checks.
- Investigate effective firewall policies.
- Identify security monitoring gaps.
- Detect TCP port scanning patterns.
- Correlate findings across multiple security tools.
- Document security findings and recommendations.

## 4. Investigation Findings

### Finding 1: DNS Version Disclosure

- Query: version.bind
- Record Type: TXT
- Query Class: CHAOS
- Reported Software: dnsmasq 2.51
- Response Time: 3.5147 ms

**Security Impact:**

The disclosed version information could assist
network reconnaissance.

**Assessment:**

Potential information disclosure. The reported
version alone does not confirm a vulnerability.

### Finding 2: TCP Retransmissions

TCP retransmissions were observed during packet
analysis using Wireshark.

**Security Impact:**

Retransmissions may indicate packet loss,
connection problems or network congestion.

**Assessment:**

Insufficient evidence to classify the activity
as malicious.

### Finding 3: TLS Communication

TLS handshake messages and encrypted traffic
were observed using Wireshark.

The investigation examined:

- TLS Client Hello
- TLS Server Hello
- Server Name Indication
- Cipher suite information
- Encrypted communication

**Assessment:**

Consistent with encrypted network communication.
Encrypted traffic alone does not establish that
the communication is safe or malicious.

### Finding 4: Open TCP Ports

An earlier Nmap localhost investigation identified
the following open TCP ports:

| Port | Associated Service |
|---|---|
| 135 | Windows RPC |
| 445 | SMB |
| 902 | VMware Authentication |
| 912 | VMware Authentication |
| 1521 | Oracle Listener (unverified association) |
| 5985 | Windows Remote Management (unverified association) |

**Security Impact:**

Unnecessary listening services may increase
the potential attack surface.

**Assessment:**

Open ports do not automatically indicate
vulnerabilities. Service identity, configuration
and network accessibility require further review.

### Finding 5: Windows Process Investigation

| Parameter | Observation |
|---|---|
| Process | vmware-authd |
| PID | 5704 |
| Associated Ports | 902, 912 |
| Executable | D:\VMWare\vmware-authd.exe |
| Digital Signature | Valid |

**Assessment:**

The process name, executable location and valid
digital signature support preliminary legitimacy.

The certificate publisher was not independently
verified. A valid signature alone cannot guarantee
software safety.

### Finding 6: Windows Firewall Configuration

Effective firewall policies were investigated
using Windows PowerShell.

| Profile | Enabled | Default Inbound | Default Outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

**Assessment:**

Firewall protection was enabled for all three
network profiles.

Default inbound blocking is a positive security
control. Individual firewall rules may create
exceptions to the default policy.

### Finding 7: Inbound Firewall Rules

A sample of 15 enabled inbound allow rules
was examined.

Observed rules included:

- Network Discovery
- LLMNR
- SSDP for Teredo
- DHCP
- IPv6 Core Networking
- Remote Assistance
- Wi-Fi Direct services

**Security Impact:**

Unnecessary inbound permissions may increase
network exposure.

**Assessment:**

Public-profile discovery rules and remote
assistance permissions require further review.

Detailed rule restrictions were not examined.
No firewall vulnerability was confirmed.

### Finding 8: Firewall Logging Disabled

| Profile | LogAllowed | LogBlocked |
|---|---|---|
| Domain | False | False |
| Private | False | False |
| Public | False | False |

Configured log location:

`%systemroot%\system32\LogFiles\Firewall\pfirewall.log`

Configured maximum log size: 4096 KB.

**Security Impact:**

Disabled firewall traffic logging may reduce
visibility into allowed connections and dropped
packets during security investigations.

**Assessment:**

A security monitoring visibility gap was
identified.

Other Windows event logging mechanisms were
not examined.

### Finding 9: TCP Port Scan Detection

An authorized TCP connect scan was performed
against localhost.

#### Command

```powershell
nmap -sT -Pn -p 1-1000 127.0.0.1
```

#### Scan Results

| Parameter | Result |
|---|---|
| Target | 127.0.0.1 |
| Ports Scanned | 1000 |
| Open Ports | 4 |
| Closed Ports | 995 |
| Filtered Ports | 1 |
| Scan Duration | 1 second |

#### Packet-Level Observations

- Rapid TCP SYN packets.
- Multiple destination ports.
- Repeated TCP reset responses.
- Four SYN-ACK responses.
- Approximately 15 connection attempts within
  3 milliseconds in the observed packet sample.

#### Nmap and Wireshark Correlation

| Port | Nmap State | Wireshark Response |
|---|---|---|
| 135 | Open | SYN-ACK |
| 445 | Open | SYN-ACK |
| 902 | Open | SYN-ACK |
| 912 | Open | SYN-ACK |

All four open ports reported by Nmap were
corroborated by Wireshark SYN-ACK responses.

Port 137 was reported as filtered. The exact
reason for filtering was not established.

Ports 1521 and 5985 from the earlier investigation
were outside this scan's port range.

**Assessment:**

The observed traffic pattern was consistent
with vertical port scanning.

The activity was intentionally generated
within an authorized local lab and was not
classified as a malicious attack.

## 5. MITRE ATT&CK Mapping

| Parameter | Details |
|---|---|
| Tactic | Discovery |
| Technique | Network Service Discovery |
| Technique ID | T1046 |
| Observed Behavior | TCP port scanning |
| Detection Method | Manual Wireshark packet analysis |
| Classification | Authorized lab simulation |

The observed scanning behavior resembles
network service discovery techniques.

This mapping does not establish malicious intent.

## 6. Preliminary Risk Assessment

| Finding | Preliminary Assessment |
|---|---|
| DNS Version Disclosure | Low |
| TCP Retransmissions | Informational |
| TLS Communication | Informational |
| Open TCP Ports | Requires Context |
| VMware Process | Preliminary Legitimacy Supported |
| Firewall Enabled | Positive Security Control |
| Inbound Firewall Rules | Requires Further Review |
| Firewall Logging Disabled | Monitoring Visibility Gap |
| TCP Port Scanning | Authorized Simulation |
| Filtered Port 137 | Requires Further Investigation |

Assessments are preliminary and based on
limited observations from a controlled lab.

## 7. Evidence and Supporting Documentation

- [01 - Lab Setup](01-lab-setup.md)
- [02 - DNS Analysis](02-dns-analysis.md)
- [03 - TCP and UDP Analysis](03-tcp-udp-analysis.md)
- [04 - TLS Analysis](04-tls-analysis.md)
- [05 - Nmap Analysis](05-nmap-analysis.md)
- [06 - PowerShell Analysis](06-powershell-analysis.md)
- [08 - Windows Firewall Analysis](08-firewall-analysis.md)
- [09 - Port Scan Detection](09-port-scan-detection.md)

Supporting screenshots are available in the
[screenshots](screenshots/) directory.

Screenshots were cropped or redacted where
necessary to protect private information.

## 8. Security Recommendations

### Network Security

- Restrict unnecessary DNS version disclosure.
- Keep operating systems and software updated.
- Monitor unusual DNS requests.
- Review unnecessary listening services.
- Investigate unexpected network connections.

### Endpoint Security

- Verify unknown processes and digital signatures.
- Investigate unexpected executable locations.
- Review services associated with listening ports.

### Firewall Security

- Maintain enabled firewall protection.
- Review unnecessary inbound firewall rules.
- Restrict unnecessary network discovery services.
- Review remote assistance permissions.
- Enable appropriate firewall traffic logging.

### Security Monitoring

- Monitor rapid connection attempts across ports.
- Investigate unexpected port scanning activity.
- Correlate endpoint and network security evidence.
- Verify whether scanning activity is authorized.
- Consider integrating security logs with a SIEM.
- Develop automated detection rules in future labs.

## 9. Investigation Limitations

- Investigation was limited to an authorized local lab.
- Continuous security monitoring was not performed.
- No exploitation or vulnerability validation was performed.
- External network exposure was not assessed.
- Detailed firewall rule restrictions were not verified.
- Firewall log contents were not analyzed.
- No firewall settings were modified.
- Digital signatures alone cannot guarantee software safety.
- The final port scan was limited to TCP ports 1-1000.
- The reason for port 137 being filtered was not confirmed.
- No automated SIEM detection rules were implemented.
- Absence of detected malicious activity does not
  establish that the system is fully secure.

## 10. Skills Demonstrated

- Network traffic analysis
- DNS security investigation
- TCP and UDP protocol analysis
- TLS handshake analysis
- Network reconnaissance
- Nmap port scanning
- Windows PowerShell investigation
- Process and digital signature verification
- Windows Firewall security assessment
- Security logging assessment
- Port scan detection
- Security evidence correlation
- MITRE ATT&CK mapping
- Preliminary risk assessment
- Security investigation reporting

## 11. Final Conclusion

The investigation successfully demonstrated
practical network traffic analysis, service
discovery, Windows process identification,
firewall assessment and manual port scan detection.

The investigation identified potential DNS
information disclosure, listening services,
firewall rules requiring review and disabled
firewall traffic logging.

An authorized TCP port scan identified four
open ports, 995 closed ports and one filtered port.

Wireshark packet analysis corroborated all four
open ports reported by Nmap.

No malicious activity was confirmed within
the observed investigation scope.

This project demonstrates foundational practical
skills relevant to entry-level SOC Analyst,
Security Analyst and cybersecurity investigation roles.

## 12. Ethical Disclaimer

All activities were conducted on authorized
personal systems and networks for educational
purposes only.
