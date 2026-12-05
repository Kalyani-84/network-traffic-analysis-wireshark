# 08 - Windows Firewall Security Analysis

## Objective

To investigate Windows Defender Firewall configurations,
effective security policies, inbound firewall rules
and network traffic logging settings.

## Tools Used

- Windows PowerShell
- Windows Defender Firewall
- Microsoft Windows

## 1. Firewall Profile Status

### Command

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### Observations

| Profile | Enabled | Inbound | Outbound |
|---|---|---|---|
| Domain | True | NotConfigured | NotConfigured |
| Private | True | NotConfigured | NotConfigured |
| Public | True | NotConfigured | NotConfigured |

All three firewall profiles were enabled.

The default actions were not explicitly configured
in the initially queried policy store.

### Evidence

![Firewall Profile Status](screenshots/firewall-profile-status.png)

## 2. Effective Firewall Policy

### Command

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### Observations

| Profile | Enabled | Inbound | Outbound |
|---|---|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

### Security Analysis

- Firewall protection is enabled for all profiles.
- Unsolicited inbound traffic is blocked by default.
- Outbound traffic is allowed by default.
- Individual firewall rules may create exceptions.

The observed default policies are consistent with
standard Windows firewall configurations.

### Evidence

![Effective Firewall Policy](screenshots/firewall-effective-policy.png)

## 3. Inbound Firewall Rule Investigation

### Command

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound -Action Allow | Select-Object DisplayName, Profile, Direction, Action | Select-Object -First 15
```

### Observed Rules

| Rule | Profile | Action |
|---|---|---|
| Wi-Fi Direct Spooler | Public | Allow |
| LLMNR | Public | Allow |
| IPv6 Core Networking | Any | Allow |
| Delivery Optimization | Any | Allow |
| DHCP | Any | Allow |
| Network Discovery WSD | Private | Allow |
| SSDP for Teredo | Public | Allow |
| Remote Assistance DCOM | Domain | Allow |

### Security Analysis

The reviewed rules support legitimate Windows
networking and application functionality.

However, the following deserve further review:

- LLMNR on the Public profile.
- SSDP on the Public profile.
- Network discovery permissions.
- Remote Assistance permissions.

These observations represent potential exposure,
not confirmed vulnerabilities.

Only the first 15 matching rules were examined.
Detailed rule restrictions were not verified.

### Evidence

![Inbound Firewall Rules](screenshots/firewall-inbound-rules.png)

## 4. Firewall Logging Investigation

### Command

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name, LogAllowed, LogBlocked, LogFileName, LogMaxSizeKilobytes
```

### Observations

| Profile | LogAllowed | LogBlocked | Maximum Size |
|---|---|---|---|
| Domain | False | False | 4096 KB |
| Private | False | False | 4096 KB |
| Public | False | False | 4096 KB |

### Configured Log Location

`%systemroot%\system32\LogFiles\Firewall\pfirewall.log`

### Security Analysis

Logging of successful connections and dropped
packets is disabled for all three profiles.

This represents a monitoring visibility gap
that may limit firewall-based incident investigation.

Other Windows event logging mechanisms were
not examined.

### Evidence

![Firewall Logging Status](screenshots/firewall-logging-status.png)

## 5. Security Findings

| Finding | Preliminary Assessment |
|---|---|
| Firewall enabled | Positive security control |
| Default inbound blocking | Positive security control |
| Default outbound allowing | Standard configuration |
| Public profile discovery rules | Requires further review |
| Remote Assistance rule | Requires further review |
| Firewall logging disabled | Monitoring visibility gap |

## 6. Security Recommendations

- Maintain enabled firewall protection.
- Review unnecessary inbound firewall rules.
- Restrict unnecessary network discovery services.
- Review remote access permissions.
- Enable appropriate firewall logging according to security requirements.
- Monitor firewall logs for unusual network activity.
- Consider integrating security logs with a SIEM.

## 7. Investigation Limitations

- Only a sample of inbound rules was reviewed.
- Detailed rule restrictions were not examined.
- Firewall log contents were not analyzed.
- Other Windows logging mechanisms were not examined.
- No firewall settings were modified.
- No malicious activity was confirmed.

## 8. Skills Demonstrated

- Windows Firewall configuration analysis
- PowerShell security investigation
- Effective policy verification
- Inbound firewall rule analysis
- Security logging assessment
- Identification of monitoring gaps
- Security evidence collection
- Technical investigation documentation

## Additional Firewall Observations

- The active network profile was identified as Public.
- Application-related inbound rules for AnyDesk,
  Flask, MySQL and Apache were observed.
- Some inbound rules allowed traffic on specific ports.
- The configured firewall log file was not present
  during the earlier investigation.

These observations require further contextual review.
An inbound allow rule does not automatically establish
that a service is exposed to the internet.

## 9. Conclusion

Windows Defender Firewall was enabled for all
three profiles with default inbound blocking
and outbound allowing policies.

The investigation identified inbound rules
requiring further review and disabled firewall
traffic logging as a monitoring visibility gap.

This practical demonstrates foundational firewall
investigation and security assessment skills
relevant to entry-level SOC Analyst roles.

All commands were executed for authorized
educational purposes without modifying
firewall configurations.
