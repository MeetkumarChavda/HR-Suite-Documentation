# Post-Launch Journey Design Document

**Version:** 2.2
**Date:** March 2026
**Parent Document:** 01-Product-Requirements-Document.md
**Depends On:** 02-User-Management-Design.md, 03-Cycle-Management-Design.md
**Related:** 05-Dashboard-Analytics-Design.md, 06-Auth-RBAC-Design.md
**Changelog:** v2.2 — Added HR Review Phase (Section 7.3), updated state reference to include HR_REVIEW, updated publishing flow to require HR review, updated admin journey, added rating adjustment audit events
**Status:** Ready for Engineering Review

---

## 1. Module Overview

### 1.1 Purpose

This document defines the **complete user journey after a review cycle is launched** — from the moment employees receive their first notification through form filling, score calculation, admin monitoring, admin overrides, and result publication. It specifies what each role experiences, what actions are available at each cycle state, and the rules governing every interaction.

Dashboard layouts, analytics views, PDF reports, and comparison tools are covered separately in **05-Dashboard-Analytics-Design.md**.

### 1.2 Key Design Decisions

| Decision                            | Detail                                                                                                                                                                           | Rationale                                                                                                                                          |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Labels only for IC/TM/HOD           | Numeric rating values (1, 2, 3, 4) and calculated scores are NEVER shown to IC, TM, or HOD users. Only text labels (Outstanding Impact, Significant Impact, etc.) are displayed. | Reduces bias, comparison anxiety, and micro-analysis of small score differences. Numbers are internal calculation logic only.                      |
| CXO/Admin sees numeric + label      | CXO and HR Admin see both numeric scores and text labels, with ability to toggle between views.                                                                                  | Admin needs numeric precision for analysis, reporting, and decision-making.                                                                        |
| No trace of completed reviews       | After a reviewer submits a feedback form, it disappears entirely from their view. No "completed" list, no read-only access to submitted forms.                                   | Protects anonymity, prevents post-submission anxiety about responses given, and reduces social pressure.                                           |
| Colleague feedback = all non-self   | The term "colleague feedback" encompasses ALL reviewer types (Reporting Manager, Peer, Subordinate, Cross-functional, CXO, custom types) — everything except self-feedback.     | Avoids confusion where "peer review" could mean specifically the "Peer" reviewer type vs. all feedback. Consistent with PRD terminology.           |
| Score-to-Label mapping configurable | Rating Scale Master defines default score-to-label ranges. Per-cycle override allows HR to adjust ranges during cycle creation.                                                  | Different cycles or organizational contexts may need different sensitivity thresholds. HR retains flexibility while maintaining sensible defaults. |
| Admin reopen in both active states  | Admin can reopen submitted forms during FORM_ACTIVE and FORM_CLOSED, not just FORM_CLOSED.                                                                                       | Allows correction of errors, reconsideration, or re-evaluation while forms are still being collected , not only after the window closes.          |
| No hardcoded reopen limits          | No predefined maximum attempts or maximum deadline days for form reopens. Admin exercises judgment each time.                                                                    | Avoids artificial constraints. Full audit trail provides accountability without arbitrary limits.                                                  |
| Submitted forms immutable           | Once submitted, actual response data cannot be edited by anyone — including Admin. Admin "reopen" discards the old submission and creates a fresh form for the reviewer.        | Ensures integrity of feedback data. Any changes are clearly documented as new submissions, not silent edits.                                       |
| Two-dimensional scoring              | Scores calculated in two dimensions: vertical (per-reviewer averages → final score) and horizontal (per-competency and per-question averages across all reviewers).             | Vertical gives the overall picture. Horizontal enables competency-level and question-level drill-down for targeted development insights.           |
| Email notifications only (Phase 1)  | All post-launch notifications delivered via email. MS Teams webhook integration deferred to Phase 2.                                                                             | Reduces Phase 1 complexity. Teams integration captured in roadmap.                                                                                 |

### 1.3 Dependencies

| Module                                  | Dependency             | Detail                                                                                   |
| --------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------- |
| Cycle Management                       | Cycle configuration    | Cycle state machine, reviewer mappings, question templates, timelines, visibility config |
| User Management                         | Employee data          | Active employees, role groups, reporting hierarchy                                       |
| Question Template Master (doc 03 §3.1) | Question sets          | Questions displayed on forms come from cycle-assigned templates                          |
| Rating Scale Master (doc 03 §3.4)      | Rating options         | Labels and colors displayed on forms, score-to-label mapping                             |
| Competency Master (doc 03 §3.3)        | Competency definitions | Questions grouped by competency on forms, scores roll up per competency                  |
| Dashboard & Analytics (doc 05)          | Data display           | Calculated scores and visibility rules feed into dashboard views                         |

### 1.4 Cycle State Reference

This document covers the user experience in these cycle states (defined in doc 03, Section 5):

```
LAUNCHED → FORM_ACTIVE → FORM_CLOSED → HR_REVIEW → PUBLISHED
```

| State       | What's Happening                                                        | Covered In             |
| ----------- | ----------------------------------------------------------------------- | ---------------------- |
| DRAFT       | Cycle being configured via wizard. Not visible to employees.            | Doc 03 only            |
| LAUNCHED    | Cycle configured and launched. Employees notified. Forms not yet open.  | This document          |
| FORM_ACTIVE | Forms are live. Reviewers fill surveys. Self-feedback open.             | This document          |
| FORM_CLOSED | Form filling ended. Scores calculated. Admin overrides possible.        | This document          |
| HR_REVIEW   | Admin reviews all ratings, makes justified adjustments before publish.  | This document (§7.3)   |
| PUBLISHED   | Results visible to employees per visibility configuration.              | This document + Doc 05 |

---

## 2. Scope

### 2.1 In Scope

- Post-launch journey for all 4 roles (IC, TM, HOD, CXO/Admin)
- Form-filling experience (self-feedback + colleague feedback)
- Form validation, draft save, submission, and privacy rules
- Score calculation trigger, formula, and score-to-label mapping configuration
- Admin monitoring and progress tracking (FORM_ACTIVE + FORM_CLOSED)
- Admin override workflows (Fill on Behalf, Reopen Form)
- Publishing flow (pre-publish checklist, publish action, post-publish)
- Data visibility rules per role per cycle state
- Email notification touchpoints for all post-launch events
- Business rules, edge cases, and audit trail

### 2.2 Out of Scope

| Item                                                                      | Reason            |
| ------------------------------------------------------------------------- | ----------------- |
| Cycle creation wizard (Steps 1–6)                                        | Covered in doc 03 |
| Master module CRUD (Question Templates, Mapping Templates, Rating Scales) | Covered in doc 03 |
| User management CRUD                                                      | Covered in doc 02 |
| Role-wise dashboard layouts and analytics                                 | Covered in doc 05 |
| PDF report content specification                                          | Covered in doc 05 |
| CSV data export                                                           | Covered in doc 05 |
| Historical trend views and comparison analytics                           | Covered in doc 05 |
| MS Teams notification integration                                         | Phase 2 roadmap   |
| AI-powered analytics and sentiment analysis                               | Phase 2 roadmap   |

---

## 3. Form-Filling Experience (FORM_ACTIVE State)

### 3.1 Pending Work Overview

**Purpose:** When a user logs in during FORM_ACTIVE, the system shows what needs their attention.

#### 3.1.1 What the User Sees

| Item                             | Detail                                                                                                                  |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Self-Feedback status             | Not Started / In Progress / Submitted                                                                                   |
| Pending colleague feedback count | Number of assigned reviews not yet submitted                                                                            |
| Deadline                         | Form filling end date with countdown (e.g., "7 days remaining")                                                         |
| List of pending reviews          | Each row: Reviewee name, your relationship type (e.g., "Peer", "Reporting Manager"), status (Not Started / In Progress) |
| Progress counter                 | "X of Y completed" — numeric counter only                                                                              |

#### 3.1.2 Privacy Rules (Critical)

| Rule ID | Rule                     | Detail                                                                                                                                  |
| ------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| PV-01   | No completed review list | Submitted reviews are NOT shown in any "completed" section. They disappear from the pending list immediately upon submission.           |
| PV-02   | Counter only, no names   | Progress shown as counter: "3 of 8 completed". No details about WHICH reviews were completed or for whom.                               |
| PV-03   | Post-completion state    | When all assigned work is submitted: "You have completed all assigned reviews. Thank you!" — with zero details about who was reviewed. |
| PV-04   | After FORM_CLOSED        | No trace of review activity. User sees: "Form filling has ended. Results will be published soon." Zero reference to who was reviewed.   |
| PV-05   | After PUBLISHED          | No record of who the user reviewed. User sees only their own results (as reviewee). No history of outbound reviews.                     |
| PV-06   | System-wide enforcement  | These privacy rules apply to ALL roles (IC, TM, HOD). Even TM/HOD cannot see who they personally reviewed after submission.             |

#### 3.1.3 Pending List Ordering

- Sorted by reviewee name alphabetically
- Only NOT STARTED and IN PROGRESS items visible
- Submitted items vanish from the list immediately
- Self-feedback appears at the top of the list (if pending)

---

### 3.2 Self-Feedback Form

**Purpose:** Every employee mapped in the cycle fills one self-assessment form reflecting on their own performance. Self-feedback scores are NOT counted in the final 360 score — they serve as reference only for self-vs-360 comparison.

#### 3.2.1 Entry Points

| Entry Point           | Detail                                           |
| --------------------- | ------------------------------------------------ |
| Dashboard action card | "Complete Self-Feedback" with status badge       |
| Pending work list     | Self-feedback row — click to open form          |
| Email notification    | Direct link from cycle-started or reminder email |

#### 3.2.2 Form Layout

**Header Section:**

| Element         | Content                              |
| --------------- | ------------------------------------ |
| Cycle name      | e.g., "Q1 2026 360 Feedback"         |
| Your role group | e.g., "Individual Contributor"       |
| Deadline        | Form filling end date with countdown |
| Status          | Not Started / In Progress            |

**Confidentiality Notice (displayed before form):**

> "This is your self-assessment. Your responses will be used as a reference for comparison with your 360 feedback results. Self-assessment scores are not included in your final 360 score."

**Question Section:**

- Questions loaded from the **Question Template** assigned to the employee's group in this cycle
- Questions organized by **competency** — grouped under competency section headers
- Within each competency, questions appear in the configured display order
- All questions for the employee's role group are displayed (e.g., IC employees see the IC question set)

**Per-Question Display:**

| Element          | Detail                                                                                                                                                                                                                                 |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Question number  | Sequential (1, 2, 3...) across the entire form                                                                                                                                                                                         |
| Competency label | Displayed as a section header when competency changes                                                                                                                                                                                  |
| Question text    | Full question text                                                                                                                                                                                                                     |
| Rating selector  | Selectable options from Rating Scale Master.**Displays ONLY text labels** (e.g., "Not Enough Impact", "Moderate Impact", "Significant Impact", "Outstanding Impact"). Each option shows the label text and its associated color. |
| Comment field    | Optional text area below the rating selector. Shown only if comments are enabled for this question in the Question Template (doc 03 §3.1, §4.5.3). Label: "Comment (Optional)". Character limit: engineering decision.                 |

> **Critical Rule:** The numeric value associated with each rating label (1, 2, 3, 4) is NEVER displayed to IC/TM/HOD users anywhere in the form. The rating selector shows text labels and colors only. Numeric values are internal backend logic used exclusively for score calculation.

**Rating Selector Behavior:**

| Aspect         | Detail                                                                                  |
| -------------- | --------------------------------------------------------------------------------------- |
| Display format | Radio buttons or clickable cards — one selection per question                          |
| Visual         | Each option shows: label text + color indicator (from Rating Scale Master)              |
| No numbers     | No numeric values (1, 2, 3, 4) shown alongside or within the options                    |
| Scale source   | Options loaded from the Rating Scale selected for this cycle (from Rating Scale Master) |
| Selection      | Single-select — exactly one option per question                                        |

**Comment Behavior:**

Comments are per-question, controlled by the Question Template configuration (doc 03 §3.1, §4.5.3). Admin can enable/disable comments globally for all questions in the template, and override per individual question. When enabled, a text area appears below the rating selector for that question.

> **Design Principle:** Per-question comments produce more actionable feedback than a single form-level comment. A reviewer saying "Struggles with cross-functional stakeholder communication" attached to a specific communication question is more useful than a generic comment at the bottom of a 15-question form.

#### 3.2.3 Form Behavior

| Behavior                | Rule                                                                                                                                                              |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All questions mandatory | Every question must have a rating selected before submission is allowed                                                                                           |
| Comments are optional   | Per-question comment fields are optional — form can be submitted without any comments                                                                            |
| Save as Draft           | User can save partial progress at any time. Ratings and comments are persisted. Status changes to "In Progress".                                                  |
| Resume from Draft       | When reopening a saved draft, all previously saved ratings and comment are pre-filled                                                                             |
| Submit                  | Final submission. Confirmation dialog: "Once submitted, you cannot edit your self-feedback. Are you sure?"                                                        |
| Post-submit             | Form becomes completely inaccessible to the user. Status = Submitted. Timestamp recorded. Form disappears from pending work list.                                 |
| Immutable after submit  | Submitted self-feedback cannot be viewed, read, or edited by the submitter. Period.                                                                               |
| Admin reopen exception  | Only Admin can reopen a submitted self-feedback form (see Section 7.2). On reopen, the reviewer gets a fresh empty form — previous responses are NOT pre-filled. |
| Auto-save (optional)    | Engineering decision: optional auto-save draft every 60 seconds if changes are detected                                                                           |

