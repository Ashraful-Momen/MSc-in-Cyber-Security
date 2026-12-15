# ১২. CAM Table (MAC Table) এবং CAM Table Full হলে কী হয়?

## ১. CAM Table (Content Addressable Memory / MAC Table) কী?
* **CAM Table** হলো একটি নেটওয়ার্ক **Switch**-এর ভেতরে থাকা একটি মেমোরি টেবিল, যেখানে কোন পোর্টের (Port) সাথে কোন ডিভাইসের **MAC Address** ও **VLAN** যুক্ত আছে তার তালিকা সংরক্ষিত থাকে।
* সুইচ এই টেবিল দেখে ডেটা প্যাকেট ব্রডকাস্ট না করে **সরাসরি নির্দিষ্ট গন্তব্য পোর্টে** পাঠায়।

```text
+-----------------------------------+
|      Switch CAM / MAC Table       |
+-------------------+---------------+
| MAC Address       | Switch Port   |
+-------------------+---------------+
| AA:BB:CC:11:22:33 | Port 1 (PC-A) |
| AA:BB:CC:44:55:66 | Port 2 (PC-B) |
+-------------------+---------------+
```

---

## ২. CAM Table Full (Overflow) হলে কী হয়?
* সুইচের CAM Table-এর মেমোরি **সীমিত (Fixed Size)**। হ্যাকার **MAC Flooding Attack** (যেমন: `macof` টুল দিয়ে) চালিয়ে সেকেন্ডের মধ্যে হাজার হাজার ভুয়া MAC অ্যাড্রেস পাঠিয়ে CAM Table পূর্ণ করে দেয়।
* **ফলাফল (Impact):**
  1. সুইচ নতুন বৈধ ডিভাইসের MAC অ্যাড্রেস আর মনে রাখতে পারে না।
  2. সুইচ তখন **Fail-Open** অবস্থায় চলে যায় এবং একটি **সাধারণ Hub-এর মতো আচরণ** করতে শুরু করে।
  3. অর্থাৎ, সুইচ নির্দিষ্ট পোর্টে ডেটা না পাঠিয়ে **সব পোর্টে (Broadcast)** ডেটা পাঠিয়ে দেয়।
  4. এর ফলে হ্যাকার সহজেই **Passive Sniffing** করে পুরো নেটওয়ার্কের সব ডেটা ও পাসওয়ার্ড দেখতে পায়।

### **ASCII ডায়াগ্রাম (MAC Flooding):**
```text
[Attacker] --(1000s Fake MACs)--> [Switch: CAM Table FULL!]
                                          |
                     (Acts like a Hub - Broadcasts to ALL ports)
                           /              |              \
                          v               v               v
                      [PC-A]          [PC-B]        [Attacker Sniffs!]
```

### **প্রতিরোধ (Mitigation):**
* সুইচে **Port Security** চালু করে প্রতি পোর্টে সর্বোচ্চ MAC অ্যাড্রেস সংখ্যা সীমিত করা (যেমন: `switchport port-security maximum 2`)।
