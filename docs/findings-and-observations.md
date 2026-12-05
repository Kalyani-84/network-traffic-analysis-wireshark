# Findings and Security Observations

## Security Findings Summary

| ID | Finding | Preliminary Assessment |
|---|---|---|
| F01 | DNS version disclosure | Potential information disclosure |
| F02 | Open TCP ports | Potential attack surface |
| F03 | TCP retransmissions | Informational |
| F04 | TLS communication | Encrypted communication |
| F05 | VMware process investigation | Preliminary legitimacy supported |
| F06 | Firewall enabled | Positive security control |
| F07 | Firewall logging disabled | Monitoring visibility gap |
| F08 | Inbound firewall rules | Requires further review |
| F09 | TCP port scanning | Authorized lab simulation |
| F10 | DNS-over-HTTPS configuration | Informational |

## Key Observations

- DNS version.bind returned dnsmasq-2.51.
- Six open TCP ports were identified in an earlier scan.
- A VMware process was associated with ports 902 and 912.
- The VMware executable had a valid digital signature.
- All three Windows Firewall profiles were enabled.
- Default inbound traffic policy was Block.
- Default outbound traffic policy was Allow.
- Allowed and blocked firewall traffic logging was disabled.
- An authorized scan of 1000 TCP ports identified
  4 open, 995 closed and 1 filtered port.
- All four open ports were corroborated using Wireshark.
- Port scanning behavior was mapped to MITRE ATT&CK T1046.

## Additional Observations

### DNS-over-HTTPS Configuration

- DoH server mappings were configured on the system.
- Configuration output did not establish whether
  DoH was actively being used.

### Network Connections

- Several HTTPS connections were observed.
- Listening ports were correlated with Windows
  processes where possible.
- Some service details could not be fully verified
  due to permission limitations.

## Priority Recommendations

1. Enable appropriate firewall traffic logging.
2. Review unnecessary inbound firewall rules.
3. Investigate unnecessary listening services.
4. Restrict unnecessary DNS version disclosure.
5. Monitor unexpected port scanning activity.
6. Maintain updated operating systems and software.

## Overall Assessment

No malicious activity was confirmed within the
investigation scope.

These observations do not independently establish
that a vulnerability or compromise exists.

## Detailed Investigation Report

For complete findings, supporting evidence,
risk assessments and investigation limitations:

[Read the Final Security Investigation Report](07-security-investigation-report.md)

[Return to Documentation Index](README.md)
