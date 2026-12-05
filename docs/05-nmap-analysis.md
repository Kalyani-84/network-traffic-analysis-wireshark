# Nmap Network Scanning and Analysis

## Objective
Use Nmap to discover active hosts, identify open ports, and detect running services in a controlled lab network.

## Activities Performed

### 1. Host Discovery
- Scanned the local lab subnet `172.16.245.0/24`.
- Identified two active hosts:
  - `172.16.245.76` – Local Windows system
  - `172.16.245.235` – Gateway / DNS server

### 2. Service and Version Detection
- Used Nmap service detection to identify services.
- Observed DNS service on port `53` TCP.
- Identified the service as `dnsmasq 2.51`.

### 3. Localhost Port Scanning
- Scanned `127.0.0.1`.
- Identified several open ports, including `135`, `445`, `902`, `912`, `1521`, and `5985`.
- Used service detection and Windows process information to investigate services.

## Key Learning Outcomes
- Understand host discovery.
- Identify open ports and services.
- Use Nmap service and version detection.
- Correlate scan results with Windows process information.

## Security Observation
An open port does not automatically indicate a security vulnerability or malicious activity. Services should be investigated in context.

## Conclusion
Nmap helped identify active devices, exposed services, and potential areas for further network security investigation.
