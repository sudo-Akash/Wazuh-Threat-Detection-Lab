# Phase 3: Detection Rule Engineering

This catalog documents 10 custom Sigma-style rules engineered to detect specific MITRE ATT&CK techniques across multiple tactics.

**1. Defense Evasion: Execution Policy Bypass**
* **MITRE ATT&CK:** T1059.001 (Command and Scripting Interpreter: PowerShell)
* **Rule Logic:** Detects `CommandLine|contains: '-ExecutionPolicy Bypass'`
* **False Positives:** Legitimate administrative software deployment.
* **Investigation Notes:** Check parent process. If spawned by Office applications, isolate immediately.

**2. Privilege Escalation: Suspicious Sudo Usage**
* **MITRE ATT&CK:** T1548.003 (Abuse Elevation Control Mechanism: Sudo and Sudo Caching)
* **Rule Logic:** Detects `a0: 'sudo'` by non-standard users in auditd.
* **False Positives:** Authorized developers.
* **Investigation Notes:** Verify if the user is in the sudoers file.

**3. Defense Evasion: Windows Event Log Cleared**
* **MITRE ATT&CK:** T1070.001 (Indicator Removal: Clear Windows Event Logs)
* **Rule Logic:** Detects `wevtutil cl` or Event ID 104.
* **False Positives:** Automated maintenance scripts.
* **Investigation Notes:** Highly suspicious if performed by a standard user account.

**4. Credential Access: LSASS Memory Dump**
* **MITRE ATT&CK:** T1003.001 (OS Credential Dumping: LSASS Memory)
* **Rule Logic:** Detects `procdump.exe` targeting `lsass.exe`.
* **False Positives:** Authorized penetration testing.
* **Investigation Notes:** Critical severity. Isolate host and force password resets.

**5. Credential Access: /etc/shadow Read Attempt**
* **MITRE ATT&CK:** T1003.008 (OS Credential Dumping: /etc/passwd and /etc/shadow)
* **Rule Logic:** Detects `cat`, `nano`, or `vi` targeting `/etc/shadow`.
* **False Positives:** System administrators.

**6. Discovery: Rapid Local Enumeration**
* **MITRE ATT&CK:** T1087 (Account Discovery)
* **Rule Logic:** Detects execution of `whoami`, `net user`, and `ipconfig` within a 1-minute window.
* **False Positives:** Logon scripts.

**7. Lateral Movement: Suspicious RDP Patterns**
* **MITRE ATT&CK:** T1021.001 (Remote Services: Remote Desktop Protocol)
* **Rule Logic:** Detects multiple failed RDP logins followed by a success (Event IDs 4625, 4624).
* **False Positives:** User forgetting their password.

**8. Lateral Movement: Suspicious SSH Usage**
* **MITRE ATT&CK:** T1021.004 (Remote Services: SSH)
* **Rule Logic:** Detects SSH connections originating from non-standard internal subnets or external IPs.

**9. Command & Control: Suspicious DNS Beacons**
* **MITRE ATT&CK:** T1071.004 (Application Layer Protocol: DNS)
* **Rule Logic:** Detects highly repetitive DNS queries to dynamic DNS providers.

**10. Persistence: Registry Run Key Modification**
* **MITRE ATT&CK:** T1547.001 (Boot or Logon Autostart Execution: Registry Run Keys)
* **Rule Logic:** Detects modifications to `HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run`.