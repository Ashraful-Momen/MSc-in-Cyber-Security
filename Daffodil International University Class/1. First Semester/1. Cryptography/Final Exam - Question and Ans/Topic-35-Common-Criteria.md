# Topic 35: Common Criteria for IT Security Evaluation

**প্রশ্ন:** Common Criteria (CC) কী? এর মূল উপাদানসমূহ (PP, ST, TOE) এবং Evaluation Assurance Levels (EAL 1–7) সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Common Criteria (CC — ISO/IEC 15408) কী?
**Common Criteria** হলো কোনো কম্পিউটার সিস্টেম বা নিরাপত্তা পণ্যের (যেমন: OS, Firewall, Smart Card) নিরাপত্তা মান যাচাই ও মূল্যায়নের একটি আন্তর্জাতিক স্ট্যান্ডার্ড।

---

### ২. Common Criteria-এর মূল উপাদানসমূহ
1. **TOE (Target of Evaluation):** যে সফটওয়্যার বা হার্ডওয়্যার পণ্যটি যাচাই করা হচ্ছে।
2. **PP (Protection Profile):** ব্যবহারকারী বা ইন্ডাস্ট্রির পক্ষ থেকে পণ্যের জন্য **সাধারণ নিরাপত্তা চাহিদা** (Requirements)-এর তালিকা।
3. **ST (Security Target):** নির্মাতা প্রতিষ্ঠানের দেওয়া ডকুমেন্ট, যেখানে নির্দিষ্ট পণ্যটি (TOE) কীভাবে নিরাপত্তা চাহিদা পূরণ করে তার বিস্তারিত থাকে।
4. **SFR (Security Functional Requirements):** পণ্যটির নিরাপত্তা ফাংশন (যেমন Authentication, Encryption, Audit)।
5. **SAR (Security Assurance Requirements):** পণ্যটি কতটা নির্ভরযোগ্যভাবে তৈরি ও টেস্ট করা হয়েছে তা যাচাইয়ের শর্ত।

---

### ৩. Evaluation Assurance Levels (EAL 1 থেকে EAL 7)
পণ্যটি কত গভীরভাবে পরীক্ষা করা হয়েছে তা **EAL 1 থেকে EAL 7** স্কেলে প্রকাশ করা হয়:
- **EAL 1:** Functionally tested (মৌলিক ফাংশনাল টেস্ট)।
- **EAL 2:** Structurally tested।
- **EAL 3:** Methodically tested and checked।
- **EAL 4:** Methodically designed, tested, and reviewed *(বাণিজ্যিক সফটওয়্যারে সবচেয়ে প্রচলিত)*।
- **EAL 5:** Semiformally designed and tested।
- **EAL 6:** Semiformally verified design and tested।
- **EAL 7:** Formally verified design and tested *(সর্বোচ্চ নিরাপত্তা, সামরিক/উচ্চ সংবেদনশীল সিস্টেমে)*।
