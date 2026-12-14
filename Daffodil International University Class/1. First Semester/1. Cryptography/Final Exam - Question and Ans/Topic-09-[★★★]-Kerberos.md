# Topic 09: Kerberos `★★★`

**প্রশ্ন:** Kerberos কী? এর উদ্দেশ্য, শর্তসমূহ (Requirements), মূল উপাদান এবং Kerberos v4 ও v5-এর পার্থক্য সংক্ষেপে লিখ।

---

## উত্তর

### ১. Kerberos কী?
**Kerberos** হলো MIT (Massachusetts Institute of Technology) কর্তৃক তৈরি একটি **Trusted Third-Party Authentication Protocol**। এটি একটি ডিস্ট্রিবিউটেড নেটওয়ার্কে **Symmetric (Private-Key) Cryptography** ব্যবহার করে ক্লায়েন্ট ও সার্ভারের মধ্যে নিরাপদ Authentication নিশ্চিত করে (Needham-Schroeder প্রোটোকলের ওপর ভিত্তি করে তৈরি; বর্তমানে Version 4 ও Version 5 ব্যবহৃত হয়)।

---

### ২. Kerberos-এর ৪টি মূল শর্ত (Requirements)
1. **Secure (নিরাপদ):** নেটওয়ার্কে কেউ প্যাসিভ বা অ্যাক্টিভ আক্রমণ করে অন্যের পরিচয় চুরি করতে পারবে না।
2. **Reliable (নির্ভরযোগ্য):** সিস্টেমটি সর্বদা সচল থাকতে হবে (ব্যাকআপ সার্ভারসহ)।
3. **Transparent (স্বচ্ছ):** ইউজার শুধু একবার পাসওয়ার্ড দিয়ে লগইন করবে; বাকি Authentication ব্যাকগ্রাউন্ডে স্বয়ংক্রিয়ভাবে হবে।
4. **Scalable (বিস্তারযোগ্য):** প্রচুর সংখ্যক ক্লায়েন্ট ও সার্ভার যুক্ত হলেও সিস্টেম সঠিকভাবে কাজ করবে।

---

### ৩. Kerberos-এর ৩টি মূল উপাদান
1. **Authentication Server (AS):** ইউজারের পরিচয় যাচাই করে এবং **Ticket-Granting Ticket (TGT)** প্রদান করে (প্রতি সেশনে ১ বার)।
2. **Ticket-Granting Server (TGS):** ইউজারের TGT যাচাই করে নির্দিষ্ট সার্ভিসের জন্য **Service-Granting Ticket** প্রদান করে।
3. **Application Server (V):** ক্লায়েন্টের Service Ticket যাচাই করে মূল সার্ভিস দেয়।

---

### ৪. Kerberos v4 বনাম Kerberos v5 `[★★★]`

| বিষয় | Kerberos v4 | Kerberos v5 |
| :--- | :--- | :--- |
| **Encryption** | শুধু DES ব্যবহার করে | যেকোনো Encryption (AES, 3DES ইত্যাদি) |
| **Ticket Lifetime** | সীমিত (সর্বোচ্চ ~২১ ঘণ্টা) | ইচ্ছামতো দীর্ঘ সময় |
| **Network Protocol** | শুধু IPv4 | যেকোনো নেটওয়ার্ক প্রোটোকল |
| **Inter-Realm Auth** | জটিল | সহজ ও নিরাপদ (Hierarchical Realms) |
