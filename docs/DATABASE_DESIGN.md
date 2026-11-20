# 6. Database Design

## 6.1 Status

PostgreSQL is the planned relational database. The final schema has not yet been approved. This document describes data domains and relationships at a conceptual level; it is not a claim that these tables already exist.

## 6.2 Conceptual data domains

| Domain | Information likely to be stored |
|---|---|
| Accounts | Login identity, account status and role association |
| Developer profiles | Profile details, skills and preferences |
| Company profiles | Organization details and verification state |
| Verification | Submitted evidence, reviewer, decision and timestamps |
| Projects | Project type, brief, difficulty, requirements, deadline and owner |
| Rubrics | Assessment criteria, descriptions and marks/weights |
| Submissions | Developer, project, source type, reference and attempt history |
| Submission files | Normalized file metadata and safe storage references |
| Evaluations | Criterion scores, evidence, feedback, overall score and result |
| Performance | Aggregated outcomes used for eligibility and ranking |
| Exams | Exam attempts, practical tasks, marks and pass/fail outcome |
| Subscriptions | Plan, status, start/end dates and provider references |
| Live applications | Applicant, project, application status and company decision |
| Live project work | Selection, progress, supervision and final company evaluation |
| Audit events | Important administrative and security-relevant changes |

These are logical areas, not a finalized entity/table list.

### Identifier strategy

- Use UUIDs as the primary-key type for application entities.
- PostgreSQL should store them using its native `UUID` type.
- Generate new identifiers in the backend (Python UUID version 4 is the intended default).
- Foreign-key columns referencing these entities must also use UUID.
- Do not use sequential integer IDs for these application records. This is a schema decision; it does not mean UUIDs replace authorization checks or make exposed records automatically private.

### Developer account types

- The platform-level account role is `DEVELOPER`, `COMPANY` or `ADMIN`.
- A Developer account also has a developer type: `STUDENT` or `PROFESSIONAL`. This is a subtype/profile classification, not a separate platform role or separate account.
- Student-specific profile details may include institution, course/degree, academic year and expected graduation date.
- Professional-specific profile details may include current company (optional), job title and years of experience.
- A developer may change their type from `STUDENT` to `PROFESSIONAL` later. The account identity and historical project submissions, evaluations, performance records, ranking history and Premium eligibility must remain associated with the same developer account. The change should be recorded for audit/history where appropriate.
- Exact validation rules and whether supporting evidence is required for a type change remain to be defined.

### Registration and administrator access

- Each account has exactly one platform-level role; a single account cannot simultaneously act as both a Developer and a Company.
- Public registration is allowed only for `DEVELOPER` and `COMPANY` accounts. Each public account chooses one of these roles at registration.
- `ADMIN` remains a valid platform-level role, but administrator accounts must be provisioned separately through a secure, administrator-controlled process. There is no public administrator registration option.
- The backend must enforce this restriction. It must not trust a role supplied by a public registration request; the accepted public roles are explicitly allow-listed as `DEVELOPER` and `COMPANY`.
- The exact secure provisioning mechanism for the first administrator account remains to be selected (for example, a controlled one-time setup/seed process).

### Email address policy (agreed 20 November 2026)

- `users.email` is the account's primary login email and is kept separate from a university email address.
- A developer's university email is stored separately and is used for university-mailbox verification and student verification; it does not replace the login email.
- A developer can continue using the same primary login email after graduation, even if access to the university mailbox ends.
- University-email verification confirms control of that mailbox only. Current enrollment must still be checked through the separate enrollment-proof review described below.
- The exact column placement, uniqueness rules, and whether the university-email field is nullable for non-student developers will be finalized in the detailed initial schema.

### Student verification

