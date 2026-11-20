# 11. Current Progress and Decision Log

**Last consolidated from project conversations:** 20 November 2026. This document should be updated whenever code or decisions change.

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

<badge color="success">Basic API, database connection, session dependency and database health endpoint tested; source changes pushed</badge>

- Python virtual environment created under `backend/.venv` and activated for package installation.
- Python version in the environment: 3.15.0.
- FastAPI and Uvicorn installed.
- The optional `uvicorn[standard]` installation initially encountered a PyYAML build issue under the then-used Python 3.15 environment; installing `fastapi` and `uvicorn` without the extras succeeded.
- FastAPI application entry point: `backend/app/main.py`.
- General router: `backend/app/routes/general.py`.
- GET `/` returns a welcome message and backend-running status; it was tested successfully through the running local API.
- GET `/health/database` was added to the general router. It receives a SQLAlchemy session through `Depends(get_db)`, executes `SELECT 1`, and returns a healthy/connected response when the query succeeds. Database failures return HTTP 503 without exposing internal exception details.
- The local Uvicorn server started successfully with `python -m uvicorn app.main:app --reload`; application startup completed without errors.
- The database health endpoint was tested in a browser and returned a healthy/connected response.
- The original GET `/` endpoint was retested after adding the health endpoint and continued to return the expected welcome response.
- SQLAlchemy 2.1.9, Psycopg 3.3.9 (including binary distribution), Alembic 1.20.1 and python-dotenv 1.2.4 were installed in the backend virtual environment.
- `backend/requirements.txt` contains the pinned backend packages and their installed dependencies. The earlier committed copy was UTF-16; it was regenerated as UTF-8 and committed as a text file.
- New configuration file `backend/app/core/database.py` reads settings from `backend/.env`, validates required settings, builds a SQLAlchemy URL with `URL.create()` (so password characters are handled safely), and creates an engine with `pool_pre_ping=True`.
- A local `backend/.env` file was created for credentials. The root `.gitignore` was checked with `git check-ignore backend/.env`, which returned `backend/.env`; the credentials file is ignored by Git and must remain uncommitted.
- A test run from the `backend` directory imported the engine, opened a connection, executed SQL `SELECT 1`, and returned `1`. This confirms application-level PostgreSQL connectivity from Python/SQLAlchemy.
- New file `backend/app/core/session.py` defines `SessionLocal` using SQLAlchemy `sessionmaker` and a `get_db()` generator that closes each session in a `finally` block.
- Session test succeeded: a session was created, SQL `SELECT 1` returned `1`, and the session was closed successfully.
- The session dependency is now connected to the FastAPI database health endpoint and was tested successfully through an HTTP request.
- Backend source/dependency changes were committed individually and pushed to the application repository `Wathsalya180/DevBridge` on branch `main`:
  - `6a6192b` — “Update backend dependencies” (`backend/requirements.txt`).
  - `a383d50` — “Add PostgreSQL database connection” (`backend/app/core/database.py`).
  - `61c2530` — “Add database session management” (`backend/app/core/session.py`).
  - `2fc9ae3` — “Add database health check endpoint” (`backend/app/routes/general.py`).
- The push of `2fc9ae3` succeeded: `61c2530..2fc9ae3 main -> main`.
- No ORM entity models or application feature APIs have been implemented yet. Alembic's migration environment has now been initialized and configured; see section 11.8.
- Authentication, project APIs and AI evaluation are not yet confirmed implemented.

## 11.4 Database progress

<badge color="success">PostgreSQL installed, authenticated, SQLAlchemy connection, session and API health check verified</badge>

- User confirmed PostgreSQL 18 was installed on Windows.
- Direct execution confirmed the installed command-line client: `psql (PostgreSQL) 18.7`.
- The executable exists at `C:\\Program Files\\PostgreSQL\\18\\bin\\psql.exe`.
- The Windows PATH was corrected to `C:\\Program Files\\PostgreSQL\\18\\bin`; a new CMD window successfully ran `psql --version`.
- The initial `postgres` password was not available. The password was reset locally by temporarily changing only the IPv4 and IPv6 localhost host-authentication rules in `pg_hba.conf` from `scram-sha-256` to `trust`.
- After the password reset, both localhost rules were restored to `scram-sha-256` and the PostgreSQL 18 Windows service was restarted. Do not leave `trust` enabled.
- A subsequent `psql -U postgres -h localhost` login succeeded, confirming password authentication after restoration.
- The `devbridge` database was created and appeared in the output of `\\l`; its owner is `postgres`, encoding is UTF8.
- The user successfully connected to the database with `\\c devbridge`; psql confirmed connection to database `devbridge`.
- Running `\\dt` reported no tables, which was expected before schema creation.
- SQLAlchemy connectivity is verified from Python: a connection was opened, `SELECT 1` executed successfully and returned `1`.
- SQLAlchemy session creation, query execution and closing are also verified.
- The FastAPI `/health/database` endpoint successfully used the session dependency to query PostgreSQL and returned a healthy response over HTTP.
- No application tables or schema migrations have been generated/applied yet. Alembic initialization and PostgreSQL connectivity are verified; see section 11.8.
- Do not commit database passwords or other secrets. Use the local `backend/.env` file excluded from Git.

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
- Developer account classification: the platform role is `DEVELOPER`, with a separate developer type of `STUDENT` or `PROFESSIONAL`. A developer may change type later (for example, after graduating and entering professional work) without creating a new account or losing submissions, evaluations, performance/ranking history or Premium eligibility. Exact change-validation requirements remain TBD.
- **Account role policy (agreed 20 November 2026):** each account has exactly one platform-level role; one account cannot simultaneously be both a Developer and a Company. A public user chooses either `DEVELOPER` or `COMPANY` during registration. `ADMIN` is a valid platform role, but administrator accounts are provisioned separately through a secure administrator-controlled process. Public registration must reject attempts to submit `ADMIN` as the requested role.
- **Email address policy (agreed 20 November 2026):** `users.email` is the primary login email. A developer's university email is a separate address used for university-mailbox verification; it does not replace the login email. This lets a developer keep the same account login after graduation and loss of university-mailbox access. University-email verification remains separate from enrollment-proof review. Exact column placement, uniqueness rules and nullability for non-student developers remain to be finalized.
- **Student verification requirement (agreed 20 November 2026):** Student developers must verify control of a university email address and submit proof of current university enrollment (for example, a student ID or official enrollment letter). Email verification and proof review are separate checks. Proof review status/history and administrator reviewer details should be recorded; files themselves should live in controlled storage, with metadata and a protected reference in PostgreSQL.
- **Student access while verification is pending (agreed 20 November 2026):** students can use ordinary developer features, including profile creation, browsing projects, demo submissions and performance-history building, while their verification is pending. They are not treated as verified students and cannot use benefits or permissions that explicitly require verified-student status until both university-email verification and enrollment-proof review are approved.
- **Primary-key strategy (agreed 20 November 2026):** use UUID primary keys for application entities, PostgreSQL's native UUID column type, and backend-generated UUID version 4 identifiers. Foreign keys referencing these entities will also use UUID.

