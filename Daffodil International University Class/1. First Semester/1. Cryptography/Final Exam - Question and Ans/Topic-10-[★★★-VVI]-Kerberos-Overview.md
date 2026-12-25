# Topic 10: Kerberos Overview (with Figure) `★★★ (v.v.i)`

**প্রশ্ন:** চিত্রসহ (Fig 15.2, Page 490) Kerberos Authentication-এর সম্পূর্ণ কার্যপ্রণালী (Overview & Message Exchange) সংক্ষেপে বর্ণনা কর।

---

## উত্তর

Kerberos-এ একজন ক্লায়েন্ট ($C$) কোনো সার্ভার ($V$)-এর সার্ভিস পেতে চাইলে **৩ ধাপে (৬টি মেসেজের মাধ্যমে)** Authentication সম্পন্ন করে:

### ধাপ-১: Authentication Service Exchange (AS থেকে TGT নেওয়া — প্রতি সেশনে ১ বার)
1. **$C \rightarrow AS$:** ক্লায়েন্ট তার নিজের ID ও TGS-এর ID পাঠায়।
2. **$AS \rightarrow C$:** AS ক্লায়েন্টের পাসওয়ার্ড-নির্ভর Key ($K_c$) দিয়ে এনক্রিপ্ট করে একটি **TGT (Ticket-Granting Ticket)** ও Session Key ($K_{c,tgs}$) পাঠায়।

### ধাপ-২: Ticket-Granting Service Exchange (TGS থেকে Service Ticket নেওয়া — প্রতিটি সার্ভিসের জন্য ১ বার)
3. **$C \rightarrow TGS$:** ক্লায়েন্ট প্রাপ্ত TGT, নিজের Authenticator এবং কাঙ্ক্ষিত সার্ভার $V$-এর ID পাঠায়।
4. **$TGS \rightarrow C$:** TGS যাচাই করে ক্লায়েন্টকে সার্ভার $V$-এর জন্য একটি **Service Ticket ($Ticket_v$)** এবং Session Key ($K_{c,v}$) দেয়।

### ধাপ-৩: Client/Server Authentication Exchange (মূল সার্ভিস নেওয়া)
5. **$C \rightarrow V$:** ক্লায়েন্ট সার্ভার $V$-কে $Ticket_v$ ও নতুন Authenticator পাঠায়।
6. **$V \rightarrow C$:** (ঐচ্ছিক Mutual Authentication) সার্ভার $V$ নিজের পরিচয় প্রমাণের জন্য Timestamp আপডেট করে $K_{c,v}$ দিয়ে এনক্রিপ্ট করে ফেরত পাঠায়।

---

### চিত্র: Kerberos Overview

```text
              +-----------------------------+
               |  Authentication Server (AS) |
               +-----------------------------+
                  ^                       |
    (1) ID_c,     |                       | (2) E(K_c, [K_{c,tgs} || TGT])
        ID_tgs    |                       v
  +----------+    |    +-------------------------------------+    +------------------------+
  |  Client  |----+    |      (3) TGT + Auth + ID_v          |--->| Ticket-Granting Server |
  |   (C)    |========>|                                     |    |         (TGS)          |
  |          |<========|(4) E(K_{c,tgs}, [K_{c,v}||Ticket_v])|<---|                        |
  +----------+         +-------------------------------------+    +------------------------+
     |    ^
     |    |    (6) E(K_{c,v}, [TS + 1]) (Mutual Auth)
     |    +----------------------------------+
     |                                       |
     +---- (5) Ticket_v + Authenticator ---->+------------------------+
                                             | Application Server (V) |
                                             +------------------------+
```

- **সংক্ষিপ্ত সূত্র:**
  - $\text{TGT} = E\big(K_{tgs},\; [K_{c,tgs} \parallel ID_c \parallel AD_c \parallel ID_{tgs} \parallel TS_2 \parallel Lifetime_2]\big)$
  - $\text{Ticket}_v = E\big(K_v,\; [K_{c,v} \parallel ID_c \parallel AD_c \parallel ID_v \parallel TS_4 \parallel Lifetime_4]\big)$