- Student developers must complete both university-email verification and university-enrollment proof verification to receive verified-student status.
- A student may use the platform while verification is pending. They may create and build their developer profile, browse projects, submit demo projects and build performance history. Pending verification does not itself block ordinary developer activity.
- Until both checks are approved, the account must not be represented as a verified student and must not receive benefits or permissions that explicitly require verified-student status. The exact list of such restricted benefits/permissions remains to be defined.
- University-email verification should use a short-lived, single-use verification link or code sent to the student's university email address. Store only a secure hash of the verification token/code where practical, together with its expiry and consumption state; do not store reusable plaintext verification secrets.
- Email verification confirms control of the university mailbox. It does not, by itself, prove current enrollment.
- The student must also submit proof such as a student ID or official enrollment/confirmation letter. Proof files should be stored in controlled file/object storage; the database should store metadata and a protected storage reference, not the document bytes.
- A verification record should track document type, submission time, review status, reviewer (an administrator), review time and rejection reason where applicable. Keep an auditable history of resubmissions/decisions rather than overwriting prior decisions.
- University email domains may vary. Domain matching can be a supporting check, but must not replace the proof review unless a trusted institution/domain verification process is established.
- Exact accepted file types, retention period and reviewer workflow remain to be decided.


### Initial implementation scope (agreed)

The first database milestone will contain these five core tables:

1. `users` — login identity, password hash, one platform role, account status and timestamps.
2. `developer_profiles` — one-to-one developer profile, including `STUDENT` or `PROFESSIONAL` developer type and shared profile fields.
3. `company_profiles` — one-to-one company profile linked to a company-role user.
4. `student_verifications` — enrollment-proof submission metadata, review status, reviewer and decision history.
5. `email_verifications` — short-lived, single-use email verification challenges, including a protected token/code hash, expiry and consumption/verification state.

These five tables are the agreed first implementation scope, not yet implemented. Detailed columns, constraints, indexes, status values and exact relationships must be designed before creating the SQLAlchemy models and first Alembic migration. Additional feature tables (projects, rubrics, submissions, evaluations, subscriptions, live applications and others) will be introduced in later milestones as their modules are designed.



### Detailed initial schema decisions

#### users table (design approved)

The first table's proposed columns and rules have been reviewed and approved:

| Column | PostgreSQL type | Rule / purpose |
|---|---|---|
| id | UUID | Primary key; unique account identifier |
| email | VARCHAR(255) | Required, unique personal primary login email |
| password_hash | VARCHAR(255) | Required password hash; never store plaintext passwords |
| role | VARCHAR(20) | Required platform role: DEVELOPER, COMPANY or ADMIN |
| account_status | VARCHAR(20) | Required account state; proposed values include ACTIVE, SUSPENDED and DEACTIVATED |
| email_verified_at | TIMESTAMPTZ | Nullable timestamp for verification of the primary login email |
| created_at | TIMESTAMPTZ | Required account creation timestamp |
| updated_at | TIMESTAMPTZ | Required last-update timestamp |

The email column stores the personal login email, not the university email. The detailed allowed status values, defaults, check constraints and index strategy will be finalized during implementation. This is an approved design, not an implemented table.



#### developer_profiles table — proposed optional profile links

The proposed developer profile includes optional GitHub, LinkedIn, portfolio website, Instagram profile and profile-image URL fields. None of these links or the profile image is required; developers, including students who do not yet have a portfolio, may leave them empty and add them later. The complete developer_profiles schema is still under review and has not been approved or implemented.



#### developer_profiles table (design approved)

The proposed developer profile design has been approved, including the following fields: user_id (UUID primary key and foreign key to users.id), full_name (VARCHAR(150)), username (VARCHAR(50), unique), developer_type (VARCHAR(20): STUDENT or PROFESSIONAL), university_email (VARCHAR(255), optional while pending verification and not used as the login email), bio (TEXT), profile_image_url (TEXT, optional), github_url (VARCHAR(255), optional), linkedin_url (VARCHAR(255), optional), portfolio_url (VARCHAR(255), optional), instagram_url (VARCHAR(255), optional), created_at (TIMESTAMPTZ) and updated_at (TIMESTAMPTZ). The profile is one-to-one with users. Optional profile/social links and the profile image may be left empty. University email is optional for professionals and subject to the separate student-verification workflow. This is an approved design; exact defaults, constraints, indexes and implementation details remain to be finalized. No ORM model or database table has been implemented yet.

## 6.3 Relationship concepts

