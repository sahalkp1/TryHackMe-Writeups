# 🛠 Gobuster Cheat Sheet for CTFs

---

## 1️⃣ Basic Directory Enumeration
```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt
```
- `dir` → Directory brute force mode  
- `-u` → Target URL  
- `-w` → Wordlist  

---

## 2️⃣ HTTPS Enumeration
```bash
gobuster dir -u https://<target-ip> -w /usr/share/wordlists/dirb/common.txt -k
```
- `-k` → Ignore SSL/TLS certificate errors  

---

## 3️⃣ Custom File Extensions
```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
```
- `-x` → File extensions to test  

---

## 4️⃣ Larger Wordlist for CTFs
```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```
- Larger lists = more hidden content found  

---

## 5️⃣ Non-Standard Ports
```bash
gobuster dir -u http://<target-ip>:8080 -w /usr/share/wordlists/dirb/common.txt
```
- Add port if web service is running on a different one  

---

## 💡 CTF Tips
- Apache/Nginx → Use Gobuster for web directory & file brute force  
- SSH → Gobuster not useful (no directories)  
- Combine with **Nmap** results to focus on only web ports  
- For stealth, slow down requests:  
  ```bash
  -t 5
  ```
