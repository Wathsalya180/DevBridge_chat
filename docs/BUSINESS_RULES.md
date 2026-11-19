# 5. Business Rules

This document records confirmed rules separately from open decisions.

## 5.1 Demo projects

- Demo projects are free and unpaid.
- They are intended to be available to all developers.
- Companies define the marking rubric for their own demo projects.
- The rubric is the reference used by the planned assessment service.
- Submission attempts and results should remain in history; failed attempts must not be removable merely to inflate performance.

## 5.2 Submission sources

The intended submission options are:
- Public GitHub repository URL.
- ZIP upload.
- Both.

The backend should normalize accepted inputs to a common internal representation. The initial integration focuses on public GitHub repositories. Private repository authorization is later work.

## 5.3 Assessment result

A report should include:
- Criterion-level marks.
- Evidence or explanation supporting each criterion result.
- Strengths.
- Weaknesses.
- Improvement suggestions.
- Overall score.
- Success/failure result.

A static review must be described as static review. The system must not claim that code compiled, ran or passed tests unless those actions actually occurred.

## 5.4 Premium eligibility — Pathway A

The user-approved thresholds are category-specific:

| Difficulty | Required completed/evaluated projects | Minimum successful |
|---|---:|---:|
| Simple | 20 | 15 |
| Medium | 10 | 8 |
| Difficult | 10 | 7 |
| **Total** | **40** | **30** |

Rules:
- Each category is checked separately.
- Successes in one category cannot compensate for a shortfall in another.
- The project-count pathway requires the stated number of completed/evaluated projects in each category and the corresponding successful minimum.
- Thresholds may be made admin-configurable, but changes must be documented and must not silently rewrite historical outcomes.

## 5.5 Premium eligibility — Pathway B

The second pathway is:
- Successfully complete at least 10 difficult demo projects.
- Pass a practical programming examination with a score of at least 80%.

The exam should assess actual coding, implementation, problem solving and debugging—not theory alone. Exam duration, question format, attempt limits, proctoring, grading and retake policy are TBD.

## 5.6 Eligibility versus subscription

These are two separate states:
1. **Eligible:** the developer has met an approved competence pathway.
2. **Premium active:** the developer has separately purchased/activated a valid Premium subscription.

Meeting eligibility does not automatically activate Premium. Access to live projects requires an active Premium subscription.

## 5.7 Live projects

- Only verified companies may publish live projects.
- Only active Premium developers may access/apply for live projects.
- Companies choose applicants; Premium does not guarantee selection.
- The company supervises and evaluates selected developers.
- Each listing must clearly state paid or unpaid status and applicable terms.

The following require explicit decisions before live projects are production-ready: compensation and payment process, scope/change control, workload, deadlines, IP ownership/licensing, confidentiality, communication expectations, cancellation, disputes and liability.

## 5.8 Ranking and performance

Performance is expected to consider:
- Quality of work.
- Project difficulty.
- Success rate.
- Consistency over time.
- Deadline performance.
- Company evaluations for live work.

**Exact weights and formula are not approved.** Do not implement illustrative weights as final business policy. The formula should be explainable, resistant to manipulation and documented before ranking is launched.

## 5.9 Company verification

Admin verification is required before a company can publish live projects. Verification evidence, review states, expiry/re-verification and rejection/appeal policies remain TBD.

## 5.10 Monetization

Potential revenue sources discussed:
- Developer Premium subscriptions.
- Premium benefits and access to live projects.
- Possible company subscriptions or featured listings in the future.

Pricing, subscription duration, renewal, cancellation, refunds, taxes and payment provider are TBD. A development demo may simulate subscription state, but it must not be represented as real payment processing.
