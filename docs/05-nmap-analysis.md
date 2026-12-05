# 05 - Nmap Network Scanning and Analysis

## Objective

To discover active hosts, identify open ports, detect running services and investigate potential security risks within an authorized lab environment.

## Tools Used

- Nmap
- Windows
- PowerShell
- Command Prompt

## 1. Network Host Discovery

### Command

`nmap -sn <lab-subnet>/24`

### Activities Performed

- Scanned the local lab subnet.
- Identified active network devices.
- Investigated device roles.

### Findings

| Host | Identified Role |
|---|---|
| Host 1 | Local Windows system |
| Host 2 | Gateway / DNS server |

Two active hosts were identified during the scan.

### Screenshot Evidence

![Nmap Host Discovery](screenshots/nmap-host-discovery.png)

### Security Significance

Host discovery helps identify active network assets and investigate unexpected devices.

## 2. Service and Version Detection

### Command

`nmap -sV <authorized-target-IP>`

### Activities Performed

- Investigated running network services.
- Examined service version information.
- Identified the DNS service.

### Findings

| Parameter | Observation |
|---|---|
| Port | 53 |
| Protocol | TCP |
| Service | DNS |
| Reported Software | dnsmasq |
| Reported Version | 2.51 |

### Screenshot Evidence

![Nmap Service Detection](screenshots/nmap-service-detection.png)

### Security Significance

Service version detection helps identify software that may require security updates or further vulnerability assessment.

The reported version alone does not confirm a vulnerability.

## 3. Localhost Port Scanning

### Command

`nmap 127.0.0.1`

### Activities Performed

- Scanned the local Windows system.
- Identified open TCP ports.
- Investigated running services.
- Correlated scan results with Windows process information.

### Findings

| Open Port | Common Service Association |
|---|---|
| 135 | Microsoft RPC |
| 445 | SMB |
| 902 | VMware-related services |
| 912 | VMware-related services |
| 1521 | Oracle Database Listener |
| 5985 | Windows Remote Management |

Service associations are common uses of these ports and require process-level verification.

### Screenshot Evidence

![Nmap Localhost Scan](screenshots/nmap-localhost-scan.png)

## 4. Security Findings

| Observation | Security Significance |
|---|---|
| Two active hosts | Network asset discovery |
| Open TCP ports | Potential attack surface |
| DNS service | Network infrastructure monitoring |
| Software version disclosure | Potential information disclosure |
| Remote management port | Access control review |

An open port does not automatically indicate a vulnerability or malicious activity.

No malicious activity was confirmed during this investigation.

## 5. Security Recommendations

- Disable unnecessary network services.
- Review exposed network ports.
- Restrict unauthorized remote access.
- Keep network services updated.
- Review Windows Firewall rules.
- Monitor unexpected network scanning activity.
- Correlate network findings with system logs.

## 6. Ethical Considerations

All scanning activities were limited to the authorized local lab environment.

Network scanning should only be performed on systems owned by the investigator or systems for which explicit permission has been granted.

## 7. Privacy and Evidence Handling

Private network addresses have been omitted from the written findings to protect network privacy.

Published screenshots should be reviewed for sensitive network information.

## 8. Learning Outcomes

- Network host discovery
- TCP port scanning
- Service and version detection
- Network asset identification
- Attack surface identification
- Windows process correlation
- Security risk assessment
- SOC investigation documentation

## Conclusion

This investigation demonstrates practical network scanning and service identification using Nmap.

The activities provide foundational skills for network reconnaissance, vulnerability assessment, security monitoring and SOC investigations.