#### 3.2.4 Deadline Behavior

| Scenario                                            | What Happens                                                                                                               |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| User submits before deadline                        | Normal flow. Form locked as Submitted. Disappears from pending list. Counter increments.                                   |
| User saves draft but doesn't submit before deadline | Draft data preserved but form marked as "Not Submitted (Missed Deadline)". Self-feedback is NOT counted in any comparison. |
| User never opens the form                           | Marked as "Not Started (Missed Deadline)". No self-feedback data exists.                                                   |
| FORM_ACTIVE → FORM_CLOSED transition               | All non-submitted forms (draft or not started) are frozen. No further access or edits possible.                            |

---

### 3.3 Colleague Feedback Form

**Purpose:** A reviewer fills this form to provide anonymous feedback about another employee (reviewee). This form is used for ALL non-self reviewer types.

> **Terminology Clarification:** "Colleague feedback" encompasses ALL reviewer types except self-feedback — including Reporting Manager, Peer, Subordinate, Cross-functional Peer, CXO, and any custom reviewer types defined in the cycle. It is NOT limited to the "Peer" reviewer type specifically.

#### 3.3.1 Entry Points

| Entry Point           | Detail                                             |
| --------------------- | -------------------------------------------------- |
| Dashboard action card | "You have X pending reviews" — click to see list  |
| Pending work list     | Click on specific reviewee row to open that form   |
| Email notification    | Direct link from survey-assigned or reminder email |

#### 3.3.2 Form Layout

**Header Section:**

| Element              | Content                                                                          |
| -------------------- | -------------------------------------------------------------------------------- |
| Cycle name           | e.g., "Q1 2026 360 Feedback"                                                     |
| Reviewee name        | The person being reviewed                                                        |
| Reviewee designation | Job title                                                                        |
| Reviewee department  | Department name                                                                  |
| Your relationship    | e.g., "Peer", "Reporting Manager", "Subordinate", "Cross-functional Peer", "CXO" |
| Deadline             | Form filling end date with countdown                                             |
| Status               | Not Started / In Progress                                                        |

> **What is NOT shown to the reviewer:** Reviewee's scores from other reviewers, other reviewers' identities, other reviewers' responses, how many other reviewers are assigned, reviewee's self-assessment — absolutely nothing about other feedback is visible.

**Confidentiality Notice (displayed before form):**

> "Your feedback is confidential and anonymous. Your identity will not be revealed to the person being reviewed. Please provide honest and constructive feedback."

**Question Section:**

- Questions loaded from the **Question Template** assigned to the **reviewee's** group (not the reviewer's group)
- The reviewer answers questions **about the reviewee** based on the reviewee's role group question set
- Questions organized by competency, same layout as self-feedback
- Rating selector: **Text labels only, no numeric values** — identical to self-feedback

**Per-Question Display:**

| Element          | Detail                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Question number  | Sequential (1, 2, 3...)                                                                             |
| Competency label | Section header when competency changes                                                              |
| Question text    | Full text, phrased for third-person evaluation (e.g., "Communicates ideas clearly and effectively") |
| Rating selector  | Same label-only rating selector as self-feedback. No numeric values visible.                        |
| Comment field    | Same per-question comment behavior as self-feedback (doc 03 §3.1, §4.5.3). Optional text area below rating, shown if enabled for that question in the template. |

**Comment Behavior:**

Same as self-feedback — per-question comments, controlled by Question Template configuration. When enabled, the comment label contextualizes the reviewee: "Comment about [Reviewee Name]'s performance on this area (Optional)".

#### 3.3.3 Form Behavior

| Behavior                | Rule                                                                                                                             |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| All questions mandatory | Every question must be rated before submission                                                                                   |
| Comments are optional   | Per-question comment fields are optional — form can be submitted without any comments                                           |
| Save as Draft           | Partial save allowed at any time. Status → In Progress.                                                                         |
| Resume from Draft       | Previously saved data pre-filled on reopen                                                                                       |
| Submit                  | Final. Confirmation: "Your feedback is anonymous and cannot be changed after submission. Are you sure?"                          |
| Post-submit             | Form becomes completely inaccessible to the reviewer. Status = Submitted. Timestamp recorded. Form disappears from pending list. |
| Immutable after submit  | Submitted colleague feedback cannot be viewed, read, or edited by the submitter.                                                 |
| One form per pair       | A reviewer fills exactly one form per assigned reviewee per cycle                                                                |
| Admin reopen exception  | Only Admin can reopen (see Section 7.2). Fresh empty form — not pre-filled with previous responses.                             |

**Confidentiality Reminder (displayed after submission):**

> "Thank you for your feedback. Your responses are confidential and anonymous. Please do not discuss your specific ratings with the person reviewed or other colleagues."

#### 3.3.4 Reviewer with Multiple Assigned Forms

A single user may be assigned to review multiple people. For example, a Team Manager may need to fill: 1 self-feedback + 5 IC reviews + 2 peer reviews = 8 forms total.

**Navigation Between Forms:**

| Aspect       | Detail                                                                 |
| ------------ | ---------------------------------------------------------------------- |
| Listing      | All pending forms listed in pending work section                       |
| Independence | Each form is independent — submitting one doesn't affect others       |
| Progress     | Counter: "3 of 8 completed" — number only, no names of completed ones |
| Page model   | Each form opens on its own page (no multi-form wizard)                 |
| Return       | After submit or save, user returns to pending work list                |

#### 3.3.5 Deadline Behavior

Same rules as self-feedback (Section 3.2.4). Non-submitted forms at FORM_CLOSED transition are marked appropriately:

| Pre-transition Status     | Post-transition Status |
| ------------------------- | ---------------------- |
| Not Started (PENDING)     | Missed                 |
| In Progress (Draft saved) | Not Submitted          |
| Submitted                 | Submitted (unchanged)  |

---

### 3.4 Form-Filling Validation Rules

| Rule ID | Rule                               | Detail                                                                                                          |
| ------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| FF-01   | Rating required for all questions  | Cannot submit with any unrated question. UI highlights unrated questions on submit attempt.                     |
| FF-02   | Rating via labels only             | UI rating selector shows text labels and colors. No numeric values (1, 2, 3, 4) displayed anywhere on the form. |
| FF-03   | Rating options from master         | Rating options loaded from the Rating Scale assigned to this cycle (via Rating Scale Master).                   |
| FF-04   | Single selection per question      | Exactly one rating option per question.                                                                         |
| FF-05   | Duplicate submission blocked       | Attempting to submit an already-submitted form returns an error.                                                |
| FF-06   | Form access gated by state         | Forms accessible only during FORM_ACTIVE state (and for admin-reopened forms during FORM_CLOSED).               |
| FF-07   | Assignment-based access            | A user can only access forms they are explicitly assigned to. Cannot view or fill unassigned forms.             |
| FF-08   | Cycle participation required       | Only employees mapped in the cycle can fill self-feedback. Only assigned reviewers can fill colleague feedback. |
| FF-09   | Confidentiality notice mandatory   | System displays confidentiality notice before the reviewer starts filling any form.                             |
| FF-10   | Confidentiality reminder on submit | System displays confidentiality reminder after every form submission.                                           |

### 3.5 Form-Filling Progress Visibility

**Purpose:** Different roles see different levels of completion information during FORM_ACTIVE.

| Role      | What They See                                                                                      | Configurable?                                                                 |
| --------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| IC        | Own pending work only (self-feedback status + pending colleague feedback list with counter)        | No — always visible                                                          |
| TM        | Own pending work + team members' completion status (per direct report: submitted / pending counts) | Yes — configurable at cycle level via visibility settings (Step 5 of wizard) |
| HOD       | Own pending work + department-wide completion status (per-team breakdown of submitted / pending)   | Yes — configurable at cycle level via visibility settings                    |
| CXO/Admin | Full org-wide progress: per-employee, per-department, per-group completion rates                   | Always visible — not configurable                                            |

> **Critical:** The "completion status" visible to TM/HOD is limited to **whether a form is submitted or not** — a simple count. They NEVER see actual ratings, comments, labels, or any form content during FORM_ACTIVE, regardless of visibility configuration. Status data only.

---

## 4. Score Calculation & Results Generation

### 4.1 Calculation Trigger

| Aspect     | Rule                                                                                                              |
| ---------- | ----------------------------------------------------------------------------------------------------------------- |
| Trigger    | Automatic when cycle transitions from FORM_ACTIVE → FORM_CLOSED                                                  |
| Scope      | All employees mapped in the cycle                                                                                 |
| Input      | All submitted colleague feedback forms. Self-feedback is EXCLUDED from the final score calculation.               |
| Output     | Per-employee: final score (internal numeric), final label, competency-wise scores, reviewer-category-wise scores  |
| Re-trigger | Scores are automatically recalculated whenever a Fill-on-Behalf submission or a reopened-form resubmission occurs |

### 4.2 Scoring Dimensions & Formulas

Score calculation produces results in **two dimensions** — vertical (per-reviewer) and horizontal (per-competency, per-question). Together they form a complete scoring matrix for each employee.

#### 4.2.1 Scoring Matrix Overview

```
For a single employee (N reviewers, M questions, K competencies):

                       │ Q1  │ Q2  │ ... │ Q5  │ Q6  │ ... │ Q15 │ Reviewer
                       │(C1) │(C1) │     │(C1) │(C2) │     │(C3) │ Average
───────────────────────┼─────┼─────┼─────┼─────┼─────┼─────┼─────┼──────────
Reviewer 1 (RM)        │  4  │  3  │ ... │  4  │  3  │ ... │  3  │  3.20  ← VERTICAL
Reviewer 2 (Peer)      │  4  │  4  │ ... │  4  │  3  │ ... │  4  │  3.67  ← VERTICAL
Reviewer 3 (Peer)      │  3  │  3  │ ... │  3  │  2  │ ... │  3  │  2.87  ← VERTICAL
Reviewer 4 (Cross-fn)  │  4  │  4  │ ... │  3  │  3  │ ... │  4  │  3.40  ← VERTICAL
───────────────────────┼─────┼─────┼─────┼─────┼─────┼─────┼─────┼──────────
Question Average        │3.75 │3.50 │     │3.50 │2.75 │     │3.50 │  ← HORIZONTAL (per-question)
                        └─────────────────────┘
Competency Average      │     C1 = 3.65      │  C2 = 2.80  │C3=3.40│ ← HORIZONTAL (per-competency)
────────────────────────────────────────────────────────────────────────
Final Score = Average of Reviewer Averages = 3.285
```

- **Vertical scoring** answers: "What is each reviewer's overall average rating for this employee?"
- **Horizontal scoring (competency)** answers: "Across ALL reviewers, what is the average rating for this specific competency?"
- **Horizontal scoring (question)** answers: "Across ALL reviewers, what is the average rating for this specific question?"

#### 4.2.2 Vertical Scoring — Final Score (Per-Reviewer Average)

```
Final Score = Sum of all reviewer average ratings / Total number of reviewers who submitted

Where:
- Each reviewer's average = Sum of their ratings across all questions / Number of questions
- All reviewer types have equal weight (1.0x) — each individual reviewer contributes equally
  regardless of type. Example: 1 RM + 3 Peers = RM is 25%, each Peer is 25%.
  Rationale: Equal per-reviewer weight ensures every individual feedback has the same
  influence. Weighted scoring by reviewer type (e.g., RM × 1.5) is deferred to future phase.
  Current approach is simple, transparent, and avoids debates about type-level weighting.
- Self-feedback is EXCLUDED
- Only SUBMITTED forms are counted (Missed / Draft / Not Submitted forms are excluded)
```

#### 4.2.3 Horizontal Scoring — Per-Competency Average

```
For Employee X, Competency C:

  Competency Average = Sum of (each reviewer's average rating on questions mapped to C)
                       / Number of reviewers who answered at least one question in C

Where:
  - Each reviewer's competency average = Sum of their ratings on questions
    mapped to C / Number of questions mapped to C that they answered
  - Self-feedback is EXCLUDED
  - Only SUBMITTED forms are counted
  - If a reviewer answered 0 questions for Competency C, that reviewer is
    excluded from C's average
```

**Use case:** Identifying competency-level strengths and gaps. An employee may have an overall "Significant Impact" label but their Communication competency could be "Outstanding Impact" while Leadership is "Moderate Impact." This horizontal view surfaces these patterns.

#### 4.2.4 Horizontal Scoring — Per-Question Average

```
For Employee X, Question Q:

  Question Average = Sum of all reviewers' ratings on Q / Number of reviewers who answered Q

Where:
  - Self-feedback is EXCLUDED
  - Only SUBMITTED forms are counted
  - If a reviewer did not answer Q (optional/not-applicable), they are excluded from Q's average
```

**Use case:** Deep-dive analysis within a competency. Admin can drill from competency level to individual questions to pinpoint exact areas. For example, within the "Communication" competency, Q3 ("Communicates effectively in cross-functional settings") might score significantly lower than Q1 ("Communicates clearly within the team"), revealing a specific development area.

