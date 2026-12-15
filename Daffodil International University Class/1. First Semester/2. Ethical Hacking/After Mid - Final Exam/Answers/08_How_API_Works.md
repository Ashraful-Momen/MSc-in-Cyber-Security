# ০৮. API কীভাবে কাজ করে (How an API Works)

একটি API মূলত **Request-Response (অনুরোধ-উত্তর)** মডেলের মাধ্যমে কাজ করে।

---

## ধাপে ধাপে কার্যপ্রণালী (Step-by-Step Workflow)

1. **Client Initiates Request:** ব্যবহারকারী বা ক্লায়েন্ট অ্যাপ (যেমন: ওয়েব ব্রাউজার বা মোবাইল অ্যাপ) কোনো কাজের জন্য API Endpoint (URL)-এ একটি রিকোয়েস্ট পাঠায়।
2. **Authentication & Headers:** রিকোয়েস্টের সাথে সাধারণত **API Key / JWT Token** এবং HTTP Method (`GET`, `POST` ইত্যাদি) পাঠানো হয়।
3. **API Gateway / Server Validation:** সার্ভার প্রথমে যাচাই করে রিকোয়েস্টটি বৈধ ও অনুমোদিত (Authenticated & Authorized) কি না।
4. **Processing & Database Query:** বৈধ হলে সার্ভার রিকোয়েস্ট অনুযায়ী প্রসেস করে এবং প্রয়োজনে **Database** থেকে ডেটা আনে বা আপডেট করে।
5. **API Response:** সার্ভার ফলাফলটি নির্দিষ্ট ফরম্যাটে (সাধারণত **JSON** বা **XML**) এবং একটি **HTTP Status Code** (যেমন: `200 OK`, `404 Not Found`) সহ ক্লায়েন্টের কাছে ফেরত পাঠায়।
6. **Client Displays Data:** ক্লায়েন্ট অ্যাপ সেই ডেটা গ্রহণ করে ব্যবহারকারীর স্ক্রিনে সুন্দরভাবে দেখায়।

---

## ASCII ডায়াগ্রাম (API Workflow)

```text
+----------------+                                +------------------+
|   Client App   |                                |    API Server    |
+----------------+                                +------------------+
        |                                                  |
        | 1. HTTP Request (GET /users/5 + Token)           |
        | -----------------------------------------------> |
        |                                                  | 2. Verify Token
        |                                                  | 3. Query Database
        |                                                  |    +----------+
        |                                                  |--->| Database |
        |                                                  |<---|          |
        | 4. HTTP Response (200 OK + JSON Data)            |    +----------+
        | <----------------------------------------------- |
        |                                                  |
   [Show on UI]
```
