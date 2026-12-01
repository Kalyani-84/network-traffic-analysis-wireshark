# Commands Reference

Commands used during the Network Traffic Analysis Lab.

## Nmap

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

## Windows PowerShell

### View network configuration
```powershell
ipconfig /all
```

### View listening ports and connections
```powershell
netstat -ano
```

### View firewall profiles
```powershell
Get-NetFirewallProfile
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

## Wireshark Display Filters

```text
dns
udp.port == 53
tls.handshake.type == 1
tcp
```

## Note
Commands were used in a controlled personal lab environment. Results depend on the system configuration and network environment.
