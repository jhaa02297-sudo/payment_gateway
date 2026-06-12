# 📱 UPI QR Code Generator

A Python-based utility that generates scannable UPI payment QR codes for popular payment platforms such as PhonePe, Google Pay, and Paytm. The application converts a user-provided UPI ID into QR codes that can be scanned to initiate digital payments instantly.

This project demonstrates QR code generation, payment link creation, file handling, and image processing using Python.

---

## 📖 Project Overview

The UPI QR Code Generator simplifies digital payment collection by creating QR codes linked to a user's UPI ID. These QR codes can be shared with customers, friends, or clients, allowing them to make payments quickly through any UPI-supported application.

The project uses the `qrcode` library to generate QR images and Pillow (PIL) for displaying them.

---

## ✨ Features

### 💳 UPI Payment Integration

* Accepts a user-provided UPI ID
* Generates valid UPI payment links
* Supports PhonePe, Google Pay, and Paytm

### 📷 QR Code Generation

* Creates QR codes instantly
* Saves QR codes as PNG images
* Generates separate QR files for different payment apps

### 🖥️ Easy to Use

* Simple command-line interface
* Automatic QR code display
* No complex setup required

---

## 🛠️ Technologies Used

| Technology     | Purpose                   |
| -------------- | ------------------------- |
| Python         | Core Programming Language |
| qrcode         | QR Code Generation        |
| Pillow (PIL)   | Image Display             |
| UPI URI Scheme | Payment Link Creation     |

---

## 📂 Project Structure

```text
UPI-QR-Code-Generator/
│
├── qr_code.py
├── phonepe_qr.png
├── paytm_qr.png
├── google_pay_qr.png
└── README.md
```

--

## 🧠 Key Concepts Demonstrated

* QR Code Generation
* Python Libraries Integration
* UPI Payment URL Creation
* String Formatting
* File Handling
* Image Processing
* User Input Handling

---

## 🎯 Learning Outcomes

This project helped in understanding:

* How QR codes work
* Payment URL encoding
* Third-party library integration
* Image generation and storage
* Building practical utility applications

---

## 📈 Skills Demonstrated

* Python Programming
* Automation Tools Development
* QR Code Technology
* FinTech Concepts
* File Handling
* Software Development

---

## 🔮 Future Enhancements

Potential improvements include:

* GUI using Tkinter
* Custom payment amount support
* Dynamic recipient names
* QR code customization
* Downloadable payment receipts
* UPI ID validation
* Batch QR code generation

---

## 🌟 Real-World Applications

* Small Business Payments
* Freelance Payment Collection
* Donation Campaigns
* Event Registration Fees
* Digital Payment Systems
* FinTech Applications

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

Feedback and suggestions are always welcome.

---
* Created reusable payment links following the UPI payment protocol and converted them into scannable QR codes.
* Automated QR code creation, storage, and display to simplify digital payment collection workflows.
* Strengthened skills in Python development, third-party library integration, 
