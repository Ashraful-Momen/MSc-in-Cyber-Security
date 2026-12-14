# Topic 14: X.509 Authentication Service

**প্রশ্ন:** X.509 Authentication Service কী? এটি কীভাবে কাজ করে এবং এর মূল বৈশিষ্ট্যগুলো চিত্রসহ সংক্ষেপে লিখ।

---

## উত্তর

### ১. X.509 Authentication Service কী?
- **X.509** হলো ITU-T (সাবেক CCITT)-এর **X.500 Directory Service** স্ট্যান্ডার্ডের একটি অংশ, যা ইউজারদের Authentication-এর জন্য একটি সর্বজনীন ফ্রেমওয়ার্ক দেয়।
- এর মূল ভিত্তি হলো **Public-Key Cryptography** এবং **Digital Signature** (কোনো নির্দিষ্ট অ্যালগরিদম বাধ্যতামূলক নয়, তবে সাধারণত RSA বা DSA ব্যবহৃত হয়)।
- এটি বর্তমানে **SSL/TLS, IPsec, এবং S/MIME**-এ ব্যাপকভাবে ব্যবহৃত হয়।

---

### ২. X.509 কীভাবে কাজ করে?
1. **Certificate তৈরি (CA দ্বারা):** একটি বিশ্বস্ত **Certification Authority (CA)** ইউজারের পরিচয় ও Public Key ($PU_{\text{Bob}}$)-এর ওপর Hash চালিয়ে নিজের Private Key ($PR_{\text{CA}}$) দিয়ে **Digital Signature** তৈরি করে একটি **X.509 Certificate** বানায়।
   $$\text{Signature} = E\big(PR_{\text{CA}},\; H(\text{Certificate Info})\big)$$
2. **Directory-তে সংরক্ষণ:** সার্টিফিকেটটি X.500 Directory-তে রাখা হয়।
3. **যাচাই (Verification):** যেকোনো ইউজার (যেমন Alice) CA-এর Public Key ($PU_{\text{CA}}$) দিয়ে Signature যাচাই করে নিশ্চিত হতে পারে যে Public Key-টি আসলেই Bob-এর।

```text
Bob's Info + PU_Bob ---> [ Hash H ] ---> [ Sign with PR_CA ] ---> Signed X.509 Certificate
                                                                         |
Alice verifies using PU_CA:  D(PU_CA, Signature) == H(Cert Info) <-------+
```

---

### ৩. Certificate Revocation (বাতিলকরণ)
- মেয়াদ শেষ হওয়ার আগেই যদি কারো Private Key চুরি হয় বা ইউজার বদলে যায়, তবে CA সেই সার্টিফিকেট বাতিল করে এবং **CRL (Certificate Revocation List)**-এ তার Serial Number যুক্ত করে প্রকাশ করে।
