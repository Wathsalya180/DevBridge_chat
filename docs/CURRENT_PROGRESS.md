# 11. Current Progress and Decision Log

**Last consolidated from project conversations:** 19 November 2026. This document should be updated whenever code or decisions change.

## 11.1 Repository separation

- Application repository: [Wathsalya180/DevBridge](https://github.com/Wathsalya180/DevBridge).
- Documentation repository: [Wathsalya180/DevBridge_chat](https://github.com/Wathsalya180/DevBridge_chat).
- This repository is intended for project knowledge and onboarding documentation; source code remains in the application repository.

## 11.2 Frontend progress

<badge color="success">Initial setup tested</badge>

- Expo Router application created.
- Project name set to DevBridge; slug `devbridge`.
- TypeScript and React Native/Expo dependencies installed.
- A web development run using `npx expo start --web` succeeded and displayed the starter screen.
- A frontend initialization commit was pushed to the application repository: `1f154b5` — “Initialize DevBridge frontend with Expo”.
- This confirms setup, not completion of product screens or business workflows.

## 11.3 Backend progress

<badge color="success">Basic API tested; database libraries installed</badge>

- Python virtual environment created under `backend/.venv` and activated for package installation.
- Python version in the environment: 3.15.0.
- FastAPI and Uvicorn installed.
- The optional `uvicorn[standard]` installation initially encountered a PyYAML build issue under the then-used Python 3.15 environment; installing `fastapi` and `uvicorn` without the extras succeeded.
- FastAPI application entry point: `backend/app/main.py`.
- General router: `backend/app/routes/general.py`.
- GET `/` returns a welcome message and backend-running status.
- The endpoint and FastAPI `/docs` were opened and tested locally.
- SQLAlchemy 2.1.9, Psycopg 3.3.9 (including binary distribution), Alembic 1.20.1 and python-dotenv 1.2.4 were successfully installed in the backend virtual environment.
- These database libraries are installed only; database connection code, ORM models, migrations and application-level connection testing are not yet confirmed.
- The initial backend structure was prepared for Git. Confirm the latest application-repository commit if exact remote state is needed.
- Authentication, project APIs, database integration and AI evaluation are not yet confirmed implemented.

## 11.4 Database progress

<badge color="success">PostgreSQL installed, authenticated and database connection verified</badge>

- User confirmed PostgreSQL 18 was installed on Windows.
- Direct execution confirmed the installed command-line client: `psql (PostgreSQL) 18.7`.
- The executable exists at `C:\Program Files\PostgreSQL\18\bin\psql.exe`.
- The Windows PATH was corrected to `C:\Program Files\PostgreSQL\18\bin`; a new CMD window successfully ran `psql --version`.
- The initial `postgres` password was not available. The password was reset locally by temporarily changing only the IPv4 and IPv6 localhost host-authentication rules in `pg_hba.conf` from `scram-sha-256` to `trust`.
- After the password reset, both localhost rules were restored to `scram-sha-256` and the PostgreSQL 18 Windows service was restarted. Do not leave `trust` enabled.
- A subsequent `psql -U postgres -h localhost` login succeeded, confirming password authentication after restoration.
- The `devbridge` database was created and appeared in the output of `\l`; its owner is `postgres`, encoding is UTF8.
- The user successfully connected to the database with `\c devbridge`; psql confirmed: “You are now connected to database "devbridge" as user "postgres".” The prompt changed to `devbridge=#`.
- Running `\dt` reported no tables, which is expected because no application schema has been created yet.
- This verifies the PostgreSQL server, password authentication and empty DevBridge database connection. It does not yet verify application-level connectivity.
- No application tables/schema or SQLAlchemy/Alembic integration are confirmed yet.
- Do not commit database passwords or other secrets. Use a local environment file excluded from Git.

## 11.5 Agreed product decisions

- Product target: developers/students and companies.
- First platform target: web and mobile.
- Demo projects: free and unpaid.
- Companies define demo project marking rubrics.
- Submission methods: GitHub URL, ZIP, or both.
- Initial assessment: AI-assisted static inspection of source and documentation; do not claim code execution unless it actually occurs.
- Live projects: verified companies only; active Premium developers can apply; company selects and supervises.
- Premium eligibility is separate from paid subscription activation.
- Eligibility Pathway A: Simple 15/20, Medium 8/10, Difficult 7/10 successful projects, with category thresholds checked separately.
- Eligibility Pathway B: at least 10 successful difficult projects and at least 80% in a practical programming exam.
- Performance/ranking factors discussed: quality, difficulty, success rate, consistency, deadlines and company evaluation. Exact weights are undecided.
- Team division: module/vertical-feature ownership, not a permanent frontend/backend split.

## 11.6 Open decisions / blockers

- Update and verify `backend/requirements.txt` with the newly installed dependencies.
- Check that the root Git ignore rules exclude the local environment file before creating it.
- Configure a private backend connection string without committing credentials.
- Implement and test SQLAlchemy database connectivity.
- Finalize initial ER diagram and Alembic migration setup.
- Decide exact auth approach and role model.
- Decide whether unverified companies may publish demo projects.
- Define rubric versioning and submission retry rules.
- Choose AI provider/model and structured output contract.
- Define practical exam format, retakes and integrity controls.
- Decide ranking formula and how it is explained to users.
- Define Premium price, duration, renewal, cancellation and refund rules.
- Define live-project compensation, IP, scope, workload, deadlines and dispute process.
- Confirm final two-person task allocation and sprint plan.

## 11.7 How to keep this document accurate

When updating progress:
- Mark a feature implemented only after it exists in the repository and has been tested.
- Record the test performed and relevant commit/PR when possible.
- Move completed checklist items only when verified.
- Preserve old decisions in Git history; explain changes in commit messages.
- Keep uncertain items marked TBD.
