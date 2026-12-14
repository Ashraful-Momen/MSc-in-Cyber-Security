# Topic 12: PGP Message Reception `★★★`

**প্রশ্ন:** চিত্রসহ PGP Message Reception প্রক্রিয়া সংক্ষেপে বর্ণনা কর।

---

## উত্তর

গ্রাহকের (Receiver) প্রান্তে PGP মেসেজ গ্রহণ ও যাচাই করার প্রক্রিয়াটি Message Generation-এর ঠিক বিপরীত ধাপে সম্পন্ন হয়:

---

### PGP Message Reception-এর ধাপসমূহ (গ্রাহকের প্রান্তে)

১. **Radix-64 Decoding:**
   - প্রাপ্ত ASCII টেক্সটকে আবার মূল বাইনারি ডেটায় রূপান্তর করা হয়।

২. **Session Key Decryption:**
   - গ্রাহক তার নিজের **Private Key ($PR_b$)** ব্যবহার করে মেসেজের শুরুতে থাকা Encrypted Session Key-টি Decrypt করে মূল **Session Key ($K_s$)** উদ্ধার করে:
     $$K_s = D\big(PR_b,\; E(PU_b, K_s)\big)$$

৩. **Message Decryption:**
   - প্রাপ্ত Session Key $K_s$ ব্যবহার করে বাকি অংশটি Decrypt করে Compressed ব্লকটি পাওয়া যায়।

৪. **Decompression (Unzip):**
   - ZIP অ্যালগরিদম ব্যবহার করে ব্লকটিকে Decompress করে **Signature** এবং মূল **মেসেজ $M$** আলাদা করা হয়।

৫. **Signature Verification (Authentication):**
   - প্রেরকের **Public Key ($PU_a$)** দিয়ে Signature-টি Decrypt করে প্রেরকের পাঠানো Hash পাওয়া যায়।
   - প্রাপ্ত মেসেজ $M$-এর ওপর একই **Hash Function (SHA-1)** চালিয়ে নতুন Hash বের করা হয় এবং দুটো মিলিয়ে দেখা হয়:
     $$D\big(PU_a,\; E(PR_a, H(M))\big) \stackrel{?}{=} H(M)$$
   - মিলে গেলে মেসেজটি **Authentic** (আসল প্রেরকের এবং অপরিবর্তিত) বলে প্রমাণিত হয়।

---

### চিত্র: PGP Message Reception

```text
Input --> [ Radix-64 Decode ] --+--> E(PU_b, K_s) --> [ D(PR_b) ] --> K_s
                                |                                      |
                                |                                      v
                                +--> Encrypted Data --------------> [ D(K_s) ]
                                                                       |
                                                                       v
                                                               [ Decompress (ZIP) ]
                                                                   |          |
                                                       Signature <-+          +-> Message M
                                                           |                        |
                                                           v                        v
                                                      [ D(PU_a) ]               [ Hash H ]
                                                           |                        |
                                                           +------> [ Compare ] <---+
```
