---
layout: post
title: XRCare Individual CPT Plan
description: A complete, evidence-based College Board CPT plan for the XRCare full-stack project.
categories: ['CSP', 'CPT', 'Projects']
author: myhomies123
permalink: /csp/xrcare-individual-cpt-plan/
toc: true
---

# XRCare Individual CPT Plan

This page is my individual burndown and review plan for **XRCare**, a full-stack care-support product. It connects the project purpose, my feature slice, code and data evidence, College Board concepts, testing, deployment, and next steps so my contribution is easy to verify in a group or individual review.

## 1. Product purpose and user problem

People looking for care resources need a clear place to learn, answer a short survey, contact a care team, and receive support without losing their progress. XRCare addresses that problem with a responsive public site, account and preference workflows, a contact workflow for team follow-up, and an AI support chatbot with a visible fallback path.

The project is split into a browser frontend and a public Python API so that UI, validation, authentication, persistence, and deployment can each be demonstrated.

**Project links:** [frontend repository](https://github.com/XRCare-AI/xrcare-frontend) · [backend repository](https://github.com/XRCare-AI/xrcare-backend) · [Kanban board](https://github.com/orgs/XRCare-AI/projects/1) · [live frontend](https://xrcare-ai.github.io/xrcare-frontend/) · [live API](https://xrcare-api.opencodingsociety.com/)

## 2. My individual feature slice

My review focuses on the account-and-support journey:

1. The user signs up or logs in through the JavaScript frontend.
2. Flask validates the request, authenticates the user, and sets an HttpOnly session cookie.
3. The account page reads and updates profile data, survey answers, and preferences.
4. The contact form validates a message and sends it to the API for admin review.
5. The chat bubble calls `/api/chat` and presents a response or a clear failure state.
6. A refresh proves important results came from persistent storage rather than only browser state.

This is an end-to-end feature: UI, JavaScript request logic, Flask routes, model/database operations, authentication, error handling, and deployment. It is distinct enough for an individual review while integrating with the team’s shared design and API.

## 3. Architecture and data flow

```text
Browser (Jekyll/HTML/CSS/JavaScript)
        │ HTTPS fetch + CORS + cookie
        ▼
Flask API (auth, validation, REST routes, chatbot fallback)
        │ model operations
        ▼
SQLite (users, survey answers, preferences, contacts, articles)
```

The frontend owns presentation and interaction. The backend owns validation, authorization, persistence, and administrative operations. A reviewer can trace one button click through the request, route, model, database update, response, and rendered state.

### Data model evidence

| Data | Purpose | Example operation | CPT connection |
| --- | --- | --- | --- |
| User | Identity, profile, password, session identity | create, authenticate, update | Data storage and privacy |
| Survey | User answers and care context | save and retrieve | User-generated data |
| Preferences | Theme and account settings | save, validate, reset | CRUD and state |
| Contact | Messages for team follow-up | create, list, handle | Persistent records |
| Article | Public educational content | list, detail, not-found handling | Retrieval and display |

## 4. Frontend implementation

The frontend uses Jekyll pages and reusable header, footer, layout, and navigation includes. JavaScript modules call the API with `fetch`, update the DOM, show loading/error states, and keep user actions understandable.

Verified frontend surfaces include home/product, explore/articles, article detail, login, signup, welcome, account/profile, preferences, contact, responsive navigation, shared footer, and the chat bubble.

The final UI review will cover 375px mobile, 768px tablet, 1440px desktop, 200% zoom, keyboard navigation, touch interaction, focus visibility, color contrast, and reduced-motion behavior.

## 5. Backend and API implementation

The Flask backend exposes JSON routes for authentication, user data, survey answers, preferences, contact messages, articles, and chat. HTTP status codes communicate success, authorization failures, missing resources, validation failures, and rate limits.

| Request | Expected result | What I explain |
| --- | --- | --- |
| `POST /api/user` | New account and session | validation, hashing, persistence |
| `POST /api/authenticate` | Authenticated session | credential check and cookie |
| `GET /api/id` | Current user or `401` | authorization boundary |
| `POST /api/survey` | Saved survey data | authenticated write |
| `PUT /api/preferences` | Updated settings | validation and update |
| `POST /api/contact/form` | Contact message accepted | public input validation |
| `GET /api/articles` | Article list | retrieval and JSON display |
| `POST /api/chat` | Chat response or fallback | provider selection and rate limit |

## 6. Algorithms and programming evidence

- **Validation:** required fields and expected types are checked before model operations.
- **Authentication and authorization:** credentials establish a session; protected routes reject anonymous or unauthorized requests.
- **Fallback selection:** chat attempts the configured provider and returns a controlled fallback when unavailable.
- **Rate limiting:** repeated chat requests are counted and eventually rejected.
- **Decomposition:** frontend modules and backend route/model files separate responsibilities.
- **Iteration:** Kanban issues turn feedback into implementation and review evidence.

```text
receive request
if payload is missing or has the wrong type: return 400
if a protected route has no valid session: return 401
validate fields
load or update the user record
commit the database transaction
return JSON with the correct status
```

## 7. Testing and debugging evidence

Testing is part of the feature. Isolated SQLite data keeps checks independent from production records, while frontend build and JavaScript syntax checks verify the browser layer separately.

### Verified checks

- 23 isolated backend checks passed across signup, cookies, profile, survey, preferences, password change, logout, contact, admin handling, articles, chat, and rate limiting.
- Public articles, survey, contact, and chat endpoints responded successfully.
- Unauthenticated protected access returned `401` as expected.
- The frontend build completed successfully in the repository workflow.
- JavaScript syntax checks passed for frontend modules.

### Test matrix

| Scenario | Expected evidence | Status |
| --- | --- | --- |
| New signup | account and HttpOnly cookie | Verified locally |
| Wrong login | controlled error and no session | Verified locally |
| Protected route without login | HTTP `401` | Verified locally |
| Survey/preferences update | values persist after refresh | Verified locally |
| Password change | old credential/token stops working | Verified locally |
| Contact submission | invalid rejected; valid reviewable | Verified locally |
| Articles | list loads; missing detail is controlled | Verified locally |
| Chat | response returned; repeated requests limited | Verified locally |
| Malformed JSON | HTTP `400`, never server error | Remaining hardening |
| Production browser flow | mobile/desktop screenshots | Remaining |

For frontend debugging I will use browser Inspect tools to inspect event handlers, request URLs, bodies, response status, and rendered errors. For backend debugging I will trace headers, cookies, JSON payloads, route decisions, and database results.

## 8. Deployment and networking

The frontend is published through GitHub Pages. The Flask backend is available over HTTPS at `xrcare-api.opencodingsociety.com`. The browser communicates with the API through HTTP methods, JSON, CORS, and cookies.

This demonstrates DNS, HTTPS, REST, CORS, environment-based secrets, Docker/Gunicorn runtime configuration, logs, and status responses. Before deployment is marked complete, I will document cookie attributes, required secrets, restart behavior, backup/recovery steps, and chatbot/server timeout coordination.

## 9. Security, privacy, and reliability

- Passwords must never be displayed or stored as plain text.
- Production cookies must use appropriate HttpOnly, Secure, and SameSite settings.
- Protected routes must verify the authenticated user.
- Admin message operations must be authorized.
- Malformed input must be rejected before database or provider calls.
- Chat rate limiting must prevent unlimited public requests.
- Secrets must remain server-side and outside committed frontend assets.

The remaining security issues are explicit in the burndown: consistent `400` handling, production auth configuration, login throttling, and backup/recovery evidence.

## 10. CPT and Big Idea mapping

| CPT requirement | XRCare evidence | Review explanation |
| --- | --- | --- |
| Feature-ready milestone | Working pages, API routes, account/support slice | Demo the complete user story |
| Persistent/dynamic data | SQLite models and CRUD routes | Show values after refresh |
| Public deployment | GitHub Pages and HTTPS Flask API | Trace DNS, HTTPS, CORS, cookies, REST |
| Team management | Kanban board and linked issues | Show movement from To do to Done/In review |
| Individual burndown | This page and portfolio Issue #4 | Identify feature slice and evidence |
| Frontend debugging | DevTools request/DOM trace | Show request, response, rendered state |
| Backend debugging | API checks and route/model trace | Explain status codes and persistence |
| Database management | SQLite user/content records | Explain schema, retrieval, updates |
| Security/privacy | Auth, cookies, authorization, rate limit | Explain public/protected boundaries |
| Deployment/networking | HTTPS, DNS, REST, CORS, Docker/Gunicorn | Explain client/server communication |

- **Big Idea 1 — Creative Development:** user problem, iterative UI, feedback, accessibility, responsive evaluation.
- **Big Idea 2 — Data:** structured models, user-generated data, retrieval, validation, and persistence.
- **Big Idea 3 — Algorithms and Programming:** procedures, conditionals, authentication, fallback, rate limiting, decomposition.
- **Big Idea 4 — Computer Systems and Networks:** HTTPS, DNS, REST, CORS, cookies, deployed services, and tracing.
- **Testing/debugging:** reproduce failures, inspect requests, isolate data, verify fixes, and record evidence.

## 11. Iteration and reflection

The project progressed from an initial site design to a feature-ready product with articles, accounts, preferences, contact handling, chatbot support, deployment, and a Kanban board.

**What worked:** separate repositories clarified ownership; Kanban made incomplete work visible; isolated database checks made persistence repeatable; endpoint checks caught integration problems.

**What I would improve:** add regression tests earlier; capture screenshots and traces during implementation; document production configuration beside deployment; design failure states as carefully as success states.

## 12. Burndown and acceptance criteria

### Completed and evidence-backed

- [x] Build frontend pages and shared navigation/footer.
- [x] Connect frontend to the deployed Flask API.
- [x] Persist account, survey, preference, contact, and article data.
- [x] Add authentication and protected account operations.
- [x] Add chatbot bubble and public chatbot route.
- [x] Verify main backend workflows with isolated test data.

### Remaining before individual review

- [ ] Run the complete account/contact/chat flow in a production browser at mobile and desktop widths.
- [ ] Add contact-form retry/fallback when the API is unavailable during initialization.
- [ ] Return `400` instead of `500` for malformed JSON and wrong JSON types.
- [ ] Add automated regression tests for accounts, contact, articles, and chat.
- [ ] Confirm production cookie settings, secrets, login throttling, restart behavior, and backups.
- [ ] Align chatbot provider and server timeout budgets.
- [ ] Record screenshots, request/response traces, and a short demo script.

**Acceptance bar:** a reviewer can create an account, complete the survey, update preferences, submit contact information, use chat, and see persisted results after refresh. Invalid input produces a controlled client response or HTTP `400`, never a server error.

## 13. Individual review script

1. Show the project goal, repositories, Kanban board, and individual feature slice.
2. Demo signup/login → survey/preferences → refresh → persisted values.
3. Use DevTools to connect one frontend request to its Flask route and model.
4. Submit a contact message, show admin review, then show invalid input handling.
5. Demonstrate chat success, rate limiting, and provider fallback.
6. Explain one bug found through testing and the fix or planned issue.
7. Map the demo to data, algorithms, systems/networks, creative development, and testing.
8. Close with completed work, remaining issues, and the next measurable iteration.

Final evidence to attach after the production pass: responsive screenshots, a request/response trace, automated test output, deployment/recovery notes, and a short demo script.

