#  CompTIA Security+ (SY0-701) Complete Study Guide

**Beginner-Friendly & Exam-Focused**

> **Goal:** To help you *understand*, *retain*, and *apply* core cybersecurity concepts so you can pass the Security+ exam with confidence.

---

##  Exam Overview

| **Objective**              | **Details**                                                                                                                                                                   |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Certification**          | CompTIA Security+ (SY0-701)                                                                                                                                                   |
| **Exam Type**              | Multiple Choice & Performance-Based                                                                                                                                           |
| **Duration**               | 90 minutes                                                                                                                                                                    |
| **Number of Questions**    | ~90                                                                                                                                                                           |
| **Passing Score**          | 750 / 900                                                                                                                                                                     |
| **Recommended Experience** | Basic IT knowledge or Network+                                                                                                                                                |
| **Domains Covered**        | 1. General Security Concepts<br>2. Threats, Vulnerabilities & Mitigations<br>3. Security Architecture<br>4. Security Operations<br>5. Security Program Management & Oversight |

---

#  DOMAIN 1: General Security Concepts

###  CIA Triad

| Concept             | Definition                            | Example                     |
| ------------------- | ------------------------------------- | --------------------------- |
| **Confidentiality** | Only authorized users can access data | Encryption, Access Controls |
| **Integrity**       | Data is accurate and unaltered        | Hashing, Digital Signatures |
| **Availability**    | Systems/data accessible when needed   | Redundancy, Backups         |

---

###  Types of Security Controls

| Type               | Description                        | Example                     |
| ------------------ | ---------------------------------- | --------------------------- |
| **Administrative** | Policies and procedures            | Security policies, training |
| **Technical**      | Software/hardware-based protection | Firewalls, Encryption       |
| **Physical**       | Physical measures                  | Locks, Guards, Cameras      |

#### Control Categories

* **Preventive** – Stop attacks before they occur (Firewalls, MFA)
* **Detective** – Identify ongoing attacks (IDS, SIEM)
* **Corrective** – Restore after attack (Backups, Patching)
* **Deterrent** – Dissuade attackers (Warning banners)
* **Compensating** – Substitute for a missing control (Extra MFA layer)

---

###  Core Security Principles

* **Least Privilege** – Only grant necessary access.
* **Defense in Depth** – Multiple overlapping security layers.
* **Zero Trust** – Always verify access; never assume trust.
* **Change Management** – Control system modifications securely.
* **Separation of Duties** – Split responsibilities among users.
* **Incident Response Preparedness** – Plan and test responses.

---

#  DOMAIN 2: Threats, Vulnerabilities, & Mitigations

###  Threat Actors

| Type                   | Motivation           | Example                     |
| ---------------------- | -------------------- | --------------------------- |
| **Script Kiddies**     | Fun, challenge       | Website defacement          |
| **Hacktivists**        | Political causes     | Data leaks                  |
| **Organized Crime**    | Profit               | Ransomware                  |
| **Nation-State (APT)** | Espionage            | Advanced persistent threats |
| **Insider Threats**    | Malice or negligence | Data theft                  |
| **Competitors**        | Advantage            | Corporate espionage         |

---

###  Common Attack Vectors

* **Phishing/Spear Phishing/Whaling**
* **Malware (Ransomware, Spyware, Trojans)**
* **Social Engineering (Tailgating, Pretexting)**
* **Web Attacks (SQL Injection, XSS, CSRF)**
* **Network Attacks (DDoS, MITM, Spoofing)**
* **Password Attacks (Brute-force, Dictionary, Rainbow Tables)**
* **Physical Attacks (Dumpster Diving, Shoulder Surfing)**

---

###  Vulnerability Management Process

1. **Identify Assets** – Create inventory.
2. **Scan for Vulnerabilities** – Use Nessus/OpenVAS.
3. **Assess Risk** – Evaluate likelihood and impact.
4. **Remediate** – Patch, mitigate, or isolate.
5. **Verify** – Re-scan to ensure fixes.

>  *Remember:* CVSS scoring helps prioritize vulnerability fixes.

---

###  Mitigation Techniques

* Keep systems patched.
* Implement MFA.
* Use IDS/IPS.
* Train users on phishing.
* Use encryption for sensitive data.
* Apply least privilege and network segmentation.

---

#  DOMAIN 3: Security Architecture

###  Architecture Models

| Model                    | Description             | Security Benefit          |
| ------------------------ | ----------------------- | ------------------------- |
| **Flat Network**         | Unsegmented environment | Simple but risky          |
| **Layered Architecture** | Separate tiers          | Isolation and control     |
| **Zero Trust**           | Always verify           | Prevents lateral movement |
| **Cloud**                | Hosted infrastructure   | Shared responsibility     |
| **Microservices**        | Modular app components  | Limits breach scope       |

---

###  Network Security Concepts

* **DMZ** – Hosts public-facing servers.
* **NAT** – Hides internal IPs.
* **Segmentation** – Limits breach spread.
* **VPNs** – Secure remote access.
* **Firewalls/Proxies** – Control inbound/outbound traffic.
* **IDS/IPS** – Detect and block intrusions.

---

###  Data Protection States

