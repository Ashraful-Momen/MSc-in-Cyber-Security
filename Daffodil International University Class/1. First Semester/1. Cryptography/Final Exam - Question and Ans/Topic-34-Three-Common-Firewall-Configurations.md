# Topic 34: Three Common Firewall Configurations

**প্রশ্ন:** চিত্রসহ ৩টি প্রচলিত Firewall Configuration (Screened Host Single-Homed, Screened Host Dual-Homed, Screened Subnet/DMZ) সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Screened Host Firewall (Single-Homed Bastion)
- এতে একটি **Packet-Filtering Router** এবং ভেতরের নেটওয়ার্কে একটি **Bastion Host** থাকে।
- রাউটার বাইরের ট্র্যাফিক শুধু Bastion Host-এ পাঠায়; Bastion Host Proxy হিসেবে যাচাই করে ভেতরের নেটওয়ার্কে পাঠায়।
- *দুর্বলতা:* রাউটার হ্যাক হলে সরাসরি ভেতরের নেটওয়ার্কে ঢোকা যায়।

```text
Internet <---> [ Packet-Filtering Router ] <---> [ Internal LAN ]
                                                   ^
                                                   |
                                            [ Bastion Host ]
```

---

### ২. Screened Host Firewall (Dual-Homed Bastion)
- এখানে Bastion Host-এর **২টি নেটওয়ার্ক ইন্টারফেস** থাকে—একটি রাউটারের সাথে, অন্যটি Internal LAN-এর সাথে।
- ফিজিক্যালি বাইরের ও ভেতরের নেটওয়ার্ক আলাদা থাকায় রাউটার কম্প্রোমাইজ হলেও কেউ সরাসরি ভেতরের LAN-এ ঢুকতে পারে না।

```text
Internet <---> [ Packet-Filtering Router ] <---> [ Bastion Host (2 NICs) ] <---> [ Internal LAN ]
```

---

### ৩. Screened Subnet Firewall (DMZ — সবচেয়ে নিরাপদ)
- এতে **২টি Packet-Filtering Router** (Exterior ও Interior) এবং মাঝখানে একটি আলাদা নেটওয়ার্ক বা **DMZ (Demilitarized Zone)** থাকে, যেখানে Bastion Host ও Web/Mail সার্ভার থাকে।
- আক্রমণকারীকে ভেতরের নেটওয়ার্কে ঢুকতে হলে রাউটার ও Bastion Host সহ ৩টি স্তর ভাঙতে হয়।

```text
Internet <---> [ Exterior Router ] <---> [ DMZ (Bastion/Web) ] <---> [ Interior Router ] <---> [ Internal LAN ]
```