- One company can own multiple projects.
- A demo project can have a rubric with multiple criteria.
- A developer can submit multiple attempts to a project, subject to policy.
- A submission can have an evaluation report.
- A developer can have multiple project outcomes over time.
- A company can publish live projects only after verification.
- A developer's live-project application requires active Premium status.
- A live project can receive multiple applications and have selected participants.

Cardinality, deletion behavior and exact constraints must be finalized in the ER diagram and SQLAlchemy models.

## 6.4 Design rules

- Use primary keys and foreign keys consistently; application entity identifiers use UUID as described above.
- Store timestamps in a consistent timezone-aware format (UTC is recommended).
- Preserve submission and evaluation history.
- Use explicit status values and document allowed transitions.
- Store file contents outside ordinary relational rows where appropriate; persist safe metadata and storage references.
- Never store plaintext passwords or secrets.
- Do not store payment card details; use a compliant payment provider if payments are introduced.
- Add indexes based on actual query patterns.
- Enforce ownership and authorization in backend logic as well as relevant database constraints.

## 6.5 Migrations and collaboration

SQLAlchemy models and Alembic migration files are the proposed schema workflow:
1. Agree on a schema change with the partner.
2. Update the relevant model(s).
3. Generate or write an Alembic migration.
4. Review the migration, especially destructive operations.
5. Test upgrade (and downgrade where supported) locally.
6. Commit models and migration together.
7. Teammates pull the changes and run migrations against their own local database.

Do not share a local database data directory through Git. Share schema changes through migrations.

## 6.6 Open design decisions

- Final entity and column names.
- Rubric versioning when a company edits a project.
- Whether a submission can be resubmitted and under what limits.
- Retention and deletion policy for uploaded source files.
- Storage provider and access control.
- Subscription history and webhook event model.
- Ranking snapshots and recalculation strategy.


#### company_profiles table (design approved)

The company profile design has been approved as a one-to-one profile linked to a company-role user through user_id (UUID primary key and foreign key to users.id). Approved columns: company_name (VARCHAR(200)), registration_number (VARCHAR(100), optional where not applicable), company_email (VARCHAR(255), public contact email separate from users.email), website_url (VARCHAR(255), optional), description (TEXT, optional), logo_url (TEXT, optional), industry (VARCHAR(100)), verification_status (VARCHAR(20): PENDING, VERIFIED or REJECTED), created_at and updated_at (TIMESTAMPTZ). A company may create its profile while verification is pending; only verified companies may publish live projects under the agreed product rules. Exact defaults, constraints, indexes and implementation details remain to be finalized. This is an approved design, not an implemented table.


#### student_verifications table (design approved)

The student enrollment-proof review design has been approved. Each submission is a separate record so rejected or superseded submissions remain in the audit history. Approved columns: id (UUID primary key), developer_user_id (UUID foreign key to developer_profiles.user_id), document_type (VARCHAR(30): STUDENT_ID, ENROLLMENT_LETTER or OTHER), file_url (TEXT protected storage reference), original_file_name (VARCHAR(255)), file_type (VARCHAR(100)), file_size_bytes (BIGINT), status (VARCHAR(20): PENDING, APPROVED or REJECTED), submitted_at (TIMESTAMPTZ), reviewed_by (nullable UUID foreign key to users.id for the reviewing administrator), reviewed_at (nullable TIMESTAMPTZ), rejection_reason (nullable TEXT), created_at and updated_at (TIMESTAMPTZ). The actual document bytes are stored outside PostgreSQL in controlled file storage; the database stores metadata and a protected reference. A student can submit a new record after rejection, preserving prior decisions. Exact constraints, indexes, upload validation, retention and implementation details remain to be finalized. This is an approved design, not an implemented table.


#### student_verifications table (design approved)

