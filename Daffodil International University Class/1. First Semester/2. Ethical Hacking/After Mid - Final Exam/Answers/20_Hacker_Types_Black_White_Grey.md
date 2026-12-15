# ২০. Black Hat, White Hat এবং Grey Hat হ্যাকারের পার্থক্য

*(PGDIT 123 Q1a এর জন্য)*

নিরাপত্তা নীতি, আইনগত অনুমোদন (Legality) ও উদ্দেশ্যের ওপর ভিত্তি করে হ্যাকারদের প্রধানত ৩ ভাগে ভাগ করা হয়:

---

## তুলনামূলক ছক (Comparison Table)

| বৈশিষ্ট্য | White Hat Hacker (Ethical) | Black Hat Hacker (Malicious) | Grey Hat Hacker |
| :--- | :--- | :--- | :--- |
| **উদ্দেশ্য ও নৈতিকতা (Ethics)** | সিস্টেমের দুর্বলতা খুঁজে বের করে **সুরক্ষা বাড়ানো**। | ব্যক্তিগত লাভ, অর্থ চুরি বা **ক্ষতি করা**। | কৌতূহল বা সচেতনতার জন্য কাজ করে (ভালো ও খারাপ দুইয়ের মিশ্রণ)। |
| **আইনগত অবস্থান (Legality)** | **১০০% বৈধ** — লিখিত অনুমতি (Authorization/NDA) নিয়ে কাজ করে। | **সম্পূর্ণ অবৈধ** — বিনা অনুমতিতে সিস্টেমে প্রবেশ করে। | **অবৈধ/ধূসর অঞ্চল** — অনুমতি ছাড়া হ্যাক করে, তবে ক্ষতি না করে মালিককে জানায়। |
| **পদ্ধতি (Methodology)** | স্ট্যান্ডার্ড VAPT পদ্ধতি (Recon → Scan → Exploit → **Report**) অনুসরণ করে। | যেকোনো উপায়ে ঢুকে ডেটা চুরি বা Ransomware/Backdoor বসায় ও **লগ মুছে ফেলে**। | অনুমতি ছাড়াই দুর্বলতা খুঁজে বের করে এবং কখনো কখনো সমাধানের বিনিময়ে ফি (Bug Bounty) চায়। |
| **উদাহরণ** | Penetration Tester, Security Analyst। | Ransomware গ্যাং, কার্ড চোর। | অনুমতি ছাড়া ওয়েবসাইটের বাগ ধরে অ্যাডমিনকে ইমেইল করা ব্যক্তি। |

```text
[White Hat]  ---> Authorized + Good Intent  ---> Legal (Protects System)
[Grey Hat]   ---> Unauthorized + Mixed      ---> Illegal/Risky (Finds & Reports)
[Black Hat]  ---> Unauthorized + Bad Intent ---> Illegal (Steals / Damages)
```
