# Topic 04: Basic Uses of Hash Function

**প্রশ্ন:** Message Authentication-এ Hash Function-এর ৪টি মৌলিক ব্যবহার চিত্র ও সমীকরণসহ সংক্ষেপে লিখ।

---

## উত্তর

Hash Function $H$ যেকোনো দৈর্ঘ্যের মেসেজ $M$-কে একটি Fixed-size **Message Digest** $h = H(M)$-এ রূপান্তর করে। শুধু $H(M)$ পাঠালে আক্রমণকারী (MitM) মেসেজ ও হ্যাশ দুটোই বদলে দিতে পারে; তাই $H(M)$-কে সুরক্ষিত করতে ৪টি উপায় ব্যবহার করা হয়:

---

### ১. মেসেজ ও হ্যাশ উভয়ই Encrypt করা (Symmetric)
- প্রেরক $A$ মেসেজের সাথে হ্যাশ যোগ করে পুরোটাকে Secret Key $K$ দিয়ে Encrypt করে:
  $$Y = E\big(K,\; [M \parallel H(M)]\big)$$
- **সুবিধা:** **Confidentiality + Authentication** দুটোই দেয়।

```text
Source A                                              Destination B
  M --+--> [ H ] --> H(M)                               +--> M
      |                |                                |
      v                v                                |
  [ M || H(M) ] --> [ E(K) ] --- Y ---> [ D(K) ] -------+--> [ H ] --> [ Compare ]
```

---

### ২. শুধু Hash Code Encrypt করা (Symmetric)
- মেসেজ $M$ খোলা (plaintext) থাকে, শুধু $H(M)$-কে Key $K$ দিয়ে Encrypt করে পাঠানো হয়:
  $$M \;\parallel\; E\big(K,\; H(M)\big)$$
- **সুবিধা:** Confidentiality না লাগলে শুধু **Authentication** দেয় এবং প্রসেসিং খরচ অনেক কম হয়।

```text
Source A                                              Destination B
  M --+--> [ H ] --> [ E(K) ]                           M --+--> [ H ] ---+
      |                 |                                   |             v
      v                 v                                   |        [ Compare ]
    [ M || E(K, H(M)) ] ------------------------------------+--> [ D(K) ] ^
```

---

### ৩. Encryption ছাড়া Shared Secret $S$ ব্যবহার করে
- $A$ এবং $B$-এর মধ্যে একটি গোপন মান $S$ শেয়ার করা থাকে (যা নেটওয়ার্কে পাঠানো হয় না)। মেসেজের সাথে $S$ যোগ করে হ্যাশ বের করা হয়:
  $$M \;\parallel\; H(M \parallel S)$$
- **সুবিধা:** কোনো Encryption ছাড়াই **Authentication** দেয় (সবচেয়ে দ্রুত)।

```text
Source A                                              Destination B
  M --+--> [ M || S ] --> [ H ]                         M --+--> [ M || S ] --> [ H ]
      |       ^             |                               |       ^             |
      v       S             v                               |       S             v
    [ M || H(M || S) ] -------------------------------------+---------------> [ Compare ]
```

---

### ৪. Shared Secret $S$ + Symmetric Encryption
- (৩) নম্বর পদ্ধতির পুরো ব্লকটিকেই Key $K$ দিয়ে Encrypt করে পাঠানো হয়:
  $$Y = E\big(K,\; [M \parallel H(M \parallel S)]\big)$$
- **সুবিধা:** সর্বোচ্চ নিরাপত্তা (**Confidentiality + Authentication**)।

```text
Source A                                                      Destination B
  M --+--> [M||S] --> [H] --> [ M || H(M||S) ] --> [ E(K) ] ---> [ D(K) ] --> M & [M||S]-->[H]-->[Compare]
```
