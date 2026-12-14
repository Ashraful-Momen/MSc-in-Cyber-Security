# Topic 17: IPsec Architecture `★★★`

**প্রশ্ন:** IPsec কী? এর সুবিধা, প্রধান সেবাসমূহ, মূল উপাদান এবং Transport বনাম Tunnel Mode চিত্রসহ সংক্ষেপে লিখ।

---

## উত্তর

### ১. IPsec (IP Security) কী ও এর সুবিধাসমূহ
**IPsec** হলো Network Layer (IPv4-এ ঐচ্ছিক, IPv6-এ বাধ্যতামূলক)-এ কাজ করা একটি নিরাপত্তা প্রোটোকল সুইট (RFC 2401/4301)।
- **সুবিধা (Benefits):**
  1. ফায়ারওয়াল/রাউটারে বসালে বাইরের সব ট্র্যাফিক সুরক্ষিত থাকে এবং কেউ বাইপাস করতে পারে না।
  2. Transport লেয়ারের নিচে কাজ করায় অ্যাপ্লিকেশন ও ইউজারের জন্য সম্পূর্ণ **স্বচ্ছ (Transparent)**।
  3. **Routing Architecture** ও **VPN (Virtual Private Network)** সুরক্ষিত করে।

---

### ২. IPsec-এর প্রধান সেবাসমূহ (Services)
- Access Control ও Connectionless Integrity
- Data Origin Authentication
- Replay Attack প্রতিরোধ (Sequence Number-এর মাধ্যমে)
- Confidentiality (Encryption) ও সীমিত Traffic Flow Confidentiality

---

### ৩. IPsec-এর মূল উপাদান (Components)
1. **AH (Authentication Header):** Authentication + Integrity (**A + I**) দেয়।
2. **ESP (Encapsulating Security Payload):** Authentication + Encryption (**A + E**) দেয়।
3. **IKE / ISAKMP:** স্বয়ংক্রিয়ভাবে Key Exchange ও SA ম্যানেজ করে।
4. **SPD (Security Policy Database) & SAD (Security Association Database):** কোন প্যাকেটে কোন পলিসি ও SA বসবে তা নির্ধারণ করে।

---

### ৪. Transport Mode বনাম Tunnel Mode (চিত্রসহ)

```text
Original IP Packet:   [ IP Header | TCP | Data ]

1. Transport Mode (Host-to-Host — শুধু Payload সুরক্ষিত):
   [ Orig IP Hdr | AH / ESP | TCP | Data | (ESP Trailer) ]

2. Tunnel Mode (Gateway-to-Gateway / VPN — পুরো IP প্যাকেট এনক্রিপ্ট):
   [ New IP Hdr | AH / ESP | Orig IP Hdr | TCP | Data | (ESP Trailer) ]
```

- **Transport Mode:** শুধু ডেটা (TCP/UDP) সুরক্ষিত থাকে, মূল IP Header খোলা থাকে।
- **Tunnel Mode:** পুরো মূল IP প্যাকেট (Header সহ) এনক্রিপ্ট হয়ে বাইরে নতুন IP Header যুক্ত হয়।
