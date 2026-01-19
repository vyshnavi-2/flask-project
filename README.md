# Expense Tracker – Flask Web Application

A full-stack **Expense Tracker Web Application** built using **Flask** and **MySQL**, designed to help users securely record, manage, and analyze their daily expenses.
The application includes **user authentication**, **email notifications**, **CSV export**, and **PDF report generation**, making it suitable for real-world use and academic projects.

This project is developed using **core Flask extensions** and **direct MySQL queries**.

---

## ✨ Key Features

* Secure **user registration and login**
* Password hashing using **Flask-Bcrypt**
* Session management with **Flask-Login**
* Add, view, and manage daily expenses
* Persistent storage using **MySQL**
* Email notifications for expense summaries
* Export expense data as **CSV files**
* Generate detailed **PDF expense reports**
* Form validation using **Flask-WTF**
* Clean and user-friendly interface

---

## 🛠️ Technology Stack

### Backend

* Python
* Flask

### Frontend

* HTML
* CSS
* JavaScript
* Jinja2 Templates

### Database

* MySQL

### Reporting & Utilities

* Pandas (CSV generation)
* NumPy
* FPDF2 (PDF reports)

---

## 📦 Dependencies

All required packages are listed in `requirements.txt`, including:

* Flask
* Flask-Login
* Flask-Bcrypt
* Flask-Mail
* Flask-MySQLdb
* Flask-WTF
* Pandas
* NumPy
* FPDF2

---

## 📁 Project Structure

```
expense-tracker-flask/
│
├── app.py             # Main Flask application
├── config.py          # Database and mail configuration
├── mail_utils.py      # Email functionality
├── models.py          # Database queries (no ORM)
├── reporting.py       # CSV and PDF report generation
├── templates/         # HTML templates
├── static/            # CSS and JavaScript files
├── requirements.txt   # Project dependencies
├── .env               # Environment variables
└── test.py            # Testing script
```

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/vyshnavi-2/expense-tracker-flask.git
cd expense-tracker-flask
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```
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
```

### 5. Run the Application

```bash
flask run
```

The application will be accessible at:

```
http://127.0.0.1:5000/
```

---

## 📌 Notes

* Ensure **MySQL** is running before starting the application.
* Gmail users may need to enable **App Passwords** for email functionality.
* This project avoids ORMs to demonstrate direct SQL query handling.

---

## 📄 License

This project is for educational and learning purposes.
