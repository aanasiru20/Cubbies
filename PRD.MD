# Cubbes Product Requirements Document

**Status:** Draft for team alignment  
**Product:** Cubbes student platform optimization and accessibility initiative  
**Owners:** Frontend/UI/UX: project requester; backend/auth/data/security: project partner  
**Backend platform:** Supabase

## 1. Product Direction

Improve the existing Cubbes student experience first, then add an optional assistive layer for students who are blind or have low vision. The accessibility work should extend the same product and core workflows, not create a separate reading app.

This direction supersedes the earlier standalone accessible-reading-platform proposal for this initiative. Uploading arbitrary documents, OCR, public resource sharing, AI tutoring, offline sync, and other features described in earlier drafts are not automatically in scope; the team must explicitly prioritize them before implementation.

The supplied research describes Cubbes as a mobile-first Nigerian student platform for organizing academic life and course materials. Treat details about the current implementation and user pain points as hypotheses until verified against the existing product and students.

## 2. Problem and Opportunity

Students need to complete Cubbes' existing academic tasks quickly and reliably, especially on mobile devices. Before adding capabilities, the team needs to identify and remove friction in the current experience. Students who are blind or have low vision also need to access those same workflows without relying solely on visual presentation. Optional text-to-speech (TTS) and speech input can help, but they supplement rather than replace semantic UI, screen-reader support, keyboard access, and usable visual controls.

## 3. Goals

1. Improve the speed, clarity, reliability, and mobile usability of the current highest-value Cubbes workflows.
2. Add an opt-in accessibility layer that works across prioritized Cubbes screens and content.
3. Keep user data private and enforce authorization in Supabase, not only in the frontend.
4. Establish measurable baselines and validate priorities with students before expanding scope.

### Non-goals for the initial delivery

- Rebuilding all of Cubbes or adding a new standalone reading product.
- Replacing the product's existing capabilities before an audit identifies a concrete need.
- Assuming AI tutoring, OCR, document uploads, resource marketplace/sharing, payments, chat, or offline operation are required for this initiative.
- Treating TTS/STT as a substitute for accessible markup and established assistive technologies.
- Storing raw voice recordings by default.

## 4. Users

- **Primary:** Existing university students using Cubbes on mobile and desktop to complete its current academic workflows.
- **Accessibility users:** Students who are blind or have low vision, including people who use screen readers, magnification, larger text, keyboard navigation, or audio output.
- **Secondary:** Students who prefer listening or speech input for situational reasons. Accessibility preferences should not require a diagnosis.

Validate these needs and the first workflows to support through a short review of the current product and student interviews.

## 5. Phased Scope

### Phase 0: Audit and baseline

- Inventory the current Cubbes screens, supported workflows, technical stack, and known performance bottlenecks.
- Identify the three most-used or most-important student workflows with product evidence or interviews.
- Measure mobile performance and task completion on representative devices and network conditions.
- Audit core screens for keyboard access, semantic structure, screen-reader labels, text scaling, and contrast. Record the issues; do not allow optimization work to introduce known accessibility regressions.

**Exit condition:** The team agrees on the three workflows, the baseline measurements, and a prioritized implementation backlog.

### Phase 1: Optimize the existing Cubbes experience

Prioritize the agreed workflows rather than broad feature additions. Likely work includes simplifying navigation and task paths, reducing avoidable loading and layout shifts, improving feedback for loading/empty/error states, and making mobile layouts more resilient. The exact work is determined by the audit.

**Acceptance criteria:**

- The selected workflows have documented before/after task steps and can be completed on supported mobile and desktop layouts.
- No critical flow has a dead end; loading, empty, success, and recoverable error states are defined for changed screens.
- Performance is measured before and after on the same representative test profile. The team records the result and resolves regressions it introduces.
- Where field data is available, target Core Web Vitals at the 75th percentile: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1. If there is no field dataset, use repeatable lab measurements and report them as lab results, not field performance.
- Existing authentication, permissions, and data ownership behavior are not weakened.

### Phase 2: Accessibility support layer

Deliver in increments, beginning with high-priority flows identified in Phase 0.