- **Initial database table scope (agreed 20 November 2026):** start with five core tables: `users`, `developer_profiles`, `company_profiles`, `student_verifications` and `email_verifications`. These are design scope only; no ORM models or tables have been implemented yet. Detailed columns and relationships remain to be finalized. Feature tables such as projects, submissions, evaluations, subscriptions and live applications will be designed in later milestones.
- users table design (approved 20 November 2026): columns are id (UUID primary key), email (required unique VARCHAR(255) personal login email), password_hash (required VARCHAR(255)), role (required VARCHAR(20): DEVELOPER, COMPANY or ADMIN), account_status (required VARCHAR(20), proposed states ACTIVE, SUSPENDED, DEACTIVATED), email_verified_at (nullable TIMESTAMPTZ), created_at and updated_at (TIMESTAMPTZ). The university email is not stored in this table. Exact defaults, constraints and indexes remain to be finalized. This table design is approved but not implemented.

- **company_profiles table design (approved 20 November 2026):** one-to-one with users, using user_id as UUID primary key and foreign key to users.id. Approved columns: company_name (VARCHAR(200)), registration_number (VARCHAR(100), optional where not applicable), company_email (VARCHAR(255), public contact email separate from users.email), website_url (VARCHAR(255), optional), description (TEXT, optional), logo_url (TEXT, optional), industry (VARCHAR(100)), verification_status (VARCHAR(20): PENDING, VERIFIED or REJECTED), created_at and updated_at (TIMESTAMPTZ). Company profiles may be created while verification is pending; only verified companies may publish live projects. Exact defaults, constraints and indexes remain to be finalized. Design approval does not mean the model/table has been implemented.\n\n- **student_verifications table design (approved 20 November 2026):** each enrollment-proof submission is a separate history record. Approved columns: id (UUID primary key), developer_user_id (UUID foreign key to developer_profiles.user_id), document_type (VARCHAR(30): STUDENT_ID, ENROLLMENT_LETTER or OTHER), file_url (TEXT protected storage reference), original_file_name (VARCHAR(255)), file_type (VARCHAR(100)), file_size_bytes (BIGINT), status (VARCHAR(20): PENDING, APPROVED or REJECTED), submitted_at (TIMESTAMPTZ), reviewed_by (nullable UUID foreign key to users.id for the reviewing administrator), reviewed_at (nullable TIMESTAMPTZ), rejection_reason (nullable TEXT), created_at and updated_at (TIMESTAMPTZ). Actual document bytes remain in controlled external file storage; PostgreSQL stores metadata and a protected reference. Resubmissions create new records so prior review history is preserved. Exact constraints, indexes, upload validation and retention remain TBD. Design approval does not mean the model/table has been implemented.\n\n- **student_verifications table design (approved 20 November 2026):** each row represents one enrollment-proof submission/review attempt, preserving rejected submissions and earlier decisions; resubmission creates a new record. Approved columns: id (UUID primary key), developer_user_id (UUID foreign key to developer_profiles.user_id), document_type (VARCHAR(30): STUDENT_ID, ENROLLMENT_LETTER or OTHER), file_url (TEXT protected storage reference), original_file_name (VARCHAR(255)), file_type (VARCHAR(100)), file_size_bytes (BIGINT), status (VARCHAR(20): PENDING, APPROVED or REJECTED), submitted_at (TIMESTAMPTZ), reviewed_by (nullable UUID foreign key to users.id for the reviewing admin), reviewed_at (nullable TIMESTAMPTZ), rejection_reason (nullable TEXT), created_at and updated_at (TIMESTAMPTZ). File bytes remain in protected file/object storage; PostgreSQL stores metadata and a protected reference. Exact defaults, constraints, indexes, upload validation and retention rules remain to be finalized. Design approval does not mean the model/table has been implemented.\n\n- During the developer_profiles review, the user requested Instagram profile support. The proposed profile links/image fields (GitHub, LinkedIn, portfolio website, Instagram and profile image) are all optional, so students without a portfolio are not blocked. The complete developer_profiles table design remains under review; no model/table is implemented.

