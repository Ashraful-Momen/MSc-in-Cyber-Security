# Topic 26: Payment Authorization (SET)

**প্রশ্ন:** SET-এ Payment Authorization প্রক্রিয়াটি চিত্রসহ সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Payment Authorization কী?
ক্রেতার কাছ থেকে Purchase Request পাওয়ার পর, মার্চেন্ট **Payment Gateway**-এর কাছ থেকে নিশ্চিত হয় যে ক্রেতার কার্ডে পর্যাপ্ত ব্যালেন্স আছে এবং ট্রানজেকশনটি অনুমোদিত।

---

### ২. Payment Authorization-এর ৪টি ধাপ
1. **Authorization Request (Merchant $\rightarrow$ Payment Gateway):**
   - মার্চেন্ট একটি `Authorization Request` তৈরি করে (Transaction ID, টাকার পরিমাণ) এবং নিজের Private Key ($PR_m$) দিয়ে Sign করে।
   - এর সাথে ক্রেতার পাঠানো **Encrypted PI**, **Dual Signature (DS)** এবং **$H(OI)$** যুক্ত করে Payment Gateway-তে পাঠায়।
2. **Payment Gateway-কর্তৃক যাচাই:**
   - Gateway মার্চেন্ট ও ক্রেতার সার্টিফিকেট এবং Signature যাচাই করে।
   - Gateway নিজের Private Key দিয়ে Encrypted PI ডিক্রিপ্ট করে কার্ডের তথ্য নেয় এবং $H(OI)$ দিয়ে **Dual Signature (DS)** মিলিয়ে নিশ্চিত হয় যে ক্রেতা ও মার্চেন্ট একই ট্রানজেকশনে রাজি:
     $$D(PU_c, \text{DS}) \stackrel{?}{=} H\big[H(PI) \parallel H(OI)\big]$$
3. **Issuer Bank অনুমোদন:**
   - Gateway ক্রেতার ব্যাংক (Issuer)-এর কাছে পেমেন্ট অনুমোদন চায়।
4. **Authorization Response (Payment Gateway $\rightarrow$ Merchant):**
   - ব্যাংক অনুমোদন দিলে Gateway একটি স্বাক্ষরিত `Authorization Response` ও **Capture Token** মার্চেন্টকে পাঠায়।

---

### ৩. চিত্র: SET Payment Authorization

```text
+------------+  (1) Auth Req + Encrypted PI + DS + H(OI)  +-----------------+
|  Merchant  | -----------------------------------------> | Payment Gateway | <---> [ Issuer Bank ]
| (বিক্রেতা)  | <----------------------------------------- |                 |       (Approve)
+------------+  (4) Auth Response + Capture Token         +-----------------+
```
