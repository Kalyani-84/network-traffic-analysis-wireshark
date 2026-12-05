# 07 - Network Security Investigation Report

## 1. Executive Summary

A network security investigation was conducted in a 
controlled lab environment using Wireshark, Nmap and
Windows PowerShell.

The investigation focused on network traffic, DNS
communication, TCP connections, TLS encryption,
exposed services and Windows process identification.

No malicious activity was confirmed within the
scope of this investigation.

## 2. Investigation Details

| Parameter | Details |
|---|---|
| Investigation Type | Network Security Analysis |
| Environment | Local Lab |
| Operating System | Windows |
| Tools | Wireshark, Nmap, PowerShell |
| Investigation Status | Completed |

## 3. Investigation Objectives

- Analyze network traffic.
- Identify active hosts and open ports.
- Investigate DNS information disclosure.
- Examine TCP and TLS communication.
- Identify processes associated with listening ports.
- Perform preliminary process legitimacy checks.

## 4. Investigation Findings

### Finding 1: DNS Version Disclosure

- Query: version.bind
- Record Type: TXT
- Query Class: CHAOS
- Reported Software: dnsmasq 2.51
- Response Time: 3.5147 ms

Security Impact:
The disclosed version information could assist
network reconnaissance.

Assessment:
Potential information disclosure. The reported
version alone does not confirm a vulnerability.

### Finding 2: TCP Retransmissions

TCP retransmissions were observed during packet analysis.

Security Impact:
Retransmissions may indicate packet loss,
connection problems or network congestion.

Assessment:
Insufficient evidence to classify the activity
as malicious.

### Finding 3: TLS Communication

TLS handshake messages and encrypted traffic
were observed using Wireshark.

Assessment:
Consistent with encrypted network communication.

### Finding 4: Open TCP Ports

Nmap identified the following open localhost ports:

| Port | Observed Service |
|---|---|
| 135 | Windows RPC |
| 445 | SMB |
| 902 | VMware Authentication |
| 912 | VMware Authentication |
| 1521 | Oracle Listener |
| 5985 | HTTP / Windows Remote Management |

Assessment:
Open ports represent potential attack surface
but do not automatically indicate vulnerabilities.

### Finding 5: Windows Process Investigation

| Parameter | Observation |
|---|---|
| Process | vmware-authd |
| PID | 5704 |
| Associated Ports | 902, 912 |
| Executable | D:\VMWare\vmware-authd.exe |
| Digital Signature | Valid |

Assessment:
The process name, executable location and valid
digital signature support preliminary legitimacy.

The certificate publisher was not independently
verified.

## 5. Risk Assessment

| Finding | Preliminary Risk |
|---|---|
| DNS Version Disclosure | Low |
| TCP Retransmissions | Informational |
| TLS Communication | Informational |
| Open TCP Ports | Requires Context |
| VMware Process | Likely Legitimate |

Risk ratings are preliminary and based on
limited lab observations.

## 6. Evidence and Supporting Documentation

- [Lab Setup](01-lab-setup.md)
- [DNS Analysis](02-dns-analysis.md)
- [TCP and UDP Analysis](03-tcp-udp-analysis.md)
- [TLS Analysis](04-tls-analysis.md)
- [Nmap Analysis](05-nmap-analysis.md)
- [PowerShell Analysis](06-powershell-analysis.md)

## 7. Security Recommendations

- Restrict unnecessary DNS version disclosure.
- Keep operating systems and software updated.
- Monitor unusual DNS requests.
- Regularly review listening ports.
- Investigate unexpected network connections.
- Verify unknown processes and digital signatures.
- Restrict unnecessary services and network exposure.
- Maintain appropriate firewall configurations.

## 8. Investigation Limitations

- Investigation was limited to a local lab.
- Continuous security monitoring was not performed.
- No exploitation or vulnerability validation
  was performed.
- Digital signature verification alone cannot
  guarantee software safety.
- Absence of detected malicious activity does
  not establish that the system is fully secure.

## 9. Final Conclusion

The investigation demonstrated practical network
traffic analysis, service discovery, process
identification and preliminary security assessment.

No malicious activity was confirmed within the
observed investigation scope.

This project demonstrates foundational skills
relevant to SOC Analyst and cybersecurity
investigation roles.
