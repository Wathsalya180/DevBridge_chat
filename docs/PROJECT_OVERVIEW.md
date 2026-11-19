# 1. Project Overview

## 1.1 What is DevBridge?

DevBridge is a web and mobile platform intended to connect software developers with companies through practical software projects. A developer can build a portfolio of assessed work. A company can publish projects, define what a good solution looks like, review evidence from submissions, and discover promising developers.

The central idea is simple: **demonstrate skills through work rather than depending only on a CV.**

## 1.2 Problem being addressed

Students and early-career developers may know programming concepts but have limited opportunities to demonstrate their ability on realistic tasks. Companies may find it difficult to evaluate applicants using CVs alone. DevBridge aims to provide a structured path from practice to professional opportunities.

## 1.3 Main value

| User | Value |
|---|---|
| Developer | Practice, receive structured feedback, build a performance history and apply for eligible live projects |
| Company | Publish project briefs, define assessment criteria and review developer submissions |
| Administrator | Verify companies, manage platform rules and oversee platform activity |

## 1.4 Two project categories

### Demo Projects

Demo projects are practice and assessment opportunities. They are free and unpaid, and are intended to be accessible to developers generally. A company supplies the brief and marking rubric. Developers submit their work. The platform's planned AI-assisted evaluation produces criterion-level feedback and a result.

### Live Projects

Live projects represent real-world work published by companies. They are intended for developers with an active Premium subscription. Only verified companies may publish live projects. Eligible Premium developers can apply; the company chooses who to work with and supervises and evaluates the selected developer.

A live project may be paid or unpaid, but the listing must clearly state its compensation status and terms. Premium membership does not guarantee selection or earnings.

## 1.5 Product surfaces

The intended first release supports **both web and mobile**. The current technical direction uses Expo, React Native and TypeScript to share application code. Web-first development is a practical implementation sequence, not a decision to abandon mobile.

## 1.6 Scope boundaries

The following are not yet finalized and must not be invented in implementation:
- Subscription price, billing duration, renewal and refund policy.
- Live-project compensation rules, intellectual property ownership and dispute handling.
- Exact performance-ranking weights.
- Final database schema and complete API contract.
- Payment gateway and production payment handling.
- Exact practical examination format and proctoring approach.

## 1.7 Product principles

1. Fairness: use consistent, visible criteria.
2. Transparency: explain scores and decisions.
3. Evidence: link feedback to submitted work where possible.
4. Safety: do not execute untrusted submissions in the ordinary API process.
5. Privacy: only request and expose data needed for platform functions.
6. Clarity: distinguish eligibility from paid subscription status.
