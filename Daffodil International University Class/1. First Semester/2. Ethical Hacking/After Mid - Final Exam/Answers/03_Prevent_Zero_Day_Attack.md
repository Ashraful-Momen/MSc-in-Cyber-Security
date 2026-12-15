# ০৩. Zero-Day Attack প্রতিরোধের উপায় (How to Prevent a Zero-Day Attack)

## Zero-Day Attack কী?
* যখন কোনো সফটওয়্যারের এমন একটি **নতুন দুর্বলতা (Vulnerability)** দিয়ে হ্যাকার আক্রমণ করে, যেটির কথা সফটওয়্যার নির্মাতা এখনো জানে না এবং এর কোনো নিরাপত্তা আপডেট বা **Patch** তৈরি হয়নি—তাকে **Zero-Day Attack** বলে।

---

## প্রতিরোধের কার্যকর উপায়সমূহ (Prevention Techniques)

যেহেতু Zero-Day এর কোনো রেডিমেড প্যাচ থাকে না, তাই **Defense-in-Depth (বহুস্তরীয় নিরাপত্তা)** ব্যবহার করতে হয়:

### **১. Next-Generation Firewall (NGFW) এবং IPS ব্যবহার**
* সাধারণ ফায়ারওয়ালের বদলে NGFW ও **IPS (Intrusion Prevention System)** ব্যবহার করা, যা ট্রাফিকের আচরণ বিশ্লেষণ করে সন্দেহজনক প্যাকেট ব্লক করে।

### **২. EDR / XDR ও Behavioral Analysis**
* সিগনেচার-ভিত্তিক অ্যান্টিভাইরাস Zero-Day ধরতে পারে না। তাই **EDR (Endpoint Detection and Response)** বা **AI/ML-ভিত্তিক Behavioral Monitoring** ব্যবহার করতে হয়, যা অস্বাভাবিক আচরণ শনাক্ত করে।

### **৩. Sandboxing (স্যান্ডবক্সিং)**
* সন্দেহজনক ফাইল বা ইমেইল অ্যাটাচমেন্ট মূল সিস্টেমে চালানোর আগে একটি আলাদা **বিচ্ছিন্ন পরিবেশে (Isolated Sandbox)** পরীক্ষা করা।

### **৪. Patch Management ও Software Update**
* জানা সব দুর্বলতা দ্রুত আপডেট (Patch) করে রাখা, যাতে হ্যাকার পুরনো ও নতুন বাগ মিলিয়ে আক্রমণ করতে না পারে।

### **৫. Network Segmentation & Least Privilege**
* নেটওয়ার্ককে ছোট ছোট অংশে ভাগ করা (**Segmentation**) এবং ব্যবহারকারীদের শুধুমাত্র প্রয়োজনীয় অনুমতি (**Least Privilege**) দেওয়া, যাতে একটি অংশ আক্রান্ত হলেও পুরো সিস্টেমে ছড়াতে না পারে।

### **৬. Web Application Firewall (WAF) ও Input Validation**
* ওয়েব অ্যাপ্লিকেশনের সামনে **WAF** বসানো এবং কঠোর Input Validation রাখা, যাতে অজানা ইনজেকশন বা মেমোরি অ্যাটাক আটকে যায়।

### **৭. Regular Backup & Incident Response Plan**
* নিয়মিত অফলাইন/ক্লাউড ব্যাকআপ রাখা এবং দ্রুত সাড়া দেওয়ার পরিকল্পনা (IR Plan) প্রস্তুত রাখা।

```text
[Incoming Traffic] ---> [NGFW / WAF] ---> [Sandbox Inspection] ---> [EDR Behavioral Check] ---> [Safe System]
```
