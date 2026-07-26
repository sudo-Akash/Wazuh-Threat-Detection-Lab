# Phase 1: Lab Setup & Architecture

## 1. Network Topology
The lab is configured on an isolated virtual network to simulate a secure enterprise environment.
* **Subnet:** `10.0.2.0/24` (NAT Network)
* **Log Routing:** All endpoints forward telemetry directly to the SIEM via port 1514 (Wazuh Agent).

## 2. Virtual Machine Inventory
| Role | OS | IP Address | Software Installed |
| :--- | :--- | :--- | :--- |
| **SIEM Server** | Ubuntu Linux 22.04 | `10.0.2.15` | Wazuh Indexer, Manager, Dashboard |
| **Windows Endpoint** | Windows 10/11 | `10.0.2.20` | Sysmon (SwiftOnSecurity config), Wazuh Agent |
| **Linux Endpoint** | Ubuntu Linux 22.04 | `10.0.2.21` | auditd, Wazuh Agent |
| **Firewall (Optional)** | pfSense | `10.0.2.1` | Syslog forwarding |

## 3. Network Diagram
graph TD
    subgraph "Local Virtual Network (10.0.2.0/24)"
        WIN[Windows Endpoint<br>IP: 10.0.2.20<br>Sysmon & Wazuh Agent]
        LINUX[Ubuntu Endpoint<br>IP: 10.0.2.21<br>auditd & Wazuh Agent]
        FW[pfSense Firewall<br>IP: 10.0.2.1<br>Optional]
        
        SIEM((Wazuh SIEM Server<br>IP: 10.0.2.15))

        WIN -- Forwards Logs (Port 1514) --> SIEM
        LINUX -- Forwards Logs (Port 1514) --> SIEM
        FW -. Syslog .-> SIEM
    end