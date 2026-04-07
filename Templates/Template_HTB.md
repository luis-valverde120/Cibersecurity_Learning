---
tags:
  - htb/machine
  - os/ # e.g., linux, windows
  - difficulty/ # e.g., easy, medium, hard
date: {{date}}
target_ip: 
status: 🔴 In Progress # Change to 🟢 Completed
---

# 🎯 [[Machine_Name]]

## 1. 🗺️ Reconnaissance & Architecture
*Goal: Map the attack surface and understand the infrastructure.*

### Nmap Scan
```bash
# Insert full nmap command and output here
# e.g., nmap -p- --min-rate 5000 -sC -sV -Pn <IP>
```

**Open Ports & Services:**
- [ ] **Port / Service / Version:** (e.g., 22 / SSH / OpenSSH 7.2)
- [ ] **Port / Service / Version:** (e.g., 80 / HTTP / Apache 2.4.18)

## 2. 🔍 Deep Enumeration

_Goal: Interact with the discovered services to find misconfigurations or vulnerabilities._

### Port XX - [Service Name]

- **Technologies Detected:** (e.g., PHP, Node.js, IIS)
    
- **Directory Brute-forcing (ffuf/gobuster):**
    
- **Analysis & Findings:** _How is the application structured? Are there interesting input fields, API endpoints, or default credentials?_
    

_(Link potential vulnerabilities here: e.g., Possible [[SQL Injection]] or [[LFI]])_

## 3. 💣 Initial Access (Foothold)

_Goal: Exploit a vulnerability to gain a reverse shell or initial system access._

- **Vulnerability / Logic Flaw:** - **Attack Vector:**
    
- **Exploit Code / Payload:**
    
```bash
# Insert the payload, reverse shell one-liner, or Python script used.
```

- **Proof of Concept:** _(Insert a screenshot or the terminal output showing the successful shell)_
    
- **Local User Flag:** `[Insert user.txt hash here]`
## 4. 👑 Privilege Escalation (PrivEsc)

_Goal: Elevate privileges from a standard user to root/Administrator._

### Local Enumeration

- **Current User:** (Output of `whoami`)
    
- **System Info:** (Kernel version, OS release)
    
- **Privilege Vectors Checked:** - [ ] Sudo permissions (`sudo -l`)
    
    - [ ] SUID binaries (`find / -perm -4000 2>/dev/null`)
        
    - [ ] Cron jobs / Scheduled tasks
        
    - [ ] Internal ports (`netstat -tulnp`)
        

### Exploitation

- **Vulnerable Configuration:** _(e.g., Writable script executed by root via cron)_
    
- **Escalation Steps:**
    

- **Root Flag:** `[Insert root.txt hash here]`

## 5. 🧠 Post-Mortem & Developer Perspective

_Goal: Solidify the knowledge and think like a secure software engineer._

- **Key Concepts Learned:** _(Link to new theory notes, e.g., Understood [[Server-Side Request Forgery]])_
    
- **Roadblocks:** _(Where did I get stuck and how did I overcome it?)_
    
- **Remediation / Secure Code:** _(If I built this system, how would I patch this vulnerability at the code or architecture level?)_