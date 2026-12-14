# Topic 03: Basic Uses of Message Authentication Code (MAC)

**প্রশ্ন:** MAC কী? চিত্র ও সমীকরণসহ MAC-এর ৩টি মৌলিক ব্যবহার (Basic Uses) লিখ।

---

## উত্তর

**MAC (Message Authentication Code):** Secret Key $K$ এবং মেসেজ $M$ থেকে তৈরি একটি ছোট Fixed-size কোড:
$$\text{MAC} = C(K, M)$$
- এটি **Many-to-One** ফাংশন (অর্থাৎ রিভার্স বা ডিক্রিপ্ট করা যায় না)।
- *গাণিতিক উদাহরণ:* $100$-bit মেসেজ ($2^{100}$ টি) ও $10$-bit MAC ($2^{10}$ টি) হলে, গড়ে প্রতিটি MAC তৈরি হতে পারে $\frac{2^{100}}{2^{10}} = 2^{90}$ টি ভিন্ন মেসেজ থেকে।

---

### MAC-এর ৩টি মৌলিক ব্যবহার

#### (ক) শুধু Message Authentication
- প্রেরক $A$ মেসেজ $M$-এর সাথে $C(K, M)$ যোগ করে সরাসরি পাঠিয়ে দেয় (কোনো Encryption নেই)।
- **সুবিধা:** Authentication ও Integrity দেয়, তবে Confidentiality দেয় না।

```text
Source A                                      Destination B
  M --+--> [ C(K) ] --> C(K, M)                 M --+--> [ C(K) ]
      |                    |                        |       |
      v                    v                        v       v
    [ M || C(K, M) ] -----------------------------> [ Compare ]
```

---

#### (খ) Authentication + Confidentiality (Plaintext-এর সাথে যুক্ত)
- এখানে ২টি আলাদা Key লাগে: MAC-এর জন্য $K_1$ এবং Encryption-এর জন্য $K_2$।
- প্রথমে Plaintext $M$-এর MAC বের করা হয়, তারপর $[M \parallel C(K_1, M)]$ পুরোটাকে $K_2$ দিয়ে **Encrypt** করা হয়:
  $$Y = E\big(K_2,\; [M \parallel C(K_1, M)]\big)$$
- **সুবিধা:** Authentication সরাসরি Plaintext-এর সাথে যুক্ত থাকায় এটি সবচেয়ে বেশি ব্যবহৃত হয়।

```text
Source A                                                Destination B
  M --+--> [ C(K1) ] --> C(K1,M)                          +--> M
      |                    |                              |
      v                    v                              |
  [ M || C(K1,M) ] --> [ E(K2) ] --- Y ---> [ D(K2) ] ----+--> [ C(K1) ] --> [ Compare ]
```

---

#### (গ) Authentication + Confidentiality (Ciphertext-এর সাথে যুক্ত)
- প্রথমে $M$-কে $K_2$ দিয়ে Encrypt করা হয়, তারপর সেই **Ciphertext**-এর ওপর $K_1$ দিয়ে MAC বের করে যোগ করা হয়:
  $$E(K_2, M) \;\parallel\; C\big(K_1,\; E(K_2, M)\big)$$
- **সুবিধা:** গ্রাহক Decrypt করার আগেই MAC যাচাই করে ভুয়া মেসেজ বাদ দিতে পারে।

```text
Source A                                                Destination B
  M --> [ E(K2) ] --> E(K2, M) --+                +--> [ D(K2) ] --> M
                                 |                |
                                 v                |
                            [ C(K1) ]             |
                                 |                |
                                 v                |
            [ E(K2,M) || C(K1, E(K2,M)) ] --------+--> [ C(K1) ] --> [ Compare ]
```
