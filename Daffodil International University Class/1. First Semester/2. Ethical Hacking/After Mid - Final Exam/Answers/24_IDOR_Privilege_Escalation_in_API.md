# ২৪. RESTful API-তে IDOR, Privilege Escalation এবং প্রতিরোধ

*(PGDIT 123 Q7a এর জন্য)*

## ১. IDOR (Insecure Direct Object Reference) কীভাবে কাজ করে?
* যখন কোনো RESTful API সরাসরি ইউজার-প্রদত্ত আইডি (যেমন: `/api/v1/users/105/profile` বা `?order_id=501`) ব্যবহার করে ডাটাবেস থেকে ডেটা আনে, কিন্তু সার্ভার **যাচাই করে না** যে লগইন করা ইউজার ওই ডেটা দেখার অনুমতি রাখে কি না—তাকে **IDOR (BOLA)** বলে।
* হ্যাকার শুধু URL-এর আইডি `105` পরিবর্তন করে `106` দিলেই অন্য ইউজারের ব্যক্তিগত ডেটা দেখতে বা পরিবর্তন করতে পারে।

```text
Normal User (ID: 105) ---> GET /api/users/105/invoice  ---> 200 OK (Own Invoice)
Attacker    (ID: 105) ---> GET /api/users/106/invoice  ---> 200 OK (Victim's Invoice! - IDOR)
```

---

## ২. Horizontal বনাম Vertical Privilege Escalation
* **Horizontal Privilege Escalation:** একই লেভেলের অন্য একজন ইউজারের ডেটা বা অ্যাকাউন্টে অ্যাক্সেস নেওয়া (যেমন: সাধারণ ইউজার `A` কর্তৃক সাধারণ ইউজার `B`-এর প্রোফাইল বা অর্ডার দেখা)।
* **Vertical Privilege Escalation:** সাধারণ ইউজার হিসেবে লগইন করে **উচ্চতর ক্ষমতাসম্পন্ন রোলের (যেমন: Admin)** ফাংশন বা ডেটা অ্যাক্সেস করা (যেমন: `/api/admin/delete_user` চালাতে পারা)।

---

## ৩. শক্তিশালী প্রতিরোধ ব্যবস্থা (Comprehensive Mitigation Strategy)
* **শুধু UUID ব্যবহার যথেষ্ট নয়:** `105`-এর বদলে লম্বা **UUID** ব্যবহার করা শুধু *Obfuscation* (লুকানো)—যদি UUID কোনোভাবে লিক হয় (লগ, রেফারার হেডার বা API রেসপন্সে), তবুও IDOR ঘটবে।
* **আসল সমাধান (Robust Server-Side Authorization):**
  1. **Object-Level Access Control:** প্রতিটি API রিকোয়েস্টে সার্ভারে যাচাই করা—`requested_resource.owner_id == current_authenticated_user.id` (অথবা ইউজার Admin কি না)।
  2. **Session/JWT থেকে পরিচয় নেওয়া:** রিকোয়েস্ট বডি বা URL-এর `user_id` বিশ্বাস না করে সার্ভারের **JWT Token / Session** থেকে ইউজার আইডি নেওয়া।
  3. **Deny by Default & RBAC:** Role-Based বা Attribute-Based Access Control (RBAC/ABAC) প্রয়োগ করা।
