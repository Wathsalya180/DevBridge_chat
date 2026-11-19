# 2. Software Requirements Specification (SRS)

## 2.1 Purpose

This document records the agreed product requirements for DevBridge. It is a living specification. Requirements marked TBD need a decision before the related feature is treated as complete.

## 2.2 Intended users

- Developer: a person who practices, submits work and applies for opportunities.
- Company: an organization that creates demo projects and, after verification, live projects.
- Administrator: a platform operator who manages verification and platform-level controls.

## 2.3 Functional requirements

### Account and identity
- Users must be able to register and sign in.
- The platform must distinguish Developer, Company and Administrator roles.
- Users must be able to manage relevant profile information.
- Authorization must prevent users from performing actions outside their role.
- Detailed authentication provider, password recovery and identity-verification requirements are TBD.

### Developer profile
- A developer should be able to maintain profile and skills information.
- The platform should show relevant project history and evaluation outcomes.
- The platform should calculate performance information from recorded outcomes according to approved business rules.

### Company profile and verification
- A company should be able to create and manage its organization profile.
- A company must be verified by an administrator before it can publish live projects.
- Required verification documents, review states, rejection reasons and re-application rules are TBD.

### Demo project management
- A company should be able to create a demo project with a title, description, requirements, difficulty, deadline, required skills/technologies and marking rubric.
- The company-defined rubric should identify assessment criteria and their marks or weights.
- Developers should be able to browse, filter and view demo project details.
- Demo projects are free and unpaid.

### Submission
- A developer should be able to submit a project using a GitHub repository URL, a ZIP file, or both.
- The backend should validate and normalize accepted submission inputs into a consistent internal representation.
- The system should retain submission attempts and their evaluation history.
- A failed attempt must not be erasable merely to improve a developer's displayed performance.
- Public GitHub repositories are the initial integration target. Private repository access through GitHub authorization is a later capability unless explicitly prioritized.

### AI-assisted assessment
- The evaluation service should compare submitted source files and documentation with the company's rubric.
- The report should include criterion-level marks, explanations/evidence, strengths, weaknesses, improvement suggestions, overall score and success/failure result.
- The system must not state that code was run, compiled or tested unless a real execution/test process occurred.
- The initial safe scope is static inspection of source and documentation. Executing untrusted code is out of scope for the initial MVP.
- A secure isolated execution environment may be considered later.

### Performance and Premium eligibility
- The platform should maintain developer performance history.
- The approved project-count pathway and practical-exam pathway are described in [Business Rules](BUSINESS_RULES.md).
- Eligibility and subscription activation are separate.
- A developer must purchase/activate a subscription to receive Premium access; meeting eligibility criteria alone does not activate it.

### Live projects
- Only verified companies may publish live projects.
- Only developers with an active Premium subscription may access/apply for live projects.
- Developers should be able to apply to a live project.
- The company selects applicants and supervises/evaluates selected developers.
- The listing must state whether the opportunity is paid or unpaid and provide the applicable terms.
- Selection is not guaranteed by Premium membership.

### Administration
- Administrators should be able to review company verification requests.
- Administrators should be able to manage configurable platform rules, subject to authorization and auditability.
- Administrative actions and sensitive changes should be logged. Exact audit requirements are TBD.

## 2.4 Non-functional requirements

- Security: enforce server-side authorization; validate inputs; protect secrets.
- Privacy: restrict access to personal, company and submission data.
- Reliability: preserve submission and evaluation history.
- Maintainability: use modular frontend/backend code and documented interfaces.
- Usability: provide understandable workflows for users with different technical experience.
- Portability: support web and mobile product surfaces.
- Performance: response-time and scale targets are TBD.
- Accessibility: formal accessibility target and testing approach are TBD.

## 2.5 MVP boundaries

Prioritize account/role foundations, company and developer profiles, demo project creation and browsing, submission intake, static AI-assisted assessment, report/history, and basic performance recording. Premium payment and live-project operations can be staged after their business and legal rules are agreed.

## 2.6 Acceptance approach

Each feature should have:
1. A user story and acceptance criteria.
2. API and data validation tests where applicable.
3. UI state coverage (loading, success, empty and error).
4. Authorization tests for relevant roles.
5. Integration testing across frontend, API and database.
6. Documentation updated when behavior or contracts change.
