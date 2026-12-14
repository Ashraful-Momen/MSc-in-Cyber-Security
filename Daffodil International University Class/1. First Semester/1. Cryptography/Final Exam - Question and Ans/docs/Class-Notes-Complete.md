# Cryptography & Network Security — Complete Class Notes (From Class Pics)

*`docs/Pic/`-এর ১৩টি ক্লাস নোটের ছবির সব টপিক, স্টার (`***`) ও `v.v.i` মার্কসহ সহজ বাংলায় সম্পূর্ণ নোট (চিত্র ও সমীকরণসহ)*

---

## পার্ট–১: Chapter 13 — Digital Signatures (`IMG_192553`, `IMG_192557`)

### ১. NIST Digital Signature Algorithm (DSA) `[***]`
- এটি **Elgamal + Schnorr** ডিজিটাল সিগনেচার অ্যালগরিদমের সমন্বয়ে তৈরি (Discrete Logarithm সমস্যার ওপর ভিত্তি করে)।
- **Global Public Parameters:** $p$ (512–1024 bit prime), $q$ ($p-1$-এর prime divisor), $g = h^{(p-1)/q} \bmod p > 1$।
- **Keys:** Private Key $x \in (0, q)$, Public Key $y = g^x \bmod p$।
- **Signing (স্বাক্ষর তৈরি):** (র‍্যান্ডম $k$, যেখানে $0 < k < q$)
  $$r = (g^k \bmod p) \bmod q$$
  $$s = \big[k^{-1}(H(M) + x r)\big] \bmod q \implies \text{Signature} = (r, s)$$
