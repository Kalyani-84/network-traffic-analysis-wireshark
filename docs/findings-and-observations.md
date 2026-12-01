# Findings and Security Observations

## 1. DNS Investigation
- A DNS TXT query for `version.bind` returned `dnsmasq-2.51`.
- This demonstrates that DNS service information may be exposed through certain queries.
- Service version disclosure can help an analyst identify software requiring further review.

## 2. Network Service Discovery
- Nmap identified active hosts in the lab subnet.
- DNS service was detected on port `53`.
- Multiple services were identified on the local Windows system.
- Open ports require contextual investigation before being classified as risks.

## 3. Firewall Configuration
- Windows Firewall was enabled for Domain, Private, and Public profiles.
- Firewall logging for allowed and blocked traffic was disabled.
- Some application-specific inbound rules were observed and should be reviewed for necessity and scope.

## 4. Network Connections
- Several HTTPS connections were observed.
- Listening ports were correlated with Windows processes where possible.
- Some service details could not be fully verified due to permission limitations.

## 5. DNS-over-HTTPS Configuration
- DoH server mappings were configured on the system.
- The configuration output did not establish whether DoH was actively being used.

## Overall Conclusion
The lab provided hands-on experience with network traffic inspection, host discovery, service identification, firewall review, and endpoint connection analysis.

The observations are educational findings from a personal lab environment. They do not independently establish that a vulnerability or compromise exists.
