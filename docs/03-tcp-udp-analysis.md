# 03 - TCP and UDP Traffic Analysis

## Objective

To analyze TCP and UDP communication, investigate connection establishment and identify network anomalies using Wireshark from a SOC Analyst perspective.

## Tools Used

- Wireshark
- Windows

## 1. TCP Traffic Analysis

### Display Filter

`tcp`

### Activities Performed

- Captured TCP network traffic.
- Examined source and destination ports.
- Inspected TCP flags.
- Analyzed connection-oriented communication.

## 2. TCP Three-Way Handshake

The TCP three-way handshake establishes a connection between a client and a server.

### Display Filter

`tcp.stream eq 1`

### Findings

| Packet Number | TCP Flag | Description |
|---|---|---|
| 8 | SYN | Client initiates connection |
| 11 | SYN-ACK | Server acknowledges request |
| 12 | ACK | Client acknowledges response |

The observed handshake was followed by a TLS Client Hello.

### Screenshot Evidence

![TCP Three-Way Handshake](screenshots/tcp-three-way-handshake.png)

### Security Significance

Monitoring TCP handshakes helps SOC Analysts investigate connection attempts, incomplete connections and potential scanning activity.

## 3. TCP Retransmission Analysis

### Display Filter

`tcp.analysis.retransmission`

### Activities Performed

- Examined repeated TCP packets.
- Investigated repeated SYN-ACK packets.
- Analyzed incomplete connection establishment.

### Findings

Repeated SYN-ACK packets were observed without a final ACK visible in the examined packet sequence.

Possible explanations include:

- Packet loss
- Network connectivity issues
- Firewall filtering
- Unresponsive clients
- Potential reconnaissance activity

Retransmissions alone do not confirm malicious activity.

### Screenshot Evidence

![TCP Retransmission](screenshots/tcp-retransmission.png)

## 4. UDP Traffic Analysis

UDP is a connectionless transport protocol that does not require a three-way handshake.

### Display Filter

`udp`

### Activities Performed

- Examined UDP packets.
- Identified source and destination ports.
- Investigated DNS communication over UDP port 53.

### Screenshot Evidence

![UDP DNS Analysis](screenshots/udp-dns-analysis.png)

## 5. TCP vs UDP Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No delivery guarantee |
| Handshake | Required | Not required |
| Retransmission | Supported | Not built into UDP |
| Common Usage | HTTPS, SSH | DNS, streaming |

## 6. Security Findings

| Observation | Security Significance |
|---|---|
| TCP three-way handshake | Connection establishment monitoring |
| Repeated SYN-ACK packets | Potential connection anomaly |
| TCP retransmissions | Network troubleshooting |
| UDP port 53 | DNS traffic monitoring |

No malicious activity was confirmed during this investigation.

## 7. Security Recommendations

- Monitor unusual TCP connection attempts.
- Investigate repeated incomplete handshakes.
- Monitor excessive retransmissions.
- Analyze unexpected UDP traffic.
- Correlate network anomalies with firewall and system logs.

## 8. Privacy and Evidence Handling

Sensitive network identifiers and packet details have been redacted or cropped from published screenshots.

## 9. Learning Outcomes

- TCP and UDP fundamentals
- TCP three-way handshake analysis
- TCP flag identification
- Port analysis
- TCP retransmission investigation
- Wireshark display filtering
- Network anomaly detection
- SOC investigation documentation

## Conclusion

This investigation demonstrates practical TCP and UDP traffic analysis using Wireshark.

The activities provide foundational skills for SOC monitoring, network troubleshooting and security incident investigation.
