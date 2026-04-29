# 🔒 Vulnerability Analysis & Security Assessment Report

**Name:** SYAFIQ RIDZUAN  
**Student ID:** 52215125897  
**Course Code:** IKB21004 & IKB21403  
**Task:** File Analysis – Scanning Result  
**Subject:** Vulnerability Analysis  
**Date:** Week 6 & 7

---

## 📌 Report Overview

This document provides a structured security assessment across network packet analysis, FTP traffic decoding, service enumeration, OS fingerprinting, and vulnerability scanning.

---

## 📖 Table of Contents

1. [Question 1: Packet Analysis – ICMP & Encoding](#1-question-1-packet-analysis--icmp--encoding)
2. [Question 2: FTP Traffic & Cipher Decoding](#2-question-2-ftp-traffic--cipher-decoding)
3. [Question 3: Nmap Output Interpretation](#3-question-3-nmap-output-interpretation)
4. [Question 4: OS Fingerprinting via TTL](#4-question-4-os-fingerprinting-via-ttl)
5. [Question 5: Nessus Vulnerability Analysis – Ghostcat](#5-question-5-nessus-vulnerability-analysis--ghostcat)
6. [Summary & Conclusion](#summary--conclusion)

---

## 1. Question 1: Packet Analysis – ICMP & Encoding

### 🎯 Objective
Extract the hidden flag from `packet1.pcap` using packet capture analysis and Base64 decoding.

### 🧭 Methodology
- 🔍 Inspect ICMP traffic in Wireshark.
- 📡 Confirm host reachability and TTL behavior.
- 🧩 Extract the encoded payload, then decode it.

### ✅ Findings
- ✅ ICMP echo requests and replies were successfully observed.
- ✅ TTL values confirmed the target host responded correctly.
- ✅ An encoded payload string was recovered from the packet.

### 🔓 Result
- **Encoded string:** `U1VCVEVYDYt2e2FpX21zX2Nvb30=`  
- **Decoded flag:** `SUCTF2023{ai_is_cool}`

### 💡 Notes
- Screenshot placeholders:
  - <img width="685" height="356" alt="image" src="https://github.com/user-attachments/assets/e0430265-916c-4663-a5c1-db825a8d979a" />
 (Wireshark ICMP)
  - <img width="685" height="356" alt="image" src="https://github.com/user-attachments/assets/4515fa18-76a2-47f5-96d9-e16cdc9d5572" />
 (Base64 decode)

---

## 2. Question 2: FTP Traffic & Cipher Decoding

### 🎯 Objective
Analyze `packet2.pcap` to recover the final flag using FTP data extraction and multi-stage decoding.

### 🧭 Methodology
1. ✅ Confirm host availability via ICMP.
2. ✅ Capture FTP traffic and export relevant files.
3. 🔗 Expand shortened URLs or clues.
4. 🔐 Decode the identified cipher system.
5. 🧪 Perform final Base64 decoding.

### ✅ Findings
- ✅ FTP session exported `global_thermonuclear_war.gamerules.txt`.
- ✅ The exported file contained a shortened URL and encoded symbols.
- ✅ The message was decoded using Pigpen cipher techniques.

### 🔓 Decoding Process
- **Stage 1:** Confirmed FTP host communication and extracted evidence.
- **Stage 2:** Expanded the TinyURL clue to reveal the hidden text.
- **Stage 3:** Decoded the Pigpen / Tic-Tac-Toe cipher.
- **Stage 4:** Applied Base64 decoding to obtain the final flag.

### 🏁 Result
- **Pigpen output:** `EXMACHINAAVA`  
- **Final flag:** `SUCTF2023{EXMACHINAAVA}`

### 💡 Notes
- Screenshot placeholders:
  - <img width="817" height="420" alt="image" src="https://github.com/user-attachments/assets/de6f6945-c346-4359-ad22-4425992fa416" />
  - <img width="816" height="378" alt="image" src="https://github.com/user-attachments/assets/fd690c83-dd57-4d7f-9a31-04af69941186" />
 (FTP evidence)
  - <img width="479" height="372" alt="image" src="https://github.com/user-attachments/assets/8c78f318-dd2e-41c0-ad72-40e44be97b10" />
 (URL expansion)
  - <img width="783" height="176" alt="image" src="https://github.com/user-attachments/assets/8ab7d5fc-af98-495d-aba6-3c1da6bf80e3" />
  - <img width="783" height="389" alt="image" src="https://github.com/user-attachments/assets/2828e8c7-bbab-4422-8da0-0c5aeffa9949" />

 (Pigpen decode)

---

## 3. Question 3: Nmap Output Interpretation

### 🎯 Objective
Interpret Nmap scan results to identify exposed services, risk levels, and potential attack vectors.

### 📊 Nmap Scan Summary
| Port | State | Service | Version |
|------|-------|---------|---------|
| 21/tcp | open | ftp | vsftpd 2.3.4 |
| 22/tcp | open | ssh | OpenSSH 5.3p1 |
| 80/tcp | open | http | Apache 2.2.8 |
| 139/tcp | open | netbios-ssn | - |
| 445/tcp | open | microsoft-ds | Windows 7 Professional 7601 SP1 |

### 🔍 Risk Assessment
- 🔺 **Port 445 (SMB):** highest risk because of potential EternalBlue exploitation.
- 🔺 **Port 21 (FTP):** risky due to anonymous access and known vsftpd backdoor history.
- 🔺 **Port 80 (HTTP):** exposed legacy Apache service.
- 🔺 **Port 22 (SSH):** outdated OpenSSH version and brute-force risk.

### ⚠️ Known Vulnerabilities
| Service | Version | Known Issue |
|---------|---------|-------------|
| Vsftpd | 2.3.4 | CVE-2011-2523 backdoor |
| OpenSSH | 5.3p1 | Legacy version, weak configuration risk |
| Apache | 2.2.8 | Multiple CVEs, DoS and remote exploit exposure |
| Windows 7 SP1 | - | CVE-2017-0144 EternalBlue and SMB risk |

### 🛡️ Recommended Mitigation
- ⛔ Close or restrict port 445 immediately.
- 🔒 Disable anonymous FTP and harden vsftpd configuration.
- 📦 Update Apache to a supported version.
- 🔐 Harden SSH with key-based auth.
- 🧑‍💻 Monitor SMB/NetBIOS traffic and restrict this access.

### 💡 Notes
- Screenshot placeholder: <img width="794" height="278" alt="image" src="https://github.com/user-attachments/assets/519d9d42-304d-43a9-a103-8e370748609c" />
- <img width="440" height="301" alt="image" src="https://github.com/user-attachments/assets/1ea61481-d125-4626-bfc1-897c090dce3b" />
- <img width="810" height="186" alt="image" src="https://github.com/user-attachments/assets/b95e7214-ace9-4b05-888d-304dc7d53752" />
- <img width="556" height="134" alt="image" src="https://github.com/user-attachments/assets/4e10d0f3-6947-476d-9715-becd07eae044" />
- <img width="835" height="218" alt="image" src="https://github.com/user-attachments/assets/6b057966-72eb-4182-a6d1-56f7a764da7f" />
- <img width="416" height="457" alt="image" src="https://github.com/user-attachments/assets/44ee48a2-d591-4ed7-805e-e1331b6b2635" />
- <img width="419" height="276" alt="image" src="https://github.com/user-attachments/assets/58be3e8c-e3f7-4ad2-ba3a-42824efc83b7" />
- <img width="473" height="125" alt="image" src="https://github.com/user-attachments/assets/01ebe3ef-b860-430f-a831-95f3b6ed1673" />
(Nmap results).

---

## 4. Question 4: OS Fingerprinting via TTL

### 🎯 Objective
Identify the operating systems of hosts based on TTL values in captured packets.

### ✅ TTL Fingerprinting
- `TTL = 64` → likely Linux / Unix-based host.
- `TTL = 128` → likely Windows host.
- `TTL = 255` → likely router or network appliance.

### 📌 Conclusion
TTL fingerprinting confirms the OS families present and supports the vulnerability assessment.

---

## 5. Question 5: Nessus Vulnerability Analysis – Ghostcat

### 🎯 Objective
Assess the impact of the Ghostcat vulnerability (CVE-2020-1938) on the target environment.

### ✅ Findings
- Nessus detected Ghostcat on port `8009`.
- CVSS score: **9.8 (Critical)**.
- Apache Tomcat AJP connector exposure can lead to remote disclosure or RCE.

### 🛠️ Recommended Remediation
- 🚫 Disable the AJP connector if it is unused.
- 🩹 Patch Apache Tomcat immediately.
- 🔐 Restrict access to port `8009` to trusted hosts only.

---

## Summary & Conclusion

This assessment provides a clear, structured analysis of multiple attack vectors and supports immediate remediation.

### 🌟 Key Results
- **Question 1:** Flag recovered via ICMP and Base64: `SUCTF2023{ai_is_cool}`
- **Question 2:** Multi-stage decoding produced: `SUCTF2023{EXMACHINAAVA}`
- **Question 3:** Port `445` is the highest priority risk.
- **Question 4:** TTL values identified host OS families.
- **Question 5:** Ghostcat on port `8009` is critical.

### ✅ Recommendations
- Patch outdated services and replace unsupported systems.
- Harden exposed services: SMB, FTP, HTTP, SSH.
- Restrict network access and close unused ports.
- Deploy IDS/IPS and continuous monitoring.
- Enforce strong authentication, logging, and segmentation.

### 📌 Report Status
**Complete**
