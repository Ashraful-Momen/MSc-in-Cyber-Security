# Topic 40: Kerberos Realms & Multiple Kerberos — Fig 15.3 & 15.4 `★★★`

**প্রশ্ন:** Kerberos Realm কী? চিত্রসহ Multiple Kerberos (Inter-Realm Authentication — Fig 15.3/15.4) কীভাবে কাজ করে তা সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. Kerberos Realm কী?
একটি পূর্ণাঙ্গ Kerberos পরিবেশকে **Realm** বলা হয়, যেখানে থাকে:
- একটি **Kerberos Server (AS + TGS)**,
- রেজিস্টার্ড অনেকগুলো **Client**, এবং
- অ্যাপ্লিকেশন **Server**।
সবাই একই Kerberos ডেটাবেজ ও Secret Key শেয়ার করে।

---

### ২. Multiple Kerberos (Inter-Realm Authentication) কীভাবে কাজ করে?
যখন **Realm A**-এর একটি ক্লায়েন্ট ($C$), **Realm B**-এর কোনো সার্ভার ($V$)-এর সার্ভিস পেতে চায়, তখন দুটি Kerberos Server-এর TGS নিজেদের মধ্যে Secret Key শেয়ার করে:

1. **স্থানীয় AS থেকে TGT নেওয়া:** ক্লায়েন্ট $C$ তার নিজস্ব $AS_A$ থেকে স্থানীয় $TGS_A$-এর জন্য TGT নেয়।
2. **রিমোট TGS-এর Ticket নেওয়া:** ক্লায়েন্ট $C$ তার $TGS_A$-এর কাছে রিমোট $TGS_B$-এর জন্য **Cross-Realm TGT** চায় এবং পায়।
3. **রিমোট Service Ticket নেওয়া:** ক্লায়েন্ট $C$ সেই Cross-Realm TGT নিয়ে রিমোট $TGS_B$-এর কাছে যায় এবং সার্ভার $V$-এর জন্য Service Ticket ($Ticket_v$) পায়।
4. **সার্ভিস গ্রহণ:** ক্লায়েন্ট $C$ রিমোট সার্ভার $V$-কে $Ticket_v$ দেখিয়ে সার্ভিস গ্রহণ করে।

---

### ৩. চিত্র: Multiple Kerberos / Inter-Realm Authentication

```text
         [ Realm A ]                                [ Realm B ]
+-----+   (1) TGT   +------+
|  C  | <---------> | AS_A |
+-----+             +------+
  |  ^
  |  | (2) Cross-Realm TGT      (TGS_A & TGS_B share key)
  |  +----------> +-------+   =============================>   +-------+
  |               | TGS_A |                                    | TGS_B |
  |               +-------+                                    +-------+
  |                                                              ^   |
  +-------------- (3) Request Service Ticket -------------------+   |
  | <------------ (3) Receive Ticket_v ------------------------------+
  |
  |               +-----------+
  +-------------> | Server V  |  (4) Access Remote Service
                  +-----------+
```
