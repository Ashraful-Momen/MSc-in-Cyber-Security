# ১৫. Session Replay Attack (MITM Attack) ডায়াগ্রামসহ (Ref: Fig 11.15)

## ১. Session Replay Attack কী?
* **Session Replay Attack** হলো এক ধরনের **Man-in-the-Middle (MITM)** আক্রমণ, যেখানে হ্যাকার ভিক্টিম ও সার্ভারের মধ্যকার বৈধ ডেটা বা **Authentication/Session Token** গোপনে ক্যাপচার করে রাখে এবং পরে সেটি **পুনরায় সার্ভারে পাঠিয়ে (Replay করে)** অবৈধ অ্যাক্সেস নেয়।

---

## ২. কীভাবে ঘটে? (CEHv13 Module 11 — Fig 11.15 অনুযায়ী ৫টি ধাপ)
1. **Connection Setup:** User (ভিক্টিম) ওয়েব সার্ভারের সাথে কানেকশন তৈরি করে।
2. **Auth Request:** Server পরিচয় যাচাইয়ের জন্য User-এর কাছে Authentication তথ্য চায়।
3. **Token Transmission:** User সার্ভারে নিজের **Authentication Token / Session Token** পাঠায়।
4. **Eavesdropping & Capture:** Attacker (MITM) কথোপকথনে আড়ি পেতে (**Eavesdrop**) সেই Authentication Token ক্যাপচার করে রাখে।
5. **Replay & Unauthorized Access:** Attacker সেই ক্যাপচার করা টোকেনটি আবার সার্ভারে পাঠিয়ে (**Replay**) অবৈধ অ্যাক্সেস পেয়ে যায়।

---

## ৩. ASCII ডায়াগ্রাম (Session Replay Attack — CEHv13 Fig 11.15)

```text
+--------+   (01) User establishes connection with server    +--------+
|  User  | ------------------------------------------------> | Server |
|        |   (02) Server asks for authentication info        |        |
|        | <------------------------------------------------ |        |
|        |   (03) User sends authentication tokens           |        |
+--------+ --------------------+---------------------------> +--------+
                               |                                 ^
            (04) Attacker      |                                 | (05) Attacker replays
            eavesdrops &       v                                 | captured token to
            captures token  +----------+                         | gain unauthorized access
                            | Attacker | ------------------------+
                            +----------+
```

---

## ৪. প্রতিরোধের উপায় (Mitigation)
* **Timestamp ও Nonce (Number used once):** প্রতিটি রিকোয়েস্টে এককালীন র‍্যান্ডম সংখ্যা (Nonce) ও সময়সীমা ব্যবহার করা, যাতে একই প্যাকেট দ্বিতীয়বার গ্রহণ না হয়।
* **HTTPS / TLS Encryption:** সম্পূর্ণ যোগাযোগ এনক্রিপ্ট রাখা।
* **Short Session Timeout & MFA:** সেশনের মেয়াদ কম রাখা এবং গুরুত্বপূর্ণ কাজে Multi-Factor Authentication (MFA) ব্যবহার করা।
