# QR Code Generator using Python

A simple and efficient Python-based QR Code Generator that converts user-provided URLs into QR code images. The generated QR code is saved as a PNG file with a user-defined filename.

## 📌 About the Project

The **QR Code Generator** is a Python application that allows users to generate QR codes from URLs using the `qrcode` library.

Users can enter a URL, specify the output filename, and generate a QR code that can be scanned using a smartphone or any QR code scanner.

This project demonstrates the use of Python libraries, user input handling, image generation, and file handling.

## ✨ Features

- Generate QR codes from user-provided URLs.
- Accept URL input through the command-line interface.
- Allow users to specify a custom output filename.
- Automatically append the `.png` extension if it is not provided.
- Save generated QR codes as PNG images.
- Simple and beginner-friendly implementation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| qrcode | QR code generation |
| Pillow | Image processing and PNG support |

## 📂 Project Structure

```text
QR-Code-Generator/
│
├── main.py
├── README.md
├── requirements.txt
├── .gitignore
│
└── screenshots/
    └── qr-code-output.png
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/QR-Code-Generator.git
```

### 2. Navigate to the Project Directory

```bash
cd QR-Code-Generator
```

### 3. Install Required Dependencies

```bash
pip install "qrcode[pil]"
```

Alternatively, install dependencies using:

```bash
pip install -r requirements.txt
```

## ▶️ How to Run the Project

Execute the following command in your terminal:

```bash
python main.py
```

### Example Execution

**Input:**

```text
Enter your url: https://www.google.com
Filename you want to save it as: google
```

**Output:**

```text
google.png
```

The QR code image will be saved in the current working directory.

## 📸 Project Screenshots

### Generated QR Code

![Generated QR Code](screenshots/qr-code-output.png)

*Example of a QR code generated using this project.*

## 🔄 Working Process

1. Start the Python application.
2. Enter the URL that you want to convert into a QR code.
3. Enter the desired filename.
4. The program checks whether the filename contains the `.png` extension.
5. The `qrcode` library generates the QR code.
6. The generated image is saved as a PNG file.

## 💡 Concepts Learned

- Python input() function.
- Importing and using external Python libraries.
- Working with the qrcode library.
- Basic string handling and conditional statements.
- Image generation and saving.
- File handling fundamentals.

## 🚀 Future Improvements

- Add a graphical user interface (GUI).
- Support text, email, phone numbers, and Wi-Fi QR codes.
- Allow customization of QR code colors.
- Add QR code size and error correction options.
- Implement input validation and exception handling.
- Allow users to select the output directory.
- Add batch QR code generation.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/your-username

## 📄 License

This project is available for educational and learning purposes. Add a LICENSE file to the repository if you want to specify formal usage and distribution permissions.

---

⭐ If you find this project useful, consider giving this repository a star!
