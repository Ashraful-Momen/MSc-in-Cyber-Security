# ২৫. CVE এবং CVSS (Identification ও Prioritization-এ ভূমিকা)

*(PGDIT 123 Q7b এর জন্য)*

## ১. CVE (Common Vulnerabilities and Exposures)
* **সংজ্ঞা:** **CVE** হলো সর্বজনীনভাবে প্রকাশিত সাইবার নিরাপত্তা দুর্বলতাগুলোর একটি **আন্তর্জাতিক তালিকা ও ইউনিক আইডি সিস্টেম** (MITRE কর্তৃক পরিচালিত)।
* **ফরম্যাট:** `CVE-YEAR-NUMBER` (যেমন: `CVE-2021-44228` — Log4Shell)।
* **Ethical Hacking-এ ভূমিকা (Identification):**
  * পেনটেস্টার বা স্ক্যানার (যেমন: `Nmap`, `Nessus`) যখন কোনো দুর্বলতা পায়, তখন সবাই যেন **একই নামে** সেটি চিনতে পারে ও এর জন্য সঠিক **Exploit / Patch** খুঁজে পায়—CVE সেটাই নিশ্চিত করে।

---

## ২. CVSS (Common Vulnerability Scoring System)
* **সংজ্ঞা:** **CVSS** হলো একটি উন্মুক্ত মানদণ্ড (Standard), যা কোনো দুর্বলতা কতটা ভয়াবহ তা **০.০ থেকে ১০.০** স্কেলে পরিমাপ করে।
* **Severity Levels:**
  * `0.0`: None | `0.1–3.9`: Low | `4.0–6.9`: Medium | `7.0–8.9`: High | `9.0–10.0`: **Critical**
* **Ethical Hacking-এ ভূমিকা (Prioritization):**
  * একটি সিস্টেমে শত শত CVE থাকতে পারে। সবগুলো একসাথে ঠিক করা সম্ভব নয়। CVSS স্কোর দেখে পেনটেস্টার ও সিকিউরিটি টিম ঠিক করে **কোনটি আগে এক্সপ্লয়েট বা প্যাচ করতে হবে** (যেমন: `CVSS 9.8` আগে, `3.1` পরে)।

---

## ৩. একসাথে কীভাবে কাজ করে? (ASCII ডায়াগ্রাম)

```text
[Vulnerability Found] ---> [CVE: Identifies "WHAT" it is] (e.g., CVE-2024-XXXX)
                                        |
                                        v
                           [CVSS: Scores "HOW BAD" it is] (e.g., 9.8 Critical)
                                        |
                                        v
                           [Prioritize Exploit / Patching First!]
```
