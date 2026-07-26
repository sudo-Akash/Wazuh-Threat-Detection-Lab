# Phase 4: Attack Simulation Report

## Attack Chain Overview
A full kill-chain was simulated across the lab environment to validate detection coverage.

### Step 1: Initial Access & Execution
* **Action:** User executes a simulated malicious payload.
* **Payload:** Spawns PowerShell with `-ExecutionPolicy Bypass`.
* **Detection:** Fired (Custom Rule ID: 100002).
*[Insert Screenshot of Alert 100002 Firing Here]*

### Step 2: Persistence
* **Action:** Payload writes a reverse shell script to the Registry Run keys.
* **Detection:** Fired (Sysmon Event ID 12 - Registry Event).

### Step 3: Discovery & Enumeration
* **Action:** Attacker runs `whoami /priv` and `net user`.
* **Detection:** Fired (Rapid Enumeration Rule).

### Step 4: Credential Dumping
* **Action:** Attacker executes `procdump.exe -ma lsass.exe lsass.dmp`.
* **Detection:** Fired (LSASS Access Rule).
*[Insert Screenshot of LSASS Alert Firing Here]*

### Step 5: Lateral Movement
* **Action:** Attacker uses stolen credentials to RDP into a secondary workstation.
* **Detection:** Fired (Anomalous RDP Login Rule).

## SOC Analyst Timeline
* **02:50:** Initial alert for PowerShell execution on `Student-PC`.
* **02:52:** Multiple discovery commands logged.
* **02:53:** High severity alert triggered for LSASS dumping. Host identified as compromised.