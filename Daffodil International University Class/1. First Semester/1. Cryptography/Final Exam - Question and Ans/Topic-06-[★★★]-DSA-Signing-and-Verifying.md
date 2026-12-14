# Topic 06: DSA Signing and Verifying `★★★`

**প্রশ্ন:** NIST Digital Signature Algorithm (DSA) কী? চিত্র ও গাণিতিক সমীকরণসহ DSA-এর Signing ও Verifying প্রক্রিয়া সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. DSA কী?
**DSA (Digital Signature Algorithm)** হলো NIST কর্তৃক প্রদত্ত একটি ডিজিটাল সিগনেচার স্ট্যান্ডার্ড, যা **Elgamal** ও **Schnorr** অ্যালগরিদমের সমন্বয়ে তৈরি এবং **Discrete Logarithm** সমস্যার ওপর ভিত্তি করে কাজ করে।

---

### ২. Global Parameters ও Keys
- **Global Public Parameters:**
  - $p$ = $512$ থেকে $1024$-bit প্রাইম সংখ্যা
  - $q$ = $(p - 1)$-এর একটি প্রাইম ভাজক (divisor)
  - $g = h^{(p-1)/q} \bmod p > 1$ (যেখানে $1 < h < p-1$)
- **User Keys:**
  - **Private Key ($x$):** র‍্যান্ডম সংখ্যা, যেখানে $0 < x < q$
  - **Public Key ($y$):** $y = g^x \bmod p$
- **Per-Message Secret ($k$):** প্রতিটি মেসেজের জন্য নতুন র‍্যান্ডম সংখ্যা ($0 < k < q$)

---

### ৩. DSA Signing (স্বাক্ষর তৈরি — প্রেরক)
মেসেজ $M$-এর Hash $H(M)$ (SHA-1/SHA-2) নিয়ে দুটি সংখ্যা $(r, s)$ তৈরি করা হয়:
$$r = (g^k \bmod p) \bmod q$$
$$s = \big[k^{-1}(H(M) + x r)\big] \bmod q$$
- **Signature:** $(r, s)$ জোড়াটি মেসেজ $M$-এর সাথে পাঠানো হয়।

---

### ৪. DSA Verifying (স্বাক্ষর যাচাই — গ্রাহক)
প্রাপ্ত $(M', r', s')$ থেকে গ্রাহক নিচের সমীকরণগুলো হিসাব করে:
1. $w = (s')^{-1} \bmod q$
2. $u_1 = [H(M') \cdot w] \bmod q$
3. $u_2 = [(r') \cdot w] \bmod q$
4. $v = \big[(g^{u_1} \cdot y^{u_2}) \bmod p\big] \bmod q$
- **সিদ্ধান্ত:** যদি **$v = r'$** হয়, তবে Signature **Valid** (বৈধ), অন্যথায় বাতিল।

---

### চিত্র: DSA Signing ও Verifying

```text
(a) Signing (Sender)                         (b) Verifying (Receiver)
  M ---> [ Hash H ] ---> H(M)                  M' ---> [ Hash H ] ---> H(M')
                           |                                             |
  k, p, q, g ---> [ r ]    |                   s', q ---> [ w ]          |
                    |      v                                |            v
  x ------------> [ s ] <--+                   r', y ---> [ u1, u2 ] <---+
                    |                                       |
                    v                                       v
           Signature (r, s)                    p, q, g ---> [ v ] ---> [ Compare: v == r' ? ]
```