- **developer_profiles table design (approved 20 November 2026):** one-to-one with users, using user_id as UUID primary key and foreign key to users.id. Approved proposed columns: full_name (VARCHAR(150)), username (VARCHAR(50), unique), developer_type (VARCHAR(20): STUDENT or PROFESSIONAL), university_email (VARCHAR(255), optional while verification is pending and not used as login email), bio (TEXT), profile_image_url (TEXT, optional), github_url (VARCHAR(255), optional), linkedin_url (VARCHAR(255), optional), portfolio_url (VARCHAR(255), optional), instagram_url (VARCHAR(255), optional), created_at and updated_at (TIMESTAMPTZ). All social/profile links and profile image are optional, so students without a portfolio are not blocked. Exact defaults, constraints and indexes remain to be finalized. Design approval does not mean the model/table has been implemented.


## 11.6 Open decisions / blockers

- Finalize the initial database schema/ER diagram and identify the first model module before generating the first Alembic migration.
- Decide the secure one-time provisioning mechanism for the first administrator account.
- Decide exact authentication approach. The platform role categories and developer subtype distinction are agreed; detailed authorization rules remain to be designed.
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

## 11.8 Alembic migration setup

<badge color="success">Alembic initialized, connected to PostgreSQL and metadata loading verified; no migrations generated yet</badge>

- Alembic 1.20.1 is installed in the backend virtual environment.
- Initialized Alembic from the `backend` directory with `python -m alembic init migrations`. This created `backend/alembic.ini`, `backend/migrations/env.py`, `backend/migrations/README`, `backend/migrations/script.py.mako` and the `backend/migrations/versions/` directory.
- Added `backend/app/db_base.py` with a shared SQLAlchemy `DeclarativeBase` class named `Base`.
- Updated `backend/migrations/env.py` to reuse the existing `app.core.database.engine`, set `target_metadata = Base.metadata`, import `app.models` so model declarations can be registered, and enable `compare_type=True`.
- Verified from the backend virtual environment that `python -m alembic current` connects successfully using PostgreSQL's Alembic implementation. No current revision was reported, as no migration has been applied.
- Verified that importing `Base` succeeds and `Base.metadata.tables` is currently empty. This is expected because no ORM model classes have been defined yet.
- The Alembic setup and shared Base were pushed to the application repository on `main` in commit `8bf9ab8`. The push output confirmed `2fc9ae3..8bf9ab8 main -> main`.
- The files committed for this milestone were `backend/alembic.ini`, `backend/app/db_base.py`, and the generated `backend/migrations/` files. The local `backend/.env` remains excluded and must never be committed.
- No migration revision has been generated and no application tables have been created. Do not create an empty migration; first agree on the initial schema and implement the corresponding ORM models.
- Next database step: finalize the first model scope and relationships, add model classes inheriting from `Base`, import them through `app.models`, verify metadata discovery, then generate and review the first migration before applying it to the local development database.


- **email_verifications table design (approved 20 November 2026):** approved columns are id (UUID primary key), user_id (UUID foreign key to users.id), email (VARCHAR(255), address being verified), verification_type (VARCHAR(30): PRIMARY_EMAIL or UNIVERSITY_EMAIL), token_hash (VARCHAR(255), secure token hash only), expires_at (TIMESTAMPTZ), verified_at (nullable TIMESTAMPTZ) and created_at (TIMESTAMPTZ). Primary login-email verification and university-email verification are separate purposes. Each new request creates a new record to preserve challenge history. Backend behavior must use random tokens, store only token hashes, enforce expiry and single use, and send the original token only through the verification link/code. Exact defaults, constraints, indexes and token-consumption rules remain TBD. Design approval does not mean the model/table has been implemented.
- **Initial five-table design review complete (20 November 2026):** the user has approved the proposed designs for users, developer_profiles, company_profiles, student_verifications and email_verifications. Detailed defaults, constraints, indexes and implementation choices still need finalization. No ORM models, migration revision or application tables have been created. Next step is to review the five designs together for consistency, finalize shared rules/constraints, then implement the SQLAlchemy models and generate/review the first Alembic migration.


- **Email/username uniqueness and profile cardinality decisions (approved 20 November 2026):** `users.email` is unique case-insensitively; `developer_profiles.username` is unique case-sensitively, so values differing only by case are distinct. Every DEVELOPER account must have exactly one `developer_profiles` row, and every COMPANY account must have exactly one `company_profiles` row. Create the corresponding profile automatically during registration, with account and profile creation handled atomically. This is a design decision; implementation and database constraints are pending.


- **Student verification eligibility (approved 20 November 2026):** only developers whose current `developer_type` is `STUDENT` may submit new enrollment-proof verification documents. If they later change to `PROFESSIONAL`, retain all existing verification records/history but do not accept new student-proof submissions while they are PROFESSIONAL. Enforce this in backend logic and add supporting database constraints where appropriate.


- **Company verification workflow (approved 20 November 2026):** new companies start as `PENDING`; only admins can set `VERIFIED` or `REJECTED`; rejected companies may update/resubmit verification information for another review; retain review history when that feature is designed. Only `VERIFIED` companies may publish live projects. Enforce permissions in the backend.


- **Student verified-status rule (approved 20 November 2026):** a developer is a verified student only after both university-email verification and admin approval of at least one enrollment document. If either check is incomplete, student verification remains pending. Backend logic must enforce the combined status.


- **University-email change rule (approved 20 November 2026):** students may change their university email, but the replacement address must be verified again. Changing it resets university-email verification to pending; existing enrollment-document records and review history remain, including an already approved document. The backend must issue a fresh verification challenge for the new address.


- **Student-to-professional transition (approved 20 November 2026):** a developer may update `developer_type` from `STUDENT` to `PROFESSIONAL` after graduation. Keep the same account/profile and preserve all past commitments, activities, projects, applications, submissions, evaluations, ranking/performance history, Premium eligibility history, and student-verification records. Do not reset or delete historical data. Professional accounts cannot submit new student-enrollment proof.


