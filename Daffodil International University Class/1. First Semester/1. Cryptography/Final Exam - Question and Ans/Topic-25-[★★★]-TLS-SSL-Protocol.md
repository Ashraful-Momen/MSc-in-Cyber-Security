# Topic 25: TLS / SSL Protocol `★★★`

**প্রশ্ন:** SSL/TLS কী? এর আর্কিটেকচার (Record Protocol ও Handshake Protocol) চিত্রসহ সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. SSL / TLS কী?
**SSL (Secure Sockets Layer)** এবং এর আধুনিক ইন্টারনেট স্ট্যান্ডার্ড **TLS (Transport Layer Security)** হলো Transport Layer (TCP-এর ওপরে) নিরাপত্তা প্রোটোকল, যা ক্লায়েন্ট (Browser) ও সার্ভারের মধ্যে **Confidentiality, Integrity এবং Authentication** দেয় (HTTPS-এ ব্যবহৃত হয়)।

---

### ২. SSL / TLS আর্কিটেকচার (২টি লেয়ার)

```text
+--------------------+--------------------+--------------------+------+
| Handshake Protocol | Change Cipher Spec |   Alert Protocol   | HTTP |
+--------------------+--------------------+--------------------+------+
|                         SSL / TLS Record Protocol                   |
+---------------------------------------------------------------------+
|                                 TCP                                 |
+---------------------------------------------------------------------+
```

1. **SSL/TLS Record Protocol:** নিচের লেয়ারে কাজ করে এবং মূল ডেটা সুরক্ষিত করে—
   - **Confidentiality:** Handshake-এ ঠিক করা Symmetric Key (AES, 3DES, RC4) দিয়ে ডেটা এনক্রিপ্ট করে।
   - **Message Integrity:** Shared Secret Key দিয়ে **MAC (HMAC)** তৈরি করে ডেটার সাথে যুক্ত করে।
2. **Upper Layer Protocols (৩টি):**
   - **Handshake Protocol:** সেশন শুরু ও Key আদান-প্রদান করে।
   - **Change Cipher Spec Protocol:** নতুন এনক্রিপশন সেটিংস কার্যকর করে (১ বাইটের মেসেজ)।
   - **Alert Protocol:** কোনো ত্রুটি (Warning বা Fatal) হলে অপর পক্ষকে জানায়।

---

### ৩. SSL Handshake Protocol (৪টি ধাপ — `[★★★]`)

```text
Client                                                    Server
  | --- Phase 1: ClientHello (Version, Cipher Suites) ---> |
  | <-- ServerHello, Certificate, ServerHelloDone -------- | Phase 1 & 2
  |                                                        |
  | --- Phase 3: ClientKeyExchange, ChangeCipherSpec ----> |
  | --- Finished (Encrypted) ----------------------------> |
  | <-- Phase 4: ChangeCipherSpec, Finished (Encrypted) -- |
  |                                                        |
  | <========== Encrypted Application Data (HTTPS) ======> |
```

- **Phase 1 (Establish Security Capabilities):** ক্লায়েন্ট ও সার্ভার `Hello` মেসেজের মাধ্যমে প্রোটোকল ভার্সন ও Cipher Suite ঠিক করে।
- **Phase 2 (Server Authentication & Key Exchange):** সার্ভার তার **X.509 Certificate** পাঠিয়ে পরিচয় প্রমাণ করে।
- **Phase 3 (Client Authentication & Key Exchange):** ক্লায়েন্ট সেশন কী (`Pre-master secret`) সার্ভারের Public Key দিয়ে এনক্রিপ্ট করে পাঠায় ও `ChangeCipherSpec` দেয়।
- **Phase 4 (Finish):** উভয় পক্ষ `Finished` মেসেজ পাঠিয়ে Handshake শেষ করে এবং এনক্রিপ্টেড ডেটা আদান-প্রদান শুরু হয়।
