# 04 - TLS Traffic Analysis

## Objective

To investigate encrypted network communication, analyze TLS handshake messages and understand encrypted traffic monitoring from a SOC Analyst perspective.

## Tools Used

- Wireshark
- Windows
- TLS protocol

## 1. TLS Traffic Capture

### Display Filter

`tls`

### Activities Performed

- Captured TLS network traffic.
- Examined encrypted network communication.
- Identified TLS handshake messages.
- Inspected TLS communication over TCP.

### Screenshot Evidence

![TLS Traffic Analysis](screenshots/tls-traffic-analysis.png)

## 2. TLS Client Hello Analysis

The Client Hello message initiates TLS negotiation between a client and a server.

### Display Filter

`tls.handshake.type == 1`

### Activities Performed

- Examined Client Hello packets.
- Inspected supported cipher suites.
- Identified Server Name Indication (SNI).
- Examined TLS handshake extensions.

### Findings

| Parameter | Observation |
|---|---|
| Handshake Message | Client Hello |
| Server Name | tryhackme.com |
| Transport Protocol | TCP |
| Destination Port | 443 |

### Screenshot Evidence

![TLS Client Hello](screenshots/wireshark-tls-client-hello.png)

## 3. TLS Server Hello Analysis

The Server Hello message communicates the server's selected TLS negotiation parameters.

### Display Filter

`tls.handshake.type == 2`

### Activities Performed

- Examined Server Hello messages.
- Investigated TLS negotiation.
- Observed server-selected handshake parameters.

## 4. TLS Cipher Suite Analysis

Cipher suites define cryptographic algorithms used during TLS communication.

### Activities Performed

- Inspected supported cipher suites.
- Examined cryptographic negotiation.
- Investigated encryption-related parameters.

### Screenshot Evidence

![TLS Cipher Suite Analysis](screenshots/tls-cipher-suite.png)

## 5. Encrypted Traffic Investigation

### Activities Performed

- Used the Follow TCP Stream feature.
- Examined encrypted TLS communication.
- Observed unreadable encrypted application data.

### Findings

Application data could not be interpreted as plaintext without the required decryption material.

## 6. Security Findings

| Observation | Security Significance |
|---|---|
| TLS Client Hello | Connection initiation monitoring |
| TLS Server Hello | Cryptographic negotiation |
| SNI | Destination hostname identification when visible |
| Cipher Suites | Cryptographic configuration analysis |
| Encrypted Traffic | Data confidentiality |

Encrypted communication alone does not guarantee that a connection is legitimate or safe.

No malicious activity was confirmed during this investigation.

## 7. Security Recommendations

- Monitor suspicious TLS connections.
- Investigate unexpected destination domains.
- Review outdated TLS configurations.
- Monitor weak cryptographic algorithms.
- Correlate encrypted traffic metadata with security logs.

## 8. Privacy and Evidence Handling

Sensitive network identifiers and packet details have been redacted or cropped from published screenshots.

## 9. Learning Outcomes

- TLS protocol fundamentals
- TLS handshake analysis
- Client Hello and Server Hello identification
- Server Name Indication analysis
- Cipher suite investigation
- Encrypted traffic analysis
- Wireshark display filtering
- SOC network security monitoring

## Conclusion

This investigation demonstrates practical TLS traffic analysis using Wireshark.

The activities provide foundational skills for encrypted traffic monitoring, network security analysis and SOC investigations.
