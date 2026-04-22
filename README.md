# 💸 Smart Expense Tracker

A modern and user-friendly **Smart Expense Tracker** web application built using **Django** to help users efficiently manage their income and expenses, visualize spending patterns, and make better financial decisions.

---

## 🚀 Project Overview

Managing personal finances manually is time-consuming and error-prone. This project provides a **web-based solution** where users can:

* Track daily income and expenses
* Categorize transactions
* Analyze spending behavior
* Generate reports

---

## ✨ Features

### 🔐 Authentication

* User Registration & Login
* Secure authentication system

### 💰 Expense Management

* Add, edit, delete transactions
* Categorize expenses (Food, Travel, Bills, etc.)
* Track income & expenses

### 📊 Data Visualization

* Charts and graphs for analysis
* Monthly / yearly summaries
* Category-wise breakdown

### 🔍 Filters & Search

* Filter by date and category
* Search transactions

### 📈 Reports

* Daily / Monthly / Yearly reports
* Financial insights

---

## 🛠️ Tech Stack

**Frontend:**

* HTML
* CSS
* JavaScript

**Backend:**

* Django (Python)

**Database:**

* SQLite (default Django DB)

---

## 📂 Project Structure

```
Smart_Expense_Tracker/
│── manage.py
│── db.sqlite3
│
│── expense_tracker/
│   ├── settings.py
│   ├── urls.py
│
│── app/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│
│── templates/
│── static/
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/TirthPanchal123/smart-expense-tracker.git
```

### 2️⃣ Navigate to project folder

```bash
cd smart-expense-tracker
```

### 3️⃣ Create Virtual Environment

```bash
python -m venv venv
```

### 4️⃣ Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### 5️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 6️⃣ Apply Migrations

```bash
python manage.py migrate
```

### 7️⃣ Create Superuser (optional)

```bash
python manage.py createsuperuser
```

### 8️⃣ Run Development Server

```bash
python manage.py runserver
```

### 9️⃣ Open in Browser

```
http://127.0.0.1:8000/
```

---

## 🧠 Notes

* Use Python **3.8 or higher**
* If `requirements.txt` is missing:

```bash
pip freeze > requirements.txt
```

## 🎯 Use Cases

* Personal finance tracking
* Budget planning
* Student expense management
* Small business tracking

---

## 📌 Future Improvements

* AI-based expense prediction
* Mobile app version
* Export reports (PDF/Excel)
* Notification system

---

## 🤝 Contributing

1. Fork the repository
2. Create a new branch
3. Commit changes
4. Push to branch
5. Create Pull Request

---

## 🧑‍💻 Author

**Tirth Panchal**
GitHub: https://github.com/TirthPanchal123

---

## 📄 License

This project is licensed under the **MIT License**.

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
