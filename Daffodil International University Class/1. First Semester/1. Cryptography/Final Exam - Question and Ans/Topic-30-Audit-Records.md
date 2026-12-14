# Topic 30: Audit Records

**প্রশ্ন:** Intrusion Detection-এ Audit Records-এর ভূমিকা কী? Native Audit Records এবং Detection-Specific Audit Records-এর মধ্যে পার্থক্য সংক্ষেপে লিখ।

---

## উত্তর

### ১. Audit Records কী?
**Audit Record** হলো সিস্টেমে ঘটা প্রতিটি কাজের (যেমন: লগইন, ফাইল অ্যাক্সেস, প্রোগ্রাম রান) লিখিত লগ বা রেকর্ড। এটি Intrusion Detection System (IDS)-এর মূল ভিত্তি বা কাঁচামাল।

---

### ২. Audit Records-এর ২টি ধরন

1. **Native Audit Records:**
   - আধুনিক প্রায় সব Multi-user OS (Windows, Linux)-এ আগে থেকেই বিল্ট-ইন থাকে।
   - *সুবিধা:* আলাদা কোনো সফটওয়্যার বা খরচ ছাড়াই পাওয়া যায়।
   - *অসুবিধা:* অনেক সময় IDS-এর প্রয়োজনীয় ফরম্যাট বা বিস্তারিত তথ্য এতে থাকে না।

2. **Detection-Specific Audit Records:**
   - শুধুমাত্র Intrusion Detection-এর জন্যই বিশেষভাবে তৈরি করা হয়, যাতে ঠিক দরকারি তথ্য (যেমন: নেটওয়ার্ক প্যাকেট, নির্দিষ্ট সিস্টেম কল) পাওয়া যায়।
   - *সুবিধা:* IDS-এর জন্য অত্যন্ত কার্যকর ও নিখুঁত।
   - *অসুবিধা:* সিস্টেমে অতিরিক্ত **Overhead** (CPU/Memory/Storage খরচ) তৈরি করে।

---

### ৩. Audit Record Analysis-এর মূল মেট্রিক্স
স্ট্যাটিস্টিক্যাল IDS-এ Audit Record থেকে মূলত ৩ ধরনের মেট্রিক্স বিশ্লেষণ করা হয়:
- **Counter:** নির্দিষ্ট সময়ে কোনো ইভেন্ট কতবার ঘটেছে।
- **Gauge:** কোনো রিসোর্সের বর্তমান মান (যেমন: লগইন ইউজার সংখ্যা)।
- **Interval Timer:** দুটি ইভেন্টের মধ্যবর্তী সময়।
