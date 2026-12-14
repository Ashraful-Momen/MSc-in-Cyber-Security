# Topic 29: Intrusion Detection `★★★`

**প্রশ্ন:** Intrusion Detection System (IDS) কী? Statistical Anomaly Detection, Rule-Based Detection এবং Distributed IDS Architecture চিত্রসহ সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. IDS কী ও কেন প্রয়োজন?
কোনো নিরাপত্তা ব্যবস্থাই ১০০% নিখুঁত নয়; তাই সিস্টেমে অনুপ্রবেশ ঘটলে তা দ্রুত শনাক্ত করে ব্লক করার জন্য **IDS** ব্যবহার করা হয় (ধারণা করা হয় অনুপ্রবেশকারীর আচরণ সাধারণ ইউজারের চেয়ে ভিন্ন)।

---

### ২. Intrusion Detection-এর ২টি প্রধান পদ্ধতি (`★★★`)

#### (ক) Statistical Anomaly Detection
- **Threshold Detection:** নির্দিষ্ট সময়ে কোনো ইভেন্ট (যেমন: ভুল পাসওয়ার্ড চেষ্টা) স্বাভাবিক সীমা ছাড়িয়ে গেলে অনুপ্রবেশ ধরে নেয়।
- **Profile-Based:** ইউজারের অতীত আচরণের প্রোফাইল তৈরি করে; বর্তমান আচরণে বড় পার্থক্য (Deviation) দেখলে অ্যালার্ট দেয়।

#### (খ) Rule-Based Detection
- **Rule-Based Anomaly Detection:** পুরনো Audit Record বিশ্লেষণ করে স্বয়ংক্রিয়ভাবে নিয়ম (Rule) তৈরি করে এবং বর্তমান আচরণের সাথে মেলায়।
- **Rule-Based Penetration Identification:** এক্সপার্ট সিস্টেম ব্যবহার করে আগে থেকে জানা আক্রমণের প্যাটার্ন/দুর্বলতার সাথে লগ মিলিয়ে অনুপ্রবেশ ধরে।

---

### ৩. Distributed IDS Architecture (চিত্রসহ)
একটি বড় নেটওয়ার্কে একাধিক হোস্ট ও ল্যান থেকে তথ্য নিয়ে **Central Manager** বিশ্লেষণ করে:

```text
+------------------+     +------------------+     +------------------+
| Host Agent (OS)  |     | Host Agent (OS)  |     | LAN Monitor Agent|
+------------------+     +------------------+     +------------------+
         |                        |                        |
         +------------------------+------------------------+
                                  | (Audit Records)
                                  v
                     +-------------------------+
                     |     Central Manager     |
                     | (Analyze & Raise Alert) |
                     +-------------------------+
```