The student enrollment-proof verification design has been approved. Each record represents one submitted proof document/review attempt, allowing a developer to have multiple records over time so rejected submissions and prior decisions are preserved. Approved columns: id (UUID primary key), developer_user_id (UUID foreign key to developer_profiles.user_id), document_type (VARCHAR(30): STUDENT_ID, ENROLLMENT_LETTER or OTHER), file_url (TEXT protected storage reference), original_file_name (VARCHAR(255)), file_type (VARCHAR(100)), file_size_bytes (BIGINT), status (VARCHAR(20): PENDING, APPROVED or REJECTED), submitted_at (TIMESTAMPTZ), reviewed_by (nullable UUID foreign key to users.id for the reviewing administrator), reviewed_at (nullable TIMESTAMPTZ), rejection_reason (nullable TEXT), created_at and updated_at (TIMESTAMPTZ). Actual document bytes are stored in protected file/object storage, not in PostgreSQL. A rejected attempt is retained and a resubmission creates a new record. Exact defaults, constraints, indexes, upload validation and retention rules remain to be finalized. This is an approved design, not an implemented table.


#### email_verifications table (design approved)

The email-verification challenge design has been approved. It supports two separate purposes: verifying the account's primary login email and verifying a developer's university email. Approved columns: id (UUID primary key), user_id (UUID foreign key to users.id), email (VARCHAR(255), the address being verified), verification_type (VARCHAR(30): PRIMARY_EMAIL or UNIVERSITY_EMAIL), token_hash (VARCHAR(255), store only a secure hash of the verification token), expires_at (TIMESTAMPTZ), verified_at (nullable TIMESTAMPTZ) and created_at (TIMESTAMPTZ). Each new verification request creates a new record so prior challenge history is not overwritten. The backend should generate a random token, store only its hash, send the original token through the verification link/code, and enforce expiry and single-use behavior. Exact defaults, constraints, indexes, token-consumption rules and implementation details remain to be finalized. This is an approved design, not an implemented table.

#### Initial five-table design review complete

As of 20 November 2026, the user has approved the proposed designs for all five initial tables: users, developer_profiles, company_profiles, student_verifications and email_verifications. These approvals cover the proposed columns and intended behavior; exact database constraints, defaults, indexes, enum/check-constraint strategy and some operational policies still need to be finalized during implementation. No ORM models, migration revision or application tables have been created yet.


#### Case sensitivity and profile cardinality decisions (approved 20 November 2026)

- `users.email` must be unique case-insensitively, so addresses that differ only by letter case are treated as the same login email.
- `developer_profiles.username` must be unique case-sensitively. Usernames that differ only by letter case (for example, `Student123` and `student123`) are distinct values.
- Every DEVELOPER account must have exactly one corresponding `developer_profiles` row, and every COMPANY account must have exactly one corresponding `company_profiles` row. The corresponding profile record should be created automatically as part of registration. Each profile remains one-to-one with its `users` row. The implementation must ensure registration and profile creation succeed or fail together.


#### Student verification eligibility rule (approved 20 November 2026)

Only developer accounts whose current `developer_type` is `STUDENT` may submit new student-enrollment verification documents. If a developer later changes their type to `PROFESSIONAL`, existing student-verification records and review history are retained, but new student-enrollment submissions are not accepted while the account is classified as PROFESSIONAL. This eligibility rule must be enforced by the backend; the database schema may add supporting constraints where appropriate.


#### Company verification workflow (approved 20 November 2026)

- Every newly registered company starts with `verification_status = PENDING`.
- Only an admin may change the status to `VERIFIED` or `REJECTED`.
- A rejected company may update/resubmit its verification information for another admin review; the review history should be retained when the verification-review feature is designed.
- Only companies with `verification_status = VERIFIED` may publish live projects.
- Backend authorization must enforce these rules; hiding UI actions is not sufficient.


#### Student verified-status rule (approved 20 November 2026)

A developer is considered a verified student only when both checks are complete: (1) the university email address has been successfully verified, and (2) an admin has approved at least one student-enrollment document. Completing only one check is insufficient; student verification remains pending until both conditions are satisfied. The backend must calculate/enforce this status from the two independent verification outcomes.


#### University-email change rule (approved 20 November 2026)

A student may change their university email address, but the new address must be verified again. When the address changes, university-email verification returns to pending, so the developer is not considered a verified student until the new address is verified. Existing student-enrollment document records and their review history are retained; an already approved document remains on record. The backend must invalidate the previous university-email verification state and issue a new verification challenge for the replacement address.


