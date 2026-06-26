# Caesar Cipher
"A Python implementation of the classic Caesar Cipher algorithm, allowing users to safely encrypt and decrypt text messages using a custom numerical shift key."
# 🔑 Caesar Cipher Tool

A lightweight Python application that implements the classic Caesar Cipher algorithm. This tool allows users to explore foundational cryptography concepts by encrypting and decrypting text messages using a custom numeric shift key.

## 🚀 Features
* **Bi-directional Processing:** Easily switch between Encryption and Decryption modes.
* **Smart Filtering:** Shifts uppercase and lowercase letters seamlessly while leaving spaces, numbers, and special characters completely untouched.
* **Boundary Wrapping:** Utilizes modulo arithmetic ($26$) to ensure alphabet wrapping (e.g., 'z' wraps back to 'a').
* **Local Processing:** Runs completely offline inside your terminal or IDE.

## 🛠️ Installation & Usage

### Prerequisites
Make sure you have [Python 3.x](https://www.python.org/) installed.

### Running the Application
1. Download or clone this repository to your local machine.
2. Open your console or VS Code terminal in the project folder and run:
   ```bash
   python caesar_cipher.py