- **Professional-to-student transition (approved 20 November 2026):** professionals may change their existing profile back to `STUDENT` (e.g. when starting a university program). Keep the same account and all historical records unchanged. They must verify their current university email and obtain admin approval for an enrollment document again; until both checks pass, student verification remains pending.


- **Account deactivation and deletion choice (approved 20 November 2026):** when requesting account deletion, users will be offered a choice between (1) deactivating the account while retaining past activity, or (2) deactivating the account and deleting personal details/activity that can safely be deleted. If deleting a historical record would damage shared project, company or evaluation data, anonymize/de-identify the user's association while preserving the integrity of the shared record. Retain only information necessary for legitimate security, audit, financial, dispute-resolution or legal obligations, for the applicable period. Exact retention periods, legal basis, anonymization design, deletion workflow and confirmation/grace period remain TBD; implementation must cover related records and stored files.


- **Account reactivation (approved 20 November 2026):** users may request reactivation of a deactivated account if permanent deletion/anonymization has not been completed. Reactivation restores the same account identity after appropriate identity/security checks. If the selected personal-data/activity deletion process has already completed, the old account/history cannot be promised as recoverable; the person would need to register again. Exact reactivation checks and any grace period remain TBD.


- **Administrator account suspension (approved 20 November 2026):** admins may suspend accounts that violate platform rules or require security review. Suspended users cannot log in or use platform features. Suspension preserves historical projects, applications, submissions, evaluations, commitments and performance records unchanged. An authorized admin may remove the suspension after review. Enforce this in authentication and protected backend APIs, and record the reason, acting admin and timestamps in an audit trail. Exact suspension reasons, appeals, notifications and time limits remain TBD.


- **Suspension notification and appeal information (approved 20 November 2026):** notify suspended users by email. The notice should state that the account is suspended, explain the reason where safe and appropriate, and provide instructions for contacting administration or submitting an appeal. Do not disclose sensitive security-detection details that could undermine platform safety. Keep the suspension decision, reason, acting admin and timestamps in the audit trail. Exact appeal workflow, response deadlines and email templates remain TBD.


- **Suspension appeals (approved 20 November 2026):** suspended users may appeal and explain why they believe the suspension was incorrect. An administrator reviews the appeal and decides whether to uphold or remove the suspension. Where reasonably possible, a different administrator should review it for impartiality. Record the appeal, reviewer, decision, reason and timestamps for audit. Submission limits, review deadlines, notifications and escalation remain TBD.


- **Appeal attempt limit (approved 20 November 2026):** a user may submit up to three appeals for each individual suspension decision. A separate new suspension decision gives the user a fresh allowance of up to three appeals. Appeal counts must be tracked per suspension decision. Treatment of withdrawn, duplicate or incomplete appeals remains TBD.


- **Appeal limit (approved 20 November 2026):** only one appeal is allowed per suspension decision. A separate future suspension decision gives the user a new appeal opportunity. The platform must prevent multiple appeals for the same suspension.


- **Access while an appeal is pending (approved 20 November 2026):** the account stays suspended throughout appeal review. Access is restored only if the appeal is accepted and an authorized administrator removes the suspension.


## Final cross-table policy decisions approved (20 November 2026)

The following consolidated decisions are the current approved policy and supersede any earlier conflicting notes in this progress document, including the older note suggesting up to three appeals per suspension.

- **Suspension:** admins may choose a fixed-period suspension (with an end timestamp and automatic expiry) or an indefinite suspension (until an authorized admin removes it). Admins may manually remove either type. Suspension preserves historical activity and must be audited with reason, acting admin and timestamps. Notify the user by email, explaining the reason where safe and appropriate and how to contact administration/appeal, without exposing sensitive security-detection details.
- **Appeals:** exactly one appeal is allowed per individual suspension decision; a separate new suspension creates a new appeal opportunity. The account remains suspended during review. Target review period is 7 days. Where reasonably possible, a different admin reviews the appeal. Record the reviewer, decision, reason and timestamps, and email the outcome. If accepted, an authorized admin removes the suspension.
- **Deletion:** users choose deactivation with history retained, or deactivation followed by deletion of safely deletable personal data and anonymization/de-identification where shared records need to remain intact. A 30-day grace period allows cancellation. After it, carry out the approved deletion/anonymization and retain only information necessary for legitimate security, audit, financial, dispute-resolution or legal obligations for justified periods. Legal/privacy review is required before production implementation.
- **Reactivation:** users may request reactivation before permanent deletion/anonymization completes, subject to identity/security checks. If data has been permanently deleted or irreversibly anonymized, recovery cannot be promised and the user must register again.
- **Email verification:** tokens expire after 15 minutes; resend invalidates the prior challenge for the same user and purpose; only one active token per user/purpose; tokens are single-use and only secure hashes are stored; resend rate limits apply. Primary and university email verification remain separate.
- **Database consistency:** enforce required fields, foreign keys, valid roles/statuses/verification values, case-insensitive uniqueness for `users.email`, case-sensitive uniqueness for `developer_profiles.username`, atomic user/profile registration, transactions for related writes, timezone-aware `TIMESTAMPTZ` values with a consistent UTC convention, and backend authorization plus appropriate database constraints.

These policies are design approvals. They do not mean the five ORM models, migration or tables have been implemented. The consolidated policy is recorded here as the authoritative current decision set; older conflicting progress notes should be treated as superseded.


#### Email verification invalidation timestamp (approved 20 November 2026)

