---
tags:
  - vulnerability/
  - owasp/ # e.g., injection, broken_access_control
  - impact/ # e.g., rce, data_leak, dos
---
# 🐛 Vulnerability: [[Vulnerability_Name]]

## 📖 What is it?
*A concise explanation of the vulnerability. Explain it simply.*

## ⚙️ The Root Cause (Code / Architecture Perspective)
*Why does this happen? What did the developer miss? (e.g., Lack of input sanitization, trusting client-side data, insecure deserialization).*

### Vulnerable Code Example (Pseudo-code / Real code):
```javascript
// Example of how the bad code looks in the backend
let query = "SELECT * FROM users WHERE username = '" + userInput + "'";
```
## 💥 Detection & Exploitation

_How do you find it and how do you trigger it?_

**Indicators / Where to look:**

- _e.g., URL parameters, HTTP Headers, JSON bodies._
    

**Common Payloads:**
```plaintext
# Insert 2 or 3 of your most reliable payloads here ' OR 1=1 -- <script>alert(1)</script>
```

## 🛡️ Remediation (Secure Coding)

_How to patch this vulnerability. What libraries, frameworks, or security practices prevent this?_

### Secure Code Example:

```Javascript
// Example of the patched, secure code (e.g., Prepared Statements)
let query = "SELECT * FROM users WHERE username = ?";
db.execute(query, [userInput]);
```

## 🔗 Related Resources & Labs

- **Official Docs:** [OWASP Link / CWE Link]
    
- **Practiced in Machines:** [[Machine_Name_1]], [[Machine_Name_2]]
