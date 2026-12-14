# Topic 18: Authentication Header (AH)

**প্রশ্ন:** IPsec Authentication Header (AH) কী? চিত্রসহ AH প্যাকেট ফরম্যাট এবং Transport ও Tunnel Mode-এ এর কাজ সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Authentication Header (AH) কী?
**AH** হলো IPsec-এর একটি প্রোটোকল যা IP প্যাকেটের **Data Integrity** এবং **Data Origin Authentication (A + I)** প্রদান করে (তবে কোনো Encryption বা Confidentiality দেয় না)।
- এটি **MAC** (যেমন: `HMAC-MD5-96` বা `HMAC-SHA-1-96`) ব্যবহার করে এবং উভয় পক্ষ একটি Secret Key শেয়ার করে।
- **Sequence Number** ব্যবহার করে Replay Attack এবং IP Spoofing প্রতিরোধ করে।

---

### ২. AH প্যাকেট ফরম্যাট (চিত্রসহ)

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Next Header   | Payload Len   |          RESERVED             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Security Parameters Index (SPI)               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Sequence Number Field                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                Integrity Check Value (ICV) (Variable)         +
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- **Next Header (8 bit):** AH-এর পরের হেডার (যেমন TCP বা IP) নির্দেশ করে।
- **Payload Len (8 bit):** AH হেডারের দৈর্ঘ্য।
- **SPI (32 bit):** নির্দিষ্ট Security Association (SA) শনাক্ত করে।
- **Sequence Number (32 bit):** প্রতিটি প্যাকেটে ১ করে বাড়ে (Replay Attack ঠেকায়)।
- **ICV (Variable):** MAC-এর মাধ্যমে তৈরি Authentication/Integrity চেক ভ্যালু।

---

### ৩. Transport বনাম Tunnel Mode-এ AH
- **Transport Mode:** মূল IP Header-এর ঠিক পরে AH বসে (`[Orig IP Hdr | AH | TCP | Data]`)।
- **Tunnel Mode:** নতুন IP Header-এর পরে AH বসে এবং পুরো মূল IP প্যাকেটকে প্রমাণীকরণ করে (`[New IP Hdr | AH | Orig IP Hdr | TCP | Data]`)।
*(বিঃদ্রঃ IP Header-এর যেসব ফিল্ড পথে রাউটারে বদলায়—যেমন TTL, Checksum—সেগুলো ছাড়া বাকি সব ফিল্ড ICV দিয়ে সুরক্ষিত থাকে।)*