#### Student-to-professional account transition (approved 20 November 2026)

A developer may change their `developer_type` from `STUDENT` to `PROFESSIONAL` (for example, after graduation). This is an update to the existing developer profile, not a new account. Preserve the same user/profile identity and all historical records, including past commitments, activities, projects, applications, submissions, evaluations, performance/ranking history, Premium eligibility history, and student-verification records. Do not delete, reset, or recreate these records because of the type change. While classified as `PROFESSIONAL`, the developer cannot submit new student-enrollment verification documents. Backend authorization and any type-dependent eligibility rules must respect the updated type without altering historical records.


#### Professional-to-student account transition (approved 20 November 2026)

A developer classified as `PROFESSIONAL` may change their `developer_type` back to `STUDENT` (for example, when enrolling in a university program). This updates the existing developer profile; it does not create a new account. All historical records, including prior commitments, activities, projects, applications, submissions, evaluations, performance/ranking history, Premium eligibility history, and previous student-verification records, remain unchanged. To regain verified-student status, the developer must verify their current university email and obtain admin approval for an enrollment document again. Until both checks are complete, student verification remains pending. The backend must enforce the same student verification and document-submission rules used for other student accounts.


#### Account deactivation, history retention and deletion choice (approved 20 November 2026)

When a user requests account deletion, the platform should present a clear choice:

1. **Deactivate account and retain past activity:** deactivate the account and prevent further login/use, while retaining the user's historical project, application, submission, evaluation, commitment and performance records as permitted by the platform's retention policy.
2. **Deactivate account and delete personal details/past activity where possible:** remove personal profile information and delete activity data that can safely be deleted. Where deleting a historical record would damage the integrity of shared project, company or evaluation records, anonymize or de-identify the user's personal association instead of deleting the shared record.

Some records may need to be retained where necessary for legitimate security, audit, financial, dispute-resolution or legal obligations. Retain only the necessary information for the applicable purpose and retention period; do not use this as a reason to keep all personal data indefinitely. Exact retention periods, legal basis, anonymization design, deletion workflow and any confirmation/grace period remain TBD and must be designed before implementation. The backend must enforce the selected choice consistently across related records, files and other storage systems.


#### Reactivation of deactivated accounts (approved 20 November 2026)

A user may request reactivation of a deactivated account, provided the account has not completed the permanent deletion/anonymization process. Reactivation restores access to the same account rather than creating a new identity. The backend must verify the user's identity and enforce any applicable security checks before restoring access. If the user selected deletion of personal details/activity and that process has already been completed, the account cannot simply be reactivated; the person would need to register again, and deleted or anonymized history must not be promised as recoverable. Exact reactivation verification steps and any waiting/grace period remain TBD.


#### Administrator account suspension and reinstatement (approved 20 November 2026)

Administrators may suspend accounts that violate DevBridge's rules or require security review. A suspended user must not be able to log in or use platform features while the suspension is active. Suspension must not delete or alter the user's historical projects, applications, submissions, evaluations, commitments or performance records. An authorized administrator may remove the suspension after review, restoring access subject to any other account restrictions. The backend must enforce suspension consistently across authentication and protected API operations and record the reason, acting administrator and timestamps in an audit trail. Exact suspension reasons, appeal process, notification policy and whether suspensions may be time-limited remain TBD.


#### Suspension notification and appeal information (approved 20 November 2026)

When an account is suspended, the platform should notify the user by email. The notice should explain that the account has been suspended, provide the reason to the extent that it can safely and appropriately be disclosed, and explain how the user can contact the administration or submit an appeal. The notification should avoid exposing sensitive security-detection details that could undermine platform safety. The suspension decision, reason, acting administrator and timestamps must remain in the audit trail. Exact appeal workflow, response deadlines and notification templates remain TBD.


#### Suspension appeals (approved 20 November 2026)

A suspended user may submit an appeal explaining why they believe the suspension was incorrect. An administrator should review the appeal and decide whether to uphold or remove the suspension. Where reasonably possible, the appeal should be reviewed by an administrator other than the person who made the original suspension decision, to support impartiality. The appeal submission, reviewer, decision, reason and relevant timestamps should be recorded for audit purposes. Exact appeal submission limits, review deadlines, notification templates and escalation process remain TBD.


