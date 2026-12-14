# Topic 24: Purchase Request (SET)

**প্রশ্ন:** SET-এ Purchase Request প্রক্রিয়া এবং ক্রেতা ও মার্চেন্টের মধ্যে Dual Signature-এর ব্যবহার চিত্রসহ সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Purchase Request প্রক্রিয়ার ৪টি ধাপ
ক্রেতা (Cardholder) অনলাইনে পণ্য নির্বাচন করার পর Purchase Request সম্পন্ন করে:
1. **Initiate Request & Response:** ক্রেতা মার্চেন্টের কাছে রিকোয়েস্ট পাঠায়; মার্চেন্ট তার নিজের এবং Payment Gateway-এর **Certificate** ও একটি ইউনিক `Transaction ID` ফেরত পাঠায়।
2. **Purchase Request পাঠানো (Cardholder $\rightarrow$ Merchant):** ক্রেতা দুটি তথ্য তৈরি করে:
   - **Order Information (OI):** মার্চেন্টের জন্য (পণ্য, দাম)।
   - **Payment Information (PI):** Payment Gateway-এর জন্য (কার্ড নম্বর, মেয়াদ)—যা Gateway-এর Public Key ($PU_{\text{PG}}$) ও Session Key ($K_s$) দিয়ে **Encrypt** করা থাকে।
   - **Dual Signature (DS):** উভয়ের Hash মিলিয়ে ক্রেতার Private Key ($PR_c$) দিয়ে সাইন করা হয়:
     $$\text{DS} = E\Big(PR_c,\; H\big[H(PI) \parallel H(OI)\big]\Big)$$
3. **Merchant-কর্তৃক যাচাই:** মার্চেন্ট $OI$ ও $H(PI)$ ব্যবহার করে `DS` যাচাই করে:
   $$D(PU_c, \text{DS}) \stackrel{?}{=} H\big[H(PI) \parallel H(OI)\big]$$
   *(সঠিক হলে মার্চেন্ট নিশ্চিত হয় অর্ডারটি বৈধ ক্রেতার, কিন্তু ক্রেতার কার্ড নম্বর জানতে পারে না।)*
4. **Purchase Response:** মার্চেন্ট অর্ডার কনফার্মেশন পাঠায় (পেমেন্ট অনুমোদনের পর)।

---

### ২. চিত্র: Cardholder-এর Purchase Request তৈরি

```text
PI (Payment Info) ---> [ H ] ---> H(PI) --+
                                          |--> [ || ] --> [ H ] --> [ E(PR_c) ] --> DS
OI (Order Info) -----> [ H ] ---> H(OI) --+
                                                |
PI ---> [ Encrypt with K_s & PU_PG ] -----------+---> Merchant-কে পাঠানো হয়:
                                                      { Encrypted PI, OI, DS, H(PI) }
```
