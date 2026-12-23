# ☎️ Phone Directory

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6)
![Type](https://img.shields.io/badge/Type-Console%20App-green)

A password-protected phone book for the Windows console, written in C. Records are saved to a file, so they are still there next time.

---

## ✨ Features

- **Add, search, modify, list and delete** contacts
- **Stores** name, city, email and phone number
- **Password prompt** at startup
- **File storage** in `record.txt`

---

## 📸 Screenshots

![image](https://github.com/nishi-0212/Phone-Directory-/assets/132808787/c0e67a20-c2e0-4cc7-a446-de72b63be4d3)

![image](https://github.com/nishi-0212/Phone-Directory-/assets/132808787/6ab8742c-4783-4baf-9aa2-58abecef1041)

---

## 🚀 Run Locally

Needs Windows and a C compiler such as MinGW, because it uses `conio.h` and `windows.h`.

```bash
git clone https://github.com/nishi-0212/phone-directory.git
cd phone-directory
gcc phonebook.c -o phonebook
phonebook
```

Demo password: `12345678`

> The password is hardcoded and records are stored as plain text. This is a learning project, so don't use it for sensitive data.

---

## 🔧 Tech Stack

### 🧩 Languages
![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white)

### 🧰 Tools & Deployment
![Windows](https://img.shields.io/badge/Windows-0078D6)
