# Topic 38: Key Distribution Center (KDC) — Fig 14.3 `★★★`

**প্রশ্ন:** Key Distribution Center (KDC) কী? চিত্রসহ (Fig 14.3) KDC-এর মাধ্যমে দুইজন ইউজারের মধ্যে Session Key বিতরণের ধাপগুলো সংক্ষেপে লিখ।

---

## উত্তর

### ১. KDC কী?
**KDC (Key Distribution Center)** হলো একটি কেন্দ্রীয় বিশ্বস্ত সার্ভার, যা বড় নেটওয়ার্কে ইউজারদের মধ্যে নিরাপদে অস্থায়ী **Session Key ($K_s$)** তৈরি ও বিতরণ করে। প্রতিটি ইউজার কেবল KDC-এর সাথে একটি **Master Key** ($K_a, K_b$) শেয়ার করে।

---

### ২. KDC Key Distribution-এর ৫টি ধাপ (Fig 14.3)
ধরা যাক $A$ এবং $B$ নিরাপদে যোগাযোগ করতে চায়:

1. **$A \rightarrow \text{KDC}:$** $A$ তার নিজের ID, $B$-এর ID এবং একটি Nonce ($N_1$) পাঠায়:
   $$ID_A \parallel ID_B \parallel N_1$$
2. **$\text{KDC} \rightarrow A:$** KDC একটি Session Key $K_s$ তৈরি করে এবং দুটি অংশ পাঠায় (একটি $K_a$ দিয়ে, অন্যটি $B$-এর জন্য $K_b$ দিয়ে এনক্রিপ্ট করা):
   $$E\big(K_a,\; [K_s \parallel ID_A \parallel ID_B \parallel N_1]\big) \;\parallel\; E\big(K_b,\; [K_s \parallel ID_A]\big)$$
3. **$A \rightarrow B:$** $A$ নিজের অংশ থেকে $K_s$ নেয় এবং $B$-এর অংশটি (Ticket) $B$-কে পাঠায়:
   $$E\big(K_b,\; [K_s \parallel ID_A]\big)$$
4. **$B \rightarrow A:$** $B$ তার $K_b$ দিয়ে $K_s$ উদ্ধার করে এবং $A$-কে যাচাই করতে একটি নতুন Nonce $N_2$ পাঠায়:
   $$E(K_s, N_2)$$
5. **$A \rightarrow B:$** $A$ প্রাপ্ত $N_2$-এর ওপর একটি ফাংশন $f(N_2)$ (যেমন $N_2 + 1$) প্রয়োগ করে ফেরত পাঠায়:
   $$E\big(K_s, f(N_2)\big)$$

---

### ৩. চিত্র: Key Distribution Scenario (Fig 14.3)

```text
+-----+    (1) ID_A || ID_B || N1     +-----+
|  A  | ----------------------------> | KDC |
|     | <---------------------------- |     |
+-----+   (2) E(Ka,[Ks..]) || Ticket  +-----+
   |   ^
   |   |  (4) E(Ks, N2)
   v   |
+-----+   (3) Ticket: E(Kb,[Ks||ID_A]) & (5) E(Ks, f(N2))
|  B  | <-------------------------------------------------+
+-----+
```
