# Topic 32: Digital Immune System

**প্রশ্ন:** Digital Immune System কী? চিত্রসহ এর স্বয়ংক্রিয় কার্যপ্রণালী সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Digital Immune System কী?
**Digital Immune System** (IBM কর্তৃক উন্নত) হলো মানুষের রোগ প্রতিরোধ ক্ষমতার মতো একটি স্বয়ংক্রিয় অ্যান্টি-ভাইরাস ব্যবস্থা, যা মানুষের হস্তক্ষেপ ছাড়াই ইন্টারনেটে ছড়ানো নতুন ভাইরাস শনাক্ত করে, বিশ্লেষণ করে এবং দ্রুত সব সিস্টেমে প্রতিষেধক (Signature/Patch) পাঠিয়ে দেয়।

---

### ২. কার্যপ্রণালীর ধাপসমূহ (চিত্রসহ)
1. কোনো ইউজারের কম্পিউটারে থাকা মনিটরিং প্রোগ্রাম সন্দেহজনক বা নতুন ভাইরাস শনাক্ত করে।
2. আক্রান্ত ফাইলটি এনক্রিপ্ট করে কেন্দ্রীয় **Administrative Machine**-এ পাঠানো হয়।
3. **Virus Analysis Machine** একটি নিরাপদ (Sandboxed) পরিবেশে ভাইরাসটি চালিয়ে এর **Signature** ও সমাধান (Prescription) তৈরি করে।
4. তৈরি করা নতুন **Signature ও Cure** মূল সার্ভারে আপডেট হয় এবং ইন্টারনেটের মাধ্যমে সব ক্লায়েন্ট কম্পিউটারে ডাউনলোড হয়ে ভাইরাসটি ধ্বংস করে।

```text
[ Infected Client ] --- (1) Send Sample ---> [ Admin Machine ]
         ^                                          |
         |                                    (2) Analyze
         |                                          v
 (4) Auto-Update Cure <--------------------- [ Virus Analysis Machine ]
   to All Clients                            (3) Create Signature & Cure
```
