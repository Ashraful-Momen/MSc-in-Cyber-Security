# Topic 02: Internal and External Error Control

**প্রশ্ন:** Internal এবং External Error Control-এর মধ্যে পার্থক্য চিত্র ও সমীকরণসহ সংক্ষেপে লিখ।

---

## উত্তর

মেসেজটি আসল নাকি এলোমেলো (random) বিট, তা বোঝার জন্য মেসেজের সাথে একটি Error-detecting code বা **FCS (Frame Check Sequence)** যোগ করা হয়, যাকে $F(M)$ দিয়ে প্রকাশ করা হয়। Encryption ($E$) ও FCS ($F$)-এর ক্রম অনুযায়ী এটি ২ প্রকার:

---

### ১. Internal Error Control
- **পদ্ধতি:** প্রথমে Plaintext $M$-এর ওপর FCS ($F(M)$) বের করে মেসেজের সাথে যোগ করা হয়, তারপর পুরোটাকে Secret Key $K$ দিয়ে **Encrypt** করা হয়।
- **সমীকরণ:**
  $$C = E\big(K,\; [M \parallel F(M)]\big)$$
- **সুবিধা:** Key $K$ ছাড়া কেউ ভুয়া মেসেজ ও সঠিক FCS একসাথে তৈরি করতে পারবে না ($n$-bit FCS-এর জন্য র‍্যান্ডমলি মিলার সম্ভাবনা মাত্র $2^{-n}$)। তাই এটি **Confidentiality ও Authentication দুটোই দেয়**।

```text
Source A                                                  Destination B
  M --+--> [ F ] --> F(M)                                   +--> M
      |               |                                     |
      v               v                                     |
  [ M || F(M) ] --> [ E(K) ] --> E(K,[M||F(M)]) --> [ D(K) ]+--> [ F ] --> [ Compare ]
```

---

### ২. External Error Control
- **পদ্ধতি:** প্রথমে $M$-কে Key $K$ দিয়ে **Encrypt** করা হয়, তারপর প্রাপ্ত Ciphertext-এর ওপর FCS ($F$) বের করে বাইরে যোগ করা হয়।
- **সমীকরণ:**
  $$C_{\text{ext}} = E(K, M) \;\parallel\; F\big(E(K, M)\big)$$
- **অসুবিধা:** $F$ ব্যবহারে কোনো Key লাগে না। তাই আক্রমণকারী যেকোনো ভুয়া ডেটা $X$ বানিয়ে নিজেই $F(X)$ যোগ করে পাঠাতে পারে। ফলে এটি **Authentication দেয় না** (শুধু Confidentiality ও ট্রান্সমিশন এরর চেক করে)।

```text
Source A                                                  Destination B
  M --> [ E(K) ] --> E(K,M) --+                     +--> [ D(K) ] --> M
                              |                     |
                              v                     |
                          [ F ] --> F(E(K,M))       |
                              |                     |
                              v                     |
                    [ E(K,M) || F(E(K,M)) ] --------+--> [ F ] --> [ Compare ]
```

---

### মূল পার্থক্য (এক নজরে)

| বিষয় | Internal Error Control | External Error Control |
| :--- | :--- | :--- |
| **ক্রম (Order)** | আগে $F$, পরে Encryption ($E$) | আগে Encryption ($E$), পরে $F$ |
| **সমীকরণ** | $E(K, [M \parallel F(M)])$ | $E(K, M) \parallel F(E(K, M))$ |
| **Authentication দেয়?** | **হ্যাঁ** | **না** |
