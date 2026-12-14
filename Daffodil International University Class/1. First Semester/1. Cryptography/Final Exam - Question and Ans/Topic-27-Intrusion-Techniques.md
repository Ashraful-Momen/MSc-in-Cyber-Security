# Topic 27: Intrusion Techniques

**প্রশ্ন:** Intrusion Techniques কী? একটি সিস্টেমে অনুপ্রবেশের সাধারণ ধাপসমূহ এবং Password Guessing ও Password Capture পদ্ধতিগুলো সংক্ষেপে লিখ।

---

## উত্তর

### ১. Intrusion-এর মূল লক্ষ্য ও ৪টি ধাপ
**Intrusion**-এর মূল লক্ষ্য হলো কোনো সিস্টেমে অননুমোদিত প্রবেশ (Access) পাওয়া বা নিজের Privilege বাড়ানো (প্রায়ই পাসওয়ার্ড চুরির মাধ্যমে)।
- **৪টি ধাপ (Basic Attack Methodology):**
  1. **Target Acquisition & Information Gathering:** টার্গেট সিস্টেমের তথ্য সংগ্রহ।
  2. **Initial Access:** কোনো দুর্বলতা বা পাসওয়ার্ড দিয়ে প্রাথমিক প্রবেশ।
  3. **Privilege Escalation:** সাধারণ ইউজার থেকে Admin/Root ক্ষমতা নেওয়া।
  4. **Covering Tracks:** লগ মুছে নিজের চিহ্ন লুকানো।

---

### ২. Password Guessing (পাসওয়ার্ড অনুমান করা)
আক্রমণকারী ইউজারের Login ID জেনে নিয়ে বিভিন্নভাবে পাসওয়ার্ড অনুমান করে:
- Default বা ছোট পাসওয়ার্ড চেষ্টা করা।
- Dictionary Attack (সাধারণ শব্দ) বা ইউজারের ব্যক্তিগত তথ্য (নাম, জন্মতারিখ, ফোন নম্বর) ব্যবহার।
- **Exhaustive / Brute-Force Search:** সব সম্ভাব্য কম্বিনেশন চেষ্টা করা (অথবা চুরি করা Password File-এর ওপর অফলাইনে চেষ্টা)।

---

### ৩. Password Capture (পাসওয়ার্ড চুরি করা)
- **Shoulder Surfing:** ইউজার টাইপ করার সময় পেছন থেকে দেখা।
- **Trojan Horse / Keylogger:** নকল প্রোগ্রাম দিয়ে পাসওয়ার্ড সংগ্রহ করা।
- **Network Sniffing:** অনিরাপদ প্রোটোকল (Telnet, FTP, HTTP) মনিটর করে পাসওয়ার্ড ধরা।
- **Cached/Recorded Info:** ব্রাউজার হিস্ট্রি বা সেভ করা তথ্য থেকে পাসওয়ার্ড বের করা।
