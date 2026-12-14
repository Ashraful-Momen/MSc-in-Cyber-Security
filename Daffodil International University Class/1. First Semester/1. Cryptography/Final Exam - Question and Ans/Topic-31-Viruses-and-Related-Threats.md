# Topic 31: Viruses and Related Threats

**প্রশ্ন:** Computer Virus কী? Virus-এর ৪টি ধাপ (Operation Phases) এবং বিভিন্ন ধরনের Malicious Software (Backdoor, Logic Bomb, Trojan Horse, Worm, Zombie) সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Computer Virus ও ৪টি Operation Phase
**Virus** হলো এমন একটি **Self-replicating (স্বয়ংক্রিয়ভাবে কপি তৈরিকারী)** ক্ষতিকর কোড, যা অন্য কোনো বৈধ প্রোগ্রামের সাথে যুক্ত হয়ে নিজেকে ছড়ায় এবং গোপন ক্ষতি (Payload) করে।
- **Virus-এর ৪টি ধাপ:**
  1. **Dormant Phase (সুপ্ত অবস্থা):** ভাইরাস নিষ্ক্রিয় থাকে এবং কোনো নির্দিষ্ট শর্ত বা ইভেন্টের জন্য অপেক্ষা করে।
  2. **Propagation Phase (বিস্তার):** নিজেকে কপি করে অন্য প্রোগ্রাম বা ডিস্কে ছড়িয়ে দেয়।
  3. **Triggering Phase (সক্রিয় হওয়া):** নির্দিষ্ট তারিখ, সময় বা ইউজারের কাজে ভাইরাসটি সক্রিয় হয়।
  4. **Execution Phase (কার্যকর হওয়া):** মূল ক্ষতিকর কাজ (Payload — যেমন ফাইল মুছে ফেলা) সম্পন্ন করে।

---

### ২. Malicious Software-এর শ্রেণিবিভাগ

```text
Malicious Software
  ├── Needs Host Program: Backdoor, Logic Bomb, Trojan Horse, Virus
  └── Independent (No Host): Worm, Zombie
```

1. **Backdoor / Trapdoor:** প্রোগ্রামের গোপন প্রবেশপথ, যা দিয়ে স্বাভাবিক পাসওয়ার্ড ছাড়াই ভেতরে ঢোকা যায়।
2. **Logic Bomb:** বৈধ প্রোগ্রামে লুকানো কোড, যা নির্দিষ্ট শর্ত (যেমন: নির্দিষ্ট তারিখ বা কোনো ফাইল মুছলে) পূরণ হলে ক্ষতি করে।
3. **Trojan Horse:** দেখতে আকর্ষণীয় ও দরকারি প্রোগ্রাম (যেমন গেম বা সফটওয়্যার আপডেট), কিন্তু ভেতরে গোপন ক্ষতিকর কোড থাকে।
4. **Worm:** এটি **স্বাধীন প্রোগ্রাম** (কোনো হোস্ট ফাইলের সাথে যুক্ত না হয়েই নেটওয়ার্ক দিয়ে নিজে নিজে দ্রুত ছড়ায়, যেমন: Morris Worm, Code Red)।
5. **Zombie:** গোপনে আক্রান্ত কম্পিউটারের দখল নিয়ে পরোক্ষভাবে অন্য সিস্টেমে (যেমন DDoS) আক্রমণ চালায়।