- Provide accessible, semantic UI and visible keyboard focus; all core actions are keyboard-operable.
- Support screen readers through correct headings, landmarks, names, roles, states, status announcements, and logical focus management.
- Support text resizing/reflow and sufficient contrast without clipping or hiding essential controls.
- Offer user-controlled reading assistance: TTS for selected supported text, with play/pause, stop, and clear current-reading feedback. Define speed/voice controls only where the chosen implementation supports them consistently.
- Consider speech-to-text (STT) for specific text-entry tasks only after validating browser/device coverage and privacy behavior. Permission is explicit; a text-input alternative is always available.
- Make assistance optional, discoverable, and usable without disclosing disability status. Persist preferences only with clear user control.
- Provide graceful fallback when speech APIs or voices are unavailable; core workflows must remain usable without them.

**Acceptance criteria:**

- The same prioritized workflows can be completed with keyboard-only input and with at least one supported screen reader/browser combination.
- TTS controls expose their state to assistive technology, do not unexpectedly begin speaking, and can be paused/stopped reliably.
- STT, if included, requests microphone permission at the point of use, communicates listening state, and falls back to ordinary text entry. No raw audio is retained by Cubbes unless a separately reviewed feature requires it and the user explicitly consents.
- Accessibility settings are user-controlled and do not require a diagnosis.
- Manual testing includes a screen reader, keyboard-only navigation, text zoom/reflow, and at least one mobile viewport. Automated checks supplement but do not replace these tests.

## 6. Functional Requirements

### Core experience optimization

- Preserve the behavior of existing Cubbes workflows unless a change is approved and documented.
- Keep navigation and action labels consistent across the prioritized workflows.
- Give users clear feedback for asynchronous actions and recoverable failures.
- Avoid loading large, nonessential code or media before it is needed where the current stack permits.

### Accessibility preferences and controls

- Users can enable or disable available assistance independently.
- TTS is invoked by a clear user action and operates only on supported, user-visible content.
- Speech features indicate their status and provide a clear stop/cancel action.
- Assistive controls are themselves keyboard and screen-reader accessible.

### Accounts and data

- Authentication and user-owned data use Supabase Auth and Postgres Row Level Security (RLS).
- The frontend never contains a Supabase service-role key or other privileged secret.
- Private data stays private by default. Any future sharing feature requires explicit product requirements, consent, and server-enforced authorization.

## 7. Success Measures

Establish baselines in Phase 0 before setting growth targets.

- Completion rate and median completion time for the three prioritized workflows.
- Mobile performance results, reported with measurement method and test conditions.
- Task completion rate for keyboard-only and screen-reader-assisted testing.
- Number and severity of accessibility defects found in the prioritized flows, and their resolution status.
- Adoption and successful completion of optional TTS/STT-supported tasks, measured only with privacy-respecting, consented analytics.
- Authentication/authorization incidents: zero known cross-user access to protected data.

## 8. Roles and Collaboration

**Frontend/UI/UX owner**

- Audit and map the existing screens and prioritized user journeys.
- Own interaction design, responsive layouts, component behavior, accessible semantics, and accessibility controls.
- Integrate Supabase client calls through agreed interfaces; never implement authorization as frontend-only logic.
- Add frontend tests and coordinate keyboard/screen-reader usability checks.

**Backend/auth/data/security owner**

- Own Supabase project configuration, schema/migrations, Auth setup, RLS policies, Storage policies if needed, and server-side/Edge Function logic.
- Define data ownership, validation, and error contracts with the frontend owner.
- Keep privileged credentials server-side, review policies with negative access tests, and document environment setup.

**Shared decisions**

- Agree on the three prioritized workflows, supported browsers/devices, privacy/analytics policy, release criteria, and any feature that expands beyond this PRD.
- Review the data contract before either side builds dependent features.

## 9. Risks and Open Decisions

- **Current product scope is not yet verified:** inspect the existing Cubbes implementation and confirm which workflows are in the team's control.
- **Speech API coverage and privacy vary:** test actual target browsers and disclose any browser/vendor speech processing before enabling STT.
- **Unknown stack and deployment:** architecture in `architecture.md` is logical and can be mapped to the current framework once confirmed.
- **Two-person capacity:** keep the first release focused on audited workflows; do not combine this work with unrelated feature development.
- **Validation:** confirm student priorities and test with people who use relevant assistive technology.
- **Release sequencing:** agree whether Phase 2 begins only after Phase 1 acceptance or can proceed on shared foundations in parallel. Do not delay basic semantic accessibility fixes discovered during Phase 1.

## 10. Definition of Done

A prioritized change is done when its acceptance criteria pass, the frontend and backend contracts match, authorization behavior has been tested where data is involved, responsive and accessibility checks are recorded, and any known limitation is documented. Release notes must distinguish tested field performance from lab measurements and must describe unsupported speech/browser combinations.
