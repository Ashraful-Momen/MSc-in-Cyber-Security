# ২৩. NGFW, Deep Packet Inspection (DPI) এবং Standalone IPS এর তুলনা

*(PGDIT 123 Q5b, Q6c এবং Q6b এর জন্য)*

## ১. NGFW ও Deep Packet Inspection (DPI)
* **Next-Generation Firewall (NGFW):** এটি ঐতিহ্যবাহী ফায়ারওয়ালের চেয়ে উন্নত। এটি শুধু IP/Port (Layer 3–4) নয়, বরং **Application Layer (Layer 7)** ট্রাফিক বুঝতে পারে এবং এতে **IPS, DPI, SSL Inspection ও Threat Intelligence** যুক্ত থাকে।
* **Deep Packet Inspection (DPI):** সাধারণ ফায়ারওয়াল শুধু প্যাকেটের **Header** (Source/Dest IP, Port) দেখে। কিন্তু **DPI** প্যাকেটের ভেতরের আসল **Payload / Data** পর্যন্ত পরীক্ষা করে ম্যালওয়্যার, SQLi বা নিষিদ্ধ অ্যাপ্লিকেশন শনাক্ত ও ব্লক করে।

```text
Traditional FW: Checks [Header: IP + Port] only
NGFW + DPI:     Checks [Header] + [Payload / App Layer Data / Signatures]
```

---

## ২. Standalone IPS বনাম NGFW
* **কার্যকারিতা:** প্রথাগত Stateful Firewall শুধু অনুমোদিত পোর্ট/IP নিয়ন্ত্রণ করে; আর **IPS** ট্রাফিকের ভেতরে থাকা এক্সপ্লয়েট বা আক্রমণ **ব্লক** করে। NGFW এই দুটিকে **একটি ডিভাইসে** একত্রিত করেছে।
* **আধুনিক এন্টারপ্রাইজে কি আলাদা IPS দরকার?**
  * **হ্যাঁ (কিছু ক্ষেত্রে):** বড় ডেটা সেন্টার বা হাই-স্পিড নেটওয়ার্কে NGFW-তে সব ফিচার চালালে পারফরম্যান্স কমে যেতে পারে। এছাড়া **Defense-in-Depth**-এর জন্য (ভিন্ন ভেন্ডরের ইঞ্জিন ব্যবহার করে Zero-Day বা বাইপাস ঠেকাতে) এবং **Internal East-West Traffic** মনিটর করতে আলাদা (Dedicated) IPS এখনো উপকারী।

---

## ৩. Signature-Based বনাম Anomaly-Based Detection
* **Signature-Based:** আগে থেকে জানা আক্রমণের প্যাটার্ন (Signature) মিলিয়ে থ্রেট ধরে। **সুবিধা:** False Positive খুব কম। **সীমাবদ্ধতা:** নতুন বা **Zero-Day Attack** ধরতে পারে না।
* **Anomaly-Based:** নেটওয়ার্কের স্বাভাবিক আচরণের একটি **Baseline** তৈরি করে; এর বাইরে কোনো অস্বাভাবিক ট্রাফিক দেখলেই অ্যালার্ট দেয়। **সুবিধা:** **Zero-Day Attack** ধরতে পারে। **সীমাবদ্ধতা:** False Positive বেশি হতে পারে।

---

## ৪. Passive Mode (IDS — SPAN/TAP) বনাম Inline Mode (IPS)

| বিষয় | Passive Mode (IDS via SPAN/TAP) | Inline Mode (IPS) |
| :--- | :--- | :--- |
| **অবস্থান** | মূল ট্রাফিকের **পাশে** কপি (Mirror) নেয়। | মূল ট্রাফিকের **সরাসরি পথে** বসে। |
| **কাজ** | শুধু **Detect ও Alert** করে; ব্লক করতে পারে না। | রিয়েল-টাইমে আক্রমণ **Detect ও Block/Drop** করে। |
| **ঝুঁকি (Trade-off)** | নেটওয়ার্কে কোনো **Latency বা Single Point of Failure** তৈরি করে না। | ভুল ব্লক (False Positive) হলে বৈধ সার্ভিস বন্ধ হতে পারে; সামান্য Latency যোগ হয়। |

```text
Passive (IDS): [Router] ---> [Switch] ---> [Server]
                                | (SPAN Copy)
                                v
                              [IDS] (Alerts Only)

Inline (IPS):  [Router] ---> [IPS] ---> [Switch] ---> [Server]
                        (Blocks Attacks in Real-Time)
```
