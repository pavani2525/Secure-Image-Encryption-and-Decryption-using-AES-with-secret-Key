# 🔒 Secure Image Encryption and Decryption using AES with Secret Key

## 📌 Overview
This project is a secure image encryption and decryption system developed using **Python Flask** and the **Advanced Encryption Standard (AES)** algorithm. It enables users to encrypt image files with a 16-character secret key and decrypt them only with the same key, ensuring secure storage and transmission of images.

## ✨ Features
- Upload and encrypt image files.
- Decrypt encrypted images using the correct secret key.
- AES-CBC mode encryption for enhanced security.
- User-friendly web interface built with Flask.
- Supports secure image storage and retrieval.
- Displays original, encrypted, and decrypted images.

## 🛠️ Technologies Used
- Python
- Flask
- PyCryptodome
- AES (Advanced Encryption Standard)
- HTML/CSS
- File Handling

## 📂 Project Structure

```
Secure-Image-Encryption-Decryption-AES/
│
├── static/
│   ├── original/      # Stores uploaded images
│   ├── encrypted/     # Stores encrypted images
│   └── decrypted/     # Stores decrypted images
│
├── templates/
│   ├── login.html
│   └── index.html
│
├── app.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/Secure-Image-Encryption-Decryption-AES.git
cd Secure-Image-Encryption-Decryption-AES
```

### Install Dependencies

```bash
pip install flask pycryptodome
```

### Run the Application

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

## 🚀 How It Works

1. Upload an image file.
2. Enter a 16-character secret key.
3. The image is encrypted using AES-CBC mode.
4. The encrypted file is stored securely.
5. To recover the original image, provide the same secret key.
6. The image is decrypted and restored successfully.

## 📸 Screenshots

Add screenshots of:
- Login Page
- Home Page
- Encryption Process
- Decryption Process

## 🔐 Security Features
- AES (Advanced Encryption Standard) algorithm.
- CBC mode encryption with Initialization Vector (IV).
- 16-character secret key validation.
- Protection against unauthorized access.

## 📌 Applications
- Secure image sharing.
- Cloud storage security.
- Medical image protection.
- Military and defense communication.
- Confidential image management.

## 🎯 Future Enhancements
- User authentication and registration.
- Database integration for storing user details.
- Support for multiple encryption algorithms.
- Image compression before encryption.
- Download encrypted and decrypted files.

## 👩‍💻 Author

**Pavani Bodapatla**

## 📜 License

This project is developed for educational and learning purposes.
