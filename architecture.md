# Cubbes Architecture

**Status:** Draft logical architecture  
**Frontend/UI/UX owner:** Project requester  
**Backend/auth/data/security owner:** Project partner  
**Backend platform:** Supabase

## 1. Architecture Goals

- Improve the existing Cubbes experience without replacing product capabilities by assumption.
- Add an optional accessibility support layer to the same frontend and workflows.
- Keep authentication, authorization, and data protection enforceable on the backend.
- Let frontend and backend work in parallel against a small, versioned contract.
- Keep speech features progressive: unsupported browser capabilities must not block core use.

This is a logical design, not a prescribed framework. The repo currently has no application source code, so the exact frontend framework, hosting, and existing Cubbes integration points remain to be confirmed.

## 2. System Context

```mermaid
flowchart LR
    Student[Student]
    subgraph Client[Frontend: existing Cubbes application]
        Shell[App shell and navigation]
        Core[Existing Cubbes workflows]
        A11y[Accessibility support layer]
        Prefs[Accessible preferences]
        Speech[Browser speech capabilities]
        Shell --> Core
        Shell --> A11y
        A11y --> Prefs
        A11y --> Speech
        A11y -. assists .-> Core
    end
    subgraph Supabase[Supabase project]
        Auth[Supabase Auth]
        DB[(Postgres with RLS)]
        Storage[Private Storage buckets, only if needed]
        Edge[Edge Functions for privileged operations, only if needed]
    end
    Student --> Client
    Client -->|session-aware requests| Auth
    Client -->|user-scoped queries| DB
    Client -->|authorized file access| Storage
    Client -->|validated requests| Edge
    Edge --> DB
    Edge --> Storage
```

The accessibility layer lives in the frontend and supports the existing Cubbes UI; it is not a second application or a bypass around product workflows. Supabase is the system of record for authenticated user data. Browser speech APIs are optional client capabilities, not a trusted backend or authorization mechanism.

## 3. Frontend Structure

Organize these responsibilities within the existing application conventions:

- **App shell:** routing, navigation, shared layout, authentication state presentation, and global error/loading boundaries.
- **Cubbes feature modules:** existing student workflows, kept as the product's primary experience. Inventory these before restructuring.
- **Shared UI layer:** reusable form controls, buttons, dialogs, status messages, and responsive layout components. Components expose semantic names, roles, and states.
- **Accessibility support layer:** preference controls, reading controls, keyboard/focus behavior, and assistive announcements. It augments feature modules instead of owning business data.
- **Speech adapter:** isolates browser TTS/STT APIs behind capability checks and a consistent interface. Avoid binding screen components directly to browser-specific APIs.
- **Supabase client/data adapters:** typed, session-aware queries and mutations. Keep API calls separate from visual components where the current framework allows.

### Speech behavior

- TTS begins only after a deliberate user action. Controls expose playing/paused/stopped state and a reliable stop action.
- STT is not required for initial accessibility support. If added, limit it to validated input tasks, request microphone permission at use time, display listening state, and retain an ordinary input alternative.
- Feature-detect browser support and handle unavailable voices, denied permissions, interruption, and errors without breaking the underlying task.
- Do not persist audio by default. If a browser/vendor service processes speech remotely, explain this before use and review data handling before release.

## 4. Backend and Data Boundaries

### Supabase services

- **Auth:** identity, sign-in/sign-out, and session lifecycle. Keep profile/application attributes in application tables linked to `auth.users`; do not recreate credential storage.
- **Postgres:** existing Cubbes domain data plus only the tables needed for agreed features. Enable RLS on every table reachable through the client API.
- **Storage:** use only if an in-scope workflow requires files. Default buckets to private; authorize reads/writes with policies and issue short-lived signed URLs only when needed.
- **Edge Functions:** use for operations requiring trusted secrets, external service calls, or privileged validation. Validate the authenticated user and input on every call. Do not use a function merely to proxy safe user-scoped database requests.

### Authorization rules

- The frontend may hide or disable controls for usability, but this is not access control.
- RLS policies must enforce ownership and membership rules for every user-scoped query and mutation.
- Use the Supabase anon/publishable key in the client only with correct RLS policies. Never expose the service-role key in frontend code, browser storage, or client-delivered configuration.
- Restrict profile updates to safe user-editable fields; users must not be able to grant themselves roles or change ownership fields.
- Define least-privilege roles and any staff/admin operation explicitly before building it.
- Test both allowed access and denied cross-user access for each protected data path.

