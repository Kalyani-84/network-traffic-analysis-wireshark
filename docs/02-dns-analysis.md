# 02 - DNS Traffic Analysis

## Objective

To analyze DNS network traffic using Wireshark, investigate DNS queries and responses, and identify potential security risks from a SOC Analyst perspective.

## Tools Used

- Wireshark
- Windows
- DNS protocol

## 1. DNS Traffic Capture

### Display Filter

`dns`

### Activities Performed

- Captured live network traffic.
- Filtered DNS packets using Wireshark.
- Examined DNS queries and responses.
- Identified requested domain names.
- Observed A, AAAA, HTTPS and TXT records.

### Screenshot Evidence

![DNS Traffic Analysis](screenshots/wireshark-dns-analysis.png)

## 2. DNS A Record Analysis

A records are used to resolve domain names to IPv4 addresses.

### Activities Performed

- Examined DNS A record queries.
- Inspected DNS transaction IDs.
- Identified query flags.
- Observed UDP destination port 53.

### Screenshot Evidence

![DNS A Query](screenshots/dns-a-query.png)

## 3. DNS AAAA Record Analysis

AAAA records are used to resolve domain names to IPv6 addresses.

### Activities Performed

- Examined AAAA record responses.
- Identified returned IPv6 address records.
- Analyzed DNS response flags.
- Observed DNS response times.

### Screenshot Evidence

![DNS AAAA Response](screenshots/dns-aaaa-response.png)

## 4. UDP-Based DNS Communication

### Display Filter

`udp.port == 53`

### Findings

- DNS communication was observed over UDP.
- DNS queries were sent to destination port 53.
- DNS responses were returned to client ports.

### Screenshot Evidence

![UDP DNS Analysis](screenshots/udp-dns-analysis.png)

## 5. DNS Version Disclosure Investigation

### Activities Performed

- Investigated the `version.bind` query.
- Examined TXT record communication.
- Analyzed DNS query and response packets.

### Findings

| Parameter | Observation |
|---|---|
| Query | version.bind |
| Record Type | TXT |
| Query Class | CHAOS (CH) |
| Transport Protocol | UDP |
| DNS Port | 53 |
| Reported Software | dnsmasq-2.51 |
| Response Time | 3.5147 ms |

### Screenshot Evidence

![DNS Version Query](screenshots/dns-version-query.png)

## 6. Security Findings

| Observation | Security Significance |
|---|---|
| DNS queries and responses | Network activity monitoring |
| A and AAAA records | Domain and address resolution |
| DNS version disclosure | Potential information disclosure |
| UDP port 53 | DNS communication monitoring |

The reported DNS software version may provide information useful for reconnaissance.

However, the version string alone does not confirm that the server is vulnerable.

No malicious activity was confirmed during this investigation.

## 7. Security Recommendations

- Monitor unusual DNS queries.
- Restrict unnecessary DNS version disclosure.
- Investigate suspicious domain requests.
- Keep DNS software updated.
- Monitor abnormal DNS traffic patterns.

## 8. Privacy and Evidence Handling

IP addresses, MAC addresses and sensitive packet details have been redacted or cropped from the published screenshots to protect privacy.

Original packet observations have been preserved.

## 9. Learning Outcomes

- DNS protocol fundamentals
- DNS query and response analysis
- A, AAAA and TXT record analysis
- UDP communication
- Wireshark display filtering
- Information disclosure investigation
- Security documentation
- SOC network traffic analysis

## Conclusion

This investigation demonstrates practical DNS traffic analysis using Wireshark, including domain resolution, DNS record inspection and potential information disclosure investigation.

These skills are relevant to SOC monitoring, network security and incident investigation.
