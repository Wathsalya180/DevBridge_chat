# 9. Team Workflow and Module Ownership

## 9.1 Agreed team principle

The project has two developers. The work should **not** be divided permanently into “one frontend developer” and “one backend developer.” Both members should gain practical experience across frontend, backend, database/SQL, integration and testing.

Use module or vertical-feature ownership: the owner coordinates a feature from UI through API and data changes, with the partner reviewing and helping where needed.

## 9.2 Responsibilities within a module

For each assigned module, its owner should:
- Understand the user story and acceptance criteria.
- Design or update the UI.
- Implement the required API/business logic.
- Update database models and migrations if needed.
- Integrate frontend and backend.
- Write and run relevant tests.
- Update documentation.
- Explain the implementation to the partner during review.

The partner should review the feature, test it and understand how it works. Ownership is coordination, not isolation.

## 9.3 Suggested module rotation

This is a proposed starting allocation. Confirm the exact split with both team members and balance effort as tasks become clearer.

| Stage | Developer A | Developer B |
|---|---|---|
| Foundation | Shared setup, conventions and first vertical slice | Shared setup, conventions and first vertical slice |
| Accounts | Developer authentication/profile slice | Company/admin authentication and role slice |
| Profiles | Developer profile and skills | Company profile and verification |
| Demo projects | Create/manage project and rubric | Browse/filter/view project |
| Submission | GitHub submission intake | ZIP upload and validation |
| Evaluation | Evaluation preparation and evidence flow | Report/history presentation and storage flow |
| Premium | Project-count eligibility and performance | Exam pathway and subscription-state flow |
| Live projects | Company live-project publishing | Developer applications and selection flow |
| Stabilization | Security, progress and integration | Reviews, tests and deployment support |

Both members should participate in AI integration, database design reviews and end-to-end testing. Rebalance if one module is substantially larger.

## 9.4 Git conventions

- Pull the latest changes before starting work.
- Use clear, focused commits.
- Avoid committing generated folders, virtual environments, secrets or local database files.
- Agree before changing shared schemas or API contracts.
- Review changes before merging.
- Do not overwrite a partner's work to resolve a conflict without understanding the changes.

Example commit messages:
- `Add developer profile API`
- `Create demo project rubric form`
- `Validate ZIP submission files`
- `Document evaluation response schema`

## 9.5 Definition of done

A module is not done merely because its screen or endpoint exists. It is done when:
- Acceptance criteria are met.
- UI and API are integrated.
- Data is persisted correctly where required.
- Role and ownership checks work.
- Success, empty and failure states are handled.
- Relevant tests pass.
- Documentation is updated.
- The partner can explain the feature.

## 9.6 Communication

Maintain a shared task board or issue list with owner, status, blockers and acceptance criteria. Raise schema/API changes early. Record unresolved decisions as TBD rather than silently choosing different behavior in separate modules.
