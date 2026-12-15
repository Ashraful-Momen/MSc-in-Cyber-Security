# ১০. Telnet এবং SSH এর পার্থক্য ও Mitigation Techniques

## ১. Telnet বনাম SSH (Differences)

| বিষয় | Telnet | SSH (Secure Shell) |
| :--- | :--- | :--- |
| **নিরাপত্তা (Security)** | **অনিরাপদ** — সব ডেটা (পাসওয়ার্ডসহ) **Plaintext**-এ পাঠায়। | **নিরাপদ** — সব ডেটা **Encrypted** অবস্থায় পাঠায়। |
| **ডিফল্ট পোর্ট** | **Port 23** | **Port 22** |
| **Authentication** | শুধুমাত্র ইউজারনেম ও পাসওয়ার্ড (দুর্বল)। | পাসওয়ার্ড + **Public Key (RSA/Ed25519)**। |
| **Sniffing ঝুঁকি** | Wireshark দিয়ে সহজেই পাসওয়ার্ড দেখা যায়। | ডেটা এনক্রিপ্টেড থাকায় Sniffing করে পড়া যায় না। |
| **ব্যবহার** | বর্তমানে পুরনো/লোকাল টেস্ট ছাড়া ব্যবহার হয় না। | আধুনিক সব রিমোট সার্ভার অ্যাডমিনিস্ট্রেশনে ব্যবহৃত হয়। |

### **ASCII ডায়াগ্রাম:**
```text
Telnet: [Client] ---- "user: admin, pass: 1234" (Plaintext) ----> [Server] (Sniffable!)
SSH:    [Client] ==== "@#8f!x9$kL..." (Encrypted Tunnel) =======> [Server] (Secure!)
```

---

## ২. Mitigation Techniques (প্রতিরোধের উপায়)
1. **Disable Telnet:** সার্ভার ও নেটওয়ার্ক ডিভাইসে Telnet সম্পূর্ণ বন্ধ করে **SSH (v2)** চালু করা।
2. **Use Key-Based Auth:** পাসওয়ার্ডের বদলে **SSH Key Pair** ব্যবহার করা ও Root Login বন্ধ (`PermitRootLogin no`) করা।
3. **Firewall / ACL:** পোর্ট 23 ব্লক করা এবং পোর্ট 22 শুধুমাত্র নির্দিষ্ট বিশ্বস্ত IP-এর জন্য খোলা রাখা।
4. **Fail2Ban / Rate Limiting:** SSH-এ Brute-Force অ্যাটাক ঠেকাতে Fail2Ban ব্যবহার করা।
5. **Non-Standard Port / VPN:** রিমোট অ্যাক্সেসের জন্য VPN ব্যবহার করা বা SSH পোর্ট পরিবর্তন করা।