## 5. Data Model Direction

Do not create a full schema until the existing Cubbes workflows and data sources are audited. Likely foundations, subject to confirmation:

- `profiles`: application profile fields keyed to the Supabase Auth user ID.
- `accessibility_preferences`: user-controlled preferences such as enabled assistance and chosen reading defaults. Keep fields minimal; do not infer or store diagnoses.
- Existing Cubbes domain tables for the workflows retained in scope.
- Course membership/role relationships only if the confirmed product workflows require them.
- File metadata and Storage policies only if file handling is explicitly included.

Use migrations for schema changes. Include ownership keys, foreign keys, useful indexes, and RLS policies in the same reviewed change. Avoid storing data derivable from Auth or browser settings without a clear product need.

## 6. Request and Data Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Cubbes frontend
    participant Auth as Supabase Auth
    participant DB as Postgres + RLS
    User->>UI: Open a prioritized workflow
    UI->>Auth: Restore/refresh session
    Auth-->>UI: User session or signed-out state
    UI->>DB: Query with user session
    DB->>DB: Apply RLS to the authenticated user
    DB-->>UI: Authorized data or denial
    UI-->>User: Render state and accessible feedback
    User->>UI: Request optional TTS
    UI->>UI: Check speech capability and read selected content
```

A privileged operation, if introduced, follows a separate path: frontend sends a validated request to an Edge Function; the function verifies identity and authorization, validates input, performs the allowed operation, and returns a minimal result. Secrets remain in function configuration, never in the browser.

## 7. Frontend/Backend Contract

Agree on this contract before dependent work begins:

- Feature name and user journey supported.
- Auth requirement and behavior for signed-out, expired-session, and unauthorized states.
- Request/response shape, required fields, validation limits, and stable error codes.
- Data ownership and expected RLS behavior.
- Loading, empty, success, and recoverable error behavior in the UI.
- Whether data is private, shared, or public; default to private.
- Migration/version and rollout expectations.

Frontend ownership includes presentation, accessibility, input validation for usability, and session-aware calls. Backend ownership includes authoritative validation, persistence, authorization, secrets, and operational configuration. Both owners review contracts and test end-to-end flows.

## 8. Environments and Configuration

- Maintain separate development and production Supabase projects; add staging if the release workflow warrants it.
- Keep project URLs and publishable keys in environment configuration. A publishable key is not a substitute for RLS.
- Keep service-role keys, external AI credentials, and other secrets in server-side secret storage only.
- Never use production student data in local development unless explicitly approved and protected.
- Apply schema changes through versioned migrations and verify policies before deployment.

## 9. Security, Privacy, and Accessibility Checks

- Enable RLS on all client-accessible tables and verify Storage policies where applicable.
- Add authorization tests for unauthenticated access, own-record access, and cross-user denial.
- Review Auth redirect URLs, session handling, password/account recovery, and rate limits appropriate to the chosen sign-in methods.
- Minimize collection and retention of analytics and accessibility preference data.
- Ask permission at the point of microphone use; document any third-party speech processing and retention before enabling STT.
- Test semantic structure, keyboard navigation, screen-reader announcements, focus handling, text zoom/reflow, contrast, and responsive layouts on the prioritized journeys.
- Treat automated accessibility and dependency checks as useful signals, not proof of accessibility or security.

## 10. Delivery Sequence

1. Frontend owner inventories Cubbes UI and records prioritized workflows and client-side bottlenecks.
2. Backend owner inventories existing data/auth integration and proposes only the schema and policies required by those workflows.
3. Both agree on success measures, target devices/browsers, data contract, and security tests.
4. Ship optimization work in small workflow-level changes and compare against Phase 0 baselines.
5. Add accessibility foundations and opt-in support progressively; test each supported journey with assistive technology.
6. Release only after RLS/Storage policy checks and frontend accessibility checks pass for the changed scope.

## 11. Decisions Still Needed

- Which existing Cubbes codebase and workflows are in scope, and which may the team modify?
- What frontend framework, hosting environment, and current Supabase setup already exist?
- Which users and devices/browsers are the initial test targets?
- Which optional speech feature is first: TTS only, or a separately scoped STT use case?
- Are any document-upload, AI, offline, sharing, or analytics capabilities explicitly part of this initiative?
- What sign-in methods and account recovery requirements apply?
