# 3. System Architecture

## 3.1 High-level view

The intended architecture separates the client application, API/business logic, database and AI assessment integration.

```text
                 +---------------------------+
                 |       Users               |
                 | Developer / Company / Admin|
                 +-------------+-------------+
                               |
                     Web / Mobile Client
                               |
                  Expo + React Native + TS
                               |
                         REST API
                               |
                       FastAPI Backend
             +-----------------+------------------+
             |                 |                  |
        Auth & Roles      Project Services   Submission /
                                              Evaluation
             |                 |                  |
             +-----------------+------------------+
                               |
                         PostgreSQL
                               |
                  AI assessment integration
                   (called by backend only)
```

This is a conceptual view, not a finalized deployment diagram. It does not imply that every module or integration has already been implemented.

## 3.2 Frontend

**Planned stack:** Expo, React Native, TypeScript and Expo Router.

Responsibilities:
- Render role-specific screens and navigation.
- Collect and validate user input at the client level.
- Call backend REST endpoints.
- Display project details, submission status and evaluation reports.
- Handle loading, empty, success and error states.
- Never contain private AI-provider keys or database credentials.

The current direction is to share web/mobile code where practical. Complex web-only company dashboards may be reconsidered if shared components become unsuitable.

## 3.3 Backend

**Planned stack:** Python and FastAPI.

Responsibilities:
- Expose REST endpoints.
- Authenticate users and authorize role-specific actions.
- Validate incoming data.
- Apply business rules.
- Coordinate database access.
- Accept and normalize submissions.
- Call AI assessment services from the server.
- Return structured reports and errors.

The backend is the authority for permissions, eligibility and scores. Client-side checks are not sufficient security controls.

## 3.4 Database

**Planned database:** PostgreSQL.

The database will persist users, profiles, organizations, verification, projects, rubrics, submissions, evaluations, performance records and subscription/access state as the detailed schema is designed. See [Database Design](DATABASE_DESIGN.md).

SQLAlchemy is the proposed ORM and Alembic the proposed migration tool. Confirm actual dependency/configuration status in the progress document.

## 3.5 AI assessment boundary

AI calls must be made from backend services. The frontend must not receive provider secrets. The assessment pipeline should:
1. Validate the submission source.
2. Obtain files through an approved ingestion path.
3. Normalize the files into an internal representation.
4. Select relevant files within size/type limits.
5. Send the rubric and permitted content to the assessment service.
6. Validate and store the structured result.
7. Present the report with a clear indication of what was and was not checked.

The MVP should statically inspect code and documentation. Do not run untrusted code on the API server. A future execution feature requires isolated infrastructure, resource limits, network restrictions and security review.

## 3.6 Integrations

- GitHub: initial public repository submission path; private access is later work.
- ZIP upload: alternate submission path, with strict validation and safe extraction.
- AI provider: provider and model selection TBD.
- Payment provider: TBD; do not simulate real payment success in production.

## 3.7 Security principles

- Keep secrets in environment variables or a secure secret manager.
- Commit a safe `.env.example`, never a real `.env`.
- Validate GitHub URLs and uploaded archives.
- Prevent path traversal and archive-bomb risks.
- Apply role and ownership checks on the backend.
- Limit file sizes and accepted file types.
- Avoid exposing private repository content or evaluation data to unauthorized users.
- Log important administrative and subscription events without logging secrets.


## 3.8 Shared skills and technology catalogue

DevBridge uses one shared skills catalogue across developer profiles, demo projects and live projects. Developers associate catalogue skills with their profiles through a developer-skill relationship; companies associate the same catalogue skills with projects through project-skill requirements. Each project requirement distinguishes required from preferred skills. This supports future discovery and matching without duplicating technology names across modules. The detailed schema is documented in `DATABASE_DESIGN.md`; the skill entities remain planned and are not implemented.


## 3.9 Shared project catalogue and categories

Demo and live projects use a shared `projects` model, distinguished by project type, with type-specific workflows represented by related entities. A project can belong to multiple categories through a project-category association. Project skills reuse the shared skills catalogue. Detailed conceptual entities and pending schema decisions are recorded in `DATABASE_DESIGN.md`; these project-domain tables are not yet implemented.


### Project publishing lifecycle

Companies can save projects as drafts before publication. The shared project lifecycle is DRAFT, PUBLISHED, CLOSED and ARCHIVED, with project-type-specific backend rules. A published project automatically becomes CLOSED when its deadline passes; the company may also close it manually earlier. The backend must prevent new submissions/applications after closure. Only VERIFIED companies may publish LIVE projects. Scheduling, timezone and deadline-extension details remain to be designed; this lifecycle is not yet implemented.


## 3.10 Additional approved product and engineering decisions (20 November 2026)

- **Lifecycle controls:** Deadline extensions are allowed only while a project is `PUBLISHED`. Reopening a `CLOSED` project requires a company request and admin approval. Companies may edit published projects, but material deadline, requirement and rubric changes notify affected participants. Rubric versions are preserved.
- **Cancellation and withdrawal history:** A company may close/cancel its project early without deleting existing submissions, applications or history. Developers can see company project-cancellation history/counts. A developer's own mid-project withdrawal is separately recorded on that developer's profile/performance history. Ranking and Premium consequences of withdrawals/cancellations remain undecided.
- **Late submissions and evaluation:** The company/project owner chooses the late-submission policy and communicates it before submissions. Multiple attempts are allowed until the deadline; the latest valid submission is evaluated by default. AI evaluation begins immediately after a valid submission.
- **Visibility:** Demo projects are publicly viewable. The company/project owner controls live-project visibility; exact audience levels and access rules remain to be designed and enforced by the backend.
- **Attachments and catalogues:** Project resources support both uploads and external links. Users may suggest skills for admin approval; admins manage the canonical category catalogue.
- **Notifications, audit and privacy:** Support in-app and email notifications; log important administrative, company and security actions. Account deletion provides a user choice between the agreed approaches, subject to the grace period, retention obligations and legal/privacy review.
- **Team and engineering workflow:** Two-week sprints; rebalance module ownership before Sprint 1; REST/JSON APIs; Alembic-only schema migrations; feature branches and reviewed pull requests before merging into `main`.

These are approved design decisions, not claims that the associated features are implemented. See `DATABASE_DESIGN.md` for data implications and remaining detailed rules.
