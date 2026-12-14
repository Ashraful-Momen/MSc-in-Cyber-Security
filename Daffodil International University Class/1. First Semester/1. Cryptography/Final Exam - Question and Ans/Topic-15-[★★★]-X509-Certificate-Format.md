# Topic 15: X.509 General Format of a Certificate (with Figure) `★★★`

**প্রশ্ন:** একটি X.509 Public-Key Certificate-এর General Format (Fig 14.15, Page 461 — v1 থেকে v3) চিত্রসহ আঁক এবং এর প্রতিটি ফিল্ড সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### চিত্র: X.509 Certificate-এর General Format

```text
+-------------------------------------------------------+
| Version (v1, v2, or v3)                               |
+-------------------------------------------------------+
| Certificate Serial Number                             |
+-------------------------------------------------------+
| Signature Algorithm Identifier (Alg + Parameters)     |
+-------------------------------------------------------+
| Issuer Name (CA-এর নাম)                               |
+-------------------------------------------------------+
| Period of Validity (Not Before / Not After)           |
+-------------------------------------------------------+
| Subject Name (সার্টিফিকেট মালিকের নাম)               |
+-------------------------------------------------------+
| Subject's Public Key Info (Alg + Parameters + Key)    |
+-------------------------------------------------------+
| Issuer Unique Identifier   (শুধু v2, v3)              |
+-------------------------------------------------------+
| Subject Unique Identifier  (শুধু v2, v3)              |
+-------------------------------------------------------+
| Extensions                 (শুধু v3)                  |
+-------------------------------------------------------+
| Signature (Alg + Parameters + CA-এর Digital Signature)|
+-------------------------------------------------------+
```

---

### প্রতিটি ফিল্ডের সংক্ষিপ্ত বর্ণনা

1. **Version:** সার্টিফিকেটের ভার্সন বোঝায় (v1, v2, বা v3; ডিফল্ট v1)।
2. **Certificate Serial Number:** প্রতিটি সার্টিফিকেটের জন্য CA-কর্তৃক প্রদত্ত একটি ইউনিক পূর্ণসংখ্যা (যা দিয়ে বাতিল বা CRL-এ শনাক্ত করা হয়)।
3. **Signature Algorithm Identifier:** সার্টিফিকেট সাইন করতে কোন অ্যালগরিদম (যেমন RSA with SHA-256) ব্যবহার করা হয়েছে।
4. **Issuer Name:** যে CA এই সার্টিফিকেট ইস্যু করেছে তার X.500 নাম।
5. **Period of Validity:** সার্টিফিকেটটি কোন তারিখ থেকে কোন তারিখ পর্যন্ত বৈধ (`Not Before` ও `Not After`)।
6. **Subject Name:** যে ইউজার বা প্রতিষ্ঠানের জন্য সার্টিফিকেটটি তৈরি, তার নাম।
7. **Subject's Public Key Info:** ইউজারের Public Key, অ্যালগরিদম এবং প্যারামিটার।
8. **Issuer & Subject Unique Identifier (v2/v3):** নাম পুনর্ব্যবহৃত হলেও যেন ইউনিকভাবে চেনা যায় তার আইডি।
9. **Extensions (v3):** অতিরিক্ত তথ্য (যেমন Key usage, Subject alternative name)।
10. **Signature:** উপরের সব ফিল্ডের Hash-এর ওপর CA-এর Private Key দিয়ে করা **Digital Signature**:
    $$\text{Signature} = E\big(PR_{\text{CA}},\; H(\text{All above fields})\big)$$
