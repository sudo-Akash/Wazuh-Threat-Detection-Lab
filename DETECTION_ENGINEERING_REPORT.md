# Phase 6: Detection Engineering Report

## Approach & Design Philosophy
The detection engineering strategy for this lab focused on **behavioral-based detections** rather than relying on static Indicators of Compromise (IoCs). By mapping rules to the MITRE ATT&CK framework, the SIEM is configured to alert on the underlying techniques (e.g., memory dumping, registry modification) rather than specific malware hashes. This ensures longevity and resilience against polymorphic threats that frequently change their signatures.

## Detection Gaps Identified
During the attack simulation, certain gaps were noted:
* **Encrypted C2 Traffic:** Standard Sysmon logging could identify the IP connection and port, but could not inspect the payload of HTTPS-based beaconing.
* **Fileless Malware:** In-memory execution required tuning Sysmon Event ID 10 (Process Access) to accurately detect malicious injection without creating excessive noise from legitimate OS processes.

## False Positive Tuning Notes
To maintain a high-fidelity alerting environment and reduce alert fatigue, several rules required tuning:
* The **Suspicious PowerShell** rule was tuned to exclude specific `SYSTEM` level scripts executed by standard Windows update services.
* The **Rapid Enumeration** rule required a time-window adjustment to capture manual attacker keystrokes effectively while filtering out authorized IT management scripts.