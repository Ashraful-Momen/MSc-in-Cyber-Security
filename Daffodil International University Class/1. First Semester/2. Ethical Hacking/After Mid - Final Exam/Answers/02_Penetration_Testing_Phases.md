# ০২. Penetration Testing (Pentest) এর ধাপসমূহ (Phases)

**Penetration Testing (Pentest)** হলো অনুমোদিতভাবে (Authorized) কোনো সিস্টেমে সাইবার আক্রমণের অনুকরণ করে দুর্বলতা খুঁজে বের করার প্রক্রিয়া।

---

## Pentest এর প্রধান ধাপসমূহ (CEHv13 অনুযায়ী)

CEHv13-এ **Penetration Testing-কে ৩টি মূল ধাপে** ভাগ করা হয়েছে (এবং হ্যাকিংয়ের **৫টি ধাপ** এর ভেতরেই পড়ে):

```text
[1. Pre-Attack Phase] ---> [2. Attack Phase] ---> [3. Post-Attack Phase]
 (Planning, NDA, Recon)     (Scan, Exploit, PrivEsc)  (Cleanup & Reporting)
```

### **১. Pre-Attack Phase (আক্রমণ-পূর্ব ধাপ)**
* **Scope, Rules of Engagement (RoE) ও NDA** নির্ধারণ করা।
* **Reconnaissance / Information Gathering:** টার্গেট সিস্টেম, ডোমেইন, আইপি ও কর্মীদের তথ্য সংগ্রহ (Passive: Whois, Google Dorks, Shodan; Active: Ping, Social Engineering)।

### **২. Attack Phase (মূল আক্রমণ ধাপ)**
* **Scanning:** খোলা পোর্ট, সার্ভিস, OS ও দুর্বলতা খোঁজা (`Nmap`, `Nessus`)।
* **Gaining Access (Exploitation):** SQLi, Buffer Overflow বা Password Cracking দিয়ে প্রবেশ করা এবং **Privilege Escalation** করে Admin/Root ক্ষমতা নেওয়া।
* **Maintaining Access:** ভবিষ্যতে প্রবেশের জন্য Backdoor বা Trojan স্থাপন যাচাই করা।

### **৩. Post-Attack Phase (আক্রমণ-পরবর্তী ধাপ)**
* **Cleanup / Clearing Tracks:** টেস্টের সময় তৈরি ফাইল বা অ্যাকাউন্ট সরিয়ে সিস্টেমকে আগের অবস্থায় ফিরিয়ে আনা।
* **Reporting:** পাওয়া দুর্বলতা, প্রমাণ (**PoC - Proof of Concept**), ঝুঁকির মাত্রা (CVSS) এবং সমাধানের উপায় (Remediation) দিয়ে ক্লায়েন্টকে বিস্তারিত রিপোর্ট জমা দেওয়া।

*(নোট: পরীক্ষায় "5 Phases of Ethical Hacking" চাইলে এই ৫টি নাম লিখবেন: **1. Reconnaissance → 2. Scanning → 3. Gaining Access → 4. Maintaining Access → 5. Clearing Tracks**।)*
