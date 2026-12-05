# 📦 Inventrack – Smart Inventory and Expiry Management System

Inventrack is a web-based inventory management application developed using Python and Flask. It helps users manage product stock, monitor expiry dates, and maintain inventory records efficiently.

The system aims to simplify inventory operations through an intuitive interface and essential stock management features.

## 🚀 Features

- **User Authentication:** Secure user registration and login.
- **Email OTP Verification:** Email-based account verification.
- **Password Security:** Password hashing for secure credential storage.
- **Inventory Management:** Add, update, view, and delete products.
- **Expiry Tracking:** Monitor product expiration dates.
- **Low Stock Alerts:** Identify products with insufficient stock.
- **Inventory Movement History:** Track stock additions and removals.
- **Database Management:** Store inventory information using SQLite.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| SQLite | Database |
| HTML | Page structure |
| CSS | Styling |
| JavaScript | Frontend interactions |
| Werkzeug | Password hashing |

## 📁 Project Structure

```text
Inventrack/
│
├── app.py
├── auth.py
├── database.db
├── requirements.txt
├── templates/
├── static/
└── README.md
```

*Note: Update this structure to match your actual repository.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Inventrack
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 🔐 Security

- Password hashing using Werkzeug.
- Environment variables for sensitive configuration.
- Email-based OTP verification.

## 🎯 Project Objective

The objective of Inventrack is to provide a simple and efficient inventory management solution that helps users maintain stock records, monitor expiry dates, and reduce inventory management errors.

## 👨‍💻 Developer

**Pruthveesh R Nagenahalli**

GitHub: https://github.com/Pruthvirnagenahalli

---

⭐ If you find this project useful, consider giving the repository a star!
