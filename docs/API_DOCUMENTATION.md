# 7. API Documentation

## 7.1 Current status

The backend is a FastAPI application. A minimal health/welcome endpoint was created and locally tested. The complete business API has not yet been designed or implemented.

Do not assume the endpoint ideas below are existing routes.

## 7.2 Implemented endpoint recorded so far

| Method | Path | Purpose | Status |
|---|---|---|---|
| GET | `/` | Returns a welcome message and backend status | Implemented and locally tested |

The FastAPI interactive documentation is available at `/docs` while the local development server is running.

## 7.3 API areas expected

The future REST API will likely need groups for:
- Authentication and account management.
- Developer profiles.
- Company profiles and verification.
- Demo project creation, editing, browsing and filtering.
- Rubric management.
- Submission intake and attempt history.
- Evaluation report retrieval.
- Performance and Premium eligibility.
- Subscription status.
- Live project publishing and browsing.
- Live project applications, selection and progress.
- Administrative review and configuration.

These are capability areas, not finalized URL paths or request schemas.

## 7.4 API conventions to adopt

- Use consistent JSON request/response structures.
- Validate request data with typed schemas.
- Return appropriate HTTP status codes.
- Apply authentication and role/ownership authorization on protected routes.
- Use pagination for potentially large lists.
- Define stable error response shapes.
- Avoid returning secrets or private file contents.
- Version the API when compatibility needs justify it.

## 7.5 Documentation required for each endpoint

For every implemented endpoint, record:
1. Method and path.
2. Purpose and permitted roles.
3. Authentication requirements.
4. Path/query parameters.
5. Request body schema and example.
6. Success response and example.
7. Possible errors.
8. Business rules and side effects.
9. Relevant tests.

Keep this document synchronized with the actual FastAPI routes and schemas.
