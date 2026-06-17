# SOC Home Lab SIEM Project

## Overview
This project demonstrates a home SIEM lab built using Splunk Enterprise, Windows 10 VM, Sysmon, and Splunk Universal Forwarder.

## Architecture
- Host machine running Splunk Enterprise
- Windows 10 VM generating logs
- Sysmon for endpoint telemetry
- Splunk Universal Forwarder for log shipping

## Use Cases
### 1. Network Reconnaissance Detection
Detected Nmap scanning activity using firewall telemetry.

### 2. PowerShell Monitoring
Monitored PowerShell executions for suspicious command usage.

### 3. File Creation Monitoring
Detected Sysmon Event ID 11 file creation activity.

### 4. Failed Authentication Monitoring
Detected Windows Event ID 4625 brute-force behavior.

## Tools Used
- Splunk Enterprise
- Splunk Universal Forwarder
- Sysmon
- VirtualBox
- Windows Event Viewer
- Nmap

## Screenshots
(Add screenshots here)

## Report
Full project report available in PDF.