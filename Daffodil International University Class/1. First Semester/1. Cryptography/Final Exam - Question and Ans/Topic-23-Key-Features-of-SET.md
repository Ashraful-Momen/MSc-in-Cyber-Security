# Topic 23: Key Features of SET

**প্রশ্ন:** Secure Electronic Transaction (SET)-এর প্রধান বৈশিষ্ট্যগুলো (Key Features) এবং Dual Signature কী তা সংক্ষেপে লিখ।

---

## উত্তর

### ১. SET-এর ৭টি প্রধান বৈশিষ্ট্য (Key Features)
1. **Confidentiality of Information:** ক্রেতার কার্ড নম্বর ও পেমেন্ট তথ্য এনক্রিপ্ট থাকে, ফলে মার্চেন্ট বা হ্যাকার কার্ড নম্বর দেখতে পায় না।
2. **Integrity of Data:** প্রেরিত অর্ডার ও পেমেন্ট তথ্য পথে কেউ পরিবর্তন করতে পারে না (Digital Signature ব্যবহার হয়)।
3. **Cardholder Account Authentication:** মার্চেন্ট নিশ্চিত হতে পারে যে ক্রেতা বৈধ কার্ডহোল্ডার (X.509 v3 Certificate-এর মাধ্যমে)।
4. **Merchant Authentication:** ক্রেতা নিশ্চিত হতে পারে যে মার্চেন্ট বৈধ ও ব্যাংকের সাথে যুক্ত।
5. **Interoperability:** যেকোনো হার্ডওয়্যার, OS বা ব্রাউজারে কাজ করে।
6. **Trust via X.509 v3 Certificates:** প্রতিটি পক্ষ (Cardholder, Merchant, Payment Gateway) CA-এর সার্টিফিকেট দিয়ে যাচাইকৃত।
7. **Privacy via Dual Signature:** প্রয়োজনীয় তথ্য শুধু সংশ্লিষ্ট পক্ষের কাছেই সীমাবদ্ধ থাকে।

---

### ২. Dual Signature (ডুয়াল সিগনেচার) কী?
এটি SET-এর সবচেয়ে গুরুত্বপূর্ণ প্রযুক্তি, যা **Order Information (OI)** এবং **Payment Information (PI)**-কে একসাথে লিংক করে, কিন্তু এক পক্ষকে অন্য পক্ষের তথ্য দেখতে দেয় না:
$$\text{DS} = E\Big(PR_c,\; H\big[H(PI) \parallel H(OI)\big]\Big)$$
- এখানে $PR_c$ = ক্রেতার Private Key, $H(PI)$ = Payment-এর Hash, $H(OI)$ = Order-এর Hash।
- মার্চেন্ট $OI$ ও $H(PI)$ পায় (তাই $PI$ দেখতে পায় না), আর ব্যাংক $PI$ ও $H(OI)$ পায় (তাই $OI$ দেখতে পায় না), কিন্তু উভয়েই `DS` যাচাই করতে পারে।
