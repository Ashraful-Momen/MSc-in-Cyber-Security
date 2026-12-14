# Topic 37: RSA-PSS Digital Signature & Verification `★★★ (VVI)`

**প্রশ্ন:** RSA-PSS (Probabilistic Signature Scheme) কী? MGF1, Encoding/Signing প্রক্রিয়া এবং Signature Verification সমীকরণসমূহ চিত্রসহ সংক্ষেপে বর্ণনা কর।

---

## উত্তর

### ১. RSA-PSS কী?
**RSA-PSS** হলো RSA Laboratories-এর সবচেয়ে নিরাপদ Probabilistic Signature Scheme (FIPS 186-এ অন্তর্ভুক্ত), যা মূলত **Financial Sector** (ব্যাংক ও পেমেন্ট)-এ ব্যবহৃত হয়। এতে র‍্যান্ডম **salt** ব্যবহার করায় একই মেসেজে প্রতিবার ভিন্ন Signature তৈরি হয়।

---

### ২. MGF1 (Mask Generation Function)
MGF1 হ্যাশ ফাংশন ব্যবহার করে যেকোনো নির্দিষ্ট দৈর্ঘ্যের (`maskLen`) মাস্ক তৈরি করে:
$$T = T \parallel \text{Hash}(X \parallel C), \quad C = 0, 1, \dots, k$$

---

### ৩. Encoding ও Signing প্রক্রিয়া (চিত্রসহ)
1. $m\text{Hash} = \text{Hash}(M)$ বের করা হয়।
2. র‍্যান্ডম `salt` দিয়ে $M' = \text{padding1} \parallel m\text{Hash} \parallel \text{salt}$ তৈরি করে $H = \text{Hash}(M')$ বের করা হয়।
3. $DB = \text{padding2} \parallel \text{salt}$ এবং $db\text{Mask} = \text{MGF}(H, \text{emLen} - h\text{Len} - 1)$।
4. $maskedDB = DB \oplus db\text{Mask}$।
5. **Encoded Message:** $EM = maskedDB \parallel H \parallel \text{0xbc}$।
6. **Signing Equation:** $m = EM$ হলে, Private Key $\{d, n\}$ দিয়ে Signature:
   $$s = m^d \bmod n$$

```text
M --> [Hash] --> mHash --> M'=[pad1||mHash||salt] --> [Hash] --> H
                                                                  |
DB=[pad2||salt] --------------------------> (+) <--- [MGF] <------+
                                             |                    |
                                             v                    v
                                      EM = [ maskedDB || H || 0xbc ] ---> s = m^d mod n
```

---

### ৪. Signature Verification Equations (`Question VVI`)
গ্রাহক Public Key $\{e, n\}$ ব্যবহার করে নিচের ধাপ ও সমীকরণে যাচাই করে:
1. **Decryption:**
   $$m = s^e \bmod n \implies EM = maskedDB \parallel H \parallel \text{0xbc}$$
   *(শেষ অক্টেট `0xbc` না হলে বাতিল।)*
2. **Mask অপসারণ:**
   $$db\text{Mask} = \text{MGF}(H, \text{emLen} - h\text{Len} - 1), \quad DB = maskedDB \oplus db\text{Mask}$$
3. **Salt উদ্ধার ও Hash মিলানো:** $DB$ থেকে `salt` নিয়ে $m\text{Hash} = \text{Hash}(M)$ এবং $M' = \text{padding1} \parallel m\text{Hash} \parallel \text{salt}$ তৈরি করে:
   $$H' = \text{Hash}(M') \implies \text{Valid if } H' = H$$
