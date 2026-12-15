# ১৮. EPP, EDR, XDR, MDR এবং Cyber Kill Chain

*(MCS 1206 Q3A এবং Q3B এর জন্য)*

## ১. EPP, EDR, XDR এবং MDR এর পার্থক্য ও ব্যবহার

| টুল / সার্ভিস | পূর্ণরূপ | মূল কাজ | Implementation Approach |
| :--- | :--- | :--- | :--- |
| **EPP** | Endpoint Protection Platform | পরিচিত ম্যালওয়্যার ও ভাইরাস **প্রতিরোধ (Prevent)** করে (যেমন: Antivirus)। | সব ল্যাপটপ/সার্ভারে এজেন্ট ইনস্টল করে সিগনেচার আপডেট রাখা। |
| **EDR** | Endpoint Detection & Response | এন্ডপয়েন্টের আচরণ মনিটর করে অজানা/Zero-Day থ্রেট **শনাক্ত ও রেসপন্স** করে। | এজেন্ট + সেন্ট্রাল কনসোল বসিয়ে সন্দেহজনক প্রসেস আইসোলেট করা। |
| **XDR** | Extended Detection & Response | শুধু এন্ডপয়েন্ট নয়—**Network, Email, Cloud ও Server** সব ডেটা একসাথে বিশ্লেষণ করে। | সব সিকিউরিটি টুলকে একটি ইউনিফাইড প্ল্যাটফর্মে যুক্ত করা। |
| **MDR** | Managed Detection & Response | এটি কোনো টুল নয়, বরং **২৪/৭ থার্ড-পার্টি বিশেষজ্ঞ টিম** যারা EDR/XDR মনিটর ও রেসপন্স করে। | আউটসোর্সড SOC সার্ভিসের মাধ্যমে সার্বক্ষণিক মনিটরিং চালু করা। |

```text
[EPP: Prevent Known] --> [EDR: Detect Endpoint] --> [XDR: Endpoint+Net+Cloud] --> [MDR: 24/7 Human Experts]
```

---

## ২. Cyber Kill Chain (৭টি আক্রমণ ধাপ — Lockheed Martin)

```text
1. Reconnaissance ---> 2. Weaponization ---> 3. Delivery ---> 4. Exploitation
                                                                     |
7. Actions on Objectives <--- 6. Command & Control (C2) <--- 5. Installation
```

1. **Reconnaissance (তথ্য সংগ্রহ):** টার্গেটের IP, ডোমেইন, ইমেইল ও দুর্বলতা খোঁজা।
2. **Weaponization (অস্ত্র তৈরি):** Exploit-এর সাথে Malware/Payload যুক্ত করে ক্ষতিকর ফাইল (যেমন: PDF/DOCX) বানানো।
3. **Delivery (প্রেরণ):** ফিশিং ইমেইল, USB বা ওয়েবসাইটের মাধ্যমে ভিক্টিমের কাছে পেলোড পাঠানো।
4. **Exploitation (এক্সপ্লয়েট):** ভিক্টিম ফাইল খুললে বা লিংকে ক্লিক করলে দুর্বলতা কাজে লাগিয়ে কোড রান করা।
5. **Installation (ইনস্টল):** সিস্টেমে **Backdoor বা Trojan** ইনস্টল করে স্থায়ী জায়গা তৈরি করা।
6. **Command & Control (C2):** হ্যাকারের সার্ভারের সাথে আক্রান্ত পিসির গোপন যোগাযোগ স্থাপন করা।
7. **Actions on Objectives (লক্ষ্য অর্জন):** ডেটা চুরি, Ransomware এনক্রিপশন বা সিস্টেম ধ্বংস করা।
