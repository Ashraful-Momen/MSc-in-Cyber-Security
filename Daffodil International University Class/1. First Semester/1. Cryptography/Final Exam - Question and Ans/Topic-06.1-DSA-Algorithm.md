# ⚙️ DSA Algorithm Details (RSA-Style Exam-Ready Note)

> **Note:** DSA দিয়ে সরাসরি **Encryption/Decryption হয় না**; তাই আপনার সুবিধার জন্য RSA-এর **Encryption $\rightarrow$ Decryption** ফরম্যাটেই DSA-এর **Signing (স্বাক্ষর তৈরি) $\rightarrow$ Verifying (স্বাক্ষর যাচাই)** সাজিয়ে দেওয়া হলো। পরীক্ষার খাতায় অবশ্যই *Signing* ও *Verifying* শব্দদুটি লিখবেন।

---

## ১. DSA অ্যালগরিদমের ৩টি পর্যায় (Step-by-Step Algorithm)

### ধাপ ১: Key Generation (কী ও প্যারামিটার তৈরি)

1. **পাবলিক প্যারামিটার ($p, q, g$):**
* **$p$:** বিশাল প্রাইম সংখ্যা ($512$ থেকে $1024$-bit বা আধুনিক ক্ষেত্রে আরও বড়)।
* **$q$:** $(p - 1)$-এর একটি প্রাইম ভাজক (divisor)।
* **$g$:** Generator, $g = h^{(p-1)/q} \pmod p$ *(যেখানে $1 < h < p-1$ এবং $g > 1$)*।


2. **প্রাইভেট কী ($x$):** র‍্যান্ডম সংখ্যা, যেখানে $0 < x < q$।
3. **পাবলিক কী ($y$):**

$$y = g^x \pmod p$$


4. **ফলাফল:**
* **Public Key:** $PU = \{p, q, g, y\}$
* **Private Key:** $PR = \{x\}$



---

### ধাপ ২: Signing (স্বাক্ষর তৈরি — RSA-এর Encryption-এর মতো)

* **ইনপুট:** মেসেজ $M$, তার হ্যাশ $H(M)$, প্রাইভেট কী $x$, এবং প্রতি মেসেজের জন্য নতুন র‍্যান্ডম সংখ্যা $k$ ($0 < k < q$)।
* **সূত্র (দুটি সংখ্যা $r, s$ তৈরি হয়):**

$$r = (g^k \pmod p) \pmod q$$


$$s = \big[k^{-1}(H(M) + x \cdot r)\big] \pmod q$$


* **ফলাফল (Signature):** $(r, s)$ জোড়াটি মেসেজ $M$-এর সাথে প্রাপকের কাছে পাঠানো হয়।

---

### ধাপ ৩: Verifying (স্বাক্ষর যাচাই — RSA-এর Decryption-এর মতো)

* **ইনপুট:** প্রাপ্ত মেসেজ ও সিগনেচার $(M', r', s')$ এবং প্রেরকের পাবলিক কী $\{p, q, g, y\}$।
* **সূত্র:**
1. $w = (s')^{-1} \pmod q$
2. $u_1 = [H(M') \cdot w] \pmod q$
3. $u_2 = [r' \cdot w] \pmod q$
4. $v = \big[(g^{u_1} \cdot y^{u_2}) \pmod p\big] \pmod q$


* **সিদ্ধান্ত:** যদি **$v = r'$** হয়, তবে Signature **Valid (বৈধ)**; অন্যথায় বাতিল।

---

## ২. ASCII Diagram (Signing ও Verifying)

```text
  [ প্রেরক / Sender ]                                  [ প্রাপক / Receiver ]

  M ---> [ Hash H ] ---> H(M)                          M' ---> [ Hash H ] ---> H(M')
                           |                                                     |
  k, p, q, g ---> [ r ]    |                           s', q ---> [ w ]          |
                    |      v                                        |            v
  x ------------> [ s ] <--+                           r', y ---> [ u1, u2 ] <---+
                    |                                               |
                    v                                               v
           Signature (r, s) -----> (ইন্টারনেট) -----> p, q, g ---> [ v ] ---> [ v == r' ? ]
                                                                                (Valid/Invalid)

```

---

## ৩. অ্যালগরিদমিক অপ্টিমাইজেশন ও নিরাপত্তা (RSA স্টাইলে)

* **ভিত্তি ও বৈশিষ্ট্য:** DSA মূলত **ElGamal ও Schnorr** অ্যালগরিদম থেকে তৈরি এবং **Discrete Logarithm** সমস্যার ওপর নির্ভর করে। এটি Encryption করে না, শুধু **Authentication ও Integrity** দেয়।
* **সম্ভাব্য আক্রমণ ও ডিফেন্স:**
* *Per-Message Secret ($k$) Reuse Attack:* দুটি আলাদা মেসেজে **একই $k$** ব্যবহার করলে আক্রমণকারী সহজেই প্রাইভেট কী **$x$** বের করে ফেলতে পারে। তাই প্রতি মেসেজে নতুন ও ইউনিক $k$ ব্যবহার করা বাধ্যতামূলক।
* *Hash Collision:* পুরোনো **SHA-1** এর পরিবর্তে আধুনিক ও নিরাপদ **SHA-256 / SHA-3** ব্যবহার করা হয়।
* *Key Size:* Brute-force বা Discrete Log আক্রমণ ঠেকাতে বর্তমানে **2048-bit বা তার বেশি** সাইজের $p$ ব্যবহার করা হয়।
