---
layout: post
title: XRCare Individual CPT Plan
description: An evidence-based individual College Board CPT plan for the XRCare full-stack project.
categories: ['CSP', 'CPT', 'Projects']
author: myhomies123
permalink: /csp/xrcare-individual-cpt-plan/
toc: true
---

# XRCare Individual CPT Plan

This plan documents my individual contribution to **XRCare**, a full-stack care-support product. It is organized as a burndown: each item has a concrete implementation, a testable result, and evidence I can show during an individual review.

## Project goal

XRCare gives users a clear way to explore care resources, complete a survey, contact the team, manage an account, and use an AI support chatbot. The project is split across a JavaScript/Jekyll frontend and a Python/Flask backend with persistent SQLite data.

- [Frontend repository](https://github.com/XRCare-AI/xrcare-frontend)
- [Backend repository](https://github.com/XRCare-AI/xrcare-backend)
- [XRCare Kanban board](https://github.com/orgs/XRCare-AI/projects/1)
- [Live frontend](https://xrcare-ai.github.io/xrcare-frontend/)
- [Live backend API](https://xrcare-api.opencodingsociety.com/)

## My individual feature slice

I will demonstrate the user-account and support workflow end to end:

1. A user signs up or logs in through the frontend.
2. Flask authenticates the request and sets an HttpOnly session cookie.
3. The account page retrieves and updates profile, survey, and preference data stored in SQLite.
4. The contact form validates input and sends it to the backend for admin review.
5. The chat bubble calls the public chatbot endpoint and shows a useful response or a clear failure state.

This slice is distinct enough for an individual review while still showing how my work integrates with the team’s UI, API, database, and deployment.

## CPT progress

| Area | Evidence currently available | Status |
| --- | --- | --- |
| Frontend UI/UX | Home, explore/articles, account, preferences, login, signup, contact, and responsive layouts exist. | Done; final browser/accessibility pass remains |
| Authentication | Signup, login, logout, profile access, HttpOnly cookie handling, and password change are implemented. | Done locally; production-cookie verification remains |
| Persistent data | User, survey, preferences, contact, and article models/routes use SQLite-backed data. | Done |
| API integration | Frontend config targets the deployed API; articles, survey, contact, and chat public endpoints respond. | Done; authorized production flow remains |
| Chat support | Chat bubble is integrated and the deployed `/api/chat` endpoint returns an available response. | Done; provider-key and timeout hardening remain |
| Testing/debugging | 23 isolated backend checks passed, including auth, CRUD, articles, contact, chat, and rate limiting. Frontend build and JS syntax checks pass. | Done; automated regression suite remains |
| Deployment | GitHub Pages frontend and public backend are reachable over HTTPS. | In review |

## Burndown and acceptance criteria

### Completed

- [x] Build the frontend pages and shared navigation/footer.
- [x] Connect the frontend to the deployed Flask API.
- [x] Persist account, survey, preference, contact, and article data.
- [x] Add authentication and protected account operations.
- [x] Add the chatbot bubble and public chatbot route.
- [x] Verify the main backend workflows with isolated test data.

### Remaining before individual review

- [ ] Run the complete account/contact/chat flow in a production browser at mobile and desktop widths.
- [ ] Add graceful retry and fallback messaging when the contact API is unavailable before the form is initialized.
- [ ] Return `400` instead of `500` for malformed JSON and wrong JSON types on user, auth, contact, and chat routes.
- [ ] Add automated regression tests for accounts, contact, articles, and chat.
- [ ] Confirm production cookie settings, secret configuration, login throttling, restart behavior, and backup/recovery steps.
- [ ] Coordinate the chatbot provider timeout with the deployed server timeout so fallback responses do not get cut off.
- [ ] Record screenshots, request/response traces, and a short demo script for the review.

The acceptance bar is simple: a reviewer can create an account, complete the survey, update preferences, submit contact information, use chat, and see the correct persisted results after a refresh. Invalid input must produce a controlled client or `400` response, never a server error.

## CPT concepts demonstrated

- **Big Idea 1 — Creative Development:** iterative UI design, responsive layout, accessibility checks, and feature feedback.
- **Big Idea 2 — Data:** structured SQLite models, persistent user-generated data, retrieval, and validation.
- **Big Idea 3 — Algorithms and Programming:** reusable Flask routes, JavaScript `fetch` flows, validation, authentication, and fallback logic.
- **Big Idea 4 — Computer Systems and Networks:** HTTPS, DNS/deployed services, RESTful HTTP methods, CORS, cookies, rate limiting, and frontend-to-backend tracing.
- **Testing and debugging:** browser inspection, API request tracing, isolated database checks, and regression tests.

## Review evidence checklist

- [ ] Show the Kanban burndown and identify the individual feature slice.
- [ ] Demo signup/login → survey/preferences → refresh → persisted values.
- [ ] Demo contact submission and the admin message workflow.
- [ ] Demo chat success and an intentional failure/fallback.
- [ ] Show one frontend request in browser DevTools and the matching Flask route/model.
- [ ] Explain one bug found through testing and the fix or planned issue.
- [ ] Link the final screenshots, test output, and deployment notes here after the production pass.

