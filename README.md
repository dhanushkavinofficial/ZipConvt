# ZipConvt
# 📦 Zip2Folder Extractor

A lightweight, secure, and efficient Java utility that extracts ZIP archives into a destination folder while preserving the original directory structure.

Built using **Core Java** and the **Java NIO File API**, this project demonstrates clean object-oriented design, secure file extraction, and modern Java best practices.

---

## ✨ Features

- 📂 Extract ZIP archives to any destination folder
- 📁 Automatically creates missing directories
- 📄 Preserves original folder hierarchy
- ⚡ Fast file extraction using buffered streams
- 🔒 Protection against Zip Slip attacks
- 🧹 Automatic resource management with Try-With-Resources
- ✅ Clean, readable, and maintainable code

---

## 🛠 Tech Stack

- Java 21+
- Java NIO (`Path`, `Files`)
- ZIP API (`ZipInputStream`, `ZipEntry`)
- Object-Oriented Programming (OOP)
- Exception Handling
- Buffered I/O Streams

---

## 📁 Project Structure

```
Zip2FolderExtractor/
│
├── ZipExtractor.java
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🏗 Low-Level Design (LLD)

```
+-----------------------+
|   ZipExtractor        |
+-----------------------+
| extractZip()          |
+-----------------------+
          │
          ▼
+-----------------------+
| ZipInputStream        |
| Files API             |
| OutputStream          |
+-----------------------+
          │
          ▼
+-----------------------+
| Extract Files/Folders |
+-----------------------+
```

---

## 🚀 How It Works

1. Opens the ZIP archive.
2. Reads each file and directory sequentially.
3. Creates missing directories automatically.
4. Extracts files while preserving the folder structure.
5. Validates file paths to prevent Zip Slip attacks.
6. Saves extracted files to the selected destination.

---

## 🔐 Security

This project includes protection against the **Zip Slip** vulnerability by validating extracted paths before writing files to disk.

---

## 📌 Key Concepts Demonstrated

- Object-Oriented Programming (OOP)
- Low-Level Design (LLD)
- Java NIO File Operations
- File and Directory Management
- Stream Processing
- Exception Handling
- Secure File Extraction
- Resource Management

---

## ▶️ Example

Input

```
Archive.zip
```

Contents

```
Documents/
    Resume.pdf
Images/
    Photo.png
Notes.txt
```

Output

```
Extracted/
│
├── Documents/
│   └── Resume.pdf
│
├── Images/
│   └── Photo.png
│
└── Notes.txt
```

---

## 🎯 Learning Outcomes

This project is ideal for developers who want to learn:

- Modern Java File I/O
- Working with ZIP archives
- Clean code practices
- Secure file handling
- Production-ready utility development

---

## 📈 Future Improvements

- JavaFX Desktop GUI
- Drag & Drop ZIP Extraction
- Password-Protected ZIP Support
- Progress Bar
- Multi-threaded Extraction
- Extraction Logging
- Command-Line Arguments
- Cross-Platform Installer

---

## 👨‍💻 Author

**Dhanush**

Backend Developer | Java Developer | Software Engineer

---

## 📄 License

This project is licensed under the MIT License.
