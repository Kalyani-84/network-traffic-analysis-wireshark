# 09 - Port Scan Detection Using Wireshark

## Objective

To simulate authorized TCP port scanning, analyze
network traffic, identify scanning patterns and
correlate packet-level evidence with Nmap results.

## Tools Used

- Wireshark
- Nmap
- Windows PowerShell
- Npcap Loopback Adapter

## Lab Environment

- Operating System: Windows
- Target IP: 127.0.0.1 (localhost)
- Scan Type: TCP Connect Scan
- Port Range: 1-1000
- Environment: Authorized personal computer

## 1. Loopback Capture Setup

The loopback adapter was selected in Wireshark
to capture communication within the local system.

### Evidence

![Adapter Selection](screenshots/port-scan-adapter-selection.png)

![Capture Started](screenshots/port-scan-capture-started.png)

## 2. Generate Port Scan Traffic

### Command

```powershell
nmap -sT -Pn -p 1-1000 127.0.0.1
```

### Scan Results

| Parameter | Result |
|---|---|
| Target | 127.0.0.1 |
| Total ports scanned | 1000 |
| Open ports | 4 |
| Closed ports | 995 |
| Filtered ports | 1 |
| Scan duration | 1 second |

### Identified Ports

| Port | State | Nmap Service Label |
|---|---|---|
| 135 | Open | msrpc |
| 137 | Filtered | netbios-ns |
| 445 | Open | microsoft-ds |
| 902 | Open | iss-realsecure |
| 912 | Open | apex-mesh |

Nmap service labels are based on port associations
and do not independently verify running applications.

### Evidence

![Nmap Results](screenshots/port-scan-nmap-results.png)

## 3. Network Traffic Capture

Wireshark captured repeated TCP SYN and RST-ACK
packets involving multiple destination ports.

This pattern is consistent with TCP port scanning.

### Evidence

![Traffic Capture](screenshots/port-scan-traffic-capture.png)

## 4. SYN Packet Detection

### Wireshark Filter

```
ip.addr == 127.0.0.1 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

### Observations

- Multiple TCP connection attempts were detected.
- Source and destination IP addresses were localhost.
- Multiple destination ports were targeted.
- Observed SYN packets contained no application payload.
- Approximately 15 connection attempts were visible
  within a period of 3 milliseconds.

### Security Analysis

Rapid connection attempts targeting multiple ports
on a single host are consistent with vertical
port scanning.

### Evidence

![SYN Detection](screenshots/port-scan-syn-detection.png)

![SYN Overview](screenshots/port-scan-syn-overview.png)

## 5. RST Packet Analysis

### Wireshark Filter

```
ip.addr == 127.0.0.1 && tcp.flags.reset == 1
```

### Observations

Multiple RST-ACK responses were captured.

Examples of refused connections included ports
22, 53, 80, 139, 199 and 443.

### Packet Correlation

| Packet | Source Port | Destination Port | Flags |
|---|---|---|---|
| 6 | 39216 | 199 | SYN |
| 7 | 199 | 39216 | RST, ACK |

The reset response to the initial SYN indicates
that the connection attempt was refused.

Not every RST packet indicates a closed port.
TCP resets can also terminate established connections.

### Evidence

![RST Detection](screenshots/port-scan-rst-detection.png)

## 6. Open Port Identification

### Wireshark Filter

```
ip.addr == 127.0.0.1 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

### Observations

| Packet Number | Source Port | Response |
|---|---|---|
| 19 | 135 | SYN, ACK |
| 29 | 445 | SYN, ACK |
| 773 | 912 | SYN, ACK |
| 1427 | 902 | SYN, ACK |

Four ports responded positively to TCP
connection attempts.

### Evidence

![Open Port Detection](screenshots/port-scan-open-ports.png)

## 7. Nmap and Wireshark Correlation

| Port | Nmap Result | Wireshark Response | Match |
|---|---|---|---|
| 135 | Open | SYN-ACK | Yes |
| 445 | Open | SYN-ACK | Yes |
| 902 | Open | SYN-ACK | Yes |
| 912 | Open | SYN-ACK | Yes |

All four open ports reported by Nmap were
corroborated by Wireshark SYN-ACK responses.

Previous PowerShell investigation associated
ports 902 and 912 with VMware authentication
processes.

## 8. SOC Investigation Findings

| Finding | Assessment |
|---|---|
| Rapid TCP connection attempts | Port scanning indicator |
| Multiple destination ports | Vertical scanning pattern |
| Repeated reset responses | Refused connection attempts |
| Four SYN-ACK responses | Open TCP port indicators |
| Port 137 filtered | Requires further investigation |
| Scan source | Authorized localhost activity |

### MITRE ATT&CK Mapping

- Tactic: Discovery
- Technique: Network Service Discovery
- Technique ID: T1046

The observed activity resembles network service
discovery behavior in a controlled lab.

This mapping does not establish malicious intent.

## 9. Security Recommendations

- Monitor rapid connection attempts across ports.
- Investigate unexpected scanning activity.
- Correlate network traffic with endpoint logs.
- Review unnecessary listening services.
- Maintain appropriate firewall configurations.
- Consider SIEM-based port scan detection.
- Verify whether scanning activity is authorized.

## 10. Investigation Limitations

- Testing was limited to localhost.
- Only TCP ports 1-1000 were scanned.
- Application versions were not verified.
- The reason for port 137 being filtered was not confirmed.
- External network exposure was not assessed.
- No automated SIEM detection rule was implemented.
- No malicious activity was confirmed.

## 11. Skills Demonstrated

- Network traffic analysis
- TCP flag analysis
- Port scan detection
- Wireshark display filtering
- Nmap scanning
- Open and closed port identification
- Security evidence correlation
- MITRE ATT&CK mapping
- SOC investigation documentation

## 12. Conclusion

Successfully simulated and manually detected
authorized TCP port scanning using Nmap
and Wireshark.

The investigation identified 4 open ports,
995 closed ports and 1 filtered port through
Nmap scanning.

Packet-level analysis corroborated all four
open ports and identified scanning patterns
through SYN and RST-ACK packets.

This practical demonstrates foundational
network security monitoring and investigation
skills relevant to entry-level SOC Analyst roles.

## Ethical Disclaimer

All activities were performed on an authorized
personal computer for educational purposes.

Screenshots were cropped to protect private
network information and personal file paths.
