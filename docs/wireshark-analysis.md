# Wireshark Traffic Analysis

## Objective
Analyze captured network traffic to understand communication between devices and identify commonly used protocols.

## Activities Performed

### 1. DNS Analysis
- Applied the `dns` display filter.
- Inspected DNS queries and responses.
- Examined a DNS TXT query for `version.bind`.
- Observed the response identifying `dnsmasq-2.51`.

### 2. TLS Analysis
- Inspected TLS Client Hello packets.
- Examined the Server Name Indication (SNI).
- Observed a Client Hello containing `tryhackme.com`.

### 3. TCP and UDP Analysis
- Inspected TCP and UDP packets.
- Examined source and destination addresses and ports.
- Practiced filtering traffic by protocol and port.

## Key Learning Outcomes
- Understand how DNS queries and responses work.
- Identify TLS Client Hello packets.
- Read source and destination information.
- Use Wireshark display filters to investigate network traffic.

## Conclusion
Wireshark provided practical experience in inspecting network communications and understanding protocol-level activity from a network security monitoring perspective.
