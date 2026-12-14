# Topic 36: ECDSA (Elliptic Curve Digital Signature Algorithm) `★★★`

**প্রশ্ন:** ECDSA কী? এর Global Domain Parameters, Key Generation এবং ৬টি ধাপে Digital Signature Generation ও Verification প্রক্রিয়া চিত্র ও সমীকরণসহ সংক্ষেপে লিখ।

---

## উত্তর

### ১. ECDSA কী?
**ECDSA** হলো **FIPS 186 (2009)** কর্তৃক স্ট্যান্ডার্ডাইজড Elliptic Curve-ভিত্তিক ডিজিটাল সিগনেচার অ্যালগরিদম। এটি কম Bit Length-এ উচ্চ নিরাপত্তা দেয় বলে **IoT (Online Connected Devices)**-এ ব্যাপকভাবে ব্যবহৃত হয়।

---

### ২. Global Domain Parameters ও Key Generation
- **Global Parameters:** Prime $q$, কার্ভের সহগ $a, b$ ($y^2 = x^3 + ax + b \bmod q$), Base Point $G = (x_g, y_g)$, Order $n$ (যেখানে $nG = O$)।
- **Key Generation (Bob):**
  - **Private Key ($d$):** র‍্যান্ডম সংখ্যা, যেখানে $d \in [1, n-1]$
  - **Public Key ($Q$):** $Q = dG$

---

### ৩. Signature Generation (৬ ধাপ — Bob)
1. র‍্যান্ডম $k \in [1, n-1]$ নির্বাচন।
2. $P = (x, y) = kG$ এবং $r = x \bmod n$ (যদি $r = 0$, ধাপ ১-এ ফেরত)।
3. $t = k^{-1} \bmod n$।
4. $e = H(m)$ (SHA-2/SHA-3)।
5. $s = k^{-1}(e + dr) \bmod n$ (যদি $s = 0$, ধাপ ১-এ ফেরত)।
6. **Signature:** $(r, s)$।

---

### ৪. Signature Verification (Alice)
1. যাচাই করা যে $r, s \in [1, n-1]$।
2. $e = H(m)$, $w = s^{-1} \bmod n$।
3. $u_1 = ew \bmod n$, $u_2 = rw \bmod n$।
4. $X = (x_1, y_1) = u_1 G + u_2 Q$।
5. যদি $X = O$ হয়, বাতিল; নতুবা $v = x_1 \bmod n$।
6. **সিদ্ধান্ত:** যদি **$v = r$** হয়, তবে Signature **Valid**।

```text
Bob (Sign):    k, G ---> (x,y)=kG ---> r = x mod n ---> s = k^-1(e+dr) mod n ---> (r, s)
Alice (Verify): e=H(m), w=s^-1 ---> X = u1*G + u2*Q ---> v = x1 mod n ---> [ v == r ? ]
```