Add nullable `invalidated_at TIMESTAMPTZ` to `email_verifications`. When a new verification challenge is issued for the same user and verification purpose, mark the previously active challenge as invalidated by setting this timestamp. A challenge is usable only when it is unexpired, not already verified, and not invalidated. Keep previous challenge rows for history. Enforce at most one active challenge per user and verification purpose through the database where practical, and enforce token expiry, single-use behavior and resend rate limits in backend logic. This is an approved schema addition; it does not mean the ORM model or table has been implemented.

## 11.9 First SQLAlchemy model implemented and verified (20 November 2026)

<badge color="success">User ORM model registered and verified; no migration generated</badge>

- Created `backend/app/models/user.py` with the SQLAlchemy `User` model mapped to the `users` table.
- Implemented the approved UUID v4 primary key, login email, password hash, role, account status, nullable primary-email verification timestamp, and creation/update timestamps.
- Added database check constraints restricting roles to `DEVELOPER`, `COMPANY`, or `ADMIN`, and account statuses to `ACTIVE`, `SUSPENDED`, or `DEACTIVATED`.
- Added unique functional index `uq_users_email_lower` on `LOWER(email)`, enforcing case-insensitive uniqueness for login email.
- Updated `backend/app/models/__init__.py` to import `User`, allowing Alembic's `app.models` import to register the model metadata.
- Verified Python compilation with `python -m py_compile .\\app\\models\\user.py`.
- Verified SQLAlchemy import and metadata registration. The `users` table was discovered, both named check constraints were present, and the `uq_users_email_lower` index was present.
- This confirms the ORM model and metadata registration only. No Alembic revision has been generated or applied, and no application table has yet been created in PostgreSQL.
- Source commit and push verified: `ae37dfd` — “Add User SQLAlchemy model”. The commit adds `backend/app/models/user.py` and updates `backend/app/models/__init__.py`; the GitHub `main` branch was checked and the `user.py` file is present.
- Next: implement and verify the remaining three approved models before generating and reviewing the first Alembic migration.


## 11.10 Second SQLAlchemy model implemented and verified (20 November 2026)

<badge color="success">DeveloperProfile ORM model registered and verified; source pushed</badge>

- Created `backend/app/models/developer_profile.py` with the `DeveloperProfile` model mapped to `developer_profiles`.
- Implemented the approved shared UUID primary key and foreign key from `developer_profiles.user_id` to `users.id`, enforcing the one-to-one profile key relationship.
- Added the `ck_developer_profiles_type` check constraint allowing only `STUDENT` or `PROFESSIONAL`.
- Added the case-sensitive unique constraint `uq_developer_profiles_username`.
- Implemented the approved full name, username, developer type, optional university email, bio, profile image URL, GitHub, LinkedIn, portfolio and Instagram fields, plus creation/update timestamps.
- Updated `backend/app/models/__init__.py` to import `DeveloperProfile` alongside `User`.
- Verified Python syntax using `python -m py_compile .\\app\\models\\developer_profile.py`.
- Verified SQLAlchemy metadata registration: both `users` and `developer_profiles` were discovered; the developer-type check and username uniqueness constraints were present; and the foreign key target was confirmed as `users.id`.
- Source commit and push verified: `b3b17a3` — “Add DeveloperProfile SQLAlchemy model”. The GitHub `main` branch was checked and the model file is present.
- No Alembic revision has been generated or applied, and no application tables have yet been created in PostgreSQL.
- Next: implement and verify the remaining two approved models (`StudentVerification` and `EmailVerification`) before generating and reviewing the first Alembic migration.


## 11.11 Third SQLAlchemy model implemented and verified (20 November 2026)

<badge color="success">CompanyProfile ORM model registered and verified; source pushed</badge>

- Created `backend/app/models/company_profile.py` with the `CompanyProfile` model mapped to `company_profiles`.
- Implemented the approved shared UUID primary key and foreign key from `company_profiles.user_id` to `users.id`, enforcing the one-to-one profile key relationship.
- Implemented the approved company name, optional registration number, public contact email, optional website URL, optional description, optional logo URL, industry, verification status, and creation/update timestamps.
- Added the `ck_company_profiles_verification_status` check constraint, allowing only `PENDING`, `VERIFIED` or `REJECTED`. The ORM default for new profiles is `PENDING`.
- Updated `backend/app/models/__init__.py` to import `CompanyProfile` alongside `User` and `DeveloperProfile`.
- Verified Python syntax using `python -m py_compile .\\app\\models\\company_profile.py`.
- Verified SQLAlchemy metadata registration: `users`, `developer_profiles` and `company_profiles` were discovered; the company verification-status check constraint was present; and the foreign key target was confirmed as `users.id`. No separate company indexes are currently defined.
- Source commit and push verified: `1372d65` — “Add CompanyProfile SQLAlchemy model”. The GitHub `main` branch was checked and `backend/app/models/company_profile.py` is present.
- This confirms the ORM model and metadata registration only. No Alembic revision has been generated or applied, and no application tables have yet been created in PostgreSQL.
- Next: implement and verify the remaining two approved models (`StudentVerification` and `EmailVerification`) before generating and reviewing the first Alembic migration.


## 11.12 Fourth SQLAlchemy model implemented and verified (20 November 2026)

<badge color="success">StudentVerification ORM model registered, metadata and foreign keys verified; source pushed</badge>

