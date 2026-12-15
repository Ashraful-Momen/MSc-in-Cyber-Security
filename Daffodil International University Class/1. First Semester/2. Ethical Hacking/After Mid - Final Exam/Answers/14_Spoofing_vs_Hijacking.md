# ১৪. Spoofing এবং Hijacking এর মধ্যে পার্থক্য (Slide 11 Figure সহ)

## ১. মূল পার্থক্য (Spoofing vs. Hijacking)

| বিষয় | Spoofing (ছদ্মবেশ ধারণ) | Hijacking (চলমান সেশন ছিনতাই) |
| :--- | :--- | :--- |
| **মূল ধারণা** | হ্যাকার কোনো বৈধ ইউজার বা ডিভাইসের **পরিচয় নকল করে** নতুন কানেকশন শুরু করে। | হ্যাকার ইউজার ও সার্ভারের **চলমান সক্রিয় সেশন** মাঝপথে দখল করে নেয়। |
| **কখন ঘটে?** | সেশন শুরু হওয়ার **আগে** বা আলাদাভাবে। | ইউজার লগইন করার **পরে** (সেশন চলাকালীন)। |
| **টার্গেট** | IP Address, MAC Address, Email, DNS নকল করা। | সক্রিয় **Session ID / TCP Sequence Number** চুরি করা। |
| **ভিক্টিমের অবস্থা** | ভিক্টিমের সাথে সার্ভারের সংযোগ নাও থাকতে পারে। | ভিক্টিমকে অনেক সময় ডিসকানেক্ট (DoS) করে হ্যাকার নিজে ঢুকে যায়। |
| **উদাহরণ** | IP Spoofing, ARP Spoofing, Email Spoofing। | Session Hijacking, TCP Hijacking। |

---

## ২. ASCII ডায়াগ্রাম (Spoofing vs. Hijacking — Slide 11 Concept)

### **(ক) Spoofing (আক্রমণকারী ভিক্টিমের ছদ্মবেশ নিয়ে নতুন করে যোগাযোগ করে):**
```text
+------------+                                       +--------------+
|  Attacker  | --- "Hi, I am Victim (Fake IP)" ----> |    Server    |
+------------+                                       +--------------+
                                                            ^
+------------+                                              | (No active session
|   Victim   |   (Idle / Not communicating with server)     |  with Victim)
+------------+
```

### **(খ) Hijacking (ভিক্টিম ও সার্ভারের চলমান সেশন দখল করে):**
```text
+------------+     1. Active Authenticated Session   +--------------+
|   Victim   | <===================================> |    Server    |
+------------+                                       +--------------+
                                                            ^
+------------+     2. Steals Session & Takes Over           |
|  Attacker  | ---------------------------------------------+
+------------+     (Victim gets kicked out / bypassed)
```
