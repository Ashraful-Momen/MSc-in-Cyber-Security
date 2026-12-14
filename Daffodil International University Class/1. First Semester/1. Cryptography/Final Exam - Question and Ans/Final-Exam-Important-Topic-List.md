# Cryptography & Network Security — Final Exam Important Question List

*`Final-Exam-prepration.pdf` ও `docs/Pic/` (ক্লাস নোট)-এর সমন্বয়ে তৈরি। ক্লাস নোটে যেগুলো **Star (`***`) / `v.v.i`** মার্ক করা ছিল, সেগুলোতে **`★★★`** দেওয়া হয়েছে।*

---

## 1. Message Authentication, Hash Functions & Digital Signatures

1. **Authentication Functions Types**
   - *Question:* What are the different types of authentication functions (Message Encryption, MAC, Hash Function)? Explain each with neat diagrams and formulas.
2. **Internal and External Error Control**
   - *Question:* Differentiate between Internal Error Control and External Error Control with neat diagrams and equations.
3. **Basic Uses of Message Authentication Code (MAC)** *(with diagram)*
   - *Question:* What is MAC? Explain the three basic uses of MAC with neat diagrams and mathematical notation.
4. **Basic Uses of Hash Function** *(with diagram)*
   - *Question:* Explain the four basic uses of a cryptographic hash function for message authentication with neat diagrams.
5. **Digital Signature Requirements**
   - *Question:* Why is a digital signature needed? State its properties and six essential requirements with a diagram.
6. **DSA Signing and Verifying** `★★★`
   - *Question:* Explain the NIST Digital Signature Algorithm (DSA — Elgamal + Schnorr) signing and verifying processes with equations and diagram.
7. **Birthday Attacks**
   - *Question:* What is a Birthday Attack? Explain the birthday paradox and Yuval's birthday attack steps with math and diagram.
8. **Brute-Force Attacks (Collision)**
   - *Question:* Explain brute-force collision attacks on hash functions and compare the effort ($2^{m/2}$) with preimage attacks ($2^m$).

---

## 2. Kerberos, PGP & Web Security (X.509)

9. **Kerberos** `★★★`
   - *Question:* What is Kerberos? Explain its requirements (Secure, Reliable, Transparent, Scalable), components (AS, TGS, V), and the differences between Kerberos v4 and v5.
10. **Kerberos Overview** *(with figure)* `★★★ (v.v.i)`
    - *Question:* Draw the Kerberos Overview diagram (Fig 15.2) and explain the 3-phase message exchange between Client, AS, TGS, and Server.
11. **PGP Message Generation** `★★★`
    - *Question:* Explain the PGP Message Generation process (Signing, ZIP Compression, Encryption, Radix-64) with a neat block diagram.
12. **PGP Message Reception** `★★★`
    - *Question:* Explain the PGP Message Reception process (Radix-64 Decode, Decryption, Decompression, Signature Verification) with a neat block diagram.
13. **Web Security** `★★★`
    - *Question:* What are the major Web Security threats? Explain the three Web Traffic Security approaches across the TCP/IP layers.
14. **X.509 Authentication Service**
    - *Question:* Explain the X.509 Authentication Service, how a CA signs and verifies certificates, and what a Certificate Revocation List (CRL) is.
15. **X.509 General Format of a Certificate** *(with figure)* `★★★`
    - *Question:* Draw the X.509 Public-Key Certificate general format (v1 to v3) and explain each field.

---

## 3. IPsec & Key Management

16. **Basic Combinations of Security Associations (SA)** *(with figure)* `★★★`
    - *Question:* Illustrate and explain the basic combinations of Security Associations (SAs) in IPsec (Transport Adjacency, Iterated Tunneling) with their types and uses.
17. **IPsec Architecture** `★★★`
    - *Question:* Define IPsec and explain its benefits, applications, and the difference between Transport Mode and Tunnel Mode with neat diagrams.
18. **Authentication Header (AH)**
    - *Question:* Explain the IPsec Authentication Header (AH) protocol, its packet format, and how it provides authentication and integrity (A+I).
19. **Encapsulating Security Payload (ESP)**
    - *Question:* Explain the IPsec Encapsulating Security Payload (ESP) protocol, its packet format, and how it provides authentication and encryption (A+E).
