# Topic 21: ISAKMP Payload Types

**প্রশ্ন:** ISAKMP কী? ISAKMP Header ফরম্যাট এবং প্রধান ISAKMP Payload Types গুলোর সংক্ষিপ্ত তালিকা লিখ।

---

## উত্তর

### ১. ISAKMP কী?
**ISAKMP (Internet Security Association and Key Management Protocol — RFC 2408)** হলো IPsec-এ Security Association (SA) তৈরি, নেগোসিয়েট, পরিবর্তন ও মুছে ফেলার এবং Key Exchange-এর জন্য ব্যবহৃত একটি সাধারণ ফ্রেমওয়ার্ক (যা IKE-এর অংশ)।

---

### ২. ISAKMP মেসেজ কাঠামো (Header + Payloads)

```text
+---------------------------------------------------------------+
| Initiator Cookie (64 bits) | Responder Cookie (64 bits)       |
+---------------+---------------+---------------+---------------+
| Next Payload  | MjVer | MnVer | Exchange Type | Flags         |
+---------------+---------------+---------------+---------------+
| Message ID (32 bits)                                          |
+---------------------------------------------------------------+
| Length (32 bits)                                              |
+---------------------------------------------------------------+
| Payload 1 ... | Payload 2 ... | ...                           |
+---------------------------------------------------------------+
```

---

### ৩. ১৩টি প্রধান ISAKMP Payload Types
1. **Security Association (SA):** কোন নিরাপত্তা ডোমেইন (যেমন IPsec) ও কী ধরনের প্রোটোকল নেগোসিয়েট হচ্ছে তা জানায়।
2. **Proposal (P):** ব্যবহৃতব্য প্রোটোকল (AH/ESP) ও SPI প্রস্তাব করে।
3. **Transform (T):** নির্দিষ্ট অ্যালগরিদম (যেমন AES, HMAC-SHA1) প্রস্তাব করে।
4. **Key Exchange (KE):** Diffie-Hellman বা অন্যান্য Key Exchange ডেটা বহন করে।
5. **Identification (ID):** প্রেরক/গ্রাহকের পরিচয় (IP বা নাম) বহন করে।
6. **Certificate (CERT):** X.509 বা অন্যান্য Public-Key Certificate পাঠায়।
7. **Certificate Request (CR):** অপর পক্ষের কাছে সার্টিফিকেট চায়।
8. **Hash (HASH):** মেসেজের অখণ্ডতা ও প্রমাণীকরণের জন্য Hash ভ্যালু বহন করে।
9. **Signature (SIG):** Digital Signature বহন করে।
10. **Nonce (NONCE):** Replay Attack ঠেকাতে র‍্যান্ডম সংখ্যা পাঠায়।
11. **Notification (N):** এরর বা স্ট্যাটাস তথ্য জানায়।
12. **Delete (D):** কোনো SA বাতিল করার নির্দেশ দেয়।
13. **Vendor ID (VID):** ভেন্ডর-নির্দিষ্ট এক্সটেনশন জানায়।
