# Insider-Threat-Investigation-Threat-Hunt-Report

- Subject: Employee under Performance Improvement Plan
- Device: win-ameer-project
- Tooling: Microsoft Defender for Endpoint (MDE), KQL, Device Timeline, Threat Hunting Dashboard
- Outcome: Confirmed Data Exfiltration

# Executive Summary

A threat hunt was initiated after management expressed concerns about potential malicious intent from an employee, John Doe, following behavioural issues and being placed on a Performance Improvement Plan (PIP).

Using Microsoft Defender for Endpoint (MDE), a full investigation was performed on his assigned corporate device (windows-target-1). The hunt confirmed that John Doe engaged in unauthorized access and exfiltration of internal employee datasets, including:

  - HR spreadsheets

  - Employee contact lists

  - Performance records

Exfiltration methods identified:

  - USB drive insertion

  - Creation of ZIP archive files containing sensitive data

  - Upload of ZIP files to Google Drive

This behaviour indicates a malicious insider threat incident, consistent with intent to remove proprietary or confidential information from the organization.

A full investigation timeline and evidence details are included below.

# Investigation Scope & Objectives
# Objectives

  - Determine whether John Doe accessed, copied, or attempted to exfiltrate internal employee data.

  - Identify any unauthorized devices or tools used during the activity.

  - Reconstruct a complete sequence of events leading to the exfiltration.

  - Provide technical evidence supporting conclusions.

  - Recommend security improvements and mitigations.

Data Sources Used

  - DeviceEvents

  - DeviceFileEvents

  - DeviceProcessEvents

  - DeviceNetworkEvents

  - DeviceLogonEvents

  - DeviceTimeline

  - Alerts & Indicators

  - Browser events

# Threat Hypothesis

A disgruntled employee may attempt to exfiltrate sensitive employee information by copying files to external storage, compressing them, and uploading them to cloud storage services.

# Detailed Threat Hunt & Findings

1) Check if John used USB Devices
   
<img width="1000" height="400" alt="USB Check" src="https://github.com/user-attachments/assets/c22d4fdc-df50-4003-aac8-65194cc5a3b2" />

2) Search for Large File Copies or Zip Creation

<img width="1000" height="413" alt="Zip File" src="https://github.com/user-attachments/assets/8f68a166-68f0-4304-b95f-a7996abefee8" />

3) Check for Access to Sensitive Folders

<img width="1000" height="400" alt="Sensitive" src="https://github.com/user-attachments/assets/a6b4a960-ff97-42fe-a62e-164ac1519692" />

4) Cloud Upload Patterns (Browser)

<img width="1000" height="400" alt="cloud" src="https://github.com/user-attachments/assets/50ffd0b9-b572-4d1b-9602-b7ae3c1cdad2" />

5) Check for File Renaming (Common in data theft)

<img width="1000" height="400" alt="FileRename" src="https://github.com/user-attachments/assets/8fee623f-55be-4ea4-9e01-3f07c7dcce93" />

6) Suspicious PowerShell or Cmd Commands

<img width="1003" height="400" alt="powershell" src="https://github.com/user-attachments/assets/a3148cd8-b4e4-466f-911a-9d2c50e2c589" />

7) Logons – Failed & Successful

<img width="1015" height="458" alt="Logon" src="https://github.com/user-attachments/assets/70ba9bff-6c9d-4ff3-a9ae-673e96b08561" />

8) Off-hours activity

<img width="1000" height="434" alt="Screen Shot 2025-11-20 at 9 11 31 am" src="https://github.com/user-attachments/assets/3014da70-1a81-414d-937e-ad4a5e4500e7" />


# Incident Conclusion

The threat hunt confirmed malicious insider activity.

Ameer intentionally:

- Accessed employee data without authorization

- Copied data to a USB device

- Created a ZIP archive containing sensitive information

- Uploaded the ZIP archive to Google Drive

- Removed the USB device immediately after

This behaviour is high risk and meets the criteria for:

  - Data Exfiltration
  - Policy Violation
  - Insider Threat Incident

# Recommendations
Immediate Actions

  - Disable Ameer’s access

  - Suspend account pending HR & legal review

  - Revoke all device and resource permissions

  - Collect device for forensic imaging

  - Request Google Workspace legal hold (if possible)

Technical Hardening

  - Block personal cloud storage domains

  - Enforce DLP policies for copying HR data

  - Disable unapproved USB devices

  - Implement insider threat monitoring rules

  - Enable PowerShell Constrained Language Mode

Detection Rules to Implement

  - Alert when ZIP files are created on HR devices

  - Alert on USB access outside business hours

  - Alert on large outbound uploads to cloud storage

  - Alert on access to HR folders by non-HR employees

# Lessons Learned

Insider threats remain one of the most difficult attack paths because users already have legitimate access.

Behavioural context is key — the PIP and conflict history made John higher risk.

Monitoring of cloud uploads and USB use is essential in modern SOC operations.

