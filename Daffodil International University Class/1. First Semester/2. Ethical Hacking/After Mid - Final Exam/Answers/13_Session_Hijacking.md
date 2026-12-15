# ১৩. Session Hijacking এর সংজ্ঞা ও কার্যপ্রণালী

## ১. Session Hijacking কী? (Definition)
* **Session Hijacking** হলো এমন একটি সাইবার আক্রমণ, যেখানে হ্যাকার কোনো বৈধ ব্যবহারকারীর (Victim) লগইন করার পর তৈরি হওয়া **সক্রিয় সেশন (Active Session)** চুরি করে নেয় এবং ব্যবহারকারীর পরিচয়ে সিস্টেমে অবৈধ প্রবেশ করে।
* এখানে হ্যাকারের **পাসওয়ার্ড জানার প্রয়োজন হয় না**; শুধু **Session ID / Session Token** চুরি করলেই চলে।

---

## ২. Session Hijacking কীভাবে কাজ করে? (CEHv13 Module 11 অনুযায়ী)

CEHv13 (Figure 11.2) অনুযায়ী Session Hijacking-এর **৫টি ধাপ** (এবং ৩টি মূল পর্যায়):

1. **Sniff (ট্র্যাকিং):** ভিক্টিম ও টার্গেট সার্ভারের মাঝে বসে নেটওয়ার্ক ট্রাফিক Sniff করা।
2. **Monitor:** প্যাকেটের প্রবাহ পর্যবেক্ষণ করা ও **TCP Sequence Number** অনুমান করা।
3. **Session Desynchronization:** ভিক্টিমের কানেকশন বিচ্ছিন্ন বা Desynchronize করা (যাতে ভিক্টিম আর প্যাকেট না পায়)।
4. **Session ID Prediction / Stealing:** Session ID চুরি বা অনুমান করে সেশন দখল করা (যেমন: **XSS**, **Sniffing**, **MITM**, **Session Fixation** দিয়ে)।
5. **Command Injection:** এবার হ্যাকার টার্গেট সার্ভারে নিজের ক্ষতিকর প্যাকেট/কমান্ড পাঠায়।

### **Session Hijacking-এর প্রকারভেদ (Types):**
* **Passive:** হ্যাকার শুধু সেশন মনিটর করে পাসওয়ার্ড/তথ্য সংগ্রহ করে।
* **Active:** হ্যাকার চলমান সেশন দখল করে নিজেই সার্ভারে কমান্ড পাঠায় (যেমন: MITM)।
* **OSI লেভেল অনুযায়ী:** **Network-Level** (TCP/UDP প্যাকেট ইন্টারসেপ্ট) এবং **Application-Level** (HTTP Session ID চুরি)।

---

## ৩. ASCII ডায়াগ্রাম (CEHv13 Fig 11.2)

```text
[1. Sniff] ---> [2. Monitor SEQ/ACK] ---> [3. Desynchronize Victim]
                                                     |
[5. Command Injection to Server] <--- [4. Predict/Steal Session ID]
```

---

## ৪. প্রতিরোধ (Prevention)
* সবসময় **HTTPS (TLS)** ব্যবহার করা এবং কুকিতে **`HttpOnly`**, **`Secure`**, **`SameSite`** ফ্ল্যাগ সেট করা।
* লগইনের পর নতুন Session ID তৈরি করা ও নিয়মিত Session Timeout রাখা।