- Created `backend/app/models/student_verification.py` with the `StudentVerification` model mapped to `student_verifications`.
- Implemented the approved UUID v4 primary key; developer profile foreign key; document type; protected file-storage reference and file metadata; review status; submission/review timestamps; nullable admin reviewer; optional rejection reason; and creation/update timestamps.
- Added `ck_student_verifications_document_type`, allowing `STUDENT_ID`, `ENROLLMENT_LETTER` or `OTHER`.
- Added `ck_student_verifications_status`, allowing `PENDING`, `APPROVED` or `REJECTED`.
- The developer foreign key targets `developer_profiles.user_id`; the optional reviewer foreign key targets `users.id`.
- Updated `backend/app/models/__init__.py` to import `StudentVerification` alongside `User`, `DeveloperProfile` and `CompanyProfile`.
- Verified Python syntax using `python -m py_compile .\\app\\models\\student_verification.py`.
- Verified SQLAlchemy metadata registration: all four implemented tables (`users`, `developer_profiles`, `company_profiles` and `student_verifications`) were discovered. Both named student-verification check constraints were present.
- Verified both foreign-key targets: `developer_profiles.user_id` and `users.id`. No separate student-verification indexes are currently defined.
- Source commit and push verified: `43f3f68` — “Add StudentVerification SQLAlchemy model”. The GitHub `main` branch was checked and both `student_verification.py` and the updated `models/__init__.py` are present.
- Actual document bytes must be stored in protected external file/object storage; `file_url` is a protected storage reference, not the document contents.
- This confirms the ORM model and metadata registration only. No Alembic revision has been generated or applied, and no application tables have yet been created in PostgreSQL.
- Next: implement and verify the final approved initial model, `EmailVerification`, then perform a consolidated schema review before generating and reviewing the first Alembic migration.

## 11.13 Fifth SQLAlchemy model implemented and verified (20 November 2026)

<badge color="success">EmailVerification ORM model registered, metadata and foreign key checks passed; source pushed</badge>

- Created `backend/app/models/email_verification.py` with the `EmailVerification` model mapped to `email_verifications`.
- Implemented the approved UUID v4 primary key, required foreign key to `users.id`, email address being verified, verification purpose (`PRIMARY_EMAIL` or `UNIVERSITY_EMAIL`), token hash, expiry timestamp, nullable verification and invalidation timestamps, and creation timestamp.
- Added `ck_email_verifications_type` to restrict verification purposes to `PRIMARY_EMAIL` and `UNIVERSITY_EMAIL`.
- Added unique partial index `uq_email_verifications_active_user_purpose` on `(user_id, verification_type)`, applying while `verified_at IS NULL` and `invalidated_at IS NULL`. This enforces at most one unverified, non-invalidated challenge for each user and purpose.
- Updated `backend/app/models/__init__.py` to import `EmailVerification` alongside the other four initial models.
- Verified Python syntax using `python -m py_compile .\\app\\models\\email_verification.py`.
- Verified metadata registration: SQLAlchemy discovered all five initial tables (`users`, `developer_profiles`, `company_profiles`, `student_verifications`, `email_verifications`). The email-verification type check constraint and unique partial index were present.
- Verified the email-verification foreign key target as `users.id`.
- Source commit and push verified: `e1cda91` — “Add EmailVerification SQLAlchemy model”. The application repository's GitHub `main` branch was checked; both `email_verification.py` and the updated `models/__init__.py` are present.
- Backend implementation must invalidate an expired challenge before issuing a replacement for the same user and purpose, because the partial index predicate checks the verification and invalidation timestamps, not `expires_at`. Token expiry, single-use consumption, 15-minute lifetime and resend rate limiting remain backend responsibilities.
- This completes implementation and registration of the five initial ORM models. It does not mean a migration revision has been generated/applied or that application tables have been created in PostgreSQL.
- Next: perform a consolidated review of all five models, relationships, constraints, indexes and approved cross-table rules. Only after resolving review findings should the first Alembic migration be generated and reviewed.


## 11.14 Student verification constraint reviewed and pushed (20 November 2026)

<badge color="success">File-size constraint compiled and registered; source push reported by user</badge>

- Updated `backend/app/models/student_verification.py` to add the named check constraint `ck_student_verifications_file_size`, requiring `file_size_bytes >= 0`.
- Verified Python syntax with `python -m py_compile .\\app\\models\\student_verification.py`; compilation completed without errors.
- Verified SQLAlchemy metadata by importing `StudentVerification`; the constraint list included `ck_student_verifications_file_size` alongside the document-type and status constraints.
- The user confirmed that the change was committed and pushed to the application repository. The commit hash and remote push output were not supplied in this conversation.
- No Alembic revision has been generated or applied, and no application tables have been created in PostgreSQL.
- Next: continue the consolidated review of all five initial ORM models, relationships, constraints, indexes and cross-table rules before generating the first migration.

## 11.15 Consolidated five-model schema review completed (20 November 2026)

<badge color="success">All five ORM models compile; metadata, constraints, indexes and foreign keys inspected; final review change pushed</badge>

- Reviewed the five initial ORM models together: `User`, `DeveloperProfile`, `CompanyProfile`, `StudentVerification` and `EmailVerification`. The existing designs for the first three models and EmailVerification were retained; no further changes were required in those files during this review.
- Updated `backend/app/models/student_verification.py` to retain the document-type, status and nonnegative file-size checks and add `ck_student_verifications_review_consistency`.
- The review-consistency constraint enforces:
  - `PENDING`: reviewer, review timestamp and rejection reason must all be NULL.
  - `APPROVED`: reviewer and review timestamp must be present; rejection reason must be NULL.
  - `REJECTED`: reviewer and review timestamp must be present; rejection reason must be non-NULL and non-empty after trimming whitespace.
