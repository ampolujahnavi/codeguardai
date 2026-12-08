# CodeGuard AI - Setup Guide

## Prerequisites
- Python installed
- Node.js and npm installed
- MySQL Server installed and running
- Git installed
- VS Code recommended

## 1. Clone the Repository
```powershell
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
git switch feature/backend
```

## 2. Backend Setup
Open the backend directory:
```powershell
cd Backend\codeguardai_backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install django djangorestframework python-dotenv mysqlclient
```

Create your local .env file using .env.example as a reference.
Configure your own Django secret key and local MySQL credentials.

## 3. Frontend Setup
Open another terminal:
```powershell
cd Frontend\codeguardai_frontend
npm install
```

Create your local .env file using .env.example as a reference.

## 4. Analyzer Tools
Install and configure the analyzers required by your assigned module.
- Python: Pylint and Bandit
- JavaScript: ESLint
- Java, C and C++: Semgrep rules and required runtime tools

## 5. Run the Project
Backend:
```powershell
python manage.py runserver
```

Frontend:
```powershell
npm run dev
```

## 6. Important Notes
- Backend and database configuration must be coordinated with backend and database developers.
- Confirm package versions with the team before finalizing requirements.
- Never commit .env files or passwords.
- Never execute uploaded source code on the main application server.
- Follow the common analyzer response format in API_CONTRACT.md.
- The exact run commands may change as development progresses.
