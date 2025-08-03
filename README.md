# 🇮🇳 Indian Army CTF 2025 – Full Writeup

**Neeraj Chaudhary**
CTF Handle: `bx00m3r`
📅 **Date**: May 20, 2025
⏱ **Time**: 11:00 AM – 5:00 PM
🏆 **Score**: 4/4 Flags Captured (Full Score)

---

## 🚩 Flags Captured

| Flag # | Description              | Points | Flag                                 |                        
| ------ | ------------------------ | ------ | ------------------------------------ |
| 1      | Web Admin Login Bypass   | 100    | `ITCTF{W3b_@dm\|n_1o9in_Succe$$}` |
| 2      | User Shell Access (john) | 200    | `ITCTF{jo#n_u$er_@ccess_Done!}`      |                        
| 3      | Admin Privilege Gained   | 300    | `ITCTF{$trin9_4dm1n_p0w3r_unl0ck3d}` |                        
| 4      | Root Compromise          | 500    | `ITCTF{Y0u_H@ve_The_P0w3r_N0w}`      |                        

---

## 🧠 Attack Path Summary

### 1. 🔍 Recon & Enumeration

* Scanned local network: `arp-scan --localnet`
* Found web interface on unknown host
* Used `ffuf` to discover hidden directories

### 2. 💥 Web Exploitation

* SQL Injection on login form to bypass authentication

### 3. 🐚 Reverse Shell & Initial Foothold

* Uploaded `php-reverse-shell.php` via `/upload.php`
* Listener caught shell using `nc -lvnp 1234`

### 4. 🧑‍💻 Privilege Escalation

* Found SUID binaries using `find / -perm /4000`
* Extracted private SSH key, logged in as `john`

### 5. 🗂 Backup Archive Cracking

* Found `/backup/backup.zip`
* Cracked password using `zip2john` + `john` + `rockyou.txt`

### 6. 🔐 Root Access via Custom Binary

* Analyzed and exploited `hydra_key` binary using `ltrace`
* Gained root shell access

---

## 🛠 Tools Used

* Network: `arp-scan`, `ffuf`
* Exploitation: SQLi, file upload, reverse shell
* Post-exploitation: `find`, `linpeas`, `zip2john`, `john`, `ltrace`
* Privilege Escalation: SSH key abuse, binary analysis

---

## 🎯 Outcome

Simulated a full compromise scenario:

* Recon to root access
* Demonstrated key offensive tactics
* Gained practical experience in red teaming and critical infrastructure exploitation

---

## 🙌 Acknowledgements

> *“Mission accomplished. Flag captured. For code, for country — Jai Hind 🇮🇳”*

---
