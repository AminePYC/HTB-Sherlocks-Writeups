<div align="center">

# HTB Sherlocks Writeups
### HackTheBox — Blue Team Forensics Challenges

![HackTheBox](https://img.shields.io/badge/Platform-HackTheBox-9FEF00?style=flat-square&logo=hackthebox&logoColor=black)
![Focus](https://img.shields.io/badge/Focus-Blue_Team-0066CC?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)
![Sherlocks](https://img.shields.io/badge/Sherlocks_Solved-0-9FEF00?style=flat-square)

</div>

---

> ⚠️ **Policy Notice**
> Writeups are published only for Sherlocks explicitly 
> marked as available for public documentation, 
> in compliance with HackTheBox's writeup policy.

---

## What Are Sherlocks?

HTB Sherlocks are blue-team defensive forensics 
challenges that simulate real incident investigation 
scenarios. Each challenge provides artifacts — 
log files, memory dumps, packet captures, or disk 
images — and asks specific investigative questions.

They directly mirror the daily work of:
- SOC Analysts
- DFIR Investigators  
- Threat Intelligence Analysts
- Malware Analysts

This is why they're the core of my HTB practice — 
not machines.

---

## Writeup Index

| # | Sherlock | Difficulty | Category | Date | Link |
|---|---|---|---|---|---|
| — | *Coming soon* | — | — | — | — |

*Table updates as Sherlocks are completed and published.*

---

## Categories Covered

| Category | Description | Sherlocks |
|---|---|---|
| 🪵 Log Analysis | Windows/Linux event logs, application logs | 0 |
| 🌐 Network Forensics | PCAP analysis, traffic investigation | 0 |
| 🧠 Memory Forensics | RAM dumps, process analysis, Volatility | 0 |
| 🦠 Malware Analysis | Artifact investigation, behavioral traces | 0 |
| 🕵️ Threat Intelligence | IOC correlation, actor attribution | 0 |
| 💾 Disk Forensics | File system investigation, timeline analysis | 0 |

---

## Methodology

Every Sherlock writeup follows this exact structure:

```
1. Scenario Understanding
   → Read carefully before touching any tool
   → Form initial hypothesis

2. Artifact Triage  
   → Inventory what's provided
   → Identify file types and relevant sources

3. Structured Investigation
   → Follow hypothesis, document every step
   → Note dead ends — they matter too

4. Timeline Reconstruction
   → Build chronological event sequence
   → Correlate across multiple log sources

5. Question Answers
   → Evidence-backed answers to each question

6. MITRE ATT&CK Mapping
   → Map attacker techniques to the framework

7. Detection Opportunities
   → How would a production SOC catch this?
   → What alerts would fire? What wouldn't?
```

The **Detection Opportunities** section exists in 
every writeup. It's the section that separates 
someone doing challenges for fun from someone 
building toward a SOC career.

---

## Tools Reference

| Tool | Purpose | Used In |
|---|---|---|
| **Wireshark** | PCAP analysis, protocol inspection | Network Forensics |
| **Volatility 3** | Memory forensics, process extraction | Memory Forensics |
| **Elastic/Kibana** | Log aggregation, KQL queries | Log Analysis |
| **Splunk** | SIEM queries, log correlation | Log Analysis |
| **Autopsy** | Disk forensics, file recovery | Disk Forensics |
| **Eric Zimmerman Tools** | Windows artifact parsing | Log/Disk Forensics |
| **CyberChef** | Decoding, data transformation | All categories |
| **strings / FLOSS** | String extraction from binaries | Malware Analysis |
| **VirusTotal** | IOC enrichment, hash lookup | Threat Intel |
| **MalwareBazaar** | Sample context and family info | Malware Analysis |
| **MISP** | IOC correlation and sharing | Threat Intel |

---

## MITRE ATT&CK Coverage

Techniques identified across all completed Sherlocks, 
linked to the relevant writeup for context.

| Tactic | Technique | ID | Sherlock |
|---|---|---|---|
| *Populates as Sherlocks are completed* | — | — | — |

---

## Stats

![Solved](https://img.shields.io/badge/Total_Solved-0-9FEF00?style=flat-square)
![Easy](https://img.shields.io/badge/Easy-0-green?style=flat-square)
![Medium](https://img.shields.io/badge/Medium-0-yellow?style=flat-square)
![Hard](https://img.shields.io/badge/Hard-0-red?style=flat-square)

---

## Repository Structure

```
htb-sherlocks-writeups/
├── README.md
├── log-analysis/
│   └── [sherlock-name]/
│       ├── writeup.md
│       ├── artifacts/        ← only if redistributable
│       └── screenshots/
├── network-forensics/
│   └── [sherlock-name]/
├── memory-forensics/
│   └── [sherlock-name]/
├── malware-analysis/
│   └── [sherlock-name]/
├── threat-intelligence/
│   └── [sherlock-name]/
└── disk-forensics/
    └── [sherlock-name]/
```

---

## Individual Writeup Template

Each writeup follows this markdown structure:

```markdown
# [Sherlock Name]

**Difficulty**: Easy / Medium / Hard
**Category**: Log Analysis / Network Forensics / etc.
**Date**: YYYY-MM-DD

## Scenario
[Challenge description]

## Artifacts Provided
- file.evtx — Windows Security Event Log
- capture.pcap — Network traffic

## Investigation

### Initial Triage
### Deep Analysis
### Timeline

## Questions and Answers
**Q1**: [Question]
**A**: [Answer + evidence]

## IOCs
| Type | Value | Context |
|---|---|---|

## MITRE ATT&CK Mapping
| Tactic | Technique | ID |
|---|---|---|

## Detection Opportunities
| Stage | Log Source | Alert Trigger |
|---|---|---|

## Lessons Learned
## Tools Used
## References
```

---

<div align="center">

*Blue team work is about asking the right questions 
before touching any tool.*

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://[your-portfolio-url])
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/[your-handle])

</div>
