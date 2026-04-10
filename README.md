# 🦆 DuckyStrike

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows_10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Platform">
  <img src="https://img.shields.io/badge/PowerShell-5.1%2B-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/MITRE-16%2B_Techniques-FF6B6B?style=for-the-badge&logo=securityscorecard&logoColor=white" alt="MITRE ATT&CK">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge&logo=open-source-initiative&logoColor=white" alt="License">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome">
  <img src="https://img.shields.io/github/stars/yourusername/DuckyStrike?style=flat-square" alt="Stars">
  <img src="https://img.shields.io/github/forks/yourusername/DuckyStrike?style=flat-square" alt="Forks">
</p>

<p align="center">
  <i>A complete USB Rubber Ducky attack framework demonstrating 16+ MITRE ATT&CK techniques across the full kill chain — from initial access and defense evasion to credential harvesting, persistence, and data exfiltration. Built for red team training, blue team detection engineering, and security education.</i>
</p>

---

## ⚠️ Legal Disclaimer

<p align="center">
  <b>🚨 EDUCATIONAL AND AUTHORIZED USE ONLY 🚨</b>
</p>

This project is intended **exclusively** for:

- ✅ Authorized penetration testing with written consent
- ✅ Red team exercises in controlled environments
- ✅ Security education and academic research
- ✅ Blue team detection engineering training
- ✅ Personal testing on your own systems

**Do NOT use this software on any system you do not own or have explicit written permission to test.** Unauthorized access to computer systems is illegal and may result in criminal prosecution. The author assumes no responsibility for misuse of this code.

---

## 📖 Table of Contents

- [Overview](#-overview)
- [MITRE ATT&CK Mapping](#-mitre-attck-mapping)
- [Attack Architecture](#-attack-architecture)
- [Features](#-features)
- [Installation](#-installation)
- [Usage Guide](#-usage-guide)
  - [1. Lab Setup](#1-lab-setup)
  - [2. Configure the Payload](#2-configure-the-payload)
  - [3. Start C2 Listeners](#3-start-c2-listeners)
  - [4. Deploy the Payload](#4-deploy-the-payload)
  - [5. Process Exfiltrated Data](#5-process-exfiltrated-data)
- [Project Structure](#-project-structure)
- [Detection & Defense](#-detection--defense)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [Acknowledgments](#-acknowledgments)
- [License](#-license)

---

## 📋 Overview

DuckyStrike is a modular, open-source framework that simulates a real-world BadUSB attack using USB Rubber Ducky devices (or compatible HID emulators like Flipper Zero). It demonstrates how a seemingly innocent USB device can compromise a fully-patched Windows 10/11 system in seconds.

### 🎯 Why This Project Exists

| For Red Teams | For Blue Teams | For Students |
|---------------|----------------|--------------|
| Practice attack techniques in a controlled lab | Understand attacker methodologies | Learn Windows internals and security |
| Test detection capabilities against real tactics | Develop detection rules and SIEM queries | Understand MITRE ATT&CK framework |
| Demonstrate risk to stakeholders | Improve incident response playbooks | Build practical security portfolio |

---

## 🗺️ MITRE ATT&CK Mapping

DuckyStrike covers **16+ MITRE ATT&CK techniques** across the complete attack lifecycle:

<table align="center">
  <thead>
    <tr>
      <th>Tactic</th>
      <th>ID</th>
      <th>Technique</th>
      <th>Implementation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1"><b>Initial Access</b></td>
      <td>T1091</td>
      <td>Replication Through Removable Media</td>
      <td>USB HID emulation via DuckyScript</td>
    </tr>
    <tr>
      <td rowspan="1"><b>Execution</b></td>
      <td>T1059.001</td>
      <td>Command and Scripting Interpreter: PowerShell</td>
      <td>PowerShell payload execution</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Defense Evasion</b></td>
      <td>T1562.001</td>
      <td>Impair Defenses: Disable or Modify Tools</td>
      <td>Windows Defender & Firewall disablement</td>
    </tr>
    <tr>
      <td>T1562.004</td>
      <td>Impair Defenses: Disable System Firewall</td>
      <td>Set-NetFirewallProfile -Enabled False</td>
    </tr>
    <tr>
      <td rowspan="3"><b>Discovery</b></td>
      <td>T1082</td>
      <td>System Information Discovery</td>
      <td>Hostname, OS, architecture enumeration</td>
    </tr>
    <tr>
      <td>T1016</td>
      <td>System Network Configuration Discovery</td>
      <td>IP addresses, gateway enumeration</td>
    </tr>
    <tr>
      <td>T1087.001</td>
      <td>Account Discovery: Local Account</td>
      <td>Get-LocalUser enumeration</td>
    </tr>
    <tr>
      <td rowspan="3"><b>Credential Access</b></td>
      <td>T1555</td>
      <td>Credentials from Password Stores</td>
      <td>Wi-Fi password extraction</td>
    </tr>
    <tr>
      <td>T1555.003</td>
      <td>Credentials from Web Browsers</td>
      <td>Chrome/Edge credential DB extraction</td>
    </tr>
    <tr>
      <td>T1003.002</td>
      <td>OS Credential Dumping: SAM</td>
      <td>SAM & SYSTEM registry hive dumping</td>
    </tr>
    <tr>
      <td rowspan="1"><b>Privilege Escalation</b></td>
      <td>T1548.002</td>
      <td>Abuse Elevation Control: Bypass UAC</td>
      <td>fodhelper.exe UAC bypass</td>
    </tr>
    <tr>
      <td rowspan="2"><b>Persistence</b></td>
      <td>T1547.001</td>
      <td>Boot/Logon Autostart: Registry Run Keys</td>
      <td>HKCU\Run\WindowsSecurityUpdate</td>
    </tr>
    <tr>
      <td>T1053.005</td>
      <td>Scheduled Task/Job: Scheduled Task</td>
      <td>30-minute recurring task</td>
    </tr>
    <tr>
      <td rowspan="1"><b>Command & Control</b></td>
      <td>T1041</td>
      <td>Exfiltration Over C2 Channel</td>
      <td>HTTP POST to attacker server</td>
    </tr>
    <tr>
      <td rowspan="3"><b>Defense Evasion</b></td>
      <td>T1070.001</td>
      <td>Indicator Removal: Clear Windows Event Logs</td>
      <td>wevtutil cl Security/System/PowerShell</td>
    </tr>
    <tr>
      <td>T1070.003</td>
      <td>Indicator Removal: Clear Command History</td>
      <td>PSReadLine history deletion</td>
    </tr>
    <tr>
      <td>T1070.004</td>
      <td>Indicator Removal: File Deletion</td>
      <td>Loot file and temp DB cleanup</td>
    </tr>
  </tbody>
</table>

---

## 🏗️ Attack Architecture

<p align="center">
  <img src="https://via.placeholder.com/800x400/1a1a2e/ffffff?text=DuckyStrike+Attack+Architecture+Diagram" alt="Architecture Diagram" width="800">
</p>
