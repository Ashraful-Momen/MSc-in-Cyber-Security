# Topic 01: Authentication Functions Types

**প্রশ্ন:** Cryptography-তে ব্যবহৃত Authentication Function-এর প্রকারভেদগুলো চিত্র ও সমীকরণসহ সংক্ষেপে লিখ।

---

## উত্তর

Message Authentication-এর জন্য মূলত **৩ ধরনের Function** ব্যবহার করা হয়:

### ১. Message Encryption
সম্পূর্ণ মেসেজের Ciphertext নিজেই Authenticator হিসেবে কাজ করে।

- **Symmetric Encryption:** প্রেরক $A$ এবং গ্রাহক $B$ একই Secret Key $K$ ব্যবহার করে।
  $$C = E(K, M), \quad M = D(K, C)$$
  - *সুবিধা:* একই সাথে **Confidentiality** ও **Authentication** দেয়।

```text
Source A                                           Destination B
  M ---> [ E(K, M) ] --- Ciphertext ---> [ D(K, C) ] ---> M
```

- **Public-Key Encryption:**
  - **শুধু Authentication ও Signature:** $A$ তার Private Key ($PR_a$) দিয়ে Encrypt করে এবং $B$ তা $A$-এর Public Key ($PU_a$) দিয়ে Decrypt করে।
    $$C = E(PR_a, M)$$
  - **Confidentiality + Authentication + Signature:**
    $$C = E\big(PU_b,\; E(PR_a, M)\big)$$

---

### ২. Message Authentication Code (MAC)
Secret Key $K$ এবং মেসেজ $M$ ব্যবহার করে একটি **ছোট Fixed-size কোড** তৈরি করা হয়, যা মেসেজের সাথে পাঠানো হয়।
$$\text{MAC} = C(K, M)$$
- **যাচাই (Verification):** গ্রাহক $B$ প্রাপ্ত $M$ ও নিজস্ব $K$ দিয়ে আবার $C(K, M)$ বের করে এবং প্রাপ্ত MAC-এর সাথে মিলিয়ে দেখে। মিলে গেলে মেসেজটি আসল ও অপরিবর্তিত।

```text
Source A                                           Destination B
  M --+--> [ MAC: C(K, M) ]                          M --+--> [ MAC: C(K, M) ]
      |           |                                      |           |
      v           v                                      |           v
    [ M || C(K, M) ] ------------------------------------+----> [ Compare ]
```

---

### ৩. Hash Function
এটি যেকোনো দৈর্ঘ্যের মেসেজ $M$-কে একটি **Fixed-length Hash Value** ($h$ বা Message Digest)-এ রূপান্তর করে (এতে কোনো Key লাগে না)।
$$h = H(M)$$
- **বৈশিষ্ট্য:** এটি **One-way** (হ্যাশ থেকে মূল মেসেজ বের করা যায় না) এবং মেসেজের ১ বিট পরিবর্তন হলেও হ্যাশ পুরো বদলে যায়।

```text
Message M (যেকোনো দৈর্ঘ্য) ---> [ Hash Function H ] ---> h = H(M) (Fixed length)
```