20. **Key Management** `★★★`
    - *Question:* Explain IPsec Key Management (Oakley, IKE/ISAKMP) and compare Centralized (KDC) vs. Decentralized Key Distribution (DKD).
21. **ISAKMP Payload Types**
    - *Question:* List and briefly explain the various ISAKMP payload types and header format.

---

## 4. Electronic Transactions (SET) & TLS

22. **Secure Electronic Transaction (SET)** `★★★`
    - *Question:* What is Secure Electronic Transaction (SET)? Explain its participants (Cardholder, Merchant, Payment Gateway, Bank) and working mechanism.
23. **Key Features of SET**
    - *Question:* List and explain the key features and security requirements of SET, including Dual Signature.
24. **Purchase Request**
    - *Question:* Explain the Purchase Request phase in SET and how Dual Signature protects both order and payment information.
25. **TLS / SSL Protocol** `★★★`
    - *Question:* Explain the SSL/TLS architecture and the **SSL Handshake Protocol** (Client & Server message exchange) with a neat diagram.
26. **Payment Authorization**
    - *Question:* Explain the Payment Authorization process in SET between the Merchant and Payment Gateway.

---

## 5. Intrusion, Malicious Software & Firewalls

27. **Intrusion Techniques**
    - *Question:* What are common intrusion techniques (password guessing, password capture, etc.) used to compromise systems?
28. **Distributed Denial of Service (DDoS) Attacks**
    - *Question:* What is a DDoS attack? Explain its architecture (Attacker, Handlers, Zombies/Agents) with a neat diagram.
29. **Intrusion Detection** `★★★`
    - *Question:* Explain Intrusion Detection Systems (Statistical Anomaly Detection & Rule-Based Detection) and the Distributed IDS Architecture (Central Manager) with a figure.
30. **Audit Records**
    - *Question:* Explain the role of Audit Records in intrusion detection and differentiate between Native and Detection-Specific audit records.
31. **Viruses and Related Threats**
    - *Question:* Classify malicious software (Backdoor, Logic Bomb, Trojan, Virus, Worm, Zombie) and explain the four phases of a virus lifecycle.
32. **Digital Immune System**
    - *Question:* Explain the Digital Immune System architecture and its operation for automated virus detection and neutralization.
33. **Firewall Types**
    - *Question:* List and explain the four types of firewalls (Packet-Filtering, Stateful Inspection, Application-Level, Circuit-Level).
34. **Three Common Firewall Configurations** *(with illustration/diagram)*
    - *Question:* Illustrate and explain the three common firewall configurations (Screened Host single/dual-homed, Screened Subnet / DMZ).
35. **Common Criteria for Information Technology Security Evaluation**
    - *Question:* Explain Common Criteria (CC), including Protection Profiles (PP), Security Targets (ST), and Evaluation Assurance Levels (EAL).

---

## 6. Extra `★★★` / `v.v.i` Questions from Class Notes (`docs/Pic/`)

36. **ECDSA (Elliptic Curve Digital Signature Algorithm)** `★★★`
    - *Question:* Explain ECDSA (FIPS 186), its global domain parameters ($q, a, b, G, n$), key generation, and the 6 steps of signature generation and verification.
37. **RSA-PSS Digital Signature & Verification Equation** `★★★ (v.v.i)`
    - *Question:* Explain RSA-PSS (Probabilistic Signature Scheme), MGF1, encoding/signing steps, and write the **Signature Verification Equations** with diagram.
38. **Key Distribution Center (KDC) — Fig 14.3** `★★★`
    - *Question:* Draw the Key Distribution Scenario (Fig 14.3) using a KDC and explain the step-by-step exchange of session keys between $A$ and $B$.
39. **PKIX Architectural Model — Fig 14.17** `★★★`
    - *Question:* Draw and explain the PKIX Architectural Model (CA, RA, Repository, CRL Issuer) and explain why certificates are purchased from a third party.
40. **Kerberos Realms & Multiple Kerberos — Fig 15.3 & 15.4** `★★★`
    - *Question:* Explain Kerberos Realms and how inter-realm authentication works across multiple Kerberos servers with a neat figure.
