
# 🛠 Nmap Cheat Sheet for CTFs

---

## 1️⃣ Full & Detailed Scan (Most Common)
```bash
nmap -p- -sC -sV -T4 <target-ip>
```
- Scans **all ports**, runs default scripts, detects service versions.  
- **Best all-rounder** for CTFs.

---

## 2️⃣ Fast Two-Step Scan (Speed + Thoroughness)
```bash
# Step 1: Find open ports fast
nmap -p- --min-rate 10000 -T4 <target-ip>

# Step 2: Deep scan only found ports
nmap -p <ports> -sC -sV <target-ip>
```
- Great for **big networks** or **slow VMs**.

---

## 3️⃣ Aggressive Enumeration
```bash
nmap -A -p- <target-ip>
```
- Runs **OS detection**, **version detection**, **default scripts**, **traceroute**.  
- **Very noisy** but useful when stealth doesn’t matter.

---

## 4️⃣ UDP Service Discovery (Often Missed in CTFs)
```bash
nmap -sU --top-ports 20 -T4 <target-ip>
```
- Checks top 20 UDP ports (DNS, SNMP, NTP, etc.).  
- Can find hidden services others miss.

---

## 5️⃣ Stealth Scan (Evade Basic IDS)
```bash
nmap -sS -p- -T2 <target-ip>
```
- SYN scan, slower timing, helps avoid detection.

---

## 6️⃣ Specific Script Scanning
```bash
nmap --script=vuln -p <ports> <target-ip>
```
- Uses NSE scripts to check for common vulnerabilities.

---

## 7️⃣ Banner Grabbing
```bash
nmap -p <ports> --script=banner <target-ip>
```
- Quickly gets banners for manual exploit searching.

---

## 💡 Pro CTF Tips
- Always start with a **full port scan** (`-p-`) — many flags hide services on high ports.
- If the target is slow, adjust speed with:  
  ```bash
  --min-rate 5000
  ```
- Save results:  
  ```bash
  nmap -p- -sC -sV -oN scan.txt <target-ip>
  ```
