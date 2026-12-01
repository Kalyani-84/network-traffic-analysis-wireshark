# Network Investigation and Connection Analysis

## Objective
Investigate active network connections, listening ports, associated processes, and network interface configuration on a Windows system.

## Activities Performed

### 1. Listening Ports
- Examined listening TCP ports using Windows PowerShell.
- Identified services associated with ports `5985`, `47001`, `7680`, and `8884`.
- Used process IDs to investigate associated services.

### 2. Active Network Connections
- Examined established TCP connections.
- Identified processes associated with selected connections.
- Observed HTTPS communication over port `443`.
- Observed connections to an IPv6 DNS server on port `53` in the `TIME_WAIT` state.

### 3. Network Interface Analysis
- Inspected network adapters and IP configuration.
- Identified the active Wi-Fi interface.
- Examined IPv4, IPv6, gateway, and DNS configuration.
- Identified VMware virtual network adapters.

### 4. DNS Configuration
- Tested DNS resolution for `google.com` and `tryhackme.com`.
- Inspected configured DNS-over-HTTPS server mappings.
- Confirmed that configured DoH mappings alone do not prove active DoH usage.

## Key Learning Outcomes
- Investigate listening ports and active connections.
- Correlate process IDs with running applications.
- Understand IPv4 and IPv6 network configuration.
- Examine DNS settings and resolution behavior.

## Conclusion
This investigation demonstrated how Windows networking tools can support basic SOC-level endpoint and network analysis.
