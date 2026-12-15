# Ethical Hacking — Final Exam Question & Topic List

Compiled from the documents in this folder:
1. `Ethical Hacking Final Exam Important Topics-1.pdf` (16-Topic Study Guide)
2. `MCS 1206 VAPT Final Exam Questions.doc` (Image: `WhatsApp Image 2026-12-15 at 7.19.58 PM.jpeg`)
3. `PGDIT 123 Special Final Fall 2025 JU Ethical Hacking (1).docx` (Images: `7.19.58 PM (1).jpeg`, `7.19.59 PM.jpeg`, `7.19.59 PM (1).jpeg`)

---

## 1. Important Topic List for Final Exam (Study Guide — 16 Topics)

### 1.1 Core Concepts, Penetration Testing & Vulnerability Analysis
- **01.** Define **Vulnerability**, **Threat**, and **Exploit**, and explain the relationship among them.
- **02.** List all **Penetration Testing (Pentest)** phases and explain every phase in detail.
- **03.** Explain how to prevent a **Zero-Day Attack**.
- **04.** Explain **Buffer Overflow** and **Fuzz Testing**.

### 1.2 API Architecture & Security
- **05.** Define **API** (Application Programming Interface).
- **06.** Describe the **types of APIs**.
- **07.** Explain **REST API** and **SOAP API**.
- **08.** Explain **how an API works**.
- **09.** List and explain the **Top 10 Vulnerabilities for APIs**.

### 1.3 Network Sniffing, Protocols & Session Attacks
- **10.** State the differences between **Telnet** and **SSH**, along with mitigation techniques.
- **11.** Define **Sniffing**, explain how sniffing works, and describe the types of sniffing.
- **12.** Define **CAM Table (MAC Table)** and explain what happens when the CAM table is full.
- **13.** Define **Session Hijacking** and explain how it works.
- **14.** Explain the differences between **Spoofing** and **Hijacking**. *(Draw figure from Slide 11)*
- **15.** Explain **Session Replay Attack (MITM Attack)** with diagram. *(Ref: Fig 11.15)*

### 1.4 Web Application Injection Attacks
- **16.** Define **SQL Injection** and **Command Injection**. Provide examples, list the types of SQL Injection, and explain each with an example.

---

## 2. MCS 1206 — VAPT Final Exam Questions

* **Time:** 3 hours | **Full Marks:** 100 | **Instructions:** Answer any five (05) questions (20 marks each).

1. IT infrastructure, composed of diverse components such as PCs, servers, switches, routers, firewalls, and business applications with underlying databases, necessitates meticulous design and implementation by IT architects. To safeguard system integrity, rigorous vulnerability assessments and penetration testing must be conducted both pre- and post-deployment. Please explain the **VAPT methodologies** and **necessity of VAPT** by showing the **scope** and **NDA** for VAPT. **[20]**
2. Vulnerability Assessments and Penetration Testing adhere to established methodologies, while also incorporating innovative and unconventional approaches. Please explain why submission of **Proof of Concept (PoC)** is important for a penetration tester. Define **zero-day vulnerabilities**, **Fuzz Testing**, **buffer overflow**, and the **difference between Telnet and SSH** and their risks and benefits. **[20]**
3. Information security arena prevention is the most critical part for a security architect to design a security approach and defense-in-depth. Please explain: **[20]**
   - **A.** **EPP, EDR, XDR, and MDR** with differences among them and implementation approach.
   - **B.** During a cyber-attack, attackers follow different steps; please explain the attack steps of the **Cyber Kill Chain**.
4. API is a critical component for present information technology infrastructure to connect different systems and business applications. In this regard, as a security professional you need to analyze, review, and test the API codes and connectivity with different application systems. Please explain: **[20]**
   - **A.** Define Application Programming Interface (API).
   - **B.** Benefits of using API.
   - **C.** Necessity of testing API.
   - **D.** Discuss different API methods.
5. When it comes to programming interface integration between two parties using an API, strict guidelines known as API protocols are enforced to regulate interactions among applications. Please explain API protocols and functionalities of **RESTful API, JSON API, XML API, and SOAP API**. **[20]**
6. OWASP is an organization which researches application vulnerabilities and advisories for remediation of those vulnerabilities. As a security architect, you need to review, test, and analyze API security to identify and mitigate API vulnerabilities. **[20]** *(partially visible)*
   - **A.** Please explain any two (2) vulnerabilities with examples from **OWASP's Top 10 API vulnerabilities**.
7. OWASP is the organization which performs research for the identification of Web application... *(cut off at bottom of photo)*

---

## 3. PGDIT 123 — Special Final Fall 2025 JU Ethical Hacking

* **Instructions:** Answer any 5 (five) of the following questions. Figures in the right margin indicate marks.

1. - **a)** Please provide distinguished differentiation of **Black Hat, White Hat, and Grey Hat** hackers based on their ethics, legality, and methodology. **[05]**
   - **b)** Please provide a technical distinction between the concepts of **vulnerability, threat, and exploit** within the context of information security risk management, including how these elements interact to create risk. **[05]**
2. - **a)** IT infrastructure, composed of different components such as PCs, servers, switches, routers, firewalls, and business applications with underlying databases, necessitates meticulous design and implementation by IT architects. Please explain the **necessity of ethical hacking**. **[06]**
   - **b)** Professional ethical hacking is conducted through a structured, multi-phased methodology. Please provide a formal overview of the **primary phases involved in an ethical hacking lifecycle**. **[04]**
3. - **a)** Define **cybersecurity risk** and explain **cybersecurity risk management**. **[05]**
   - **b)** Please explain different types of **vulnerability scans** and **port scans**. **[05]**
4. - **a)** Define **Insecure Design** in OWASP software vulnerability. **[05]**
   - **b)** Define **Security Logging and Alerting Failures** in OWASP software vulnerability. **[05]**
5. - **a)** Define **Zero-Day Attacks** and explain with an example. **[05]**
   - **b)** Define **Next-Generation Firewall (NGFW)** and explain **Deep Packet Inspection (DPI)**. **[05]**
6. - **c)** Compare and contrast the operational roles of a standalone **Intrusion Prevention System (IPS)** and a **Next-Generation Firewall (NGFW)**. In your answer, explain how the NGFW evolves beyond traditional stateful inspection by integrating IPS capabilities, and discuss whether a modern enterprise still benefits from deploying a dedicated IPS alongside an NGFW. **[05]** *(labeled `c)` in the original paper)*
   - **b)** Analyze the primary differences between **Signature-based detection** and **Anomaly-based detection** within the context of an IDS/IPS framework. Furthermore, evaluate the strategic trade-offs of deploying an IDS in **Passive Mode** (via a SPAN port or Network TAP) versus deploying an IPS in **Inline Mode**. **[05]**
7. - **a)** Explain the mechanics of an **Insecure Direct Object Reference (IDOR)** vulnerability within a RESTful API environment. In your discussion, distinguish between **Horizontal** and **Vertical** privilege escalation, and outline a comprehensive mitigation strategy that moves beyond simple obfuscation (like using UUIDs) to implement robust server-side authorization checks. **[05]**
   - **b)** Please provide a technical analysis of **Common Vulnerabilities and Exposures (CVE)** and the **Common Vulnerability Scoring System (CVSS)**, explaining their respective roles in the identification and prioritization of exploits within the ethical hacking lifecycle. **[05]**