#### Appeal attempt limit (approved 20 November 2026)

A user may submit a maximum of three appeals for each individual suspension decision. A new suspension decision arising from a separate incident provides a new allowance of up to three appeals. The platform must count and enforce appeal attempts separately for each suspension decision. The policy for withdrawn, duplicate or incomplete appeals remains to be specified.


**Appeal limit (approved 20 November 2026):** A user may submit only one appeal for each suspension decision. A later, separate suspension decision creates a new appeal opportunity. The platform must prevent duplicate appeals for the same suspension.


**Account access while an appeal is pending (approved 20 November 2026):** The account remains suspended while the appeal is under review. Access is restored only if the appeal is accepted and an authorized administrator removes the suspension.


## Final cross-table policy decisions (approved 20 November 2026)

The following consolidated decisions are the current approved policy and supersede any earlier conflicting or unresolved notes in this document, including the earlier note suggesting multiple appeals per suspension.

### Account suspension
- An administrator may impose either a fixed-period suspension with an end timestamp or an indefinite suspension.
- A fixed-period suspension automatically ends at its scheduled end time, unless another active restriction or a new suspension applies.
- An indefinite suspension remains in force until an authorized administrator removes it.
- An authorized administrator may manually remove either type of suspension.
- Suspension preserves historical projects, applications, submissions, evaluations, commitments and performance records.
- Suspension decisions must be audited with the affected account, reason, acting administrator and timestamps.
- The user is notified by email. The notice explains the suspension and reason where safe and appropriate, and explains how to contact administration or appeal. Sensitive security-detection details must not be disclosed.

### Suspension appeals
- A user may submit exactly one appeal for each individual suspension decision. A new, separate suspension decision provides a new appeal opportunity.
- The account remains suspended while the appeal is reviewed.
- Target appeal review period: 7 days.
- Where reasonably possible, an administrator other than the original decision-maker reviews the appeal.
- The reviewer records the decision and reason. The user is emailed the outcome.
- If the appeal is accepted, an authorized administrator removes the suspension; otherwise it remains in force.
- The system must enforce one appeal per suspension decision and retain the appeal, reviewer, decision and timestamps for audit.

### Account deletion and reactivation
- Users choose either (1) deactivation with historical activity retained, or (2) deactivation followed by deletion of personal details/activity that can safely be deleted and anonymization/de-identification of associations needed to preserve shared records.
- The deletion request has a 30-day grace period. The user may cancel during this period.
- After the grace period, delete data that can safely be deleted and anonymize/de-identify data that must remain to preserve shared records. Retain only information necessary for legitimate security, audit, financial, dispute-resolution or legal obligations, for justified periods. This policy requires an appropriate legal/privacy review before production implementation.
- A user may request reactivation before permanent deletion/anonymization has completed. Restore the same account after identity/security checks.
- Once personal information and account history have been permanently deleted or irreversibly anonymized, recovery cannot be promised; the person must register again if they wish to use the platform.

### Email verification
- Verification tokens expire after 15 minutes.
- Resending creates a new challenge and invalidates the previous challenge for the same user and verification purpose.
- Permit only one active token per user and verification purpose.
- Tokens are single-use; store only a secure token hash and enforce expiry and consumption on the backend.
- Apply resend rate limits to prevent abuse.
- Primary login-email verification and university-email verification remain separate purposes.

### Database consistency and integrity
- Enforce required fields, foreign keys and valid role/status/verification values.
- Preserve the agreed case-insensitive uniqueness of `users.email` and case-sensitive uniqueness of `developer_profiles.username`.
- Keep profile creation and user registration atomic.
- Use database transactions for related multi-record operations.
- Store timestamps as timezone-aware PostgreSQL `TIMESTAMPTZ`; use a consistent UTC convention in the backend.
- Enforce ownership and authorization in backend logic as well as appropriate database constraints.
- These are policy decisions; implementation details and exact constraints/indexes are to be finalized during the schema review.



#### Email verification invalidation timestamp (approved 20 November 2026)

