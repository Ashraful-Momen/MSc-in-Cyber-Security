# ০৯. API এর Top 10 Vulnerabilities (OWASP API Security Top 10)

**OWASP API Security Top 10** অনুযায়ী API-এর প্রধান ১০টি নিরাপত্তা দুর্বলতা নিচে দেওয়া হলো:

---

### **১. Broken Object Level Authorization (BOLA / IDOR)**
* API যখন যাচাই করে না যে ব্যবহারকারী কোন অবজেক্টের (Object ID) ডেটা দেখার অনুমতি রাখে।
* **উদাহরণ:** `/api/orders/101` পরিবর্তন করে `/api/orders/102` দিলে অন্য ইউজারের অর্ডার দেখা।

### **২. Broken Authentication**
* লগইন বা টোকেন যাচাইয়ের দুর্বলতা (যেমন: দুর্বল JWT, পাসওয়ার্ড ব্রুট-ফোর্স লিমিট না থাকা)।

### **৩. Broken Object Property Level Authorization**
* ইউজারকে অপ্রয়োজনীয় ডেটা ফিল্ড দেখানো বা পরিবর্তন করতে দেওয়া (আগের Excessive Data Exposure ও Mass Assignment-এর সমন্বয়)।
* **উদাহরণ:** প্রোফাইল আপডেটে `"role": "admin"` পাঠিয়ে অ্যাডমিন হয়ে যাওয়া।

### **৪. Unrestricted Resource Consumption**
* API রিকোয়েস্টে **Rate Limiting** বা সাইজ লিমিট না থাকা, যার ফলে হ্যাকার বিপুল রিকোয়েস্ট পাঠিয়ে সার্ভার ডাউন (**DoS**) বা বিল বাড়িয়ে দেয়।

### **৫. Broken Function Level Authorization**
* সাধারণ ইউজার যখন অ্যাডমিন ফাংশনের API Endpoint (যেমন: `DELETE /api/admin/user/5`) ব্যবহার করতে পারে।

### **৬. Unrestricted Access to Sensitive Business Flows**
* অটোমেশন বা বট দিয়ে ব্যবসার স্বাভাবিক ফ্লো অপব্যবহার করা (যেমন: একসাথে সব টিকিট বুক করে ফেলা বা কুপন স্প্যামিং)।

### **৭. Server-Side Request Forgery (SSRF)**
* API-তে দেওয়া কোনো URL যাচাই না করে সার্ভার নিজেই সেখানে রিকোয়েস্ট পাঠালে হ্যাকার ইন্টারনাল নেটওয়ার্ক স্ক্যান করতে পারে।

### **৮. Security Misconfiguration**
* ভুল সার্ভার/API কনফিগারেশন, যেমন: অপ্রয়োজনীয় HTTP মেথড চালু থাকা, ডিবাগ এরর দেখানো বা দুর্বল CORS পলিসি।

### **৯. Improper Inventory Management**
* পুরনো বা অপ্রচলিত API ভার্সন (যেমন `/v1/` চালু রাখা যখন `/v2/` নিরাপদ) এবং ডকুমেন্টেশনহীন Endpoint থেকে আক্রমণ।

### **১০. Unsafe Consumption of APIs**
* থার্ড-পার্টি API থেকে আসা ডেটা যাচাই (Validate/Sanitize) না করেই সরাসরি নিজেদের সিস্টেমে বিশ্বাস করে ব্যবহার করা।
