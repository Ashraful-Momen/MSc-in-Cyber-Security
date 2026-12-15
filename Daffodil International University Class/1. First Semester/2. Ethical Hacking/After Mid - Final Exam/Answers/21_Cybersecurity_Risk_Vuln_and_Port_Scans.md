# ২১. Cybersecurity Risk, Risk Management এবং Vulnerability ও Port Scan

*(PGDIT 123 Q3a এবং Q3b এর জন্য)*

## ১. Cybersecurity Risk এবং Risk Management

### **Cybersecurity Risk কী?**
* কোনো **Threat** যখন সিস্টেমের **Vulnerability** কাজে লাগিয়ে প্রতিষ্ঠানের সম্পদের (Assets) ক্ষতি করে, সেই ক্ষতির **সম্ভাবনা ও প্রভাবকেই (Likelihood × Impact)** Cybersecurity Risk বলে।

### **Risk Management এর ৪টি ধাপ:**
1. **Risk Identification:** সিস্টেমের অ্যাসেট, থ্রেট ও দুর্বলতা চিহ্নিত করা।
2. **Risk Assessment:** ঝুঁকির মাত্রা (High/Medium/Low) ও আর্থিক প্রভাব হিসাব করা।
3. **Risk Treatment (Mitigation):** ঝুঁকি কমানোর ব্যবস্থা নেওয়া (**Mitigate/Fix**, **Avoid**, **Transfer/Insurance**, অথবা **Accept**)।
4. **Monitoring & Review:** নিয়মিত মনিটর ও আপডেট করা।

---

## ২. Vulnerability Scan এর প্রকারভেদ
* **Network-Based Scan:** নেটওয়ার্কের খোলা পোর্ট, ফায়ারওয়াল ভুল ও দুর্বল সার্ভিস খোঁজে (যেমন: `Nessus`, `OpenVAS`)।
* **Host-Based Scan:** নির্দিষ্ট সার্ভার বা পিসির ভেতরের OS প্যাচ, কনফিগারেশন ও ফাইল পারমিশন পরীক্ষা করে।
* **Web Application Scan:** SQLi, XSS, CSRF-এর মতো ওয়েব বাগ খোঁজে (যেমন: `OWASP ZAP`, `Nikto`)।
* **Authenticated vs. Unauthenticated Scan:** লগইন তথ্য দিয়ে গভীর পরীক্ষা (Authenticated) বনাম বাইরে থেকে হ্যাকারের দৃষ্টিতে পরীক্ষা (Unauthenticated)।

---

## ৩. Port Scan এর প্রকারভেদ (Nmap Techniques)

```text
1. TCP Connect (-sT): Client --SYN--> Server <--SYN/ACK-- Client --ACK--> (Complete, Logged)
2. SYN Stealth (-sS): Client --SYN--> Server <--SYN/ACK-- Client --RST--> (Half-Open, Fast)
```

* **TCP Connect Scan (`-sT`):** পূর্ণাঙ্গ 3-Way Handshake করে পোর্ট খোলা আছে কি না দেখে (লগ হয়)।
* **SYN / Half-Open Scan (`-sS`):** হ্যান্ডশেক সম্পূর্ণ না করেই `RST` পাঠায়; খুব দ্রুত ও তুলনামূলক গোপন।
* **FIN / Xmas / NULL Scan:** অস্বাভাবিক TCP ফ্ল্যাগ পাঠিয়ে ফায়ারওয়াল এড়িয়ে পোর্ট স্ট্যাটাস বোঝার চেষ্টা করে।
* **UDP Scan (`-sU`):** DNS (53), SNMP (161)-এর মতো UDP পোর্ট স্ক্যান করে।