Add nullable `invalidated_at TIMESTAMPTZ` to `email_verifications`. When a new verification challenge is issued for the same user and verification purpose, mark the previously active challenge as invalidated by setting this timestamp. A challenge is usable only when it is unexpired, not already verified, and not invalidated. Keep previous challenge rows for history. Enforce at most one active challenge per user and verification purpose through the database where practical, and enforce token expiry, single-use behavior and resend rate limits in backend logic. This is an approved schema addition; it does not mean the ORM model or table has been implemented.


## 6.3 Shared skills and technology catalogue (approved concept, 20 November 2026)

The platform will include one shared, normalized skills/technology catalogue. Developers can associate skills with their profiles, and companies can attach skill requirements to projects. The same catalogue is reused for demo and live projects; do not create separate skill lists for each project type.

### Proposed entities

| Entity | Purpose | Key relationships |
|---|---|---|
| `skills` | Canonical catalogue of technologies and skills (for example Python, React, SQL, UI/UX design) | Referenced by developer-skill and project-skill association records |
| `developer_skills` | Associates a developer profile with a skill and an optional proficiency level/experience detail | Many-to-many bridge between developer profiles and skills |
| `project_skill_requirements` | Associates a project with a skill and records whether it is required or preferred; may include a minimum proficiency expectation | Many-to-many bridge between projects and skills |

### Relationship outline

- One skill can appear on many developer profiles.
- One developer profile can list many skills.
- One project can specify many skills.
- One skill can be required or preferred by many projects.
- The same project-skill requirement structure applies to both demo and live projects.
- A project requirement must reference a catalogue skill, not an arbitrary duplicated text label.

### Rules and open details

- The catalogue should avoid duplicate entries for the same canonical skill. Skill naming, category/grouping, aliases (for example JS/JavaScript) and administrator curation rules need detailed design.
- Developer proficiency is initially self-reported unless a later assessment process verifies it. Do not present self-reported proficiency as objectively certified.
- Required versus preferred is stored per project-skill association.
- Minimum proficiency, years of experience and importance/weight are optional design candidates; decide whether they are needed before finalizing columns.
- Skill matching may later support project discovery and developer recommendations, but matching/ranking algorithms are not part of this schema decision.
- These are approved conceptual entities and relationships, not implemented SQLAlchemy models or PostgreSQL tables.


## 6.4 Project categories and shared project model (category decision approved, 20 November 2026)

### Shared project record

Use one common `projects` entity for both DEMO and LIVE projects. A `project_type` attribute distinguishes the two types. Shared information belongs on the common project record; type-specific workflows and records belong in related entities rather than duplicating the project core.

The shared project record is expected to hold information such as its owning company, title, description, difficulty, publication/status state, and relevant dates. Exact columns, allowed values, constraints and indexes remain to be designed.

### Multiple categories per project

A project may belong to more than one category. For example, an AI-powered shopping website may be categorized under both Artificial Intelligence and Web Development.

Proposed entities and relationships:

| Entity | Purpose |
|---|---|
| `categories` | Canonical category catalogue |
| `project_categories` | Bridge table associating projects with one or more categories |
| `projects` | Shared DEMO/LIVE project record |

This is a many-to-many relationship: each project can have multiple categories, and each category can be associated with multiple projects. Enforce uniqueness of each project/category pair to prevent duplicate assignments.

### Other related project entities under consideration

- `project_requirements`: detailed requirements, tasks and expected outcomes for a project.
- `project_attachments`: metadata and protected storage references for supporting documents/files.
- `project_skill_requirements`: previously approved shared skill-catalogue association, distinguishing required and preferred skills.

The project-category decision is approved. The complete column-level schema, category governance and type-specific fields remain to be reviewed. The shared project lifecycle is defined in Section 6.5; reopening behavior and any exceptional deadline extensions remain to be designed. These are conceptual designs only; no project tables or migrations have been created.


## 6.5 Project draft and publication lifecycle (DRAFT approved, 20 November 2026)

Companies may save a project as a draft before publishing it. The conceptual project lifecycle is:

`DRAFT` → `PUBLISHED` → `CLOSED` → `ARCHIVED`

