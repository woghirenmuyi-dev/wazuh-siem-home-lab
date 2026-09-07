# Wazuh SIEM Home Lab

## Overview

I built this home lab to gain hands-on experience with SIEM deployment, Windows security monitoring, event analysis, and detection validation.

The environment uses a Wazuh manager running on Ubuntu and a Windows endpoint running the Wazuh agent. I generated controlled security events on the Windows system and verified that Wazuh successfully collected and analyzed the resulting telemetry.

The lab includes four detection scenarios covering account activity, failed authentication, endpoint malware detection, and PowerShell process monitoring.

## Lab Architecture

```text
Windows Endpoint
      |
      | Wazuh Agent
      |
      v
VirtualBox Host-Only Network
      |
      v
Ubuntu Wazuh Manager
      |
      v
Wazuh Alert Analysis
```

## Technologies Used

- Wazuh SIEM
- Ubuntu Linux
- Windows
- VirtualBox
- PowerShell
- Windows Security Event Logs
- Microsoft Defender
- MITRE ATT&CK
- Windows Security Auditing

---

## Detection Scenario 1: Local Account Creation and Deletion

I created and deleted a temporary local Windows account to generate account-management events.

Wazuh successfully collected the Windows security activity and generated alerts associated with account manipulation and account access removal.

This scenario demonstrated how changes to local user accounts can be centrally monitored and investigated within a SIEM.

![Account Creation and Deletion Detection](screenshots/01-account-creation-deletion.png)

---

## Detection Scenario 2: Failed Login Attempts

I generated multiple intentionally failed authentication attempts against a temporary Windows account.

Wazuh detected Windows Security Event ID `4625`, representing a failed account logon.

The alert included:

- Event ID `4625`
- Wazuh rule `60122`
- Authentication failure classification
- Logon failure / incorrect password activity
- Windows endpoint information

This scenario demonstrated how failed authentication activity can be centralized and analyzed for potential brute-force or unauthorized-access attempts.

![Failed Login Detection](screenshots/02-failed-login-detection.png)

---

## Detection Scenario 3: Microsoft Defender Malware Detection

I used the harmless EICAR antivirus test file to generate a controlled malware-detection event.

Microsoft Defender detected the test file and generated Defender Operational events. The Wazuh agent collected the telemetry and forwarded it to the Wazuh manager.

The resulting Wazuh alert included:

- Microsoft Defender Event ID `1116`
- Threat `Virus:DOS/EICAR_Test_File`
- Detection source: Real-Time Protection
- Wazuh alert level `12`
- Microsoft Defender Operational event channel

This scenario demonstrated how endpoint security telemetry can be integrated with a SIEM for centralized threat monitoring.

![Microsoft Defender EICAR Detection](screenshots/03-defender-eicar-detection.png)

---

## Detection Scenario 4: Encoded PowerShell Process Monitoring

I enabled Windows process creation auditing and command-line logging to increase visibility into PowerShell execution.

I then executed a harmless Base64-encoded PowerShell command.

Windows generated Security Event ID `4688`, and Wazuh captured:

- `powershell.exe` process creation
- The `-EncodedCommand` argument
- The encoded command data
- Windows endpoint information

This scenario demonstrated how process creation auditing can provide visibility into PowerShell activity that may require investigation during a security incident.

![Encoded PowerShell Detection](screenshots/04-encoded-powershell-detection.png)

---

## Troubleshooting

A major part of this project involved troubleshooting communication between the Windows Wazuh agent and the Ubuntu Wazuh manager.

The Ubuntu virtual machine initially used the VirtualBox NAT address `10.0.2.15`. The Windows system could not properly communicate with the required Wazuh services through that interface.

To resolve the issue, I:

1. Added a VirtualBox host-only network adapter.
2. Established a separate `192.168.56.x` network between the systems.
3. Tested Wazuh connectivity on ports `1514` and `1515`.
4. Updated the Wazuh agent configuration to use the reachable manager address.
5. Verified successful agent enrollment and active communication.

I also configured Microsoft Defender Operational log collection and enabled Windows process creation command-line auditing for additional detection visibility.

## What I Learned

Through this project, I gained hands-on experience with:

- Deploying and configuring a Wazuh SIEM environment
- Connecting a Windows endpoint to a centralized Wazuh manager
- Collecting Windows Security and Microsoft Defender logs
- Investigating Windows Event IDs such as `4625`, `4688`, `1116`, and `1117`
- Generating and validating controlled security events
- Interpreting Wazuh alert severity and MITRE ATT&CK mappings
- Enabling Windows process creation auditing
- Troubleshooting Wazuh agent enrollment and connectivity
- Configuring VirtualBox NAT and host-only networking
- Searching and analyzing Wazuh JSON alert data from Linux

## Conclusion

This project gave me practical experience with endpoint monitoring, log collection, security event analysis, and SIEM troubleshooting.

Rather than only deploying Wazuh, I validated the environment by generating multiple types of Windows security activity and confirming that the resulting events could be collected and investigated through the SIEM.
