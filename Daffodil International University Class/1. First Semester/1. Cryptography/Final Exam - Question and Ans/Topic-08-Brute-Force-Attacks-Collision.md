# Topic 08: Brute-Force Attacks (Collision)

**প্রশ্ন:** Hash Function-এর ওপর Brute-Force Attack বলতে কী বোঝায়? Collision Attack-এর জন্য কতটুকু প্রচেষ্টা (effort) লাগে তা Preimage Attack-এর সাথে তুলনা করে সংক্ষেপে লিখ।

---

## উত্তর

### ১. Brute-Force Attack কী?
Brute-Force Attack অ্যালগরিদমের ভেতরের গঠনের ওপর নির্ভর করে না; এটি **শুধুমাত্র Hash Value-এর Bit Length ($m$)**-এর ওপর নির্ভর করে। আক্রমণকারী র‍্যান্ডমলি বিভিন্ন ইনপুট দিয়ে সঠিক Hash বের করার চেষ্টা করে।

---

### ২. Brute-Force Attack-এর প্রকারভেদ ও গাণিতিক হিসাব ($m$-bit Hash-এর জন্য)

#### (ক) Preimage এবং Second Preimage Attack
- **লক্ষ্য:** নির্দিষ্ট একটি Hash $h$ (বা মেসেজ $x$) দেওয়া থাকলে, এমন একটি $y$ খুঁজে বের করা যেন $H(y) = h$ (বা $H(y) = H(x)$) হয়।
- **প্রয়োজনীয় প্রচেষ্টা (Effort):**
  $$\text{Effort} \propto 2^m \quad (\text{গড়ে } 2^{m-1} \text{ বার চেষ্টা})$$

#### (খ) Collision Attack
- **লক্ষ্য:** যেকোনো দুটি ভিন্ন মেসেজ $x$ এবং $y$ ($x \neq y$) খুঁজে বের করা যেন তাদের Hash সমান হয়:
  $$H(x) = H(y)$$
- **প্রয়োজনীয় প্রচেষ্টা (Birthday Paradox অনুযায়ী):**
  $$\text{Effort} \propto \sqrt{2^m} = 2^{m/2}$$
  *(এটি Preimage Attack-এর চেয়ে অনেক কম সময়ে করা সম্ভব।)*

```text
  Preimage / 2nd Preimage:   নির্দিষ্ট h দেওয়া আছে ---> y খোঁজা (H(y) = h)     ---> Effort: 2^m
  Collision Attack:          যেকোনো দুটি x ≠ y খোঁজা (H(x) = H(y))            ---> Effort: 2^(m/2)
```

---

### ৩. বাস্তব উদাহরণ ও নিরাপত্তা তুলনা
যেহেতু Collision Resistance-এর শক্তি **$2^{m/2}$** দিয়ে মাপা হয়, তাই $m$-এর মান বড় হওয়া জরুরি:

| Hash Size ($m$) | উদাহরণ | Collision Effort ($2^{m/2}$) | বাস্তব অবস্থা |
| :--- | :--- | :--- | :--- |
| **128-bit** | MD5 | $2^{64}$ | অনিরাপদ (২৪ দিনে ভাঙা সম্ভব) |
| **160-bit** | SHA-1 | $2^{80}$ | বর্তমানে দুর্বল |
| **256-bit** | SHA-256 | $2^{128}$ | নিরাপদ |
| **512-bit** | SHA-512 | $2^{256}$ | অত্যন্ত নিরাপদ |

---

### ৪. সংক্ষিপ্ত তুলনা টেবিল

| Attack-এর ধরন | কী খুঁজতে হয়? | প্রয়োজনীয় Effort ($m$-bit Hash) |
| :--- | :--- | :---: |
| **Preimage Resistant** | $H(y) = h$ | $2^m$ |
| **Second Preimage Resistant** | $H(y) = H(x)$ (যেখানে $y \neq x$) | $2^m$ |
| **Collision Resistant** | $H(x) = H(y)$ (যেখানে $x \neq y$) | **$2^{m/2}$** |
