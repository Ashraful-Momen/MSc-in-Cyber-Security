# Topic 20: Key Management `★★★`

**প্রশ্ন:** IPsec Key Management (Manual vs. Automated — Oakley & ISAKMP/IKE) এবং Centralized বনাম Decentralized Key Distribution সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. IPsec Key Management-এর ২টি ধরন
IPsec-এ SA-এর জন্য Secret Key তৈরি ও আদান-প্রদান ২ ভাবে হয়:

1. **Manual Key Management:**
   - অ্যাডমিনিস্ট্রেটর হাতে-কলমে প্রতিটি সিস্টেমে Key কনফিগার করে (শুধু ছোট নেটওয়ার্কে উপযোগী)।
2. **Automated Key Management (IKE — Internet Key Exchange):**
   - বড় নেটওয়ার্কের জন্য স্বয়ংক্রিয়ভাবে Key তৈরি ও আদান-প্রদান করে। IKE দুটি প্রোটোকলের সমন্বয়ে তৈরি:
     - **Oakley Key Determination Protocol:** Diffie-Hellman-এর ওপর ভিত্তি করে নিরাপদে Session Key তৈরি করে (Cookies ব্যবহার করে DoS ঠেকায় এবং Perfect Forward Secrecy দেয়)।
     - **ISAKMP (Internet Security Association and Key Management Protocol):** Key বিনিময় ও SA নেগোসিয়েশনের জন্য নির্দিষ্ট মেসেজ ফরম্যাট ও কাঠামো (Framework) দেয়।

```text
  [ Oakley (Diffie-Hellman Key Exchange) ] + [ ISAKMP (SA Framework) ] ===> [ IKE ]
```

---

### ২. Centralized বনাম Decentralized Key Distribution (ক্লাস নোট অনুযায়ী `[★★★]`)

| বিষয় | Centralized (KDC) | Decentralized (DKD) |
| :--- | :--- | :--- |
| **কোথায় ব্যবহার হয়?** | **বড় নেটওয়ার্কে** (যেমন: Kerberos) | **ছোট লোকাল নেটওয়ার্কে** |
| **কীভাবে কাজ করে?** | একটি কেন্দ্রীয় সার্ভার (KDC) সবার হয়ে Session Key ($K_s$) তৈরি ও বিতরণ করে। | কোনো কেন্দ্রীয় সার্ভার ছাড়াই প্রেরক $A$ সরাসরি $B$-কে Master Key ($K_m$) দিয়ে Session Key পাঠায়। |
| **প্রয়োজনীয় Key সংখ্যা** | $N$ জন ইউজারের জন্য মাত্র **$N$** টি Master Key | $N$ জন ইউজারের জন্য **$\frac{N(N-1)}{2}$** টি Master Key |

- **Control Vector / Hybrid Scheme:** আধুনিক সিস্টেমে KDC + Public-Key Certificate ব্যবহার করে আরও নিরাপদ Key Management করা হয়।
