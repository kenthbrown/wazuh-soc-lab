# Home SOC Lab Using Wazuh SIEM + Windows Endpoint Monitoring

## Overview
This project demonstrates a fully functional Security Operations Center (SOC) environment built using **Wazuh SIEM**, **Ubuntu Server**, and a **Windows 11 endpoint**. The lab is designed to simulate real-world attacker techniques, generate security events, and analyze them using Wazuh’s MITRE ATT&CK–mapped detections.

This lab provides hands-on experience with SIEM configuration, endpoint monitoring, threat detection, and incident response—skills relevant to SOC Analyst and Cybersecurity Analyst roles.

---

## 🏗 Lab Architecture

### **Components**
- **Ubuntu Server 22.04**  
  - Wazuh Manager  
  - Wazuh Indexer  
  - Wazuh Dashboard  

- **Windows 11 Endpoint (win11-lab)**  
  - Wazuh Agent installed  
  - Log forwarding enabled  
  - Simulated attack events generated  

- **VirtualBox**  
  - NAT + Host-Only networking  
  - Isolated SOC lab environment  

---

## ⚙️ Wazuh Configuration

### ✔ Wazuh Manager  
- Processes logs from Windows endpoints  
- Correlates events with MITRE ATT&CK  
- Generates alerts and severity levels  

### ✔ Wazuh Agent (Windows 11)
Configured to monitor:
- Authentication events  
- PowerShell activity  
- Windows Defender alerts  
- File Integrity Monitoring (FIM)  
- System processes and services  

### ✔ Wazuh Dashboard
Used for:
- Real-time alert monitoring  
- MITRE ATT&CK visualization  
- Threat investigation  
- Event categorization  

---

## 🔥 Simulated Attack Scenarios

### **1. Brute Force Authentication Attacks**
Performed multiple failed logons on the Windows VM.

**Detected:**
- Authentication failures  
- MITRE ATT&CK: **T1078 – Valid Accounts**  
- Excessive failed login attempts  

---

### **2. Suspicious PowerShell Activity**

Commands executed:
```powershell
powershell -nop -w hidden
powershell -ExecutionPolicy Bypass -Command "Write-Host 'test'"