- `DRAFT`: the company is preparing the project; it is not publicly discoverable.
- `PUBLISHED`: the project is available for the relevant developer workflow.
- `CLOSED`: no new submissions or applications are accepted.
- `ARCHIVED`: retained for historical/reference purposes and not available for new activity.

The same high-level lifecycle is intended for both DEMO and LIVE projects, while backend business rules determine the actions allowed for each project type. In particular, a LIVE project may be published only by a VERIFIED company. The backend must enforce this restriction; frontend visibility is not sufficient.

A project must automatically transition from `PUBLISHED` to `CLOSED` when its configured deadline passes. A company may also close its own published project manually before the deadline. The backend must enforce both transitions and prevent new submissions/applications once closed. The exact scheduling mechanism, timezone handling, deadline-extension rules and reopening behavior remain to be designed. This is an approved conceptual rule, not an implemented status enum, database constraint or scheduled job; no project tables or migrations have been created.


## 6.7 Sprint 0 product and platform decisions approved (20 November 2026)

The following decisions were approved for the conceptual design. They must be reflected in the detailed schema, API contracts and acceptance criteria before the relevant feature is implemented.

### Project lifecycle, editing and cancellation
- A company may extend a project deadline only while the project is `PUBLISHED`.
- Reopening a `CLOSED` project requires a company request and admin approval; it must not reopen automatically.
- Companies may edit published project information. Material changes to deadlines, requirements or rubrics must notify affected participants. Rubric changes preserve versions; submissions remain associated with the rubric version applicable to them.
- A company may cancel/close its project early. Existing submissions/applications and history remain accessible; the project is not permanently deleted.
- The platform should expose company cancellation history/counts to developers so they can make informed decisions about company reliability.
- A developer may withdraw/stop participating in an ongoing project. This must be recorded in that developer's own profile/performance history as a withdrawal or early exit, distinct from a company cancellation. Exact effects on ranking and Premium eligibility remain to be defined; do not automatically treat every withdrawal as a failed project without a separately approved rule.

### Demo submissions and evaluation
- Late-submission handling is configurable by the company/project owner; the project must clearly communicate its policy before developers submit. The backend enforces the configured policy.
- Multiple submission attempts are allowed until the deadline; the latest valid submission is the one evaluated under the default policy.
- Rubric changes are versioned. Existing submissions retain the rubric version applicable to them; later submissions use the updated version.
- AI evaluation starts immediately after a valid submission is received. Any reevaluation must be explicitly controlled and recorded.

### Visibility, attachments and catalogues
- Demo projects are publicly viewable. Live-project visibility is controlled by the company/project owner, who decides the intended audience/visibility setting. Exact visibility levels and access rules must be specified in the live-project design; backend authorization must enforce them.
- Project attachments support both direct file uploads and external links, subject to safe file validation and access controls.
- Users may suggest skills/technologies; admins curate and approve additions to the canonical shared catalogue.
- Admins manage the canonical project-category catalogue; companies select from available categories rather than creating categories directly.

### Platform-wide policies
- Support both in-app and email notifications.
- Account deletion offers the user a choice between the approved deletion/anonymization approaches, subject to the 30-day grace period, retention obligations and legal/privacy review.
- Record important security, company and administrative actions in audit logs, including actor, timestamp and relevant action/change details.

### Collaboration and engineering conventions
- Use two-week sprints.
- Before Sprint 1, the two collaborators will rebalance module ownership together; each person remains responsible for complete full-stack modules.
- Use REST APIs with JSON, consistent HTTP status codes and standardized error responses.
- Use Alembic migrations for all database schema changes; do not manually alter shared schemas outside the migration workflow.
- Use feature branches and pull requests; review changes before merging into `main`.

### Still to be specified during feature design
- Exact live-project visibility choices and their access rules.
- How companies configure late-submission policies.
- Whether withdrawal/cancellation events affect ranking, scores or Premium eligibility, and under what conditions.
- Exact notification preferences and delivery rules.
- Account-deletion legal basis, retention periods and operational implementation.
- Reopening request workflow, deadline-extension audit details and material-change notification content.
