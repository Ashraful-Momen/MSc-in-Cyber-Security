# ০৫. API (Application Programming Interface) এর সংজ্ঞা

## সংজ্ঞা (Definition)
* **API (Application Programming Interface)** হলো কিছু **নিয়মাবলি ও প্রোটোকলের সেট (Set of Rules & Protocols)**, যা দুটি ভিন্ন সফটওয়্যার বা অ্যাপ্লিকেশনকে একে অপরের সাথে **যোগাযোগ (Communicate)** এবং **ডেটা আদান-প্রদান (Data Exchange)** করতে সাহায্য করে।
* সহজ কথায়, API দুইটি সিস্টেমের মধ্যে একজন **দূত বা মধ্যস্থতাকারী (Messenger/Waiter)** হিসেবে কাজ করে।

---

## বাস্তব উদাহরণ (Real-Life Analogy)
* রেস্তোরাঁয় আপনি (Client) সরাসরি রান্নাঘরে (Server/Database) না গিয়ে **ওয়েটার (API)**-কে অর্ডার দেন। ওয়েটার রান্নাঘর থেকে খাবার এনে আপনাকে দেয়।

```text
+---------------+      Request (Order)       +-----------+      Query       +------------------+
|  Client App   | -------------------------> |    API    | ---------------> |  Server / DB     |
| (Mobile/Web)  | <------------------------- | (Waiter)  | <--------------- | (Kitchen/System) |
+---------------+      Response (Data)       +-----------+      Result      +------------------+
```

---

## মূল বৈশিষ্ট্য ও সুবিধা (Key Points)
* **Interoperability:** ভিন্ন প্রোগ্রামিং ভাষায় তৈরি দুটি সিস্টেম একসাথে কাজ করতে পারে।
* **Abstraction:** অভ্যন্তরীণ কোড বা ডাটাবেস গোপন রেখে শুধু প্রয়োজনীয় ডেটা শেয়ার করে।
* **Reusability:** যেমন—Google Maps API বা bKash/SSLCommerz Payment API যেকোনো অ্যাপে সহজেই যুক্ত করা যায়।
