# Phase 5: Detection Runbooks

## Playbook 1: Suspicious PowerShell Bypass
**Trigger:** Detection of `-ExecutionPolicy Bypass` (Rule 100002).
1. **Triage:** Check the parent process. Was it spawned by a user application (Word/Excel) or an admin tool?
2. **Investigate:** Review the `commandLine` field in the Wazuh dashboard to see the exact script executed.
3. **Escalate:** If the script is obfuscated (Base64) or establishes unexpected network connections, isolate the host and escalate to Tier 2.

## Playbook 2: LSASS Credential Dumping
**Trigger:** Procdump or Mimikatz accessing `lsass.exe` memory space.
1. **Triage:** This is a Critical alert. Validate if an authorized vulnerability scanner is running. If not, assume breach.
2. **Investigate:** Identify the user account that ran the tool. Assume those credentials are compromised.
3. **Escalate:** Initiate an enterprise password reset for the compromised account. Isolate the endpoint from the network immediately.

## Playbook 3: Rapid Account Enumeration
**Trigger:** Multiple enumeration commands (`whoami`, `net user`) executed in a short timeframe.
1. **Triage:** Check if the commands were executed via an automated, legitimate logon script.
2. **Investigate:** Look at the preceding logs. How did the user get access? (RDP, SSH, Malware execution).
3. **Escalate:** If unauthorized, suspend the user account and review lateral movement logs to determine if the attacker accessed other hosts.