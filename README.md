# 🔀 Bash Conditional Statements — Complete Guide for Shell Scripting (2026)

![Linux](https://img.shields.io/badge/Linux-Guide-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-green)
![Updated](https://img.shields.io/badge/Updated-2026-orange)
![Focus](https://img.shields.io/badge/Focus-Conditional%20Logic-important)

> Want your Bash scripts to make intelligent decisions automatically?  
> Conditional statements are the foundation of automation in Linux shell scripting.

📖 **[Full Guide (if + elif + case + operators + examples → linuxteck.com)](https://www.linuxteck.com/bash-conditional-statements/?utm_source=github&utm_medium=repo&utm_campaign=conditional-statements)**

---

## ⚡ 1-Minute Understanding

Conditional statements allow Bash scripts to:

- Check conditions  
- Compare values  
- Validate input  
- Make decisions dynamically  

💡 Without conditions, scripts can’t react intelligently.

---

## 🖼️ Preview

> Conditional logic in Bash shell scripting

![Preview](https://raw.githubusercontent.com/linuxteck/bash-conditionals/main/conditional-preview.png)

---

## 🧠 Why This Guide Exists

Most shell scripts rely heavily on decision-making logic.  
Understanding conditional statements is essential for real automation.

This guide helps you:
- Understand Bash decision-making  
- Build smarter shell scripts  
- Automate tasks safely and efficiently  

---

## 🔄 Types of Bash Conditional Statements

| Statement | Purpose |
|-----------|---------|
| `if` | Run commands if condition is true |
| `if-else` | Add fallback logic |
| `if-elif-else` | Check multiple conditions |
| `case` | Handle menu-style choices |
| Nested conditions | Complex logic workflows |

---

## 👉 Want full explanations and real-world scripting examples?  
Read here:  
https://www.linuxteck.com/bash-conditional-statements/?utm_source=github&utm_medium=repo

---

## 🚀 Simple if Statement (Copy-Paste Ready)

```bash
#!/bin/bash

num=10

if [ $num -gt 5 ]; then
    echo "Number is greater than 5"
fi
```

---

## 🧪 if-else Example

```bash
#!/bin/bash

read -p "Enter password: " pass

if [ "$pass" = "linuxteck" ]; then
    echo "Access Granted"
else
    echo "Access Denied"
fi
```

---

## 🧪 case Statement Example

```bash
#!/bin/bash

read -p "Choose option (1-2): " choice

case $choice in
    1) echo "Option One" ;;
    2) echo "Option Two" ;;
    *) echo "Invalid option" ;;
esac
```

---

## 🔄 Common Conditional Operators

| Operator | Meaning |
|----------|--------|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-f` | File exists |
| `-d` | Directory exists |
| `-z` | String is empty |

---

## 🎯 Real-World Use Cases

```bash
# Deployment validation
# File existence checks
# User authentication
# Backup verification
# Interactive CLI tools
```

---

## 🎯 Who Gets the Most Value

| You Are | Benefit |
|---------|--------|
| 🟢 Beginner | Learn scripting fundamentals |
| 🔵 Sysadmin | Build automation tools |
| 🔴 DevOps Engineer | Create intelligent workflows |
| 🟡 Developer | Improve Bash scripting skills |

---

## 🔗 More LinuxTeck Guides You'll Want

> 📂 *Part of the **LinuxTeck Master Series** — practical Linux guides*

- ⚡ https://www.linuxteck.com/modern-linux-tools/
- 📊 https://www.linuxteck.com/linux-logging-best-practices/
- 🔐 https://www.linuxteck.com/uefi-secure-boot-linux/
- 🔤 https://www.linuxteck.com/sort-command-in-linux/
- 🔍 https://github.com/linuxteck?tab=repositories

---

## ✍️ About LinuxTeck

**https://www.linuxteck.com** publishes practical, real-world Linux guides — no fluff, no filler.  
If you're learning Bash scripting, these guides will save you hours.

⭐ Found this useful? Star this repo — it helps more learners discover it  
🔁 Share with your team — especially if they’re learning Linux automation 😄  
👤 https://github.com/linuxteck

---

**Topics:** bash • shell-scripting • conditional-statements • linux • automation • scripting • devops • sysadmin • terminal • beginner
