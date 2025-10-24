# 🚀 Python FastAPI + MySQL Backend Project

This project is a backend REST API built with **FastAPI** and **MySQL**, designed for efficient and scalable web applications.  
It follows clean architecture principles with environment-based configuration and modular routes.

---

## 🧩 Features
✅ Built with **FastAPI** (high-performance Python web framework)  
✅ Integrated with **MySQL** database  
✅ Uses **Pydantic** models for validation  
✅ Organized project structure (main.py, config, routes, etc.)  
✅ `.env` support for database credentials and environment variables  

---

## ⚙️ Tech Stack
- **Language:** Python  
- **Framework:** FastAPI  
- **Database:** MySQL  
- **ORM:** SQLAlchemy  
- **Environment Management:** python-dotenv  

---

## 1🧱 Project Structure
PROJ1/
├── main.py
├── config.py
├── requirements.txt
├── .env
└── README.md




2️⃣ Create a Virtual Environment
python -m venv venv
venv\Scripts\activate     # For Windows
source venv/bin/activate  # For Mac/Linux

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Set Up Database

Create a MySQL database.

Update your .env file with DB credentials:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=your_database

5️⃣ Run the Server
uvicorn main:app --reload


Server will start at 👉 http://127.0.0.1:8000






