# Windows Firewall Configuration Analysis

## Objective
Review Windows Defender Firewall configuration and examine enabled profiles, inbound rules, and logging settings.

## Activities Performed

### 1. Firewall Profiles
- Inspected Domain, Private, and Public firewall profiles.
- Confirmed that all three profiles were enabled.
- Identified the active network profile as Public.

### 2. Firewall Rules
- Reviewed inbound firewall rules.
- Observed application-related rules for services such as AnyDesk, Flask, MySQL, and Apache.
- Noted rules that allowed traffic on specific ports.

### 3. Firewall Logging
- Checked logging configuration for all firewall profiles.
- Found that logging of allowed and blocked connections was disabled.
- The configured firewall log file was not present during the investigation.

## Security Observations
- Firewall logging can help security analysts investigate allowed and blocked network connections.
- Inbound rules should be reviewed to ensure they are necessary and appropriately scoped.
- A rule allowing traffic does not automatically mean the service is exposed to the internet.

## Conclusion
This activity provided practical experience reviewing Windows Firewall profiles, inbound rules, and logging configuration.
