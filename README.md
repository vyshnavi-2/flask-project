# Expense Tracker – Flask Application

A full-stack **Expense Tracker web application** built using **Flask** and **MySQL** that helps users securely manage daily expenses.  
The application supports **user authentication**, **email notifications**, **CSV export**, and **PDF report generation**.

This project is developed using core Flask extensions and direct MySQL queries (no ORM).

---

## 🚀 Features
- User registration and login with **secure password hashing (bcrypt)**
- Session management using **Flask-Login**
- Add, view, and manage daily expenses
- Store expense data in **MySQL**
- Send expense summaries via **email**
- Download expense data as **CSV**
- Generate expense reports in **PDF format**
- Form validation using **Flask-WTF**
- Clean and user-friendly UI

---

## 🛠️ Tech Stack
### Backend
- Python
- Flask


### Frontend
- HTML
- CSS
- JavaScript
- Jinja2 Templates

### Database
- MySQL

### Data & Reporting
- Pandas (CSV generation)
- FPDF2 (PDF reports)

---

## 📦 Dependencies
All required packages are listed in `requirements.txt`, including:
- Flask
- Flask-Login
- Flask-Bcrypt
- Flask-Mail
- Flask-MySQLdb
- Pandas
- NumPy
- FPDF2

---

##  Project Structure
    expense-tracker-flask/
│
├── app.py # Main Flask application
├── config.py # Database & mail configuration
├── mail_utils.py # Email functionality
├── models.py # Database queries (no ORM)
├── reporting.py # CSV & PDF report generation
├── templates/ # HTML templates
├── static/ # CSS & JavaScript files
├── requirements.txt # Project dependencies
├── .env # Environment variables
└── test.py # Testing script


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/vyshnavi-2/expense-tracker-flask.git
cd expense-tracker-flask

### Create & activate virtual environment
    python -m venv venv
    venv\Scripts\activate

### Install dependencies
    pip install -r requirements.txt

### Configure environment variables
Create a .env file:
FLASK_APP=app.py
FLASK_ENV=development
SECRET_KEY=your_secret_key

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=expense_db

MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=your_email
MAIL_PASSWORD=your_email_password

### Run the application
   flask run



