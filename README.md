# akira-threat-intel-briefing
Threat intelligence briefing on Akira ransomware for a healthcare MSSP client, with Splunk detections (ECA Cohort 2 Capstone)
# Akira Ransomware: Threat Intelligence Briefing

Capstone project for Ellington Cyber Academy (Cohort 2), Cyber Defense Analyst track.
A threat briefing for a fictional healthcare MSSP client (IronVale Security / Ellington Health Systems).

## What's inside
- **Briefing deck** (PDF and PPTX): adversary profile, 4 MITRE ATT&CK techniques, client impact, risk rating, and 3 prioritized recommendations
- **Splunk detections** (`/detections`): credential dumping (T1003) and shadow copy deletion (T1490), each with true positives, false positives and triage steps

## Key techniques covered
| Move | ATT&CK technique |
|---|---|
| Initial access via VPN | T1133 External Remote Services |
| Credential theft | T1003 OS Credential Dumping |
| Data theft | T1567.002 Exfiltration to Cloud Storage |
| Destroy recovery and encrypt | T1490 Inhibit System Recovery / T1486 |

## Tools and sources
Splunk SPL, MITRE ATT&CK, CISA/FBI/HHS Advisory AA24-109A, HHS HC3, and vendor threat research. Public sources only.

**Author:** Kewan Green Jr.