#### 4.2.5 Drill-Down Path

The scoring dimensions support a top-down drill-down from overall result to individual data points:

```
Final Score (overall label / numeric for Admin)
  └── Per-Competency Averages (horizontal — competency level)
        └── Per-Question Averages (horizontal — question level)
              └── Per-Reviewer Ratings per Question (Admin only — individual reviewer detail)
```

| Role       | Maximum Drill-Down Depth                                                                                          |
| ---------- | ----------------------------------------------------------------------------------------------------------------- |
| IC         | Final Label → Competency Labels → Question Labels (if configured in cycle visibility)                           |
| TM         | Same as IC for own results. For team members: Final Label → Competency Labels → Question Labels (if configured) |
| HOD        | Same as TM scope but extended to all department employees                                                         |
| CXO/Admin  | Final Score → Competency Scores → Question Scores → Per-Reviewer Ratings per Question (full numeric at every level) |

> **Key Rule:** At every drill-down level, IC/TM/HOD see labels only. CXO/Admin sees numeric + label. The drill-down depth for non-admin roles is configurable per cycle in the visibility settings (doc 03, Step 5).

#### 4.2.6 Self-Assessment Score Calculation

Self-assessment scores are calculated separately using the same formula structure as 360 scores, but using only the employee's self-feedback form responses. Self-assessment scores are used exclusively for the "Self vs 360 Comparison" views — they are NEVER included in the final 360 score.

```
Self-Assessment Overall = Average of all self-ratings across all questions

Self-Assessment Per-Competency:
  For Competency C: Average of self-ratings on questions mapped to C

Self-Assessment Per-Question:
  For Question Q: The single self-rating on Q (no averaging needed — only one self-form)
```

These self-assessment scores are mapped to labels using the same Score-to-Label mapping as the 360 scores (§4.3). This ensures the "Self vs 360 Comparison" views compare labels derived from the same scale.

> **Key Rule:** If the employee did not submit self-feedback, all self-assessment data points are NULL. The "Self vs 360 Comparison" section shows: "Self-assessment not submitted. Comparison not available."

#### 4.2.7 Worked Example

```
Employee: Darshi Parikh (IC group)
Template: 15 questions mapped to 3 competencies
  - Communication (5 questions: Q1–Q5)
  - Leadership (5 questions: Q6–Q10)
  - Technical Excellence (5 questions: Q11–Q15)

Submitted reviewers (self-feedback EXCLUDED from calculation):

──────────────────────────────────────────────────────────────────────────────
SCORING MATRIX
──────────────────────────────────────────────────────────────────────────────
                        │ Communication │ Leadership  │ Technical     │ Reviewer
Reviewer                │ (Q1-Q5 avg)   │ (Q6-Q10 avg)│ (Q11-Q15 avg) │ Average
────────────────────────┼───────────────┼─────────────┼───────────────┼──────────
Kshama Patel (RM)       │     3.60      │    2.80     │     3.20      │   3.20
Meetkumar Chavda (Peer) │     4.00      │    3.20     │     3.80      │   3.67
Ravi Mehta (Peer)       │     3.20      │    2.40     │     3.00      │   2.87
Priya Shah (Cross-fn)   │     3.80      │    2.80     │     3.60      │   3.40
────────────────────────┼───────────────┼─────────────┼───────────────┼──────────
Competency Average      │     3.65      │    2.80     │     3.40      │   3.285
(horizontal)            │               │             │               │  (final)
──────────────────────────────────────────────────────────────────────────────

VERTICAL SCORING (Final Score):
  Final Score = (3.20 + 3.67 + 2.87 + 3.40) / 4 = 3.285
  Score-to-Label: 3.285 → "Significant Impact" (range 2.50–3.49)

HORIZONTAL SCORING (Per-Competency):
  Communication      = (3.60 + 4.00 + 3.20 + 3.80) / 4 = 3.65 → "Outstanding Impact"
  Leadership         = (2.80 + 3.20 + 2.40 + 2.80) / 4 = 2.80 → "Significant Impact"
  Technical Excellence = (3.20 + 3.80 + 3.00 + 3.60) / 4 = 3.40 → "Significant Impact"

PER-QUESTION DRILL-DOWN (example — Communication questions):
  Q1 "Communicates clearly within the team"         = (4+4+3+4)/4 = 3.75 → Outstanding
  Q2 "Listens actively and acknowledges others"     = (3+4+3+4)/4 = 3.50 → Outstanding
  Q3 "Communicates in cross-functional settings"    = (3+4+3+3)/4 = 3.25 → Significant
  Q4 "Provides constructive feedback to colleagues" = (4+4+4+4)/4 = 4.00 → Outstanding
  Q5 "Communicates project status proactively"      = (4+4+3+4)/4 = 3.75 → Outstanding

  → Insight: Q3 (cross-functional communication) is the weakest question
    within Darshi's strongest competency. Targeted development area.

PER-QUESTION DRILL-DOWN (example — Leadership questions):
  Q6 "Takes ownership of team goals"                = (3+3+2+3)/4 = 2.75 → Significant
  Q7 "Motivates and supports team members"          = (3+4+3+3)/4 = 3.25 → Significant
  Q8 "Makes timely decisions under pressure"        = (2+3+2+2)/4 = 2.25 → Moderate
  Q9 "Delegates effectively"                        = (3+3+2+3)/4 = 2.75 → Significant
  Q10 "Leads by example"                            = (3+3+3+3)/4 = 3.00 → Significant

  → Insight: Q8 (decision-making under pressure) scores "Moderate Impact" —
    the only question across all competencies below "Significant".
    Most specific development recommendation.

REVIEWER-CATEGORY BREAKDOWN (vertical, by reviewer type):
  Manager (1 reviewer):   avg = 3.20 → "Significant Impact"
  Peers (2 reviewers):    avg = (3.67 + 2.87) / 2 = 3.27 → "Significant Impact"
  Cross-fn (1 reviewer):  avg = 3.40 → "Significant Impact"

──────────────────────────────────────────────────────────────────────────────
WHAT EACH ROLE SEES:
──────────────────────────────────────────────────────────────────────────────

Darshi (IC):
  Final: "Significant Impact"
  Competencies: Communication → Outstanding, Leadership → Significant,
                Technical → Significant
  Questions: (if configured) per-question labels within each competency
  Reviewer Categories: Manager → Significant, Peers → Significant,
                       Cross-fn → Significant
  → No numeric values anywhere

Admin:
  Final: 3.29 — "Significant Impact"
  Competencies: Communication → 3.65 Outstanding, Leadership → 2.80 Significant,
                Technical → 3.40 Significant
  Questions: all per-question numeric averages
  Per-Reviewer Detail: Kshama 3.20, Meetkumar 3.67, Ravi 2.87, Priya 3.40
  Per-Reviewer per-Question: full matrix visible
```

### 4.3 Score-to-Label Mapping (Configurable)

**Purpose:** Map calculated numeric scores to human-readable text labels. This mapping is configurable — not hardcoded.

#### 4.3.1 Configuration Levels

| Level                         | Detail                                                                                                                                                                                                            |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Rating Scale Master** | Defines the default score-to-label ranges as part of the rating scale definition. Every rating scale in the master includes: the rating options (labels + values + colors) AND the score-to-label mapping ranges. |
| **Per-Cycle Override**  | During cycle creation (Review Form step), HR Admin can override the default score-to-label ranges for that specific cycle. The override applies to that cycle only and does not affect the master.                |

#### 4.3.2 Default Mapping (from Rating Scale Master)

