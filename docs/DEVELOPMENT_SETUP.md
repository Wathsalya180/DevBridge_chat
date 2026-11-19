# 8. Development Setup

## 8.1 Repository layout

The application repository is separate from this documentation repository.

Expected application repository layout:

```text
DevBridge/
├── backend/
│   ├── app/
│   │   ├── core/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── schemas/
│   │   └── services/
│   └── requirements.txt
├── database/
├── docs/
├── frontend/
└── README.md
```

The exact structure may evolve as modules are implemented.

## 8.2 Tools and stack

Current/planned tools:
- Git and GitHub for source control.
- Node.js and npm for frontend dependencies.
- Expo / React Native / TypeScript for the client.
- Python and FastAPI for the backend.
- PostgreSQL for persistent storage.
- SQLAlchemy and Alembic are proposed for ORM and migrations.
- Figma for UI/UX design.

Use compatible stable versions and record version changes in the application repository.

## 8.3 Frontend

From the application repository root:

```powershell
cd C:\DevBridge\frontend
npm install
npx expo start --web
```

The frontend has previously been started successfully in web mode. Use the Expo terminal instructions to open the app. Stop the development server with Ctrl+C.

## 8.4 Backend

From the application repository root:

```powershell
cd C:\DevBridge\backend
py -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/` to check the welcome endpoint and `http://127.0.0.1:8000/docs` for FastAPI's interactive documentation.

If PowerShell blocks activation, review the execution policy for the current user rather than running unknown scripts. The project's prior setup used a Python 3.15 environment; package compatibility should be checked if installation errors occur.

## 8.5 Database — PostgreSQL 18 on Windows

The user has installed PostgreSQL 18. The installed command-line client was verified with:

```cmd
"C:\\Program Files\\PostgreSQL\\18\\bin\\psql.exe" --version
```

Verified output: `psql (PostgreSQL) 18.7`.

The PostgreSQL `bin` directory has now been added to the user's Windows PATH and verified from a newly opened CMD window with `psql --version`, returning `psql (PostgreSQL) 18.7`. If this command is not recognized on another machine, add this directory to that machine's PATH:

```text
C:\\Program Files\\PostgreSQL\\18\\bin
```

Steps:
1. Search Windows for **Edit the system environment variables** and open it.
2. Select **Environment Variables**.
3. Under **System variables**, select `Path`, then **Edit**.
4. Select **New** and add the PostgreSQL `bin` directory above.
5. Confirm all dialogs, close existing terminals, and open a new CMD or PowerShell window.
6. Run `psql --version` to verify PATH.

The PATH change only makes the command discoverable; it does not prove the database server is running or connected. Next, verify the PostgreSQL Windows service and make a local connection before creating the DevBridge database.

Keep the database password private. Configure connection details in a local environment file. Add only a sanitized `.env.example` to Git. Never commit `.env`, database data directories or credentials. Share schema changes through SQL/migration files, not copied local database folders.

Exact database creation commands and migration commands should be added after the team finalizes its SQLAlchemy/Alembic configuration.

## 8.6 Two-person Git workflow

Typical update process:

```powershell
git status
git pull origin main
# make and test your changes
git add .
git commit -m "Describe the change"
git push origin main
```

For parallel work, use feature branches and pull requests where practical. Do not both make conflicting edits to the same files without coordinating. Review `.gitignore` before committing.

## 8.7 Troubleshooting principles

- If the frontend cannot start, check Node/npm versions and dependency installation.
- If the API cannot start, activate the correct virtual environment and inspect the full Python error.
- If the browser cannot reach the API, verify that Uvicorn is running and the port is correct.
- If the database connection fails, check that PostgreSQL is installed/running and the local connection settings match.
- Never solve a dependency error by blindly forcing major package upgrades.
