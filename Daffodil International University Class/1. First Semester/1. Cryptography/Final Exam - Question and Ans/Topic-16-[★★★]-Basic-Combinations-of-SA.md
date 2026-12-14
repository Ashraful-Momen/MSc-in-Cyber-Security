# Topic 16: Basic Combinations of Security Associations (SA) `★★★`

**প্রশ্ন:** Security Association (SA) কী? চিত্রসহ IPsec-এ Security Associations একত্রিত করার (Basic Combinations of SA) পদ্ধতি ও ব্যবহার সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Security Association (SA) কী?
**SA** হলো প্রেরক ও গ্রাহকের মধ্যে একটি **One-way (একমুখী)** যৌক্তিক সম্পর্ক, যা ট্র্যাফিককে নিরাপত্তা দেয় (দুইমুখী যোগাযোগের জন্য ২টি SA লাগে)। প্রতিটি SA তিনটি প্যারামিটার দিয়ে চিহ্নিত হয়:
1. **SPI (Security Parameters Index)**
2. **IP Destination Address**
3. **Security Protocol Identifier (AH বা ESP)**

---

### ২. SA একত্রিত করার ২টি মূল পদ্ধতি (Combining SAs)
একটি SA একসাথে হয় AH নতুবা ESP দেয়। উভয় সেবা (Authentication + Encryption) পেতে একাধিক SA-কে **SA Bundle** হিসেবে একত্রিত করতে হয়:

1. **Transport Adjacency:** কোনো টানেলিং ছাড়াই একই IP প্যাকেটে পরপর একাধিক প্রোটোকল (যেমন: আগে ESP, তারপর বাইরে AH) বসানো হয়।
2. **Iterated Tunneling:** একের ভেতর আরেকটি টানেল তৈরি করে একাধিক SA প্রয়োগ করা হয়।

---

### ৩. ৪টি মৌলিক SA Combination (Fig 20.10 অনুযায়ী)

```text
Case 1: End-to-End Transport Adjacency (শুধু হোস্ট-টু-হোস্ট)
  [ Host A* ] ===(Transport SA: AH / ESP)===> [ Host B* ]

Case 2: Gateway-to-Gateway Tunnel (শুধু গেটওয়ে/VPN-এর মাঝে)
  [ Host A ] --- [ Gateway 1* ] ===(Tunnel SA)===> [ Gateway 2* ] --- [ Host B ]

Case 3: Transport + Tunnel Bundle (হোস্ট-টু-হোস্ট ভেতরে + গেটওয়ে টানেল বাইরে)
  [ Host A* ] -----------------(Transport SA)-----------------> [ Host B* ]
                 [ Gateway 1* ] ===(Tunnel SA)===> [ Gateway 2* ]

Case 4: Remote Host-to-Gateway Tunnel + End-to-End Transport (যেমন: Remote VPN)
  [ Remote Host A* ] ===(Tunnel SA)===> [ Gateway* ] --- [ Host B* ]
  [ Remote Host A* ] -------------(Transport SA)---------> [ Host B* ]
```

- **সতর্কতা (Order):** আগে **ESP** (Encryption), তারপর **AH** (Authentication) প্রয়োগ করা উত্তম, যাতে মাঝখানের রাউটার/গেটওয়ে পুরো প্যাকেট যাচাই করতে পারে।