- Compiled all five model files together using `python -m py_compile`; the command completed without errors.
- Inspected SQLAlchemy metadata for all five tables. Confirmed five tables are registered, expected columns and nullability are present, named check/unique constraints and indexes are registered, and foreign keys target the intended parent columns.
- Inspected the actual student review-consistency SQL expression and the PostgreSQL partial unique-index condition for email challenges. The latter remains unique on `(user_id, verification_type)` while `verified_at IS NULL AND invalidated_at IS NULL`.
- Confirmed model-level timezone-aware declarations use `DateTime(timezone=True)`, which maps to PostgreSQL `TIMESTAMP WITH TIME ZONE`.
- Final source change committed as `0c71c09` — “Add student verification review consistency constraint”. The user confirmed that the commit was pushed to `main`.
- Backend responsibilities remain: ensure student-verification reviewers are admins; ensure the developer account/profile role pairing; ensure verification email values correspond to the current primary/university email; invalidate expired email challenges before issuing replacements; enforce token expiry, single-use behavior and resend rate limits; and perform related registration/profile writes atomically.
- The review-consistency database check does not itself authorize reviewers or enforce that the reviewer has the ADMIN role.
- This completes the consolidated review of the five initial ORM models. No Alembic revision has been generated or applied, and no application tables have been created in PostgreSQL.
- Next: generate the first Alembic revision, inspect its generated operations and SQL (including the functional and partial unique indexes, check constraints, UUID columns and foreign-key dependency order), and only then decide whether to apply it to the local development database.



## 11.16 Initial database migration generated, reviewed, applied and verified (20 November 2026)

<badge color="success">Initial five-table schema created in local PostgreSQL; migration committed and pushed</badge>

- Generated the first Alembic revision from the five registered SQLAlchemy models while working from the `backend` directory:
  - Revision: `3e48e81352a0`
  - File: `backend/migrations/versions/3e48e81352a0_create_initial_database_tables.py`
  - Message: `Create initial database tables`.
- Reviewed the generated migration and corrected malformed SQL text in the email-verification partial-index predicate. The migration now uses `verified_at IS NULL AND invalidated_at IS NULL` in both upgrade and downgrade index definitions.
- Confirmed the `student_verifications` review-consistency constraint preserves the approved PENDING, APPROVED and REJECTED field rules.
- Python compilation of the migration file completed without errors using `python -m py_compile`.
- Generated an offline SQL preview using `python -m alembic upgrade head --sql`. Reviewed the SQL and confirmed it includes all five application tables, the `alembic_version` table, expected foreign keys, check constraints, the case-insensitive users-email index, the active email-verification partial unique index, UUID columns and timezone-aware timestamps.
- Applied the migration to the local PostgreSQL `devbridge` database using `python -m alembic upgrade head`. Alembic reported the upgrade from the base revision to `3e48e81352a0` successfully.
- Verified the database directly with `psql -U postgres -d devbridge -c "\\dt"`. The result listed all five application tables: `users`, `developer_profiles`, `company_profiles`, `email_verifications` and `student_verifications`, plus `alembic_version`.
- Committed the migration file in the application repository as `22be8c3` — “Add initial database migration”. The user confirmed that the commit was pushed to `origin/main`.
- The local database now has the initial schema. This is a development-database milestone; it does not mean authentication, registration workflows, verification workflows or other application APIs have been implemented.
- Keep `backend/.env` and all database credentials out of Git. Future schema changes must be made through new Alembic revisions rather than editing an already-applied migration.
- Next: verify the pushed migration in the application repository, then proceed to the next backend implementation milestone using the approved schema.


## 11.17 Authentication dependency setup and security-library tests (20 November 2026)

<badge color="success">Password hashing and JWT library smoke tests passed; dependency commit pushed per user confirmation</badge>

- Installed and verified the backend authentication dependencies in the active virtual environment:
  - `pwdlib==0.4.2`
  - `argon2-cffi==25.1.0`
  - `PyJWT==2.15.1`
- Added these pinned dependencies to `backend/requirements.txt`.
- Tested password hashing and verification with `pwdlib.PasswordHash.recommended()`. The correct test password verified successfully and a different password was rejected. The test password was temporary and is not an account credential.
- Tested JWT creation and decoding with PyJWT using HS256 and a temporary test-only secret. Token creation and decoding succeeded. Production must use a strong secret held in the backend environment configuration; never commit it or expose it to the frontend.
- The user confirmed the dependency change was pushed to the application repository. The commit hash and remote push output were not supplied.
- These were library smoke tests only. No registration endpoint, login endpoint, token-protected route, email delivery or production secret configuration has been implemented yet.
- Agreed registration baseline: public roles are `DEVELOPER` and `COMPANY`; public registration must not allow `ADMIN`. Developer accounts select `STUDENT` or `PROFESSIONAL`. Company profiles start with `PENDING` verification. User and matching profile records must be created atomically in one database transaction. Passwords are stored only as secure hashes. Primary-email verification is a separate workflow after registration.
- Next: design and implement the registration request schemas and service in small, testable steps, then add the registration API route and tests.


## 11.18 Common foundation, architecture and two-person incremental plan agreed (20 November 2026)

- The user confirmed the sequence: complete the common foundation first, then independently develop assigned modules, followed by planned integration.
- The user clarified that the team divides both responsibilities and the project into increments. Both collaborators are full-stack module owners, not a frontend/backend pair. Each module owner handles UI/UX, frontend, backend, database/SQL, APIs, tests and documentation.
- Earlier “debate chat” allocation recovered:
  - **Person 1:** developer registration/profile; company demo-project publishing; GitHub URL submissions; AI evaluation engine/static code analysis; performance history/ranking; live-project publishing; later execution workspace, progress and feedback.
  - **Person 2:** company registration/profile; project discovery/browsing; ZIP submissions; rubric/criteria handling, scoring and evaluation-report storage/presentation; Premium eligibility/subscription; live-project applications; later admin dashboard, user management, verification, moderation and configuration.
  - **Joint:** Sprint 0 foundation; admin authentication/RBAC foundation; common submission schema; unified evaluation contract/integration; Premium-pathway and entitlement integration; marketplace restrictions; API/database contracts; reviews, security/privacy, documentation standards, final testing and deployment.
