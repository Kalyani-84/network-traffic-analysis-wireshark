# Wireshark Traffic Analysis

## Objective

To analyze network traffic, understand network protocols, and investigate network communication from a SOC Analyst perspective.

## Tools Used

- Wireshark
- Windows

## 1. DNS Analysis

### Activities Performed

- Applied the `dns` display filter.
- Inspected DNS queries and responses.
- Examined A, AAAA and TXT records.
- Investigated a TXT query for `version.bind`.

### Findings

- DNS server reported `dnsmasq-2.51`.
- Query type: TXT.
- Query class: CHAOS (CH).
- Destination port: 53.
- Response time: 3.5147 milliseconds.

### Evidence

![DNS Analysis](screenshots/wireshark-dns-analysis.png)

*Figure 1: DNS queries and responses captured using Wireshark.*

### Security Significance

DNS version queries may reveal software information useful for reconnaissance. However, this alone does not confirm an attack.

## 2. TCP Three-Way Handshake

### Activities Performed

- Inspected TCP connection establishment.
- Applied the `tcp.stream eq 1` display filter.
- Examined SYN, SYN-ACK and ACK packets.

### Findings

| Packet | TCP Flag | Description |
|---|---|---|
| 8 | SYN | Client requests connection |
| 11 | SYN-ACK | Server acknowledges |
| 12 | ACK | Connection established |

- Client port: 52457.
- Server port: 443.
- Packet 13 contained a TLS Client Hello.

### Evidence

![TCP Three-Way Handshake](screenshots/tcp-three-way-handshake.png)

*Figure 2: Successful TCP connection establishment showing SYN, SYN-ACK and ACK packets.*

### Security Significance

Understanding normal TCP connection establishment helps analysts investigate unusual or incomplete connection attempts.

## 3. UDP Traffic Analysis

### Activities Performed

- Inspected UDP traffic on port 53.
- Examined DNS queries and responses.

### Findings

- DNS communication was observed over UDP.
- UDP does not require a TCP-style handshake.

### Security Significance

UDP traffic analysis helps analysts investigate DNS activity and unusual communication patterns.

## 4. TLS Traffic Analysis

### Display Filters

- `tls.handshake.type == 1`
- `tls.handshake.type == 2`

### Activities Performed

- Inspected TLS Client Hello.
- Inspected TLS Server Hello.
- Examined Server Name Indication (SNI).
- Examined offered cipher suites.
- Used Follow TCP Stream.

### Findings

- Observed SNI containing `tryhackme.com`.
- Observed HTTPS-related communication on TCP port 443.
- Inspected TLS encryption-related metadata.
- Observed encrypted application traffic.

### Evidence

![TLS Client Hello](screenshots/wireshark-tls-client-hello.png)

*Figure 3: TLS Client Hello packets displaying destination domain information through SNI.*

### Security Significance

TLS metadata can help analysts investigate network connections without decrypting application traffic.

## 5. TCP Retransmission Analysis

### Findings

- Packet 3407 contained a SYN.
- Packet 3408 contained a SYN-ACK.
- Packets 3460, 3507 and 3575 contained SYN-ACK retransmissions.
- The final ACK was not visible in the examined screenshot.

### Security Significance

Repeated SYN-ACK packets may indicate connection problems, packet loss, filtering or scanning activity.

Additional investigation is required before classifying the activity as malicious.

## Key Learning Outcomes

- Network packet analysis.
- DNS query and response investigation.
- TCP connection establishment.
- UDP traffic inspection.
- TLS handshake analysis.
- TCP retransmission investigation.
- Network security monitoring.
- Evidence-based security documentation.

## Conclusion

This project demonstrates practical network traffic analysis using Wireshark.

The investigation identified normal network communication, DNS software version disclosure and TCP retransmission patterns.

These observations provide foundational skills for SOC monitoring and network security investigations.
