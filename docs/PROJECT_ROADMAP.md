# 10. Project Roadmap

This roadmap is a planning sequence, not a promise that every stage is already implemented. Reorder tasks based on course deadlines, available time and technical risks.

## Phase 0 — Foundation
- [x] Create application repository and initial project structure.
- [x] Set up Expo frontend project.
- [x] Run frontend in web mode.
- [x] Set up initial FastAPI backend.
- [x] Run and test the basic API welcome endpoint.
- [ ] Confirm shared coding conventions and module split.
- [ ] Install/configure PostgreSQL.
- [ ] Agree on first database schema and migration workflow.
- [ ] Configure environment variables safely.

## Phase 1 — Accounts and profiles
- [ ] Registration/sign-in.
- [ ] Role-based access control.
- [ ] Developer profile and skills.
- [ ] Company profile.
- [ ] Admin verification workflow.

## Phase 2 — Demo project management
- [ ] Company creates demo projects.
- [ ] Rubric creation and validation.
- [ ] Developer project browsing and filtering.
- [ ] Project details and deadlines.

## Phase 3 — Submission pipeline
- [ ] Public GitHub URL validation and ingestion.
- [ ] ZIP upload validation and safe handling.
- [ ] Normalize submission inputs.
- [ ] Store attempt history and submission status.

## Phase 4 — AI-assisted assessment
- [ ] Agree on rubric and evaluation response schema.
- [ ] Implement backend AI service boundary.
- [ ] Perform static source/documentation assessment.
- [ ] Validate and persist structured reports.
- [ ] Display evidence, marks and feedback.
- [ ] Test failure, malformed output and provider-unavailable cases.

## Phase 5 — Performance and Premium
- [ ] Record outcomes and calculate category counts.
- [ ] Implement the approved eligibility pathways.
- [ ] Build practical exam workflow.
- [ ] Decide pricing, billing and cancellation rules.
- [ ] Integrate a payment provider only after policy and security decisions.

## Phase 6 — Live projects
- [ ] Finalize company verification policy.
- [ ] Define live-project listing and legal/operational terms.
- [ ] Publish live projects for verified companies.
- [ ] Gate access by active Premium status.
- [ ] Applications, selection and progress tracking.
- [ ] Company evaluation and feedback.

## Phase 7 — Quality and release
- [ ] End-to-end tests across roles.
- [ ] Security and privacy review.
- [ ] Accessibility and usability testing.
- [ ] Deployment and monitoring.
- [ ] Mobile testing and release preparation.
- [ ] User documentation and support process.

## Prioritization guidance

Build a narrow, working vertical slice before expanding. For example: company creates one demo project → developer views it → developer submits a sample → backend stores it → report page displays a clearly labelled sample result. Keep mocked/demo data visibly separate from real evaluation and payment behavior.
