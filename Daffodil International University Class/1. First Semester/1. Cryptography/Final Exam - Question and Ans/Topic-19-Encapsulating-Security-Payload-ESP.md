# Topic 19: Encapsulating Security Payload (ESP)

**প্রশ্ন:** IPsec Encapsulating Security Payload (ESP) কী? চিত্রসহ ESP প্যাকেট ফরম্যাট এবং Transport ও Tunnel Mode-এ এর ব্যবহার সংক্ষেপে লিখ।

---

## উত্তর

### ১. Encapsulating Security Payload (ESP) কী?
**ESP** হলো IPsec-এর একটি প্রোটোকল যা মূলত **Confidentiality (Encryption)** ও সীমিত Traffic Flow Confidentiality দেয় এবং ঐচ্ছিকভাবে **Authentication + Integrity (A + E)** প্রদান করে।
- এটি **AES, 3DES, DES, CAST** ইত্যাদি ব্লক সাইফার (CBC মোড) ও Padding ব্যবহার করে।

---

### ২. ESP প্যাকেট ফরম্যাট (চিত্রসহ)

```text
+---------------------------------------------------------------+
|                 Security Parameters Index (SPI)               | \
+---------------------------------------------------------------+  | ESP Header
|                    Sequence Number Field                      | /
+---------------------------------------------------------------+
|                    Payload Data (Variable)                    | \
+---------------------------------------------------------------+  | Encrypted
|                     Padding (0-255 bytes)                     |  |
+-------------------------------+-------------------------------+  |
|        Pad Length (8)         |       Next Header (8)         | /  (ESP Trailer)
+-------------------------------+-------------------------------+
|               Authentication Data / ICV (Variable)            | -> (Authenticated)
+---------------------------------------------------------------+
```

- **SPI (32 bit) & Sequence Number (32 bit):** SA শনাক্ত করে ও Replay Attack ঠেকায়।
- **Payload Data:** এনক্রিপ্ট করা মূল ডেটা (Transport-এ TCP/UDP; Tunnel-এ পুরো IP প্যাকেট)।
- **Padding & Pad Length:** ব্লক সাইফারের সাইজ মেলানো এবং Traffic Flow গোপন করার জন্য।
- **Next Header:** ভেতরের ডেটার ধরন (যেমন TCP বা IP-in-IP) জানায়।
- **Authentication Data (ICV):** SPI থেকে ESP Trailer পর্যন্ত অংশের MAC ভ্যালু (ঐচ্ছিক)।

---

### ৩. Transport বনাম Tunnel Mode-এ ESP
- **Transport Mode (Host-to-Host):** শুধু IP Payload (TCP + Data) এনক্রিপ্ট হয়, মূল IP Header বাইরে থাকে।
  `[ Orig IP Hdr | ESP Hdr | (Encrypted: TCP + Data + ESP Trailer) | ESP Auth ]`
- **Tunnel Mode (Gateway-to-Gateway / VPN):** পুরো মূল IP প্যাকেট (Header সহ) এনক্রিপ্ট হয়ে নতুন IP Header বসে।
  `[ New IP Hdr | ESP Hdr | (Encrypted: Orig IP Hdr + TCP + Data + ESP Trailer) | ESP Auth ]`
