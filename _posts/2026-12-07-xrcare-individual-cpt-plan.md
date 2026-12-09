---
layout: post
title: XRCare Individual CPT Plan - DM Inbox Filter
description: A detailed College Board CPT plan for a focused direct-message filtering splinter in XRCare.
categories: ['CSP', 'CPT', 'Projects']
author: myhomies123
permalink: /csp/xrcare-individual-cpt-plan/
toc: true
---

# XRCare Individual CPT Plan: DM Inbox Filter

This is my makeup plan for one focused splinter of XRCare’s team DM feature: **filtering and displaying messages for the signed-in user in one selected conversation**. The larger DM system supplies the data; my individual CPT contribution is the reusable message-list procedure and the UI behavior controlled by its result.

The current XRCare site has account authentication, articles, a survey, preferences, contact messages, and chatbot support. It does **not** yet have peer-to-peer DMs. Contact messages are an admin-facing form, not a private conversation system. The work below therefore separates what is already verified from what I will implement for the DM feature.

**Project links:** [frontend repository](https://github.com/XRCare-AI/xrcare-frontend) · [backend repository](https://github.com/XRCare-AI/xrcare-backend) · [portfolio issue #4](https://github.com/myhomies123/portfolio/issues/4) · [Kanban board](https://github.com/orgs/XRCare-AI/projects/1) · [live frontend](https://xrcare-ai.github.io/xrcare-frontend/) · [live API](https://xrcare-api.opencodingsociety.com/)

## 1. Team feature and individual splinter

XRCare is a care-support website for people exploring care resources and the care-team members who support them. The team DM feature gives a member a private conversation with an approved care-team recipient. My one-minute individual splinter is the message filter inside one selected conversation: the user chooses a search term or unread-only view, the procedure processes the message list, and the UI displays the matching messages and count.

Members need a private, persistent way to ask a care-team member a question and return to the answer later. A public contact form cannot show a conversation history, unread state, recipient, or reply boundary. DMs solve that gap without exposing private messages to other users.

Login is an existing prerequisite, not my selected feature; Preferences is also not my selected feature.

### DM scope

For the first release, a signed-in member can message an approved care-team recipient. The member can:

- open an inbox and see conversations they belong to;
- see the latest message, timestamp, and unread count;
- open one conversation and read its messages in order;
- send a non-empty message;
- see their sent message immediately after a successful response;
- mark a conversation read when it is opened; and
- receive clear errors for logged-out, unauthorized, empty, too-long, or unavailable requests.

Admins/care-team members can reply through the same conversation API. A member can never request another member's conversation by changing an ID in the URL.

### Explicit non-goals

The first DM slice will not include group chats, file uploads, push notifications, read receipts per message, message editing, message deletion, or end-to-end encryption. Defining these as later work keeps the CPT feature testable and prevents an over-broad demo.

## 2. Existing work versus DM work

| Area | Already verified in XRCare | DM implementation I will add |
| --- | --- | --- |
| Identity | Signup, login, logout, HttpOnly cookie, protected account routes | Reuse the authenticated user on every DM route |
| Frontend | Jekyll pages, shared navigation, account hub, API helper | Inbox page, conversation list, thread view, composer, unread state |
| Backend | Flask routes, SQLAlchemy models, JSON responses, CORS | Conversation/message models and permission-checked routes |
| Data | SQLite users, articles, survey, preferences, contact messages | Conversation membership and message rows |
| Testing | 23 isolated backend checks passed | Add DM tests for permissions, persistence, ordering, validation, and unread state |
| Deployment | GitHub Pages frontend and public HTTPS API | Deploy the DM slice and verify the production browser flow |

## 3. Architecture and diagrams

### System flow

```mermaid
flowchart LR
    U["Signed-in member"] --> UI["Inbox and thread UI<br/>Jekyll + JavaScript"]
    UI -->|HTTPS JSON + HttpOnly cookie| API["Flask DM API"]
    API --> AUTH["Session and permission check"]
    API --> DB[("SQLite<br/>conversations + messages")]
    API --> UI
    ADMIN["Care-team recipient"] --> UI
```

The browser never decides whether a user may read a conversation. It sends the request; the backend checks the session and membership before querying or changing data.

### Send-message sequence

```mermaid
sequenceDiagram
    participant M as Member
    participant UI as DM UI
    participant API as Flask API
    participant DB as SQLite
    M->>UI: Type message and press Send
    UI->>API: POST /api/conversations/{id}/messages
    API->>API: Validate session, membership, length, and body
    API->>DB: Insert message with sender and timestamp
    DB-->>API: Saved message id
    API-->>UI: 201 JSON message
    UI-->>M: Append message and clear composer
```

### Data model

```mermaid
erDiagram
    USER ||--o{ CONVERSATION : participant
    CONVERSATION ||--o{ DIRECT_MESSAGE : has
    CONVERSATION ||--o{ CONVERSATION_READ : tracks
    USER ||--o{ DIRECT_MESSAGE : sends
    USER {
        int id PK
        string uid
        string role
    }
    CONVERSATION {
        int id PK
        int participant_a_id FK
        int participant_b_id FK
        datetime created_at
        datetime updated_at
    }
    CONVERSATION_READ {
        int conversation_id FK
        int user_id FK
        datetime last_read_at
    }
    DIRECT_MESSAGE {
        int id PK
        int conversation_id FK
        int sender_id FK
        text body
        datetime sent_at
    }
```

## 4. Frontend implementation plan

### Page and components

I will add `/messages/` to the authenticated navigation. The page will have:

1. an inbox column with conversation preview, latest timestamp, and unread badge;
2. a thread panel with ordered messages and sender labels;
3. a composer with a character limit and disabled Send button for blank input;
4. loading, empty, unauthorized, network, and server-error states; and
5. keyboard-visible focus, responsive stacking on mobile, and an `aria-live` status for send results.

### JavaScript request flow

The page will use the existing `apiRequest` helper so cookies and error parsing remain consistent. The module will:

- load `GET /api/conversations` on page start;
- load `GET /api/conversations/{id}/messages` when a conversation is selected;
- submit `POST /api/conversations/{id}/messages` from the composer;
- update the local message list only after a successful `201` response; and
- reload the inbox after sending so preview and unread state are not stale.

The UI will never display a successful message before the API confirms persistence. That makes the refresh test meaningful.

## 5. Backend and database implementation plan

### Tables

```text
direct_message_conversations(id, participant_a_id, participant_b_id, created_at, updated_at)
conversation_reads(conversation_id, user_id, last_read_at)
direct_messages(id, conversation_id, sender_id, body, sent_at)
```

This follows the Open Coding Society Flask DM pattern: one canonical conversation represents one pair of participants, and each message belongs to that conversation. Before creating a conversation, the backend orders the two user IDs so `(A, B)` and `(B, A)` cannot create duplicate threads. XRCare adapts that pattern by allowing a member to start a thread only with an approved care-team recipient and checking that both participants are still allowed to communicate.

The small `conversation_reads` table keeps unread state separate for each participant without changing the core two-user conversation/message design.

### API contract

| Method | Route | Purpose | Permission |
| --- | --- | --- | --- |
| `GET` | `/api/conversations` | List my conversations with preview/unread count | Signed-in member |
| `POST` | `/api/conversations` | Find or start a canonical pair conversation | Signed-in member |
| `GET` | `/api/conversations/<id>/messages` | Read ordered messages and mark thread read | Conversation member |
| `POST` | `/api/conversations/<id>/messages` | Create a message | Conversation member |
| `PUT` | `/api/conversations/<id>/read` | Explicitly update read time | Conversation member |

Every route returns JSON. Missing/invalid JSON is `400`, missing login is `401`, a non-member is `403` or an intentionally indistinguishable `404`, and a missing conversation is `404`. A message that exceeds the configured maximum is rejected before the database write.

### Server-side authorization rule

```text
current_user = session user
conversation = find conversation by id
if current_user is not a conversation member:
    reject the request
otherwise:
    perform the requested read or write
```

This rule must run on every read and write route, not only when the inbox is first loaded.

## 6. The CPT program requirements in the DM feature

The attached AP scoring guide requires the demonstrated program to show **input, program functionality, and output**. It also requires a student-developed procedure, a call to that procedure, a list, meaningful use of the list, selection, and iteration. The DM design deliberately includes each item.

| Requirement | DM evidence in the running program |
| --- | --- |
| Input | Login, recipient selection, search/filter choice, message text, and Send action |
| Student-developed procedure | `visible_messages(messages, viewer_id, search_text, unread_only)` |
| Call to procedure | Inbox code calls it after loading the conversation’s message list |
| List/collection | `messages`, the list returned from the API/database |
| Use of the list | The procedure filters messages to the current viewer and selected view |
| Selection | Membership and unread/search conditions determine which messages are included |
| Iteration | A `for` loop examines every message in the list |
| Output | Inbox previews, filtered messages, unread count, sent-message confirmation, and errors |

### The student-developed procedure

This is the planned code segment for the personalized project reference. It is intentionally small enough to explain and nontrivial enough to affect the DM output:

```python
def visible_messages(messages, viewer_id, search_text="", unread_only=False):
    """Return the messages this viewer should see in the selected view."""
    visible = []
    search = search_text.strip().lower()

    for message in messages:
        belongs_to_viewer = (
            message["sender_id"] == viewer_id
            or message["recipient_id"] == viewer_id
        )
        if belongs_to_viewer and (not unread_only or message["read_at"] is None):
            if not search or search in message["body"].lower():
                visible.append(message)

    return visible


messages_to_show = visible_messages(
    messages, viewer_id=42, search_text="training", unread_only=True
)
```

The database/API implementation will preserve the same list-processing idea even if the production query also filters for security and performance. The procedure is not a decorative example: its returned list controls the messages displayed in the thread.

## 7. Written Response 1: output and program functionality

The video will show a signed-in member selecting a conversation, typing a message, pressing Send, and receiving a new message in the thread. The output is visible in two places:

1. the new message appears in the ordered conversation thread with sender and timestamp; and
2. the inbox preview and unread state update after the API confirms the database write.

This output demonstrates functionality because it is produced by the normal program execution: user input travels through the frontend request, authenticated backend route, database insert, JSON response, and DOM update. I will not use screenshots as a substitute for the running program.

## 8. Written Response 2a: algorithm development and selection

The first meaningful selection in `visible_messages` is:

```python
if belongs_to_viewer and (not unread_only or message["read_at"] is None):
```

The Boolean expression evaluates to `true` when the message belongs to the viewer and it satisfies the selected unread filter. For example, with `viewer_id = 42`, `message["sender_id"] = 7`, `message["recipient_id"] = 42`, `unread_only = True`, and `message["read_at"] = None`, the expression is true: the message is addressed to user 42 and has not been read. The message is appended and appears in the filtered thread.

The procedure also includes a second selection for the optional search term. Both selections affect the output; neither is a trivial “always true” check.

## 9. Written Response 2b: errors and testing

One plausible modification is changing the membership test from `or` to `and`:

```python
belongs_to_viewer = (
    message["sender_id"] == viewer_id
    and message["recipient_id"] == viewer_id
)
```

That creates a logic error. Normal DMs have one sender and a different recipient, so no ordinary sent or received message can satisfy both comparisons. The inbox would appear empty even though the database contains messages. This is a logic error because the program still runs, but its behavior is incorrect. A regression test with one sent message and one received message catches it.

Other tests will cover an unauthorized conversation ID, a blank body, a body over the limit, a duplicate conversation, a refresh after sending, and a read/unread transition.

## 10. Written Response 2c: data and procedural abstraction

`messages` is a list of message dictionaries returned by the API. It is meaningful because the purpose of the DM program is to display and filter a collection of conversation messages; a one-element list would not demonstrate a real inbox.

If several new message rows are added to the database, the `for message in messages` loop processes them without changing the procedure. The API supplies a longer list, and the same selection logic determines which elements appear. This is procedural abstraction: the caller supplies the message list and viewing choices, while `visible_messages` hides the repeated filtering steps behind a reusable procedure.

## 11. Video plan

The recording will be short and reproducible:

1. Log in as a test member.
2. Open Messages and show the empty/loading state transitioning to the inbox.
3. Select a seeded care-team conversation.
4. Search/filter for an unread message so selection and iteration affect visible output.
5. Type and send a new message.
6. Show the `201` response in DevTools and the new thread output.
7. Refresh and show that the message remains because it is stored in SQLite.
8. Open the recipient/admin view and show the same message is available only to a conversation member.
9. Trigger one invalid input case and explain the controlled error.

The video will visibly include input, functionality, and output. The written responses will refer to the exact procedure and code segment shown in the personalized project reference.

## 12. Testing, privacy, and deployment

### Test matrix

| Test | Expected result |
| --- | --- |
| Logged-out inbox request | `401`; no private data returned |
| Member opens own conversation | `200`; ordered messages and unread state |
| Non-member requests conversation ID | `403`/`404`; no message leak |
| Blank or oversized message | `400`; no database row created |
| Valid send | `201`; sender, body, timestamp persisted |
| Refresh after send | Same message loads from API/database |
| Read transition | Unread count decreases only for that member |
| Two messages in either direction | Procedure iterates and displays both correctly |
| Logic-error regression | Sent and received messages remain visible |
| Production browser | Mobile and desktop layouts work over HTTPS |

### Security decisions

- Never trust a conversation ID supplied by the browser; check membership server-side.
- Do not expose password, token, or private messages in public article responses.
- Validate length and content before database/provider work.
- Use HttpOnly/Secure/SameSite cookie settings in production.
- Rate-limit message creation to prevent spam.
- Keep an audit-friendly timestamp and sender ID on every message.

### Deployment evidence

The frontend will be deployed through GitHub Pages and the Flask API through the existing HTTPS deployment. I will verify CORS credentials, production cookie attributes, database migration/backup steps, restart behavior, and the API timeout before marking the DM feature complete.

## 13. CPT roadmap

```mermaid
flowchart LR
    A["Current foundation<br/>auth + SQLite + API"] --> B["DM data model<br/>conversations + members + messages"]
    B --> C["Permission-checked<br/>Flask routes"]
    C --> D["Inbox/thread UI<br/>composer + states"]
    D --> E["Tests + DevTools trace"]
    E --> F["HTTPS deployment<br/>video + written responses"]
```

| Phase | Deliverable | Evidence |
| --- | --- | --- |
| 1. Model | Tables, migration, seed conversation | Schema and database check |
| 2. API | List/create/read/send routes with permissions | Request/response traces and tests |
| 3. UI | Inbox, thread, composer, unread/error states | Browser demo and screenshots |
| 4. CPT algorithm | Procedure, call, list, selection, iteration | Personalized project reference |
| 5. Reliability | Invalid input, rate limit, privacy, timeout checks | Automated regression output |
| 6. Review | Live deployment, video, written responses, reflection | Final portfolio evidence |

## 14. Acceptance criteria

The DM feature is ready for review only when:

- a member can send and retrieve a message after refresh;
- the API rejects anonymous and non-member access;
- the inbox and thread show useful loading, empty, error, and success states;
- the procedure call visibly uses a nontrivial list, selection, and iteration;
- the video shows input, functionality, and output;
- Written Response 1 identifies a real output and explains its purpose;
- Written Response 2a names the exact Boolean expression, true values, and reasoning;
- Written Response 2b describes a real modification that causes an incorrect behavior;
- Written Response 2c explains the list and why adding elements does or does not require code changes;
- tests cover persistence, permissions, validation, unread state, and the logic-error case; and
- the deployed demo works over HTTPS at mobile and desktop sizes.

## 15. Individual review checklist

- [ ] Show the problem, feature boundary, and why contact messages are not DMs.
- [ ] Show the architecture, sequence, and data-model diagrams.
- [ ] Demo login → inbox → filter → send → refresh → persisted message.
- [ ] Show the API request and matching backend route/model.
- [ ] Point to the exact procedure, call, list, selection, and iteration.
- [ ] Explain the true Boolean values for Written Response 2a.
- [ ] Explain the `or` → `and` logic error for Written Response 2b.
- [ ] Explain adding message rows for Written Response 2c.
- [ ] Show unauthorized, invalid, and rate-limit behavior.
- [ ] Attach production screenshots, test output, deployment notes, and video link.