| Score Range  | Label              | Color           |
| ------------ | ------------------ | --------------- |
| 3.50 – 4.00 | Outstanding Impact | Green (#22C55E) |
| 2.50 – 3.49 | Significant Impact | Blue (#3B82F6)  |
| 1.50 – 2.49 | Moderate Impact    | Amber (#F59E0B) |
| 1.00 – 1.49 | Not Enough Impact  | Red (#EF4444)   |

#### 4.3.3 Configuration Rules

| Rule ID | Rule                  | Detail                                                                          |
| ------- | --------------------- | ------------------------------------------------------------------------------- |
| SL-01   | Contiguous ranges     | Score ranges must be contiguous with no gaps (e.g., cannot skip 2.50–2.99)     |
| SL-02   | Full coverage         | Ranges must cover the entire scale from minimum (1.00) to maximum rating value  |
| SL-03   | No overlaps           | No two ranges can overlap                                                       |
| SL-04   | One label per range   | Each range maps to exactly one label                                            |
| SL-05   | Master independence   | Per-cycle override does not affect the master defaults                          |
| SL-06   | Optional override     | If no per-cycle override is set, master defaults apply automatically            |
| SL-07   | Consistent with scale | The labels in the mapping must correspond to labels defined in the rating scale |

#### 4.3.4 Per-Cycle Override Flow

```
During cycle creation → Review Form step:
  1. System loads default score-to-label ranges from the selected Rating Scale
  2. Admin sees the current mapping and can toggle "Customize for this cycle"
  3. If customizing: Admin adjusts range boundaries (e.g., move Outstanding threshold to 3.75 instead of 3.50)
  4. System validates: contiguity, full coverage, no overlaps
  5. Saved as cycle-specific configuration
  6. This cycle uses the overridden mapping; other cycles unaffected
```

### 4.4 Calculated Data Points Per Employee

| Data Point                              | Description                                                      | Visible to IC/TM/HOD?                   | Visible to CXO/Admin?       |
| --------------------------------------- | ---------------------------------------------------------------- | --------------------------------------- | --------------------------- |
| Final Score (numeric)                   | Decimal value (e.g., 3.29)                                       | **NO** — internal only           | YES                         |
| Final Label                             | Text label (e.g., "Significant Impact") with color               | YES                                     | YES                         |
| Self-Assessment Label                   | Label for self-feedback average                                  | YES (for self-vs-360 comparison)        | YES                         |
| Self-Assessment Score (numeric)         | Decimal average of self-feedback ratings                         | **NO** — internal only           | YES                         |
| Competency-wise Labels                  | Per-competency text label                                        | YES (configurable per cycle)            | YES                         |
| Competency-wise Scores (numeric)        | Per-competency decimal average                                   | **NO** — internal only           | YES                         |
| Reviewer-Category-wise Labels           | Per-reviewer-type text label (e.g., "Peers: Outstanding Impact") | YES (configurable, anonymous)           | YES                         |
| Reviewer-Category-wise Scores (numeric) | Per-reviewer-type decimal average                                | **NO** — internal only           | YES                         |
| Total Reviewers Submitted               | Count of reviewers who submitted                                 | **NO**                            | YES                         |
| Per-Reviewer-Type Count                 | Count submitted per category                                     | **NO**                            | YES                         |
| Individual Reviewer Scores              | Each reviewer's individual average                               | **NO** (never, for any non-Admin) | YES                         |
| Per-Question Scores (numeric)           | Average rating per question across all reviewers                 | **NO** — internal only           | YES                         |
| Per-Question Labels                     | Per-question text label derived from per-question average        | Configurable per cycle                  | YES                         |
| Per-Reviewer Per-Question Ratings       | Each reviewer's individual rating on each question               | **NO** (never, for any non-Admin) | YES                         |
| Comments                                | Anonymized text comments from reviewers                          | YES (configurable, anonymized)          | YES (with full attribution) |

> **Critical Design Rule:** IC, TM, and HOD users NEVER see numeric scores — not for themselves, not for their team members, not for anyone. They interact exclusively with text labels and colors. Numeric values exist only in the backend and are accessible only to CXO/HR Admin.

> **Anonymity Trade-off (Reviewer Category Breakdown):** When a reviewer category has only 1 submitted reviewer (e.g., "Manager" is always 1 person — the employee's direct RM), the employee can infer who gave that rating. This is a known and accepted design trade-off. Manager feedback is inherently non-anonymous in most 360 systems. Hiding single-reviewer categories would remove valuable feedback context, especially RM feedback which is critical for development conversations. The system still protects the reviewer's identity by showing only the TYPE label (e.g., "Manager: Significant Impact") — never the reviewer's name.

### 4.5 Score Calculation Edge Cases

| #     | Scenario                                         | Behavior                                                                                                         |
| ----- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| 4.5.1 | Employee has 0 submitted reviews                 | No score calculated. Final label = "Insufficient Data". No label color assigned.                                 |
| 4.5.2 | Employee has only 1 submitted review             | Score calculated from single reviewer. Admin warning: "Based on 1 reviewer".                                     |
| 4.5.3 | Some reviewer categories have 0 submissions      | That category shows "N/A" in reviewer-category breakdown. Final score calculated from available data only.       |
| 4.5.4 | Self-feedback submitted but no colleague reviews | Self-assessment label available for reference. Final label = "Insufficient Data" (only colleague reviews count). |
| 4.5.5 | Competency has 0 questions answered              | That competency shows "N/A" in competency breakdown. Excluded from competency-level drill-down.                  |
| 4.5.6 | Score falls exactly on a range boundary          | Lower bound is inclusive. E.g., 2.50 maps to "Significant Impact" (range: 2.50–3.49).                           |
| 4.5.7 | Admin Fill-on-Behalf after score calculation     | Score recalculation triggered automatically. Updated scores replace previous — including all horizontal averages. |
| 4.5.8 | Reopened reviewer resubmits                      | Score recalculation triggered automatically. Previous submission's data discarded; new data used. All competency and question averages recalculated. |
| 4.5.9 | Competency has questions answered by some but not all reviewers | Competency average calculated from reviewers who answered at least one question in that competency. Other reviewers excluded from that competency's average. |
| 4.5.10 | Question answered by only 1 reviewer            | Question average = that single rating. Admin warning: "Based on 1 response." Label still derived normally. |
| 4.5.11 | Question not answered by any reviewer (optional question skipped by all) | Question shows "N/A" in per-question drill-down. Excluded from competency average calculation. |
| 4.5.12 | Different reviewers have different question sets (e.g., role-specific template variations) | Each question's average calculated only from reviewers who had that question in their form. Competency average includes only applicable questions per reviewer. |

---

## 5. Admin Monitoring Experience

**Purpose:** Admin monitors cycle progress, manages exceptions, and prepares for publication. This section is the single source for all post-launch admin monitoring.

**Available in:** FORM_ACTIVE and FORM_CLOSED states.

### 5.1 Admin Progress Dashboard

#### 5.1.1 Overall Progress Summary

| Data Point                         | Detail                                                                     |
| ---------------------------------- | -------------------------------------------------------------------------- |
| Cycle name and state               | Current cycle with state badge (FORM_ACTIVE / FORM_CLOSED)                 |
| Overall completion rate            | Percentage: total submitted forms / total assigned forms                   |
| Self-feedback completion rate      | Percentage: employees who submitted self-feedback / total mapped employees |
| Colleague feedback completion rate | Percentage: colleague feedback forms submitted / total assigned            |
| Days remaining                     | Countdown to form-filling deadline (FORM_ACTIVE only)                      |
| Total forms                        | Total number of forms assigned across all employees                        |
| Submitted forms                    | Number of forms submitted                                                  |
| Pending forms                      | Number of forms not yet submitted                                          |
| In-progress forms                  | Number of forms with saved drafts                                          |
| Missed forms                       | Number of forms not submitted before deadline (FORM_CLOSED only)           |

#### 5.1.2 Department Breakdown (Hierarchical)

| Column                        | Detail                                              |
| ----------------------------- | --------------------------------------------------- |
| Department name (tree, expandable) | Department hierarchy with expand/collapse. Top-level departments show first. Click expand to see sub-departments inline. Indented by level. |
| Total employees               | Employees in this department + all descendants included in the cycle |
| Self-feedback completion      | X of Y submitted (count + percentage, rolled up from descendants) |
| Colleague feedback completion | X of Y submitted (count + percentage, rolled up from descendants) |
| Overall completion %          | Combined percentage (includes all descendants)      |
| Status indicator              | On Track / At Risk / Behind (see calculation below) |

**Status Calculation:**

| Status   | Condition                                          |
| -------- | -------------------------------------------------- |
| On Track | Completion % ≥ (days elapsed / total days) × 100 |
| At Risk  | 10–25% below expected linear progress             |
| Behind   | More than 25% below expected progress              |

Admin can click into any department or sub-department to drill down. Breadcrumb navigation: Org → Engineering → Backend → employee-level detail.

#### 5.1.3 Employee-Level Detail

When Admin drills into a specific employee:

| Data Point                             | Detail                                                                                          |
| -------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Employee name, designation, department | Basic info                                                                                      |
| Self-feedback status                   | Not Started / In Progress / Submitted / Missed                                                  |
| Assigned reviewers list                | Each reviewer row: Name, Reviewer Type, Status (Not Started / In Progress / Submitted / Missed) |
| Total assigned reviewers               | Count                                                                                           |
| Completion rate for this employee      | X of Y reviewers submitted                                                                      |

> **During FORM_ACTIVE:** Admin sees completion status only — NOT actual ratings, comments, or labels. No form content visible.

> **During FORM_CLOSED:** Same status view, plus access to overrides (Fill on Behalf, Reopen). Calculated scores (numeric + label) become visible to Admin after score calculation completes.

#### 5.1.4 Group Breakdown

| Column                          | Detail                                         |
| ------------------------------- | ---------------------------------------------- |
| Group name                      | e.g., "IC", "TM", "HOD", or custom group names |
| Total employees                 | Count in this group                            |
| Self-feedback completion %      | Percentage submitted                           |
| Colleague feedback completion % | Combined percentage                            |
| Status indicator                | On Track / At Risk / Behind                    |

### 5.2 Admin Actions During FORM_ACTIVE

| Action                   | Detail                                                                                                                |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| View Progress            | All monitoring views described in 5.1                                                                                 |
| Send Broadcast Reminder  | Email reminder to all pending reviewers (filterable by department/group)                                              |
| Send Individual Reminder | Email reminder to a specific reviewer for a specific form. Throttled: max 1 per person per 24 hours.                  |
| Export Progress Report   | Download CSV of completion status: employee, reviewer, type, status, last activity timestamp                          |
| Reopen Submitted Form    | Reopen an already-submitted form for a reviewer to resubmit. Requires justification. Fully audited. (See Section 7.2) |

**What Admin CANNOT do during FORM_ACTIVE:**

| Restriction                                 | Reason                                                        |
| ------------------------------------------- | ------------------------------------------------------------- |
| Cannot view form content (ratings/comments) | Protects integrity of the feedback process while it's ongoing |
| Cannot fill forms on behalf of anyone       | Fill-on-Behalf is only for missed forms after FORM_CLOSED     |
| Cannot publish results                      | Scores not yet calculated                                     |

### 5.3 Admin Actions During FORM_CLOSED

| Action                 | Detail                                                                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| View Progress          | Same monitoring views, now with missed/not-submitted counts                                                           |
| View Calculated Scores | After score calculation completes: Admin sees all employee scores (numeric + label)                                   |
| Fill on Behalf         | Fill a form on behalf of a reviewer who missed the deadline. Requires justification. Fully audited. (See Section 7.1) |
| Reopen Form            | Reopen a specific form for a reviewer to resubmit. Requires justification. Fully audited. (See Section 7.2)           |
| Publish Results        | Transition cycle to PUBLISHED state. (See Section 8)                                                                  |
| Export Progress Report | Download CSV of completion and score data                                                                             |

### 5.4 Admin Notification Management

| Capability                  | Detail                                                                                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| View sent notifications     | List of all email notifications sent for this cycle, with status (Sent / Failed / Pending)                                                                                                        |
| Resend failed notifications | Retry sending for failed email notifications                                                                                                                                                      |
| Manual reminder broadcast   | Send ad-hoc reminder to all pending reviewers                                                                                                                                                     |
| Individual reminder         | Send reminder to specific person. Throttled: max 1 per person per 24 hours.                                                                                                                       |
| Scheduled reminders         | Automatic reminders at configured intervals (from Timelines step, default: 7, 3, 1 days before deadline). Admin can modify the schedule during FORM_ACTIVE — only future reminders are affected. |

---

## 6. Data Visibility Rules

**Purpose:** Defines what each role can see at each cycle state. All visibility is subject to the per-cycle visibility configuration set in Step 5 of the cycle wizard (doc 03, Section 4.7). The tables below show **default visibility** (PRD rules as defaults).

### 6.1 During FORM_ACTIVE (While Filling)

| Data Point                       | IC  | TM                         | HOD                        | CXO/Admin        |
| -------------------------------- | --- | -------------------------- | -------------------------- | ---------------- |
| Own pending forms                | Yes | Yes                        | Yes                        | N/A              |
| Own self-feedback form           | Yes | Yes                        | Yes                        | N/A              |
| Other people's form content      | No  | No                         | No                         | No (status only) |
| Own completion status            | Yes | Yes                        | Yes                        | Yes              |
| Team members' completion status  | No  | Configurable (default: No) | Configurable (default: No) | Yes              |
| Department completion status     | No  | No                         | Configurable (default: No) | Yes              |
| Org-wide completion status       | No  | No                         | No                         | Yes              |
| Reviewer identities              | No  | No                         | No                         | Yes              |
| Any ratings, comments, or labels | No  | No                         | No                         | No               |

### 6.2 During FORM_CLOSED (After Filling, Before Publish)

| Data Point                  | IC | TM                                                   | HOD                                        | CXO/Admin              |
| --------------------------- | -- | ---------------------------------------------------- | ------------------------------------------ | ---------------------- |
| Own score                   | No | No                                                   | No                                         | Yes (all employees)    |
| Team members' results       | No | Configurable (default: labels)                       | Configurable (default: labels)             | Yes (numeric + label)  |
| Department results          | No | No                                                   | Configurable (default: labels)             | Yes (numeric + label)  |
| Org-wide results            | No | No                                                   | No                                         | Yes (numeric + label)  |
| Reviewer identities         | No | No                                                   | No                                         | Yes                    |
| Individual review responses | No | Configurable for direct reports (default: Anonymous) | Configurable for dept (default: Anonymous) | Yes                    |
| Comments                    | No | Configurable (default: Anonymous)                    | Configurable (default: Anonymous)          | Yes (with attribution) |
| Competency breakdown        | No | Configurable (labels)                                | Configurable (labels)                      | Yes (numeric)          |
| Self-feedback content       | No | Configurable (default: Yes, for direct reports)      | Configurable                               | Yes                    |

### 6.3 During PUBLISHED (After Publishing)

| Data Point                   | IC (self)                           | TM (self)                           | TM (team)               | HOD (self)                          | HOD (dept)      | CXO/Admin           |
| ---------------------------- | ----------------------------------- | ----------------------------------- | ----------------------- | ----------------------------------- | --------------- | ------------------- |
| Final label                  | Yes (always)                        | Yes (always)                        | Yes                     | Yes (always)                        | Yes             | Yes                 |
| Final numeric score          | **No**                        | **No**                        | **No**            | **No**                        | **No**    | Yes (togglable)     |
| Competency labels            | Configurable (default: Yes)         | Configurable (default: Yes)         | Yes (labels)            | Configurable (default: Yes)         | Yes (labels)    | Yes (numeric)       |
| Competency numeric scores    | **No**                        | **No**                        | **No**            | **No**                        | **No**    | Yes                 |
| Reviewer-category labels     | Configurable (default: Yes)         | Configurable (default: Yes)         | Yes (labels, anonymous) | Configurable (default: Yes)         | Yes (labels)    | Yes (numeric)       |
| Reviewer-category numeric    | **No**                        | **No**                        | **No**            | **No**                        | **No**    | Yes                 |
| Individual reviewer identity | No (never)                          | No (never)                          | No (never)              | No (never)                          | No (never)      | Yes                 |
| Individual reviewer scores   | No                                  | No                                  | No                      | No                                  | No              | Yes                 |
| Comments                     | Configurable (default: Anonymous)   | Configurable (default: Anonymous)   | Yes (Anonymous)         | Configurable (default: Anonymous)   | Yes (Anonymous) | Yes (with identity) |
| Self vs 360 comparison       | Configurable (default: Yes, labels) | Configurable (default: Yes, labels) | Yes (labels)            | Configurable (default: Yes, labels) | Yes (labels)    | Yes (numeric)       |
| Self vs Department average   | Configurable (default: Yes, labels) | Configurable (default: Yes, labels) | Yes (labels)            | Configurable (default: Yes, labels) | Yes (labels)    | Yes (numeric)       |
| Historical trends            | Configurable (default: Yes, labels) | Configurable (default: Yes, labels) | Yes (labels)            | Configurable (default: Yes, labels) | Yes (labels)    | Yes (numeric)       |

### 6.4 Key Visibility Rules

| Rule ID | Rule                                           | Detail                                                                                                                                                                                           |
| ------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| VR-01   | No numeric for IC/TM/HOD                       | IC, TM, and HOD users never see numeric scores — not for themselves, not for team/department members, not anywhere. Only text labels and colors.                                                |
| VR-02   | CXO/Admin sees everything                      | CXO/HR Admin has full unrestricted access to all data including numeric scores, reviewer identities, individual responses, and comments with attribution. This is implicit and not configurable. |
| VR-03   | Employee always sees their label               | After publishing, an employee can always see at minimum their final text label. This cannot be disabled.                                                                                         |
| VR-04   | Reviewer identity never shown to non-Admin     | Even if anonymity is relaxed, individual reviewer names are NEVER shown to IC/TM/HOD. Maximum non-admin visibility is reviewer TYPE (e.g., "Peer", "Manager") without the name.                  |
| VR-05   | Configurable = per-cycle setting               | Every "Configurable" cell is determined by the visibility configuration set in Step 5 of the cycle wizard. Defaults are pre-populated from PRD rules.                                            |
| VR-06   | Server-side enforcement                        | Backend must enforce visibility rules. API responses must strip data the requester's role is not authorized to see. Frontend visibility alone is insufficient.                                   |
| VR-07   | Manager visibility flows upward                | If TM can see data for direct reports, HOD can see the same for the entire department (HOD visibility ⊇ TM visibility within their scope).                                                      |
| VR-08   | Manager's after-filling settings carry forward | For TM/HOD, the "after filling" visibility settings also apply "after publishing" — they don't lose access upon publish.                                                                        |
| VR-09   | CXO numeric is togglable                       | CXO/Admin can toggle between label-only view and numeric+label view in their dashboard.                                                                                                          |

---

## 7. Admin Override Workflows

**Purpose:** Privileged actions that allow Admin to manage exceptions. Available in FORM_ACTIVE (reopen only) and FORM_CLOSED (both overrides). All overrides require justification and are fully audited.

### 7.1 Fill Survey on Behalf of a Reviewer

**Purpose:** Admin completes a colleague feedback form on behalf of a reviewer who did not submit before the deadline.

**When Available:** FORM_CLOSED state only.

**Access:** Admin navigates to Cycle → Progress → Pending Submissions → selects a reviewer with status MISSED or NOT_SUBMITTED.

**Workflow:**

```
Step 1: Select Reviewer
    Admin selects a reviewer with status MISSED or NOT_SUBMITTED
    System shows: Reviewer name, reviewer type, employee being reviewed, question set

Step 2: Provide Justification
    ┌──────────────────────────────────────┐
    │ Fill Survey on Behalf                │
    │                                      │
    │ Reviewer: {name} ({type})            │
    │ Reviewing: {employee_name}           │
    │                                      │
    │ Reason: [Dropdown]                   │
    │   ├── Reviewer on extended leave     │
    │   ├── Reviewer unresponsive          │
    │   ├── Reviewer left organization     │
    │   ├── Technical issue                │
    │   └── Other                          │
    │                                      │
    │ Additional Notes: [Text area]        │
    │ (Required if "Other")                │
    │                                      │
    │ [Cancel] [Proceed to Survey]         │
    └──────────────────────────────────────┘

Step 3: Fill the Survey
    Admin sees the same form the reviewer would have seen:
    - Modified confidentiality notice: "You are filling this survey on behalf of {reviewer_name}"
    - All questions from the applicable question template
    - Rating selector with labels (Admin sees labels during filling, same as any reviewer)
    - Comment field (if enabled)
    Admin can save as draft and return later

Step 4: Submit Confirmation
    "Submit survey on behalf of {reviewer_name} for {employee_name}?
     Reason: {selected_reason}
     This action is permanently logged and cannot be undone."
    [Cancel] [Confirm & Submit]

Step 5: Processing
    - Survey responses saved as a new submission
    - Reviewer status updated to COMPLETED
    - Scores automatically recalculated for the subject employee
    - Audit log entry created with full details (admin ID, reason, all responses)
```

**Fill-on-Behalf Business Rules:**

| Rule ID | Rule                        | Detail                                                                                            |
| ------- | --------------------------- | ------------------------------------------------------------------------------------------------- |
| FB-01   | FORM_CLOSED only            | Available only after form filling period ends                                                     |
| FB-02   | Missed/Not Submitted only   | Can only fill for reviewers who did NOT submit. Cannot override an existing submission.           |
| FB-03   | Justification required      | Reason (from dropdown) + optional notes required                                                  |
| FB-04   | Admin cannot be the subject | Admin cannot fill on behalf for a survey where they are the employee being reviewed               |
| FB-05   | One submission per pair     | Once filled on behalf, cannot be re-done for the same reviewer-subject pair                       |
| FB-06   | Triggers recalculation      | Subject employee's scores are automatically recalculated                                          |
| FB-07   | Not visible to employee     | The fact that this was filled by Admin is recorded in audit but NOT disclosed in employee results |
| FB-08   | Draft support               | Admin can save progress and return later                                                          |
| FB-09   | Full audit trail            | Every detail logged: admin ID, reviewer ID, subject ID, reason, notes, all responses, timestamp   |

### 7.2 Reopen Form for a Reviewer

**Purpose:** Admin reopens the survey submission opportunity for a specific reviewer. The previous submission (if any) is discarded, and the reviewer gets a fresh empty form.

**When Available:** FORM_ACTIVE and FORM_CLOSED states.

> **Design Principle:** Reopening in FORM_ACTIVE allows corrections while the cycle is still live (e.g., reviewer submitted too hastily, or rated the wrong person by mistake). Reopening in FORM_CLOSED handles cases where reviewers missed the deadline or submitted with issues discovered later.

**No Hardcoded Limits:**

| Aspect                            | Rule                                                                                                                       |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Maximum reopens per reviewer      | No predefined limit. Admin exercises judgment each time.                                                                   |
| Maximum deadline for resubmission | No predefined limit. Admin sets an appropriate deadline for each reopen.                                                   |
| Accountability                    | Every reopen is individually audited with justification. The audit trail is the control mechanism — not arbitrary limits. |

**Individual Reopen Only:** Admin reopens the form for ONE specific reviewer at a time. Bulk reopen is not supported — ensuring deliberate, audited decisions per reviewer.

**Workflow:**

```
Step 1: Select Reviewer
    Admin navigates to:
      - FORM_ACTIVE: Progress Dashboard → Employee Detail → click on submitted reviewer → "Reopen Form"
      - FORM_CLOSED: Pending Submissions list → select reviewer → "Reopen Form"

Step 2: Configure Reopen
    ┌──────────────────────────────────────────┐
    │ Reopen Form                              │
    │                                          │
    │ Reviewer: {name} ({type})                │
    │ Reviewing: {employee_name}               │
    │ Current Status: {SUBMITTED/MISSED/etc.}  │
    │ Cycle State: {FORM_ACTIVE/FORM_CLOSED}   │
    │                                          │
    │ Reopen Deadline: [Date picker]           │
    │                                          │
    │ Reason: [Dropdown]                       │
    │   ├── Incorrect responses submitted      │
    │   ├── Reviewer requested correction      │
    │   ├── Reviewer was on leave              │
    │   ├── Technical issue prevented proper   │
    │   │   submission                         │
    │   ├── Insufficient review coverage       │
    │   └── Other                              │
    │                                          │
    │ Additional Notes: [Text area]            │
    │ (Required if "Other")                    │
    │                                          │
    │ Notify Reviewer: [Checkbox, default ON]  │
    │                                          │
    │ ⚠ Previous submission (if any) will be   │
    │   discarded. The reviewer will receive   │
    │   a fresh empty form.                    │
    │                                          │
    │ [Cancel] [Reopen]                        │
    └──────────────────────────────────────────┘

Step 3: Processing
    - If reviewer had a previous submission: responses are preserved in audit log, then discarded from scoring
    - Reviewer status changes to PENDING (fresh start)
    - Reviewer gets a fresh EMPTY form (previous responses are NOT pre-filled)
    - If notify ON: email sent with new deadline and explanation that form has been reopened
    - Audit log entry created with: admin ID, reviewer ID, subject employee, reason, notes,
      new deadline, reopen count for this reviewer, previous submission data (if any)

Step 4: Reviewer Fills Form
    - Reviewer accesses the fresh empty form
    - Same form-filling experience as original (Section 3.3)
    - Must complete within the reopen deadline
```

**What Happens After Reopen Deadline Passes:**

| Status at deadline                     | Result                                                                     |
| -------------------------------------- | -------------------------------------------------------------------------- |
| Reviewer submitted                     | Normal. New submission used for scoring. Scores recalculated.              |
| Reviewer saved draft but didn't submit | Draft preserved but form marked as "Not Submitted". Not counted in scores. |
| Reviewer never started                 | Form marked as "Missed". Not counted in scores.                            |

**Reopen Business Rules:**

| Rule ID | Rule                                     | Detail                                                                                                                                                         |
| ------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RO-01   | Available in FORM_ACTIVE and FORM_CLOSED | Admin can reopen in either state                                                                                                                               |
| RO-02   | No attempt limits                        | No predefined cap on how many times a reviewer's form can be reopened                                                                                          |
| RO-03   | No deadline limits                       | Admin sets appropriate deadline each time based on the situation                                                                                               |
| RO-04   | Fresh form on reopen                     | Reviewer always gets a blank form. Previous responses are NOT pre-filled. This ensures the new submission is a deliberate fresh evaluation, not a minor tweak. |
| RO-05   | Previous data preserved in audit         | Original submission data (if any) is saved in the audit trail before being discarded from scoring                                                              |
| RO-06   | Triggers score recalculation             | When the reopened reviewer submits, scores for the subject employee are automatically recalculated                                                             |
| RO-07   | Publish blocked during pending reopens   | Cannot publish results while any reopened reviewer has a pending submission whose deadline has not yet passed                                                  |
| RO-08   | Individual only                          | Admin reopens one reviewer at a time — no bulk reopen                                                                                                         |
| RO-09   | Justification required                   | Reason (from dropdown) + optional notes required for every reopen action                                                                                       |
| RO-10   | Full audit trail                         | Every reopen logged: admin ID, reviewer ID, subject, reason, notes, new deadline, reopen count, previous data                                                  |
| RO-11   | Cycle state unchanged                    | The cycle state does NOT change during reopens. FORM_ACTIVE stays FORM_ACTIVE. FORM_CLOSED stays FORM_CLOSED.                                                  |
| RO-12   | Notification optional                    | Admin can choose whether to notify the reviewer of the reopen                                                                                                  |

### 7.3 HR Review Phase (HR_REVIEW State)

**Purpose:** After FORM_CLOSED, the cycle enters HR_REVIEW state. This is a **mandatory step** before publishing. It allows HR Admin to review all ratings, identify anomalies, and make justified adjustments before results become visible to employees. Ensures fairness, removes bias, and documents all decisions transparently.

**When Active:** After FORM_CLOSED, when Admin clicks "Begin Review" or automatically after score calculation completes.

**Access:** Admin navigates to Cycle → HR Review Dashboard (S37). Requires `hr_review.view` permission to view, `hr_review.adjust` permission to make adjustments.

#### 7.3.1 HR Review Dashboard (S37)

```
┌──────────────────────────────────────────────────────────────────────┐
│ HR Review: Q1 2026 360 Feedback                     [Publish Results]│
│ Status: HR_REVIEW │ Adjustments: 3 │ Pending: 0                     │
├──────────────────────────────────────────────────────────────────────┤
│ SUMMARY CARDS                                                        │
│ ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────────┐     │
│ │ Total  │  │ Flagged│  │Adjusted│  │ Review │  │ Ready to   │     │
│ │ 312    │  │ 15     │  │ 3      │  │ Pending│  │ Publish    │     │
│ │ employ.│  │ items  │  │ adjust.│  │ 12     │  │ ✓ Yes      │     │
│ └────────┘  └────────┘  └────────┘  └────────┘  └────────────┘     │
├──────────────────────────────────────────────────────────────────────┤
│ [🔍 Search employee...]  Filters: [Department ▾] [Group ▾] [Flags ▾]│
│                                                                      │
│ Show: [All] [Flagged Only] [Adjusted] [Reviewed] [Not Reviewed]     │
├──────────────────────────────────────────────────────────────────────┤
│ Employee    │ Dept    │ Group│Score │ Reviewers │ Flags   │ Actions  │
│ John Doe    │ Engg    │ IC   │ 3.42 │ 12/12     │ —       │ [Review] │
│ Alice Smith │ Product │ IC   │ 1.20 │ 10/10     │ ⚠ Low   │ [Review] │
│ Bob Jones   │ Sales   │ TM   │ 3.98 │ 8/9       │ ⚠ Gap   │ [Review] │
│ Carol Lee   │ Engg    │ IC   │ 2.10 │ 12/12     │ ⚠ Outlr │ [Review] │
│ Dave Kim    │ HR      │ HOD  │ 3.55 │ 6/6       │ —       │ [Review] │
│ ...                                                                  │
├──────────────────────────────────────────────────────────────────────┤
│ Showing 1-25 of 312                                     [< 1 2 3 >] │
└──────────────────────────────────────────────────────────────────────┘
```

**Summary Cards:**

| Card | Description |
| --- | --- |
| Total Employees | Total employees in this cycle |
| Flagged Items | Employees with auto-detected anomalies (see §7.3.2) |
| Adjusted | Number of rating adjustments made by Admin so far |
| Review Pending | Flagged items not yet reviewed/acknowledged by Admin |
| Ready to Publish | Whether publish is possible (all blocking checks pass) |

**Auto-Flagging Rules (System-Detected Anomalies):**

| Flag | Condition | Icon |
| --- | --- | --- |
| Low Score | Employee's final score is in the bottom 10% of all employees in the cycle | ⚠ Low |
| High Score | Employee's final score is in the top 5% with all ratings at maximum | ⚠ High |
| Score Gap | Difference between highest and lowest reviewer average > 2.0 (on 4-point scale) | ⚠ Gap |
| Outlier Rating | One reviewer's average differs from other reviewers' average by > 1.5 | ⚠ Outlr |
| Low Coverage | Employee has fewer submitted reviewers than the configured minimum | ⚠ Coverage |

> **Flags are informational, not blocking.** Admin can acknowledge a flag without making adjustments. Flags help surface items worth reviewing — they do not mandate action.

#### 7.3.2 Per-Employee Review Detail

When Admin clicks [Review] on an employee:

```
┌──────────────────────────────────────────────────────────────────────┐
│ ← Back to Review List                                                │
│                                                                      │
│ Review: Alice Smith (Product, IC)                                    │
│ Original Score: 1.20 → Adjusted Score: 1.75                         │
│ Flags: ⚠ Low Score, ⚠ Outlier Rating                                │
├──────────────────────────────────────────────────────────────────────┤
│ REVIEWER BREAKDOWN                                                   │
│                                                                      │
│ Reviewer        │ Type     │ Avg Score │ Status   │ Actions           │
│ ─────────────────────────────────────────────────────────────────── │
│ Ravi Mehta      │ Peer     │ 1.00      │ Active   │ [Exclude] [Edit]  │
│ Priya Shah      │ Manager  │ 2.50      │ Active   │ [Exclude] [Edit]  │
│ Amit Patel      │ Cross-fn │ 1.10      │ Excluded │ [Undo]            │
│   └─ Reason: "Rating pattern inconsistent with other reviewers.     │
│       All questions rated 1 despite positive peer feedback."        │
│ Neha Gupta      │ Peer     │ 1.20      │ Active   │ [Exclude] [Edit]  │
│ Self            │ Self     │ 3.00      │ N/A      │ (not in 360)      │
│                                                                      │
│ Score Summary:                                                       │
│   Original: (1.00 + 2.50 + 1.10 + 1.20) / 4 = 1.20                │
│   Adjusted: (1.00 + 2.50 + 1.20) / 3 = 1.57 (Amit excluded)       │
├──────────────────────────────────────────────────────────────────────┤
│ COMPETENCY BREAKDOWN                                                 │
│ Communication: Original 1.45 → Adjusted 1.72                        │
│ Leadership:    Original 1.10 → Adjusted 1.35                        │
│ Technical:     Original 1.15 → Adjusted 1.40                        │
├──────────────────────────────────────────────────────────────────────┤
│ ADJUSTMENT HISTORY                                                   │
│ [Mar 3, 10:15] Admin excluded Amit Patel's rating                   │
│   Reason: "Rating pattern inconsistent..."                          │
│   Score changed: 1.20 → 1.57                                       │
│                                                                      │
│ Mark as: [Reviewed ✓] [Needs Follow-up]                             │
└──────────────────────────────────────────────────────────────────────┘
```

#### 7.3.3 Available Adjustment Actions

All actions require a documented reason (minimum 10 characters). Original ratings are NEVER modified — adjustments are stored as separate records.

| Action | What It Does | Use Case | Data Stored |
| --- | --- | --- | --- |
| **Exclude** | Remove a specific reviewer's ALL ratings for this reviewee from score calculation | Reviewer gave clearly biased, retaliatory, or malicious ratings | `rating_adjustments` record: type=EXCLUDE, reviewer_id, reviewee_id, reason, admin_id, timestamp |
| **Override** | Change a specific reviewer's rating on a specific question to a different value | Reviewer misunderstood a question; admin has evidence of correct intent | `rating_adjustments` record: type=OVERRIDE, reviewer_id, reviewee_id, question_id, original_value, new_value, reason, admin_id, timestamp |
| **Mark DNC** | "Do Not Consider" — semantically similar to exclude but with distinct meaning | Rating should not count due to insufficient reviewer exposure, conflict of interest, etc. | `rating_adjustments` record: type=DNC, reviewer_id, reviewee_id, reason, admin_id, timestamp |
| **Undo** | Revert a previous adjustment, restoring original data to scoring | Admin reconsidered the adjustment | Soft-delete the adjustment record (set reverted_at, reverted_by) |

#### 7.3.4 Rating Adjustments Data Model

```sql
CREATE TABLE rating_adjustments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id        UUID NOT NULL REFERENCES cycles(id),
    reviewee_id     UUID NOT NULL REFERENCES employees(id),
    reviewer_id     UUID NOT NULL REFERENCES employees(id),
    adjustment_type VARCHAR(20) NOT NULL,          -- EXCLUDE, OVERRIDE, DNC
    question_id     UUID REFERENCES questions(id), -- NULL for EXCLUDE/DNC (affects all questions)
    original_value  DECIMAL(3,2),                  -- for OVERRIDE: the original rating value
    new_value       DECIMAL(3,2),                  -- for OVERRIDE: the replacement value
    reason          TEXT NOT NULL,                  -- minimum 10 characters
    adjusted_by     UUID NOT NULL REFERENCES employees(id), -- admin who made the adjustment
    adjusted_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    reverted_at     TIMESTAMPTZ,                   -- NULL if active; set when undone
    reverted_by     UUID REFERENCES employees(id)  -- admin who reverted
);

CREATE INDEX idx_adjustments_cycle ON rating_adjustments(cycle_id);
CREATE INDEX idx_adjustments_reviewee ON rating_adjustments(reviewee_id);
CREATE INDEX idx_adjustments_reviewer ON rating_adjustments(reviewer_id);
```

#### 7.3.5 Score Recalculation with Adjustments

When adjustments are made, scores are recalculated in real-time:

```
Adjusted Final Score = Average of (non-excluded, non-DNC reviewer averages)
    where each reviewer's average uses override values where applicable

Step 1: Filter out EXCLUDED and DNC reviewers
Step 2: For remaining reviewers, apply OVERRIDE values (replace original rating with new_value on specific questions)
Step 3: Recalculate each reviewer's average with adjusted ratings
Step 4: Recalculate final score as average of adjusted reviewer averages
Step 5: Recalculate all horizontal scores (per-competency, per-question) with same adjustments
Step 6: Apply score-to-label mapping to all recalculated scores
```

**Recalculation is automatic and immediate.** Every adjustment action triggers a recalculation. Admin sees the adjusted score in real-time.

#### 7.3.6 HR Review Business Rules

| Rule ID | Rule | Detail |
| --- | --- | --- |
| HR-01 | Immutable originals | Original ratings are NEVER modified in the database. All adjustments are stored as separate records in `rating_adjustments` table. |
| HR-02 | Reason required | Every adjustment must include a text reason (minimum 10 characters). No silent changes. |
| HR-03 | Full audit trail | Who made the adjustment, when, what was changed, why. All actions logged permanently. |
| HR-04 | Real-time recalculation | Scores are recalculated immediately as adjustments are made. Admin sees adjusted scores in real-time. |
| HR-05 | Transparency to CXO | After publish, the FACT that HR review occurred (with adjustment count) is visible to CXO in the Admin/CXO dashboard. Individual adjustment details are visible only to HR Admin. |
| HR-06 | Undo is reversible | Admin can undo any adjustment, restoring the original data to scoring. Undo is itself audited. |
| HR-07 | No cascade | Excluding a reviewer for one reviewee does NOT affect their ratings for other reviewees. Each adjustment is per reviewer-reviewee pair. |
| HR-08 | Override limits | Override value must be within the rating scale range (1-4 for default scale). Cannot override to a value outside the scale. |
| HR-09 | Self-feedback exempt | Self-feedback ratings cannot be adjusted (they're not in the 360 score anyway). |
| HR-10 | Mandatory before publish | Admin must enter HR_REVIEW state before publishing. Cannot skip from FORM_CLOSED directly to PUBLISHED. |
| HR-11 | All flags reviewed | Admin must review (acknowledge or act on) all auto-flagged items before publishing. This is a soft gate — Admin can mark items as "Reviewed" without making adjustments. |
| HR-12 | Adjustment count visible | The number of adjustments made is shown in the publish confirmation dialog and in the post-publish CXO dashboard. |

#### 7.3.7 HR Review Edge Cases

| # | Scenario | Behavior |
| --- | --- | --- |
| 7.3.7.1 | Admin excludes all reviewers for an employee | Warning: "Excluding all reviewers will result in 'Insufficient Data' for this employee. Continue?" Score becomes NULL, label = "Insufficient Data". |
| 7.3.7.2 | Admin overrides a rating to the same value | Allowed but pointless. System accepts it (no validation against same-value overrides). |
| 7.3.7.3 | Admin excludes a reviewer, then undoes, then excludes again | Allowed. Each action creates a new record. Full history preserved in audit trail. |
| 7.3.7.4 | Two admins review the same employee simultaneously | Optimistic locking on adjustments. If Admin B makes an adjustment while Admin A is viewing, Admin A sees a refresh notification: "Scores updated by another admin. Click to refresh." |
| 7.3.7.5 | Admin tries to publish with unreviewed flags | Soft block: "12 flagged items have not been reviewed. Review all flagged items before publishing." Admin can mark items as reviewed without adjusting. |
| 7.3.7.6 | Fill-on-Behalf or Reopen happens during HR_REVIEW | Allowed. If a reopened reviewer resubmits, scores are recalculated incorporating both the new submission and existing adjustments. |
| 7.3.7.7 | Admin wants to see what the score WOULD be if they undo an exclusion | Preview: before undoing, show "If you restore this reviewer's ratings, the score would change from X to Y." |

---

## 8. Publishing Flow

### 8.1 Pre-Publish Checklist

**Purpose:** Before Admin publishes results, the system shows a summary of readiness.

| Check                           | Detail                                                                         | Blocking?                                 |
| ------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------- |
| HR Review completed             | Admin has reviewed all flagged items (acknowledged or adjusted)                 | Yes — must review all flags              |
| Score calculation complete      | All employee scores have been calculated (including adjustments)                | Yes — cannot publish without scores      |
| No pending reopened forms       | All reopened forms have been resubmitted or their deadline has passed          | Yes — cannot publish with active reopens |
| Adjustment summary              | X rating adjustments made during HR review (Y excludes, Z overrides, W DNC)   | Informational                             |
| Incomplete reviews summary      | X employees have 0 submitted colleague reviews (will show "Insufficient Data") | Warning only — not blocking              |
| Low reviewer count warning      | X employees have fewer than configured minimum reviewers who submitted         | Warning only — not blocking              |
| Visibility configuration review | Summary of what each role will see after publishing                            | Informational                             |

### 8.2 Publish Action

| Step                              | Detail                                                                                                                           |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1. Admin clicks "Publish Results" | Button available in HR_REVIEW state only, after pre-publish checklist passes                                                      |
| 2. Confirmation dialog            | "Publishing will make results visible to all employees per the visibility configuration. {N} rating adjustments were made during review. This action cannot be undone. Proceed?" |
| 3. State transition               | Cycle moves from HR_REVIEW → PUBLISHED                                                                                           |
| 4. Notifications sent             | "Results Published" email sent to all mapped employees                                                                           |
| 5. Results accessible             | Employees can now access their results per visibility configuration                                                              |

### 8.3 Post-Publish Behavior

| Aspect                      | Rule                                                                                                      |
| --------------------------- | --------------------------------------------------------------------------------------------------------- |
| Irreversible                | Publishing cannot be undone. PUBLISHED is a terminal state.                                               |
| No further data changes     | No forms can be modified, no scores recalculated, no overrides possible                                   |
| Visibility config locked    | The visibility configuration is frozen at the moment of publishing. Admin **can** edit visibility settings during FORM_CLOSED (before clicking "Publish Results"), but once published, the configuration is permanently locked and cannot be changed. |
| Historical data preserved   | All data preserved permanently for historical comparison across cycles                                    |
| Multiple published cycles   | Multiple PUBLISHED cycles can coexist (for trend views in future cycles)                                  |
| No trace of review activity | Employees see only their OWN results. No record of who they reviewed is visible. (PV-05)                  |

---

## 9. Role-Based Journey Summary

**Purpose:** Summarizes what each role experiences at each cycle state. Detailed dashboard views are in doc 05.

### 9.1 IC (Individual Contributor) Journey

| State       | What IC Experiences                                                                                                                                                                | What IC Can Do                                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| LAUNCHED    | Receives "Cycle Started" email. Sees banner: "A review cycle has been launched. Form filling will begin on [date]."                                                                | View cycle info only. No actions available.                                                                         |
| FORM_ACTIVE | Sees pending work: self-feedback + assigned colleague feedback forms with deadline countdown.                                                                                      | Fill self-feedback. Fill assigned colleague feedback forms. Save drafts. Submit forms. View own completion counter. |
| FORM_CLOSED | "Form filling has ended. Results will be published soon." Own completion summary as counter only (e.g., "You completed 5 of 6 assigned items"). No details about who was reviewed. | Nothing. Wait for results. Exception: if Admin reopens a form, that specific form becomes accessible.               |
| PUBLISHED   | Results page with own 360 results — labels only. See doc 05 for dashboard detail.                                                                                                 | View own results. Download own PDF report (if configured).                                                          |

**What IC CANNOT do at any state:**

- View anyone else's submissions, ratings, or labels
- See who is reviewing them (reviewer identities)
- See any numeric scores
- See team, department, or org-level data
- Access admin functions
- View a record of who they reviewed after submission

### 9.2 TM (Team Manager) Journey

TM has a dual role: **reviewee** (receiving their own 360 feedback) AND **team leader** (viewing direct reports' results).

| State       | What TM Experiences                                                                                                                                                              | What TM Can Do                                                                     |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| LAUNCHED    | Receives "Cycle Started" email. Same banner as IC.                                                                                                                               | View cycle info only.                                                              |
| FORM_ACTIVE | Own pending work (same as IC). If visibility configured: team progress section showing direct reports' completion status (submitted/pending counts, no form content).            | All IC actions. View team completion status (if configured).                       |
| FORM_CLOSED | Own completion summary. Team completion summary (if configured): "Your team: 12 of 15 forms submitted". If visibility allows after-filling access: may see team members' labels. | Wait. View team completion.                                                        |
| PUBLISHED   | Own results (labels only — same as IC). Team results (labels only for each direct report). See doc 05 for dashboard detail.                                                     | View own results. View team results (labels). Download reports for direct reports. |

**What TM CANNOT do at any state:**

- See numeric scores for anyone (including team members)
- See reviewer identities for team members
- See individual reviewer scores (only aggregates by reviewer type as labels)
- See other teams' data
- See department-wide or org-wide aggregates
- Access admin functions
- Send reminders

**Data scope rule:** TM sees individual detail for **direct reports only**. TM does NOT see data for indirect reports (reports of their reports).

### 9.3 HOD (Head of Department) Journey

HOD has three perspectives: **reviewee**, **department leader**, and **manager of TMs**.

| State       | What HOD Experiences                                                                                                                                        | What HOD Can Do                                                      |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| LAUNCHED    | Same as IC/TM.                                                                                                                                              | View cycle info only.                                                |
| FORM_ACTIVE | Own pending work. If visibility configured: department progress (per-team breakdown of completion).                                                         | All IC actions. View department completion (if configured).          |
| FORM_CLOSED | Own and department completion summary. If visibility allows: may see department-level labels.                                                               | Wait. View department completion.                                    |
| PUBLISHED   | Own results (labels only). Direct reports (TMs) results (labels). Department-wide results (labels for all dept employees). See doc 05 for dashboard detail. | View own + department results (labels). Download department reports. |

**What HOD CANNOT do at any state:**

- See numeric scores for anyone
- See reviewer identities
- See individual reviewer scores
- See other departments' data
- See org-wide aggregates
- Access admin functions

**Data scope rule:** HOD sees individual detail for **all employees in their department**. HOD does NOT see data for employees in other departments.

### 9.4 CXO / HR Admin Journey

Admin has the broadest access and the most actions throughout the cycle.

| State       | What Admin Experiences                                                                                                                                       | What Admin Can Do                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| LAUNCHED    | Launch confirmation. Can verify reviewer mappings, timeline.                                                                                                 | View launch status. Adjust reviewer mappings and timeline (if still in LAUNCHED).                       |
| FORM_ACTIVE | Full org-wide progress dashboard (see Section 5). Status data only — no form content visible.                                                               | Monitor progress. Send reminders. Export progress reports. Reopen submitted forms (with justification). |
| FORM_CLOSED | Full org-wide progress + all calculated scores (numeric + label).                                                                                            | View all scores. Fill on Behalf. Reopen forms. Generate reports. Export data.                           |
| HR_REVIEW   | HR Review Dashboard (see §7.3). Auto-flagged anomalies highlighted. All scores visible with drill-down to per-reviewer detail.                               | Review all ratings. Exclude/Override/DNC ratings with reason. Undo adjustments. Recalculate scores. Publish results. |
| PUBLISHED   | Full unrestricted access to all data: numeric scores, reviewer identities, individual responses, comments with attribution. See doc 05 for dashboard detail. | View everything. Generate all reports. Export all data.                                                 |

**Admin-Only Capabilities (not available to any other role):**

| Capability                      | Detail                                               |
| ------------------------------- | ---------------------------------------------------- |
| See reviewer identities         | Admin sees who reviewed whom, with names             |
| See individual reviewer scores  | Each reviewer's numeric average for each reviewee    |
| See comments with attribution   | Which reviewer wrote which comment                   |
| Access any employee's full data | No scope restriction                                 |
| Fill on Behalf                  | Fill forms for missed reviewers                      |
| Reopen forms                    | Reopen submitted forms in FORM_ACTIVE or FORM_CLOSED |
| Send reminders                  | Email reminders to pending reviewers                 |
| Exclude rating                  | Mark a reviewer's rating as excluded (with reason)   |
| Override rating                 | Change a specific rating value (with reason)         |
| Mark Do Not Consider            | Flag a rating as "do not consider" (with reason)     |
| Undo adjustment                 | Revert any previous rating adjustment                |
| Publish results                 | Transition cycle from HR_REVIEW to PUBLISHED         |
| Generate all report types       | Individual, department, organization PDFs            |
| Export raw data                 | CSV export of all response data                      |
| Toggle numeric/label view       | Switch between label-only and numeric+label display  |

---

## 10. Notifications (Email Only — Phase 1)

### 10.1 Notification Channel

| Channel  | Status            | Detail                                                                        |
| -------- | ----------------- | ----------------------------------------------------------------------------- |
| Email    | Phase 1 (active)  | All notifications delivered via SMTP (Outlook). Primary notification channel. |
| MS Teams | Phase 2 (roadmap) | Webhook-based notifications. Deferred to reduce Phase 1 complexity.           |

### 10.2 Post-Launch Notification Events

| Event                       | Recipients                                    | Timing                                                        | Email Subject                                                              |
| --------------------------- | --------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Cycle Launched              | All mapped employees                          | On LAUNCHED state                                             | "360 Feedback Cycle '{cycle_name}' is starting soon"                       |
| Forms Opened                | All mapped reviewers + employees              | On FORM_ACTIVE state                                          | "360 Feedback forms are now open — complete by {deadline}"                |
| Survey Assigned             | Each reviewer individually                    | On FORM_ACTIVE state                                          | "You have been assigned to review {count} employees"                       |
| Self-Feedback Reminder      | Employees who haven't submitted self-feedback | Per reminder schedule (default: 7, 3, 1 days before deadline) | "Reminder: Your self-feedback is pending — {days} days remaining"         |
| Colleague Feedback Reminder | Reviewers with pending forms                  | Per reminder schedule                                         | "Reminder: You have {count} pending reviews — {days} days remaining"      |
| Forms Closing Soon          | All pending reviewers + employees             | 1 day before form close deadline                              | "Final reminder: Submit your pending reviews by tomorrow"                  |
| Forms Closed                | All mapped employees                          | On FORM_CLOSED state                                          | "360 Feedback form filling has ended"                                      |
| Form Reopened               | Specific reviewer whose form was reopened     | On admin reopen action                                        | "Your review form has been reopened — please resubmit by {deadline}"      |
| Results Published           | All mapped employees                          | On PUBLISHED state                                            | "Your 360 Feedback results are now available"                              |
| Admin: Low Completion       | Admin                                         | When department falls "Behind" threshold                      | "Alert: {department} has low completion rate ({%})"                        |
| Admin: Forms Closed Summary | Admin                                         | On FORM_CLOSED state                                          | "Cycle '{name}' form filling ended — {submitted}/{total} forms submitted" |

### 10.3 Notification Rules

| Rule ID | Rule                           | Detail                                                                                                                                                            |
| ------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NT-01   | Email only (Phase 1)           | All notifications via email. No Teams webhooks in Phase 1.                                                                                                        |
| NT-02   | Reminder schedule configurable | Admin configures reminder days in Timelines step (doc 03 §4.6.4). Available options: 1, 2, 3, 5, 7, 10, 14, 21, 30 days before deadline. Max 10 reminder points. |
| NT-03   | Only pending recipients        | Reminders sent only to people with pending/in-progress forms. Already submitted = no reminder.                                                                    |
| NT-04   | No duplicate sends             | If a scheduled reminder was already sent for a specific day, it won't be resent (idempotent).                                                                     |
| NT-05   | Ad-hoc reminders throttled     | Admin can send manual reminders. Max 1 per person per 24 hours.                                                                                                   |
| NT-06   | Modifiable during FORM_ACTIVE  | Admin can add/remove reminder days during FORM_ACTIVE. Only future reminders affected.                                                                            |
| NT-07   | No review details in emails    | Notifications never include who the reviewer is reviewing or any form content. Links lead to the platform where access is gated.                                  |

---

## 11. Business Rules Summary

### 11.1 Form-Filling Rules

| Rule ID | Rule                                                                                                |
| ------- | --------------------------------------------------------------------------------------------------- |
| FF-01   | All questions must be rated before a form can be submitted (no partial submissions)                 |
| FF-02   | Rating selector displays text labels only — no numeric values visible to IC/TM/HOD                 |
| FF-03   | Rating options loaded from Rating Scale assigned to the cycle (via Rating Scale Master)             |
| FF-04   | Comments are optional unless specifically marked as required in the question template               |
| FF-05   | A reviewer can save draft multiple times before final submission                                    |
| FF-06   | Once submitted, a form is immutable — cannot be viewed, read, or edited by the submitter           |
| FF-07   | Submitted forms disappear from the reviewer's pending list immediately (no trace)                   |
| FF-08   | After all forms submitted, user sees "Thank you" message with zero details about who was reviewed   |
| FF-09   | After FORM_CLOSED, no record of outbound review activity is visible to any non-Admin user           |
| FF-10   | Forms are accessible only during FORM_ACTIVE (plus admin-reopened forms during FORM_CLOSED)         |
| FF-11   | A reviewer can only access forms they are explicitly assigned to                                    |
| FF-12   | Self-feedback is available only for employees mapped in the cycle                                   |
| FF-13   | Confidentiality notice displayed before every form; confidentiality reminder after every submission |
| FF-14   | All reviewers fill forms in parallel during FORM_ACTIVE (parallel filling only, no sequential)      |

### 11.2 Score Calculation Rules

| Rule ID | Rule                                                                                                  |
| ------- | ----------------------------------------------------------------------------------------------------- |
| SC-01   | Self-feedback is EXCLUDED from the final 360 score                                                    |
| SC-02   | Final score = simple average of all submitted reviewer averages (equal weight 1.0x for all types)     |
| SC-03   | Only SUBMITTED forms count. Missed, Draft, and Not Submitted forms are excluded.                      |
| SC-04   | Score calculation triggers automatically on FORM_ACTIVE → FORM_CLOSED transition                     |
| SC-05   | Score recalculation triggers automatically after Fill-on-Behalf or reopened-form resubmission         |
| SC-06   | Score-to-Label mapping is configurable: defaults from Rating Scale Master, per-cycle override allowed |
| SC-07   | Score range boundaries: lower bound inclusive (e.g., 2.50 maps to "Significant Impact")               |
| SC-08   | Employee with 0 submitted colleague reviews gets "Insufficient Data" — no label assigned             |
| SC-09   | Per-competency average = average of all reviewers' competency-specific averages (horizontal scoring)  |
| SC-10   | Per-question average = average of all reviewers' individual ratings on that question (horizontal scoring) |
| SC-11   | Horizontal averages use the same Score-to-Label mapping as the final score — same ranges, same labels |
| SC-12   | Per-question drill-down visibility for IC/TM/HOD is configurable per cycle (default: enabled)        |
| SC-13   | Recalculation updates all scoring dimensions — final score, competency averages, and question averages simultaneously |
| SC-14   | If a reviewer's template differs (role-specific questions), their ratings only contribute to questions they actually received |

### 11.3 Score Visibility Rules

| Rule ID | Rule                                                                                                     |
| ------- | -------------------------------------------------------------------------------------------------------- |
| SV-01   | IC/TM/HOD NEVER see numeric scores — for themselves, for team/department members, or for anyone         |
| SV-02   | IC/TM/HOD see only text labels and associated colors                                                     |
| SV-03   | CXO/Admin sees both numeric scores and labels, with toggle between views                                 |
| SV-04   | Reviewer identities are NEVER visible to IC/TM/HOD — maximum visibility is reviewer TYPE (e.g., "Peer") |
| SV-05   | Admin always has full unrestricted visibility (implicit, not configurable)                               |
| SV-06   | Employee always sees at minimum their final text label after publishing (cannot be disabled)             |
| SV-07   | All "Configurable" visibility is set per-cycle in Step 5 of the wizard                                   |
| SV-08   | Visibility is enforced server-side — API responses strip unauthorized data                              |

### 11.4 Admin Override Rules

| Rule ID | Rule                                                                                              |
| ------- | ------------------------------------------------------------------------------------------------- |
| AO-01   | Fill on Behalf: available in FORM_CLOSED state only                                               |
| AO-02   | Fill on Behalf: only for reviewers with MISSED or NOT_SUBMITTED status                            |
| AO-03   | Fill on Behalf: requires justification (reason + optional notes)                                  |
| AO-04   | Fill on Behalf: Admin cannot fill for a survey where they are the subject employee                |
| AO-05   | Fill on Behalf: one submission per reviewer-subject pair (cannot redo)                            |
| AO-06   | Fill on Behalf: triggers automatic score recalculation                                            |
| AO-07   | Reopen: available in FORM_ACTIVE and FORM_CLOSED states                                           |
| AO-08   | Reopen: no predefined limits on attempts or deadline duration                                     |
| AO-09   | Reopen: discards previous submission and provides fresh empty form (not pre-filled)               |
| AO-10   | Reopen: previous submission data preserved in audit trail                                         |
| AO-11   | Reopen: blocks publish while any reopened reviewer has pending submission with unexpired deadline |
| AO-12   | Reopen: individual only (one reviewer at a time)                                                  |
| AO-13   | Both overrides: require justification and are fully audited                                       |

### 11.5 Publishing Rules

| Rule ID | Rule                                                                                      |
| ------- | ----------------------------------------------------------------------------------------- |
| PB-01   | Publishing is ALWAYS manual — never auto-triggered                                       |
| PB-02   | Cannot publish without completed score calculation                                        |
| PB-03   | Cannot publish while any reopened reviewer has pending submission with unexpired deadline |
| PB-04   | Publishing is irreversible — PUBLISHED is a terminal state                               |
| PB-05   | Visibility configuration is frozen at publish time                                        |
| PB-06   | No data modifications possible after publishing                                           |
| PB-07   | Cycle must be in HR_REVIEW state before publishing — cannot publish directly from FORM_CLOSED |
| PB-08   | All rating adjustments (exclude/override/DNC) must have a documented reason               |
| PB-09   | Original ratings are always preserved — adjustments stored as separate records            |
| PB-10   | Scores must be recalculated after any rating adjustment before publishing is allowed       |

---

## 12. Edge Cases

### 12.1 Form-Filling Edge Cases

| #      | Scenario                                                      | Behavior                                                                                                                                                   |
| ------ | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12.1.1 | Reviewer is also a reviewee in the same cycle                 | They fill self-feedback AND colleague feedback forms. Completely separate forms with separate statuses.                                                    |
| 12.1.2 | Reviewer assigned to review their own manager                 | Allowed. Reviewer type = "Subordinate". Anonymity protects the reviewer.                                                                                   |
| 12.1.3 | Employee deactivated during FORM_ACTIVE                       | Blocked by User Management (doc 02). User Management prevents deactivation if employee has active cycle participation. Admin must remove from cycle first. |
| 12.1.4 | Reviewer deactivated during FORM_ACTIVE                       | Blocked by User Management. Must wait for cycle completion or Admin removes the reviewer assignment.                                                       |
| 12.1.5 | Browser crashes while filling form                            | Auto-save (if implemented) protects data. Otherwise, last manual "Save as Draft" is preserved.                                                             |
| 12.1.6 | User opens form in 2 browser tabs                             | Last save wins. No multi-session locking required for Phase 1.                                                                                             |
| 12.1.7 | User clicks old email link after FORM_CLOSED                  | Message: "This form is no longer accepting submissions. The deadline has passed."                                                                          |
| 12.1.8 | Reviewer submits, then wants to change response               | Cannot. Form is immutable after submission. Only Admin can reopen (fresh form, not edit).                                                                  |
| 12.1.9 | Self-feedback and colleague feedback have different deadlines | No. All forms share the same FORM_ACTIVE deadline ("Same time for all" — doc 03).                                                                         |

### 12.2 Score Calculation Edge Cases

| #      | Scenario                                             | Behavior                                                                                                      |
| ------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 12.2.1 | All reviewers missed deadline                        | Employee gets "Insufficient Data" — no label, no score. Admin notified.                                      |
| 12.2.2 | Only self-feedback submitted, no colleague reviews   | Self-assessment label available for reference. Final result = "Insufficient Data".                            |
| 12.2.3 | Score falls exactly on a range boundary              | Lower bound is inclusive. E.g., 2.50 → "Significant Impact" per default mapping.                             |
| 12.2.4 | Admin changes score-to-label mapping mid-cycle       | Not possible. Score-to-label mapping is locked when cycle moves from DRAFT to LAUNCHED.                       |
| 12.2.5 | Score exactly equals 4.00 (perfect)                  | Maps normally. 4.00 falls in 3.50–4.00 → "Outstanding Impact".                                              |
| 12.2.6 | Reviewer rates all questions the same value          | Valid. Reviewer's average = that value. No special handling.                                                  |
| 12.2.7 | Admin Fill-on-Behalf after initial score calculation | Automatic recalculation. New submission included. Updated scores replace previous.                            |
| 12.2.8 | Admin reopens → reviewer resubmits                  | Automatic recalculation with new submission. Previous submission discarded from scoring (preserved in audit). |

### 12.3 Admin Override Edge Cases

| #      | Scenario                                                                                          | Behavior                                                                                                                                                                  |
| ------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 12.3.1 | Admin reopens a form during FORM_ACTIVE, reviewer resubmits, Admin reopens again                  | Allowed. No limit on reopens. Each reopen creates a fresh form. All actions audited.                                                                                      |
| 12.3.2 | Admin reopens form with deadline after FORM_CLOSED                                                | Allowed. Reopened form is accessible even in FORM_CLOSED state.                                                                                                           |
| 12.3.3 | Admin tries to publish while reopened reviewer has pending deadline                               | Blocked. Must wait for deadline to pass (auto-marks as Missed) or reviewer submits.                                                                                       |
| 12.3.4 | Admin wants to Fill on Behalf for a reviewer who already submitted                                | Not possible. Fill on Behalf is only for MISSED/NOT_SUBMITTED reviewers. Admin must use Reopen first (which discards previous submission), then Fill on Behalf if needed. |
| 12.3.5 | Multiple admins try to reopen same reviewer simultaneously                                        | First action succeeds. Second action fails with: "This reviewer's form has already been reopened by {admin_name}."                                                        |
| 12.3.6 | Admin reopens during FORM_ACTIVE, then cycle transitions to FORM_CLOSED before reviewer resubmits | Reopened form remains accessible through the reopen deadline, regardless of cycle state transition.                                                                       |

### 12.4 Publishing Edge Cases

| #      | Scenario                                                    | Behavior                                                                                                           |
| ------ | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 12.4.1 | Admin publishes with employees having "Insufficient Data"   | Allowed (warning shown, not blocking). Those employees see: "Results not available — insufficient reviewer data." |
| 12.4.2 | Admin publishes with employees below minimum reviewer count | Allowed (warning shown, not blocking). Labels are assigned based on available data.                                |
| 12.4.3 | Two admins try to publish simultaneously                    | First action succeeds. Second action fails: "Cycle has already been published."                                    |

---

## 13. Audit Trail

### 13.1 Post-Launch Audited Actions

| Action             | Trigger                                          | Data Captured                                                                                                     |
| ------------------ | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| STAGE_TRANSITION   | Any state change (auto or manual)                | From state, to state, trigger type (auto/manual), admin ID (if manual), timestamp                                 |
| FORM_SUBMITTED     | Reviewer submits a form                          | Reviewer ID, reviewee ID, form type (self/colleague), reviewer type, submission timestamp                         |
| FORM_SAVED_DRAFT   | Reviewer saves draft                             | Reviewer ID, reviewee ID, save timestamp                                                                          |
| FILL_ON_BEHALF     | Admin fills survey for reviewer                  | Admin ID, reviewer ID, subject ID, reason, notes, all response data, timestamp                                    |
| REOPEN_FORM        | Admin reopens form                               | Admin ID, reviewer ID, subject ID, reason, notes, new deadline, reopen count, previous submission data, timestamp |
| SEND_REMINDER      | Scheduled or ad-hoc reminder                     | Reminder type (scheduled/manual), recipient count or specific ID, trigger (system/admin ID), timestamp            |
| PUBLISH_RESULTS    | Admin publishes results                          | Admin ID, completion statistics, score summary, timestamp                                                         |
| SCORE_CALCULATED   | Score calculation completes                      | Cycle ID, employee count, calculation timestamp, trigger (state transition / recalculation)                       |
| SCORE_RECALCULATED | Scores recalculated after override               | Trigger (Fill on Behalf / Reopen resubmission), affected employee ID, previous score, new score, timestamp        |
| VISIBILITY_CHANGED | Visibility config modified during allowed states | Admin ID, before/after settings, timestamp                                                                        |
| BEGIN_HR_REVIEW    | Cycle transitions to HR_REVIEW state             | Cycle ID, admin ID (if manual), trigger type (auto/manual), timestamp                                             |
| RATING_EXCLUDED    | Admin excludes a reviewer's rating               | Admin ID, cycle ID, reviewee ID, reviewer ID, question ID (if per-question), reason, timestamp                    |
| RATING_OVERRIDDEN  | Admin overrides a specific rating value          | Admin ID, cycle ID, reviewee ID, reviewer ID, question ID, original value, new value, reason, timestamp           |
| RATING_DNC         | Admin marks rating as "do not consider"          | Admin ID, cycle ID, reviewee ID, reviewer ID, question ID (if per-question), reason, timestamp                    |
| ADJUSTMENT_UNDONE  | Admin reverts a previous rating adjustment       | Admin ID, original adjustment ID, adjustment type, reason, timestamp                                              |

### 13.2 Audit Access & Retention

| Rule                   | Detail                                                                 |
| ---------------------- | ---------------------------------------------------------------------- |
| Access                 | Admin only, via cycle detail → Audit Log tab                          |
| Retention              | Indefinite — audit logs are never deleted                             |
| Searchable             | By action type, performer (admin ID), date range, affected employee    |
| Immutable              | Audit entries cannot be modified or deleted by anyone                  |
| Includes previous data | Reopen actions include the full previous submission in the audit entry |

---

## 14. Open Questions for Engineering

| #    | Question                                                                                                                                                     | Context                                                                                                    | Impact                  |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ----------------------- |
| 14.1 | Should form auto-save be implemented for Phase 1, or is manual "Save as Draft" sufficient?                                                                   | Auto-save improves UX but adds complexity (conflict resolution, network error handling).                   | Form-filling experience |
| 14.2 | When Admin reopens a form during FORM_ACTIVE, should the deadline default to the cycle's FORM_ACTIVE end date, or should Admin always set a custom deadline? | If cycle ends in 2 days, should the reopen deadline auto-suggest 2 days?                                   | Reopen UX               |
| 14.3 | Should score recalculation (after Fill-on-Behalf or Reopen) be synchronous or async?                                                                         | Synchronous is simpler but may cause delay for employees with many reviewers. Async needs status tracking. | Score calculation       |
| 14.4 | For the "Insufficient Data" label — should it have an associated color, or should it be a neutral/grey indicator?                                           | It's not a real score, so it shouldn't use the 4-point color scheme. Grey seems appropriate.               | UI consistency          |
| 14.5 | Should the pending work list show the deadline as a date, a countdown, or both?                                                                              | "March 15, 2026" vs "7 days remaining" vs "March 15 (7 days remaining)"                                    | Form-filling UX         |
| 14.6 | When multiple forms are pending, should the system suggest an order (e.g., RM reviews first) or leave ordering to the user?                                  | Some organizations prefer RM reviews to be completed first for process reasons.                            | Form-filling UX         |

---

## 15. Document Cross-References

| Topic                                                         | Document                            | Section     |
| ------------------------------------------------------------- | ----------------------------------- | ----------- |
| Cycle creation wizard (Steps 1–6)                            | 03-Cycle-Management-Design.md       | Section 4   |
| Visibility configuration (Step 5 detail)                      | 03-Cycle-Management-Design.md       | Section 4.7 |
| Reviewer mapping (Step 6 detail)                              | 03-Cycle-Management-Design.md       | Section 4.8 |
| State machine definition and transitions                      | 03-Cycle-Management-Design.md       | Section 5   |
| Timeline and reminder configuration                           | 03-Cycle-Management-Design.md       | Section 4.6 |
| Master modules (Question Templates, Rating Scale, Competency) | 03-Cycle-Management-Design.md       | Section 3   |
| User management, roles, deactivation safeguards               | 02-User-Management-Design.md        | All         |
| Rating scale (4-point default)                                | 01-Product-Requirements-Document.md | Section 3.2 |
| Anonymity rules (PRD defaults)                                | 01-Product-Requirements-Document.md | Section 3.4 |
| Role-wise dashboards, analytics, comparison tools             | 05-Dashboard-Analytics-Design.md    | All         |
| PDF reports and CSV exports                                   | 05-Dashboard-Analytics-Design.md    | Section 9   |
| Historical trends                                             | 05-Dashboard-Analytics-Design.md    | Section 10  |
| Authentication (Email OTP), JWT strategy                      | 06-Auth-RBAC-Design.md              | Sections 1–4 |
| Dynamic RBAC, permission model, role management               | 06-Auth-RBAC-Design.md              | Sections 5–9 |
| Department head management (HOD multi-dept)                   | 02-User-Management-Design.md        | Section 3.9 |

---

## 16. Document History

| Version | Date       | Author             | Changes                                                                                                                                                                                                                                                                |
| ------- | ---------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.0     | March 2026 | Product Management | Initial document (combined journey + dashboards)                                                                                                                                                                                                                       |
| 2.0     | March 2026 | Product Management | Split into journey (this doc) + dashboards (doc 05). Added: labels-only for IC/TM/HOD, no-trace privacy rules, configurable score-to-label mapping, admin reopen in FORM_ACTIVE, no hardcoded reopen limits, email-only notifications, colleague feedback terminology. |
| 2.1     | March 2026 | Product Management | Added horizontal scoring dimensions: per-competency averages across all reviewers (§4.2.3), per-question averages (§4.2.4), drill-down path (§4.2.5). Expanded worked example with full scoring matrix showing both vertical and horizontal calculations (§4.2.6). Added per-question labels and per-reviewer per-question data points (§4.4). Added horizontal scoring edge cases (§4.5.9–4.5.12) and business rules (SC-09 through SC-14). |
| 2.2     | March 2026 | Product Management | Added HR Review Phase (§7.3): HR Review Dashboard (S37), auto-flagging rules, rating adjustment actions (Exclude/Override/DNC/Undo), rating_adjustments data model, score recalculation with adjustments, 12 business rules (HR-01–HR-12), 7 edge cases. Updated state reference to include HR_REVIEW. Updated admin journey (§9.4) with HR_REVIEW row. Added publishing rules PB-07–PB-10 for HR Review gate. Added 6 HR Review audit events (§13.1). Updated cross-references with doc 06. |

---

**End of Document**
