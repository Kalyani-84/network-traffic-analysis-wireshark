# 06 - Windows PowerShell Security Analysis

## Objective

Investigate listening TCP ports, identify associated processes,
inspect executable locations and verify digital signatures
using Windows PowerShell from a SOC Analyst perspective.

## Tools Used

- Windows PowerShell
- Nmap
- Windows Operating System

## 1. Listening Port Investigation

### Command

```powershell
Get-NetTCPConnection -State Listen
```

### Findings

| Port | Process ID | Associated Service |
|---|---|---|
| 135 | 1704 | Windows RPC |
| 445 | 4 | SMB |
| 902 | 5704 | VMware |
| 912 | 5704 | VMware |
| 1521 | 5768 | Oracle Listener |
| 5985 | 4 | Windows Remote Management |

Service associations are based on earlier Nmap observations.

### Screenshot Evidence

![Listening Ports](screenshots/powershell-listening-ports.png)

## 2. Process Identification

### Command

```powershell
Get-Process -Id 5704
```

### Findings

- Process ID: 5704
- Process Name: vmware-authd
- Associated Ports: 902 and 912
- Application: VMware

The process was correlated with earlier Nmap scan results.

### Screenshot Evidence

![Process Identification](screenshots/powershell-process-identification.png)

## 3. Executable Path Investigation

### Command

```powershell
Get-Process -Id 5704 | Select-Object Id, ProcessName, Path
```

### Findings

- Process Name: vmware-authd
- Executable Path: D:\VMWare\vmware-authd.exe

The executable location was consistent with the VMware
installation directory.

### Screenshot Evidence

![Executable Path](screenshots/powershell-process-path.png)

## 4. Digital Signature Verification

### Command

```powershell
Get-AuthenticodeSignature "D:\VMWare\vmware-authd.exe"
```

### Findings

| Parameter | Observation |
|---|---|
| Executable | vmware-authd.exe |
| Signature Status | Valid |
| Assessment | Likely legitimate |

A valid digital signature supports executable legitimacy
but does not guarantee that the software is safe.

### Screenshot Evidence

![Digital Signature](screenshots/powershell-digital-signature.png)

## 5. Security Assessment

- Ports 902 and 912 were associated with the VMware process.
- The executable location was consistent with VMware.
- Windows reported a valid digital signature.
- No suspicious activity was confirmed during this investigation.
- The certificate publisher was not independently verified.

## 6. Security Recommendations

- Regularly monitor listening ports.
- Investigate unknown processes.
- Verify executable locations and digital signatures.
- Monitor unexpected network services.
- Disable unnecessary services after assessing their impact.

## 7. Privacy and Evidence Handling

Sensitive network addresses have been redacted from
published screenshot evidence.

## 8. Learning Outcomes

- Windows PowerShell fundamentals
- TCP listening port analysis
- Process identification
- Nmap and PowerShell correlation
- Executable path investigation
- Digital signature verification
- Basic SOC investigation
- Security documentation

## Conclusion

This investigation demonstrates how a SOC Analyst can
correlate network scanning results with Windows processes
and perform preliminary process legitimacy checks using
PowerShell.
