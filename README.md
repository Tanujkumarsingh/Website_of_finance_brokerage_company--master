# Finance Brokerage Company Website

A modern and secure web application for a finance brokerage company, designed to provide a seamless user experience for managing finances, viewing transactions, and more.

## 🚀 Tech Stack

- **Frontend:** React.js
- **Backend:** Django (Python) + Django Rest Framework (DRF)
- **Database:** SQLite (Development)

## 👥 Author
- **Tanuj Kumar**

## 🛠️ Setup Instructions

### 1. Backend Setup (Django)

1. Navigate to the root directory of the project.
2. Create and activate a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run database migrations:
   ```bash
   python manage.py migrate
   ```
5. Start the development server:
   ```bash
   python manage.py runserver
   ```
   The backend API will be available at `http://127.0.0.1:8000/`.

### 2. Frontend Setup (React)

1. Open a new terminal and navigate to the `frontend` folder:
   ```bash
   cd frontend
   ```
2. Install Node.js dependencies:
   ```bash
   npm install
   ```
3. Start the React development server:
   ```bash
   npm start
   ```
   The frontend application will run on `http://localhost:3000/` in your browser.

## ✨ Features
- User Authentication (Login/Signup)
- User Dashboard & Real-time Stats
- Secure Transactions & Balance Transfer
- Rewards System
- Responsive, Modern UI

---
*Built with ❤️ by Tanuj Kumar*
