# Commands Reference

Network security commands and Wireshark display
filters for the Network Traffic Analysis Lab.

## 1. Nmap Commands

### Discover active hosts

```bash
nmap -sn 172.16.245.0/24
```

### Detect services and versions

```bash
nmap -sV 127.0.0.1
```

### Scan all TCP ports

```bash
nmap -p- 127.0.0.1
```

### Operating system detection

```bash
nmap -O 127.0.0.1
```

### TCP connect scan

```bash
nmap -sT -Pn -p 1-1000 127.0.0.1
```

## 2. Windows Network Investigation

### View network configuration

```powershell
ipconfig /all
```

### View network connections

```powershell
netstat -ano
```

### View DNS client configuration

```powershell
Get-DnsClientServerAddress
```

### Test DNS resolution

```powershell
Resolve-DnsName google.com
Resolve-DnsName tryhackme.com
```

### View DNS-over-HTTPS mappings

```powershell
Get-DnsClientDohServerAddress
```

## 3. Windows Process Investigation

### Identify listening TCP ports

```powershell
Get-NetTCPConnection -State Listen
```

### Identify a process using its PID

```powershell
Get-Process -Id 5704
```

### Identify executable location

```powershell
Get-Process -Id 5704 | Select-Object Id, ProcessName, Path
```

### Verify executable digital signature

```powershell
Get-AuthenticodeSignature "D:\VMWare\vmware-authd.exe"
```

Process IDs and executable paths may differ
between systems.

## 4. Windows Firewall Investigation

### View firewall profiles

```powershell
Get-NetFirewallProfile
```

### View effective firewall policies

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### Review enabled inbound allow rules

```powershell
Get-NetFirewallRule -Enabled True -Direction Inbound -Action Allow | Select-Object -First 15
```

### Investigate firewall logging

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name, LogAllowed, LogBlocked, LogFileName, LogMaxSizeKilobytes
```

## 5. Wireshark Display Filters

### DNS Analysis

| Filter | Purpose |
|---|---|
| `dns` | Display DNS traffic |
| `udp.port == 53` | Display UDP port 53 traffic |
| `dns.qry.type == 1` | A record queries |
| `dns.qry.type == 28` | AAAA record queries |
| `dns.qry.type == 16` | TXT record queries |
| `dns.qry.name == "version.bind"` | DNS version queries |

### TCP and UDP Analysis

| Filter | Purpose |
|---|---|
| `tcp` | Display TCP traffic |
| `udp` | Display UDP traffic |
| `tcp.stream eq 1` | Display TCP stream 1 |
| `tcp.analysis.retransmission` | Identify TCP retransmissions |
| `tcp.flags.syn == 1` | Display packets with SYN set |
| `tcp.flags.reset == 1` | Display TCP reset packets |

### TLS Analysis

| Filter | Purpose |
|---|---|
| `tls` | Display TLS traffic |
| `tls.handshake.type == 1` | Client Hello |
| `tls.handshake.type == 2` | Server Hello |

### Port Scan Detection

Identify initial SYN packets:

```text
ip.addr == 127.0.0.1 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Identify TCP reset packets:

```text
ip.addr == 127.0.0.1 && tcp.flags.reset == 1
```

Identify SYN-ACK responses:

```text
ip.addr == 127.0.0.1 && tcp.flags.syn == 1 && tcp.flags.ack == 1
```

These filters support manual packet analysis.
Individual TCP flags alone do not confirm
malicious port scanning.

## 6. Important Notes

- Commands and filters are intended for authorized labs.
- Results depend on system and network configuration.
- Some commands require administrator privileges.
- Process IDs and TCP stream numbers may change.
- Open ports do not automatically indicate vulnerabilities.
- A valid digital signature does not guarantee safety.
- This reference includes supplementary commands
  and filters for future practice.

## 7. Related Documentation

- [DNS Analysis](02-dns-analysis.md)
- [TCP and UDP Analysis](03-tcp-udp-analysis.md)
- [TLS Analysis](04-tls-analysis.md)
- [Nmap Analysis](05-nmap-analysis.md)
- [PowerShell Investigation](06-powershell-analysis.md)
- [Firewall Analysis](08-firewall-analysis.md)
- [Port Scan Detection](09-port-scan-detection.md)
- [Final Investigation Report](07-security-investigation-report.md)

[Return to Documentation Index](README.md)