- Adopted increment sequence:
  - **Sprint 0:** shared architecture, full database design/ERD, API conventions, repository structure, Git workflow and quality standards.
  - **Sprint 1:** accounts and profiles.
  - **Sprint 2:** demo marketplace.
  - **Sprint 3:** submissions (GitHub and ZIP paths plus shared submission contract).
  - **Sprint 4:** AI evaluation (engine and rubric/report responsibilities plus shared integration).
  - **Sprint 5:** performance/ranking and Premium/eligibility/subscription.
  - **Sprint 6:** live-project publishing and applications.
  - **Sprint 7:** execution/progress/feedback and administration/operations.
  - **Sprint 8:** final integration, testing, security/privacy review, documentation and deployment.
- Person 1 and Person 2 are neutral allocation labels. The collaborators still need to map the labels to themselves and agree sprint durations and acceptance criteria.
- Added `docs/SYSTEM_ARCHITECTURE.md` to this repository. It documents the logical architecture, layers, modules, product rules, data flows, ownership, increments, shared conventions, implementation baseline and open decisions.
- Updated the application repository root `README.md` with the product overview, stack, team approach, incremental delivery, architecture link and current status.
- The five current database tables are an implemented initial shared core, not the complete platform schema. Sprint 0 must design and review the full platform ERD and future domain tables before independent module feature development. Add later schema changes through new Alembic revisions; do not rewrite the applied initial migration.
- No feature API was implemented in this planning milestone. Continue with shared architecture/database/API/Git foundation work rather than starting registration feature coding immediately.


## 11.19 Shared skills and technology catalogue approved at conceptual level (20 November 2026)

- The user approved including a shared Skills and Technologies system in the full database design.
- The catalogue is shared across developer profiles, demo projects and live projects; separate skill lists per project type will not be created.
- Proposed conceptual entities: `skills` (canonical catalogue), `developer_skills` (developer-to-skill association with optional self-reported proficiency details), and `project_skill_requirements` (project-to-skill association with required/preferred designation and optional minimum proficiency).
- The many-to-many relationships, reuse across project types, duplicate-skill prevention, category/alias curation and future discovery/matching use are recorded in `docs/DATABASE_DESIGN.md`.
- These are conceptual design decisions only. No new ORM models, tables or migrations were created.


## 11.20 Shared project model and multiple categories approved conceptually (20 November 2026)

- The user approved one shared conceptual `projects` entity for DEMO and LIVE project types, with type-specific workflows handled by related entities.
- The user approved multiple categories per project.
- Proposed category entities: `categories` (canonical catalogue) and `project_categories` (many-to-many bridge); each project/category pair should be unique.
- The project-domain concept also includes `project_requirements`, `project_attachments` and the already-approved `project_skill_requirements`.
- These decisions and open schema details are documented in `docs/DATABASE_DESIGN.md` and `docs/SYSTEM_ARCHITECTURE.md`.
- This is conceptual design only. No new project ORM models, database tables or migrations were created.


## 11.21 Project draft and publishing lifecycle decision (20 November 2026)

- The user approved allowing companies to save projects as drafts before publishing.
- Conceptual shared lifecycle: `DRAFT` → `PUBLISHED` → `CLOSED` → `ARCHIVED`.
- Drafts are not publicly discoverable; closed projects accept no new submissions/applications; archived projects remain for history/reference.
- LIVE project publication is restricted to VERIFIED companies, enforced by the backend.
- The user approved automatic transition from `PUBLISHED` to `CLOSED` when the project deadline passes; the company may also close a published project manually before the deadline.
- The backend must reject new submissions/applications after closure. Scheduling mechanism, timezone handling, deadline extensions and reopening behavior remain open.
- This is design only; no project status model, table, scheduled job or migration has been created.


## 11.22 Additional Sprint 0 decisions approved (20 November 2026)

The user supplied decisions for the remaining Sprint 0 checklist:

- Deadline extensions are allowed only while a project is `PUBLISHED`.
- Reopening a `CLOSED` project requires a company request and admin approval.
- Companies may edit published projects; material deadline, requirement and rubric changes notify affected participants. Rubrics must be versioned.
- Companies may close/cancel projects early; existing submissions/applications and history remain accessible. Developers can see how many projects a company has cancelled midway.
- Developers may also withdraw from an ongoing project; their own mid-project withdrawal must be visible in their profile/history, separately from company cancellation. Effects on ranking and Premium eligibility remain open.
- Late-submission policy is selected by the company/project owner and must be communicated to developers.
- Multiple submissions are allowed until the deadline; the latest valid submission is evaluated by default.
- Existing submissions retain their original rubric version; later submissions use the updated rubric version.
- AI evaluation starts immediately after a valid submission.
- Demo projects are publicly viewable. Live-project visibility is controlled by the company/project owner; exact audience levels remain to be specified.
- Project resources support both uploaded files and external links.
- Users may suggest skills/technologies for admin approval; admins manage the project-category catalogue.
- Notifications support both in-app and email.
- Account deletion offers a user choice between the agreed approaches, subject to the grace period, retention and legal/privacy review.
- Important administrative, company and security actions are recorded in audit logs.
- Sprint duration is two weeks.
- Module ownership will be rebalanced together before Sprint 1; both collaborators remain full-stack owners of their assigned modules.
- Use REST/JSON APIs with consistent status codes and error responses.
- Use Alembic migrations for schema changes.
- Use feature branches and pull requests, with review before merging into `main`.

These decisions update the conceptual design only. No new application tables, APIs, UI screens, background jobs or migrations were implemented by this decision-record update. Detailed visibility levels, late-submission configuration, withdrawal/cancellation scoring effects and other explicitly open rules must be specified during their feature design.