| State          | Example         | Security Mechanism     |
| -------------- | --------------- | ---------------------- |
| **At Rest**    | Stored data     | AES encryption         |
| **In Transit** | Network traffic | TLS, VPN               |
| **In Use**     | Processed data  | Secure memory handling |

---

###  Data Protection Techniques

* **Encryption** – AES, RSA, TLS.
* **Hashing** – SHA-256, SHA-3.
* **Tokenization** – Replace sensitive data with tokens.
* **Masking** – Hide fields in databases.
* **DLP (Data Loss Prevention)** – Prevent data exfiltration.

---

###  Resilience and Recovery

| Concept        | Purpose                         | Example                         |
| -------------- | ------------------------------- | ------------------------------- |
| **Redundancy** | Remove single points of failure | RAID, HA clusters               |
| **Backup**     | Data recovery                   | 3-2-1 backup rule               |
| **BCP/DRP**    | Continuity after disruption     | Alternate sites (Hot/Warm/Cold) |
| **RTO/RPO**    | Time & data loss tolerances     | 2 hrs / 30 mins                 |

---

#  DOMAIN 4: Security Operations

###  Hardware & Software Security

* **TPM/Secure Boot** – Prevent firmware tampering.
* **Patch Management** – Regular updates.
* **App Whitelisting** – Only allow trusted apps.
* **System Hardening** – Disable unused services.

---

###  Vulnerability Management Tools

* **Nessus**, **Qualys**, **OpenVAS** – Scanning.
* **CVE/CVSS** – Vulnerability databases.
* **NIST SP 800-40** – Patch management guidance.

---

###  Monitoring & Alerting

| Tool        | Function                         |
| ----------- | -------------------------------- |
| **SIEM**    | Correlates and analyzes log data |
| **SOAR**    | Automates incident response      |
| **EDR/XDR** | Endpoint visibility              |
| **UEBA**    | Detects behavioral anomalies     |
| **IDS/IPS** | Detects and prevents intrusions  |

>  Common log sources: Firewalls, DNS, Authentication, System, Application logs.

---

###  Identity & Access Management

* **Authentication Factors:**

  1. Know (Password)
  2. Have (Token)
  3. Are (Biometric)
  4. Do (Behavior)
  5. Are Located (Geolocation)

* **Access Models:** DAC, MAC, RBAC, ABAC

* **PAM (Privileged Access Management)** for admin accounts

* **Federation & SSO:** SAML, OAuth, OpenID Connect

---

###  Automation & Incident Response

* **Automation** – Speed up repetitive security actions.
* **Orchestration** – Link tools into coordinated workflows.
* **Incident Response Phases (NIST 800-61):**

  1. Preparation
  2. Detection & Analysis
  3. Containment
  4. Eradication
  5. Recovery
  6. Lessons Learned

>  *IR success = practice + documentation.*

---

#  DOMAIN 5: Security Program Management & Oversight

###  Governance Frameworks

| Framework           | Purpose                                     |
| ------------------- | ------------------------------------------- |
| **NIST CSF**        | Identify, Protect, Detect, Respond, Recover |
| **ISO 27001/27002** | Global ISMS standards                       |
| **COBIT**           | IT governance and management                |
| **COSO**            | Enterprise risk and control framework       |
| **CIS Controls**    | Actionable best practices                   |

---

###  Risk Management

* **Steps:** Identify → Analyze → Prioritize → Mitigate → Monitor
* **Approaches:** Qualitative (heat maps) / Quantitative (ALE, SLE, ARO)
* **Treatment:** Avoid, Mitigate, Transfer, Accept
* **Residual Risk** = Risk remaining after controls

---

###  Compliance & Third-Party Risk

| Law/Framework | Protects            | Region |
| ------------- | ------------------- | ------ |
| **HIPAA**     | Health data         | US     |
| **GDPR**      | Personal data       | EU     |
| **PCI DSS**   | Cardholder data     | Global |
| **SOX**       | Financial integrity | US     |
| **FISMA**     | Federal data        | US     |

> Conduct **vendor risk assessments**: questionnaires, SOC 2 reports, continuous monitoring.

---

###  Audits, Assessments, & Awareness

| Type                   | Purpose                             |                          |
| ---------------------- | ----------------------------------- | ------------------------ |
| **Audit**              | Formal review of compliance         | PCI DSS                  |
| **Assessment**         | Evaluate control effectiveness      | Vulnerability assessment |
| **Penetration Test**   | Simulated attack to find weaknesses |                          |
| **Awareness Training** | Human layer defense                 | Phishing simulations     |

>  *People are your first line of defense.* Security culture = constant awareness.

---

#  TEST STRATEGY & EXAM TIPS

###  Before the Exam

* Review **all 5 domains** using CompTIA objectives.
* Use **practice exams** (MeasureUp, ExamCompass, Dion Training).
* Memorize **acronyms** — you’ll see dozens (DNSSEC, PKI, EDR, etc.).
* Understand **scenarios**, not just definitions.

###  During the Exam

* Read each question *carefully*.
* Eliminate obviously wrong answers first.
* Don’t overthink — CompTIA tests best practice, not real-world complexity.
* Flag and return to difficult questions.

---

Would you like me to create your **Security+ Q&A Study Sheet next** — with 100+ exam-style questions and concise answers organized by domain (with difficulty levels)?
That would be the perfect companion for active recall and final exam prep.
