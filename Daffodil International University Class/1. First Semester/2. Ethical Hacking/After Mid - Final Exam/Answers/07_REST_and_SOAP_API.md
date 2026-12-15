# ০৭. REST API এবং SOAP API এর ব্যাখ্যা ও পার্থক্য

## ১. REST API (Representational State Transfer)
* এটি একটি আধুনিক, হালকা ও ফ্লেক্সিবল **আর্কিটেকচারাল স্টাইল (Architectural Style)**, যা স্ট্যান্ডার্ড HTTP প্রোটোকলের ওপর কাজ করে।
* ডেটা আদান-প্রদানে সাধারণত **JSON** (পাশাপাশি XML, Text) ব্যবহার করে।
* **HTTP Methods:** `GET` (পড়া), `POST` (তৈরি করা), `PUT/PATCH` (আপডেট করা), `DELETE` (মুছে ফেলা)।
* **বৈশিষ্ট্য:** Stateless (প্রতিটি রিকোয়েস্ট স্বয়ংসম্পূর্ণ), দ্রুতগতির এবং মোবাইল/ওয়েব অ্যাপের জন্য আদর্শ।

---

## ২. SOAP API (Simple Object Access Protocol)
* এটি একটি **কঠোর ও স্ট্যান্ডার্ড প্রোটোকল (Strict Protocol)**, যা ডেটা আদান-প্রদানে শুধুমাত্র **XML** ফরম্যাট ব্যবহার করে।
* এতে বিল্ট-ইন নিরাপত্তা (**WS-Security**) এবং নির্ভরযোগ্যতা (ACID Compliance) থাকে।
* **বৈশিষ্ট্য:** ভারী ও তুলনামূলক ধীর, তবে **ব্যাংকিং, পেমেন্ট ও এন্টারপ্রাইজ সিস্টেমে** অত্যন্ত নিরাপদ হিসেবে ব্যবহৃত হয়।

---

## ৩. REST API বনাম SOAP API (পার্থক্য)

| বিষয় | REST API | SOAP API |
| :--- | :--- | :--- |
| **ধরন** | Architectural Style | Strict Protocol |
| **ডেটা ফরম্যাট** | JSON, XML, HTML, Plain Text (JSON বেশি) | শুধুমাত্র **XML** |
| **ব্যান্ডউইথ ও গতি** | হালকা এবং খুব দ্রুতগতির | ভারী এবং তুলনামূলক ধীর |
| **প্রোটোকল** | শুধুমাত্র HTTP/HTTPS | HTTP, SMTP, TCP, UDP ইত্যাদি |
| **নিরাপত্তা** | HTTPS (TLS), OAuth, JWT | বিল্ট-ইন **WS-Security** ও SSL |
| **ব্যবহার** | ওয়েব, মোবাইল অ্যাপ, মাইক্রোসার্ভিস | ব্যাংকিং, টেলিকম, লিগ্যাসি এন্টারপ্রাইজ |

```text
REST Request:  GET /api/users/101  ---> Response: {"id": 101, "name": "Rahim"}
SOAP Request:  POST /soap (XML Envelope) ---> Response: <soap:Envelope>...</soap:Envelope>
```