- **Verifying (যাচাই):**
  $$w = (s')^{-1} \bmod q, \quad u_1 = [H(M')w] \bmod q, \quad u_2 = (r')w \bmod q$$
  $$v = \big[(g^{u_1} y^{u_2}) \bmod p\big] \bmod q \implies \text{Valid if } v = r'$$

---

### ২. Elliptic Curve Digital Signature Algorithm (ECDSA) `[***]`
- **FIPS 186 (2009)** কর্তৃক স্ট্যান্ডার্ডাইজড; **IoT (Online Connected Device)**-এ কম বিটে বেশি নিরাপত্তার জন্য ব্যবহৃত হয়।
- **Global Domain Parameters:** Prime $q$, কার্ভ প্যারামিটার $a, b$ ($y^2 = x^3 + ax + b \bmod q$), Base Point $G = (x_g, y_g)$, Order $n$ ($nG = O$)।
- **Key Generation:** Private Key $d \in [1, n-1]$, Public Key $Q = dG$।
- **Signing (৬ ধাপ):**
  1. র‍্যান্ডম $k \in [1, n-1]$ নির্বাচন।
  2. $P = (x, y) = kG$ এবং $r = x \bmod n$ (যদি $r=0$, ধাপ ১-এ ফেরত)।
  3. $t = k^{-1} \bmod n$।
  4. $e = H(m)$ (SHA-2/SHA-3)।
  5. $s = k^{-1}(e + dr) \bmod n$ (যদি $s=0$, ধাপ ১-এ ফেরত)।
  6. Signature = $(r, s)$।
- **Verification:** $w = s^{-1} \bmod n$, $u_1 = ew$, $u_2 = rw$, $X = (x_1, y_1) = u_1 G + u_2 Q$। যদি $v = x_1 \bmod n = r$ হয়, তবে Signature বৈধ।

---

### ৩. RSA-PSS (Probabilistic Signature Scheme) `[*** | v.v.i]`
- **ব্যবহার:** Financial Sector (ব্যাংক/পেমেন্ট)-এ সবচেয়ে নিরাপদ RSA সিগনেচার স্কিম।
- **MGF1 (Mask Generation Function):** যেকোনো দৈর্ঘ্যের মাস্ক তৈরি করে:
  $$T = T \parallel \text{Hash}(X \parallel C), \quad \text{counter } C = 0 \dots k$$
- **Encoding & Signing (চিত্রসহ):**
  1. $m\text{Hash} = \text{Hash}(M)$, র‍্যান্ডম `salt` দিয়ে $M' = \text{padding1} \parallel m\text{Hash} \parallel \text{salt}$।
  2. $H = \text{Hash}(M')$, $DB = \text{padding2} \parallel \text{salt}$।
  3. $db\text{Mask} = \text{MGF}(H, \text{emLen} - h\text{Len} - 1)$, $maskedDB = DB \oplus db\text{Mask}$।
  4. $EM = maskedDB \parallel H \parallel \text{0xbc}$।
  5. **Signature Equation:** $s = m^d \bmod n$ (যেখানে $m = EM$)।
- **Verification Equation (`Question v.v.i`):**
  $$m = s^e \bmod n \quad (\text{রিসিভার } m \text{ ডিক্রিপ্ট করে } maskedDB, H \text{ আলাদা করে } DB \text{ ও } H' \text{ মিলিয়ে যাচাই করে})$$

```text
M --> [Hash] --> mHash --> M'=[pad1||mHash||salt] --> [Hash] --> H
                                                                  |
DB=[pad2||salt] --------------------------> (+) <--- [MGF] <------+
                                             |                    |
                                             v                    v
                                      EM = [ maskedDB || H || 0xbc ] ---> s = m^d mod n
```

---

## পার্ট–২: Chapter 14 — Key Management & Distribution (`IMG_192608` – `IMG_192633`)

### ৪. Symmetric Key Hierarchy (Fig 14.2)
- **Data** $\leftarrow$ এনক্রিপ্ট হয় **Session Key** দিয়ে $\leftarrow$ এনক্রিপ্ট হয় **Master Key** দিয়ে (অ-ক্রিপ্টোগ্রাফিক সুরক্ষা)।
- **Key Distribution:** (১) ফিজিক্যাল ডেলিভারি, (২) তৃতীয় পক্ষ (KDC), (৩) পুরনো Key দিয়ে নতুন Key।

### ৫. Key Distribution Center (KDC) — Fig 14.3 `[***]`
দুইজন ইউজার $A$ এবং $B$ নিরাপদে যোগাযোগের জন্য KDC থেকে Session Key ($K_s$) নেয়:
1. $A \rightarrow \text{KDC}: ID_A \parallel ID_B \parallel N_1$ (Nonce)
2. $\text{KDC} \rightarrow A: E(K_a, [K_s \parallel ID_A \parallel ID_B \parallel N_1]) \parallel E(K_b, [K_s \parallel ID_A])$
3. $A \rightarrow B: E(K_b, [K_s \parallel ID_A])$
4. $B \rightarrow A: E(K_s, N_2)$
5. $A \rightarrow B: E(K_s, f(N_2))$

```text
+-----+   (1) ID_A || ID_B || N1   +-----+
|  A  | -------------------------> | KDC |
|     | <------------------------- |     |
+-----+  (2) E(Ka,[Ks..]) || Ticket+-----+
   |   ^
   |   | (4) E(Ks, N2)
   v   |
+-----+  (3) Ticket: E(Kb,[Ks||ID_A]) & (5) E(Ks, f(N2))
|  B  | <-----------------------------------------------+
+-----+
```

### ৬. Centralized vs. Decentralized Key Distribution `[***]`
- **Centralized (KDC):** বড় নেটওয়ার্কে ভালো, একটি কেন্দ্রীয় সার্ভার সব Key ম্যানেজ করে (যেমন: Kerberos)।
- **Decentralized (DKD):** ছোট লোকাল নেটওয়ার্কে ভালো; কোনো কেন্দ্রীয় সার্ভার ছাড়াই $A$ সরাসরি $B$-কে Master Key ($K_m$) দিয়ে Session Key পাঠায় ($N$ জন নোডের জন্য $\frac{N(N-1)}{2}$ টি Key লাগে)।
- **অন্যান্য টপিক:** Control Vector (Fig 14.6), Asymmetric Encryption দিয়ে Symmetric Key Distribution (Man-in-the-Middle Attack-এর ঝুঁকি থাকে), IBM Hybrid Scheme (Fig 14.9)।

### ৭. X.509 Certificate Format (Fig 14.15, Page 461) `[***]`
CA-এর Private Key ($PR_{\text{CA}}$) দিয়ে সাইন করা Public-Key Certificate:
- **ফিল্ডসমূহ:** `Version (v1/v2/v3)` $\rightarrow$ `Serial Number` $\rightarrow$ `Signature Alg ID` $\rightarrow$ `Issuer Name (CA)` $\rightarrow$ `Period of Validity` $\rightarrow$ `Subject Name` $\rightarrow$ `Subject Public Key Info` $\rightarrow$ `Issuer/Subject Unique ID (v2/v3)` $\rightarrow$ `Extensions (v3)` $\rightarrow$ `Signature`।

### ৮. PKIX Architectural Model (Fig 14.17) `[***]`
- **কেন থার্ড পার্টি (CA) থেকে সার্টিফিকেট কিনি?** বিশ্বাসযোগ্যতা (Trust), পরিচয় যাচাই (Authentication), এবং সার্টিফিকেট বাতিল (CRL) ম্যানেজ করার জন্য।
- **মূল উপাদান:** End Entity (ইউজার), **CA** (Certificate ইস্যু করে), **RA** (Registration Authority — পরিচয় যাচাই করে), **CRL Issuer**, এবং **Repository** (সার্টিফিকেট সংরক্ষণ)।

---

## পার্ট–৩: Chapter 15 — User Authentication & Kerberos (`IMG_192643` – `IMG_192653`)

### ৯. Replay Attack প্রতিরোধ & Kerberos Overview (Fig 15.2, Page 490) `[v.v.i]`
- **Replay Attack প্রতিরোধ:** **Timestamp** এবং **Challenge/Response (Nonce)** ব্যবহার করে।
- **Kerberos:** MIT-এর Project Athena; মূল শর্ত: **Secure, Reliable, Transparent**।
- **৩ ধাপ:** (১) $C \rightarrow AS$ থেকে TGT নেওয়া, (২) $C \rightarrow TGS$ থেকে Service Ticket নেওয়া, (৩) $C \rightarrow V$ সার্ভিস নেওয়া।
  $$\text{Ticket} = E\big(K_v,\; [K_{c,v} \parallel ID_c \parallel AD_c \parallel ID_v \parallel TS \parallel \text{Lifetime}]\big)$$

### ১০. Kerberos v4 vs. Kerberos v5 `[***]` & Realms (Fig 15.3, 15.4) `[***]`
| বিষয় | Kerberos v4 | Kerberos v5 |
| :--- | :--- | :--- |
| **Encryption** | শুধু DES | যেকোনো Encryption (AES, 3DES ইত্যাদি) |
| **Ticket Lifetime** | সর্বোচ্চ ~২১ ঘণ্টা | ইচ্ছামতো দীর্ঘ সময় |
| **Network Protocol** | শুধু IPv4 | যেকোনো নেটওয়ার্ক প্রোটোকল |
| **Inter-Realm Auth** | জটিল | সহজ ও নিরাপদ (Hierarchical Realms) |

- **Kerberos Realms (Fig 15.3/15.4):** একটি Realm-এর ক্লায়েন্ট অন্য Realm-এর সার্ভিস পেতে চাইলে স্থানীয় TGS থেকে রিমোট TGS-এর জন্য Cross-Realm TGT নেয়।

---

## পার্ট–৪: CNC Slide 9 — PGP, IPsec, Web Security, SSL, SET (`IMG_192653`, `IMG_192706`)

### ১১. PGP (Pretty Good Privacy) `[***]`
- **Message Generation:** $M \rightarrow \text{Hash} \rightarrow \text{Sign } (PR_a) \rightarrow \text{ZIP} \rightarrow \text{Encrypt } (K_s) \rightarrow K_s \text{ Encrypt } (PU_b) \rightarrow \text{Radix-64}$।
- **Message Reception:** ঠিক উল্টো ধাপ ($\text{Radix-64 Decode} \rightarrow D(PR_b) \rightarrow D(K_s) \rightarrow \text{Unzip} \rightarrow \text{Verify } (PU_a)$)।

### ১২. IP Security (IPsec) `[***]`
- **কেন ব্যবহার করি:** Network Layer-এ সব অ্যাপ্লিকেশনের জন্য স্বচ্ছ (Transparent) নিরাপত্তা, Routing Security ও VPN-এর জন্য।
- **AH (Authentication Header):** **Authentication + Integrity (A+I)** দেয় (Confidentiality দেয় না)।
- **ESP (Encapsulating Security Payload):** **Authentication + Encryption (A+E)** দুটোই দেয়।
- **Modes:**
  - **Transport Mode:** শুধু IP Payload এনক্রিপ্ট হয় (Host-to-Host)।
  - **Tunnel Mode:** পুরো IP প্যাকেট (Header সহ) এনক্রিপ্ট হয়ে নতুন IP Header যুক্ত হয় (Gateway-to-Gateway / VPN)।
- **Combining SAs:** Transport Adjacency ও Iterated Tunneling-এর মাধ্যমে AH ও ESP একসাথে ব্যবহার করা যায়।

### ১৩. Web Security, SSL Handshake & SET `[***]`
- **Web Security Layers:** Network (IPsec), Transport (SSL/TLS/HTTPS), Application (SET/Kerberos)।
- **SSL Handshake Protocol (Client + Server):** (১) Capabilities বিনিময় (Hello), (২) Server Certificate পাঠানো, (৩) Key Exchange, (৪) Finished — এরপর এনক্রিপ্টেড ডেটা আদান-প্রদান শুরু।
- **SET (Secure Electronic Transaction):** ব্যাংক (Visa/Mastercard) কর্তৃক অনলাইন ক্রেডিট কার্ড পেমেন্ট সুরক্ষার প্রোটোকল (**Dual Signature** ব্যবহার করে যাতে Merchant কার্ড নম্বর না দেখে, আর Bank অর্ডারের বিবরণ না দেখে)।

---

## পার্ট–৫: CNC Slide 10 — Intruders, Malware, DDoS (`IMG_192711`, `IMG_192719`)

### ১৪. Intruders & Intrusion Detection `[***]`
- **Intrusion Detection-এর ২টি ধরন:**
  1. **Statistical Anomaly Detection:** স্বাভাবিক আচরণের প্রোফাইল বা Threshold-এর সাথে তুলনা করে অস্বাভাবিক কিছু ধরলে অ্যালার্ট দেয়।
  2. **Rule-Based (Signature) Detection:** আগে থেকে জানা আক্রমণের প্যাটার্ন বা রুলের সাথে মিলিয়ে অনুপ্রবেশ শনাক্ত করে।
- **Audit Records:** Native (OS-এর লগ) ও Detection-Specific।
- **Distributed IDS Architecture:** অনেকগুলো **Agent** (হোস্ট ও ল্যান মনিটর) $\rightarrow$ **Central Manager**-এ রিপোর্ট পাঠায়।

### ১৫. Malicious Software, Virus & Countermeasures
- **ধরন (Fig Tree):** Backdoor/Trapdoor, Logic Bomb, Trojan Horse, Virus, Worm, Zombie।
- **Virus Operation Phases:** (১) **Dormant** (সুপ্ত), (২) **Propagation** (বিস্তার), (৩) **Triggering** (সক্রিয় হওয়া), (৪) **Execution** (ক্ষতি করা)।
- **Worm Technology:** Multiplatform, Multiexploit, Ultrafast spreading (নেটওয়ার্ক দিয়ে নিজে নিজে ছড়ায়)।
- **Countermeasures:** Anti-Virus (Signature, Generic Decryption), **Digital Immune System** (স্বয়ংক্রিয়ভাবে নতুন ভাইরাস ধরে প্যাচ/সিগনেচার ছড়ানো), Behaviour-Blocking Software।

### ১৬. Distributed Denial of Service (DDoS)
- আক্রমণকারী (Attacker) অনেকগুলো **Handler (Master)** এবং হাজার হাজার **Zombie (Agent)** কম্পিউটার দখল করে একসাথে টার্গেট সার্ভারে প্রচুর ট্র্যাফিক পাঠিয়ে সার্ভার অচল করে দেয়।

```text
  Attacker ---> [ Handlers ] ---> [ Zombies / Agents ] ===(Flood Traffic)===> [ Victim Server ]
```
