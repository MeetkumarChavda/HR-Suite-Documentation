# Role-Wise Dashboard & Analytics Design Document

**Version:** 2.0
**Date:** March 2026
**Parent Document:** 01-Product-Requirements-Document.md
**Depends On:** 02-User-Management-Design.md, 03-Cycle-Management-Design.md, 04-Post-Launch-Journey-Design.md, 06-Auth-RBAC-Design.md
**Changelog:** v2.0 — HOD multi-department dashboard support (department selector, cross-dept views), reviewer type breakdown analytics for CXO/Admin, HR_REVIEW state integration, permission-based access control references, new edge cases and business rules
**Status:** Ready for Engineering Review

---

## 1. Module Overview

### 1.1 Purpose

This document defines the **dashboard functional requirements, analytics capabilities, report specifications, and comparison tools** for each role in the 360 Feedback Platform. It specifies what data appears on each role's dashboard, what filters and drill-downs are available, what reports can be generated, and how historical trends are presented — all while enforcing the score visibility and anonymity rules established in the journey document (doc 04).

### 1.2 Key Design Decisions

| Decision | Detail | Rationale |
| --- | --- | --- |
| Labels only for IC/TM/HOD dashboards | All score-related data on IC, TM, and HOD dashboards displays text labels and colors only — never numeric values. | Consistent with the platform-wide rule that numbers are internal backend logic. Reduces comparison anxiety. |
| CXO/Admin sees numeric + label (togglable) | CXO/Admin dashboard shows both numeric and label, with a toggle to switch between views. | Admin needs numeric precision for analysis, reporting, comparisons, and decision-making. |
| Functional + visual specifications | This document defines WHAT data each dashboard provides AND HOW it is visually represented — chart types, axis definitions, and visual formats for every section. | Engineering needs specific visual specifications to build consistent, purposeful dashboards. Each chart type is chosen to best represent the data pattern. |
| Predefined views + Comparison Builder (CXO) | CXO/Admin gets both quick-access predefined comparison views AND a flexible comparison builder. | Predefined views cover 80% of needs quickly. Builder covers custom, ad-hoc analysis. |
| Future-ready historical trends | Historical trend views are designed and built in Phase 1 but show meaningful data only when 2+ PUBLISHED cycles exist. | Avoids redesign later. First cycle shows single data point with clear empty-state messaging. |
| Scope-based data access | Each role sees individual detail for their direct scope and aggregated data within that scope. No cross-scope access. | IC = self, TM = self + direct reports, HOD = self + department, Admin = everything. |
| Email-only for Phase 1 | No MS Teams integration in dashboards or notification preferences. | Teams deferred to Phase 2. |

### 1.3 Dependencies

| Module | Dependency | Detail |
| --- | --- | --- |
| Post-Launch Journey (doc 04) | Score calculation, visibility rules | Dashboard data sourced from calculated scores. Visibility rules from doc 04 §6 enforced. |
| Cycle Management (doc 03) | Cycle configuration | Visibility settings, reviewer types, groups, timelines from cycle setup. |
| User Management (doc 02) | Employee data | Employee hierarchy, departments, designations for filters and drill-downs. |
| User Management (doc 02 §3.9) | Department head mapping | HOD-to-department assignments (many-to-many) for multi-department dashboard scope. |
| Auth & RBAC (doc 06) | Permission enforcement | Dashboard access controlled by permissions (e.g., `dashboard.view_org`, `dashboard.view_dept`). |
| Rating Scale Master (doc 03 §3.4) | Labels and colors | Label text and color codes displayed on dashboards. |
| Score-to-Label Mapping (doc 04 §4.3) | Score ranges | Configurable mapping determines which label is shown for calculated scores. |

---

## 2. Scope

### 2.1 In Scope

- Role-wise dashboard functional requirements (IC, TM, HOD, CXO/Admin)
- Dashboard views during active cycle and after publish
- Data abstraction levels and score display rules
- CXO comparison analytics (predefined views + Comparison Builder)
- PDF report content specifications (Individual, Department, Organization)
- CSV raw data export specifications
- Historical trend views (future-ready design with empty states)
- Filters and drill-down capabilities per role
- Privilege matrix (actions × roles × states)
- Role capabilities comparison matrix

### 2.2 Out of Scope

| Item | Reason |
| --- | --- |
| Form-filling experience and journey | Covered in doc 04 |
| Score calculation formula and trigger | Covered in doc 04 |
| Admin override workflows (Fill on Behalf, Reopen) | Covered in doc 04 |
| Publishing flow | Covered in doc 04 |
| Notification delivery | Covered in doc 04 |
| Widget layout, pixel-level visual design | Engineering/design decision (chart types are specified in this doc, but exact layout/styling is not) |
| Cycle creation wizard | Covered in doc 03 |
| MS Teams integration | Phase 2 roadmap |

---

## 3. Data Abstraction Levels

### 3.1 Abstraction Hierarchy

Each role sees data at different levels of granularity. Higher roles see everything lower roles see plus additional aggregate views.

```
┌────────────────────────────────────────────────────────────────────┐
│ CXO / Admin                                                        │
│   Sees: Organization aggregate + all departments + all teams       │
│         + all individuals (numeric + label, full attribution)      │
│                                                                    │
│   ┌────────────────────────────────────────────────────────────┐   │
│   │ HOD                                                        │   │
│   │   Sees: Department aggregate + per-team breakdown          │   │
│   │         + all department individuals (labels only)         │   │
│   │                                                            │   │
│   │   ┌────────────────────────────────────────────────────┐   │   │
│   │   │ TM                                                 │   │   │
│   │   │   Sees: Team aggregate + direct reports            │   │   │
│   │   │         (labels only)                              │   │   │
│   │   │                                                    │   │   │
│   │   │   ┌────────────────────────────────────────────┐   │   │   │
│   │   │   │ IC                                         │   │   │   │
│   │   │   │   Sees: Self only (labels only)            │   │   │   │
│   │   │   └────────────────────────────────────────────┘   │   │   │
│   │   └────────────────────────────────────────────────────┘   │   │
│   └────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────┘
```

### 3.2 Scope Definition Per Role

| Role | Individual Detail Scope | Aggregate Access | Score Format |
| --- | --- | --- | --- |
| IC | Self only | None | Labels only |
| TM | Self + direct reports | Team aggregate | Labels only |
| HOD | Self + all employees in managed department(s) | Department aggregate(s) + per-team breakdown | Labels only |
| CXO/Admin | All employees (unrestricted) | Org aggregate + per-department + per-team | Numeric + Label (togglable) |

### 3.3 Score Display Rules

| Rule ID | Rule | Detail |
| --- | --- | --- |
| SD-01 | IC dashboards: labels only | All scores shown as text labels with associated colors. No numeric values anywhere. |
| SD-02 | TM dashboards: labels only | Both own results and team members' results shown as labels. No numeric values. |
| SD-03 | HOD dashboards: labels only | Own, direct reports', and department employees' results — all as labels. No numeric values. |
| SD-04 | CXO/Admin dashboards: numeric + label | Default view shows numeric scores alongside labels. Admin can toggle to label-only view. |
| SD-05 | Aggregates for IC/TM/HOD | Where aggregate scores are shown (team average, department average), they are displayed as labels derived from the averaged numeric (internal calculation). E.g., team average numeric = 3.15 → displayed as "Significant Impact". |
| SD-06 | Distribution charts: label-based | For IC/TM/HOD, score distribution charts show count per label category (e.g., "3 at Outstanding, 5 at Significant, 2 at Moderate") — not numeric histogram. |
| SD-07 | CXO distribution charts: numeric | Admin sees full numeric distribution (histograms, bell curves) in addition to label-based views. |

---

## 3.5 Cycle Selection

**Purpose:** When multiple PUBLISHED cycles exist, users need to view results from different cycles.

| Element | Detail |
| --- | --- |
| Cycle selector dropdown | Located at the top of the dashboard, above all content sections. Shows all PUBLISHED cycles the user has data for, sorted by publish date (most recent first). |
| Default selection | Most recently published cycle is auto-selected on dashboard load. |
| Switching cycles | User selects a different cycle from the dropdown. All dashboard sections update to show data from the selected cycle. |
| Historical trend charts | Always pull data from ALL published cycles regardless of which cycle is selected in the dropdown — trends are inherently cross-cycle. |
| No published cycles | Dropdown hidden. Dashboard shows empty state: "No 360 feedback cycles have been completed yet." |
| Single published cycle | Dropdown shows one option (current cycle). Functions normally but no other cycles to switch to. |
| Active cycle + published cycle | If an active cycle is in progress, dashboard shows two areas: (1) active cycle section at top with pending actions, and (2) published results below with cycle selector for published data. |

> **Scope rule:** The dropdown only shows cycles where the user was a participant. IC sees only cycles they were reviewed in. TM sees cycles where they or their direct reports participated. Admin sees all published cycles.

---

## 4. IC Dashboard

**Context:** IC sees only their own data. Simplest dashboard.

### 4.1 During Active Cycle (FORM_ACTIVE)

| Section | Functional Requirement |
| --- | --- |
| **Cycle Banner** | Active cycle name, form-filling deadline, days remaining countdown |
| **Pending Actions** | Count of pending items (self-feedback + colleague feedback). Click navigates to pending work list. |
| **Self-Feedback Status** | Badge: Not Started / In Progress / Submitted. Click opens form (if not submitted). |
| **Pending Reviews** | List of pending colleague feedback forms: reviewee name, relationship type, status. Only pending items shown. Submitted items disappear. Click opens form. |
| **Completion Counter** | "X of Y completed" — number only, no details about which were completed |

### 4.2 During FORM_CLOSED

| Section | Functional Requirement |
| --- | --- |
| **Status Message** | "Form filling has ended. Results will be published soon." |
| **Completion Summary** | Counter only: "You completed X of Y assigned items." No names, no details. |
| **No Actions** | Nothing to do. Exception: if Admin reopened a specific form, that form appears as accessible. |

### 4.3 After Publish (PUBLISHED) — My Results

| Section | Functional Requirement | Score Format |
| --- | --- | --- |
| **Overall Result** | Final label with color-coded badge. Always visible (cannot be disabled). **Value:** The single most important takeaway — gives the employee a clear, immediate understanding of their overall 360 standing. | Label only (e.g., "Significant Impact" in blue) |
| **Self vs 360 Comparison** | Per-competency side-by-side: employee's self-assessment label vs their 360 label. Shows alignment or gap. **Value:** Surfaces blind spots — where self-perception diverges from colleague reality. Over-raters may lack self-awareness; under-raters may need confidence building. | Labels only (e.g., Self: "Outstanding" vs 360: "Significant") |
| **Self vs Department Average** | Per-competency: employee's label vs department average label. Shows relative standing within department. **Value:** Helps employee understand where they stand relative to peers — a "Moderate" in Communication is more urgent if the department average is "Outstanding." | Labels only |
| **Competency Breakdown** | Each competency listed with its label and color. Identifies strongest and weakest competencies. **Value:** Enables targeted development — overall "Significant" hides that Communication is "Outstanding" but Leadership is "Moderate." Focuses growth efforts where they matter most. | Labels only |
| **Reviewer Category Breakdown** | Labels from each reviewer type (Manager, Peer, Subordinate, etc.). Anonymous — no reviewer names, only type labels. **Value:** Reveals perception differences by relationship. High from peers but low from manager may indicate visibility issues, not performance issues. Different perspectives surface different insights. | Labels only (e.g., "Peers: Outstanding Impact") |
| **Comments** | Per-question comments from reviewers, grouped by competency and then by question. Each comment is tagged by reviewer type (e.g., "Peer") — never by reviewer name. Within each question, comments from different reviewers appear as separate anonymized entries. Provides actionable, question-specific qualitative feedback. | Text only |
| **Historical Trends** | Score label across past cycles. **First cycle:** "This is your first 360 review. Trends will appear after future cycles." Single label data point for current cycle. | Labels only |
| **Download Report** | Button to download own PDF report (if configured as available for IC). | — |

### 4.4 Visual Specifications (IC Dashboard — After Publish)

| Section | Chart Type | X-Axis / Dimension | Y-Axis / Value | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Overall Result** | Color-coded label badge (single card) | N/A | N/A | Final label text with associated color as a prominent card/badge at the top of the dashboard | Not a chart — a single KPI-style card. Example: large "Significant Impact" text in blue (#3B82F6) |
| **Self vs 360 Comparison** | Grouped horizontal bar chart | Competency names (Y-axis) | Label categories as colored segments (X-axis) | For each competency: two bars side by side — "Self" label bar and "360" label bar. Color-coded by label. | Labels displayed as categorical positions on X-axis (Not Enough → Moderate → Significant → Outstanding). Two bars per competency allow quick gap identification. |
| **Self vs 360 Comparison (alt)** | Radar / spider chart | Competency axes radiating from center | Label positions (inner to outer: Not Enough → Outstanding) | Two overlaid shapes: self-assessment (dashed line) vs 360 result (solid line) per competency | Shows shape alignment or misalignment between self-perception and colleague feedback. If more than 6 competencies, prefer horizontal bar chart instead. |
| **Self vs Department Average** | Grouped horizontal bar chart | Competency names (Y-axis) | Label categories (X-axis) | Two bars per competency: "You" label vs "Department Average" label | Same format as Self vs 360 chart. Consistent visual language. |
| **Competency Breakdown** | Horizontal bar chart | Competency names (Y-axis) | Label categories (X-axis, color-coded) | Each competency's label shown as a colored bar reaching the corresponding label position | Sorted by label strength (strongest at top). Color of bar = label color. Strongest/weakest competency highlighted with a badge. |
| **Competency Drill-Down (Questions)** | Horizontal bar chart (nested) | Question text (Y-axis, truncated with tooltip) | Label categories (X-axis, color-coded) | Per-question labels within a competency. Appears when user expands/clicks a competency row. | Indented under parent competency. Sorted by label. Configurable visibility per cycle. |
| **Reviewer Category Breakdown** | Horizontal bar chart | Reviewer type names (Y-axis: Manager, Peers, Subordinates, Cross-fn, etc.) | Label categories (X-axis) | Each reviewer type's aggregate label as a colored bar | Anonymous — no reviewer names, only type labels. If a category has 0 submissions, shows "N/A" bar in grey. |
| **Comments** | Grouped text list (no chart) | N/A | N/A | Comments organized by competency → question. Under each question, anonymized comments appear as text cards tagged by reviewer type (e.g., "Peer", "Manager"). | No visualization needed. Primary grouping: competency sections. Secondary grouping: questions within competency. Each comment card shows: question text (context), reviewer type tag, comment text. |
| **Historical Trends** | Line chart (categorical Y-axis) | Cycle names (X-axis, chronological left to right) | Label categories (Y-axis: Not Enough → Moderate → Significant → Outstanding) | Employee's final label plotted per cycle. Points connected by a line showing trajectory. | First cycle: single point with message "Trends will appear after future cycles." Y-axis positions are evenly spaced label categories, not numeric. |

### 4.5 Empty States

| Condition | Display |
| --- | --- |
| No cycle ever conducted | "No 360 feedback cycles have been conducted yet." |
| Has published cycle but no active one | Show most recent published cycle results |
| Active cycle but not yet FORM_ACTIVE | "A review cycle has been launched. Form filling will begin on [date]." |
| Published results with "Insufficient Data" | "Results not available — insufficient reviewer data for this cycle." |

---

## 5. TM Dashboard

**Context:** TM sees own data + direct reports' data. Dual perspective: reviewee + team leader.

### 5.1 During Active Cycle (FORM_ACTIVE)

| Section | Functional Requirement |
| --- | --- |
| **Own Pending Actions** | Same as IC — self-feedback + colleague feedback pending work with counter |
| **Team Progress** (if visibility allows) | Per direct report: name, self-feedback status (Submitted / Pending), colleague feedback completion (X of Y submitted). Overall team completion percentage. **Status data only — no form content.** |

### 5.2 During FORM_CLOSED

| Section | Functional Requirement |
| --- | --- |
| **Own Status** | Same as IC FORM_CLOSED view |
| **Team Completion Summary** | "Your team: X of Y forms submitted." If visibility config allows after-filling access: team members' result labels may be visible. |

### 5.3 After Publish — My Results Tab

Same as IC published dashboard (Section 4.3). TM views their own 360 results with labels only.

### 5.4 After Publish — My Team Tab

| Section | Functional Requirement | Score Format |
| --- | --- | --- |
| **Team Overview** | All direct reports listed. Each row: name, designation, final label (color-coded badge). Sortable by name. | Labels only |
| **Individual Drill-down** | Click any team member → expands to: competency labels, reviewer-category labels, self-vs-360 gap (labels), anonymized comments | Labels only |
| **Team Competency Summary** | Aggregate competency view across team. Each competency shows team-level label. Identifies which competencies are team strengths vs areas for improvement. **Value:** Reveals team-wide capability gaps. If the entire team scores low on "Innovation," it's a training investment decision, not individual feedback. | Labels only (aggregated internally, label derived from team average) |
| **Self vs 360 Gap (Per Team Member)** | For each direct report: their self-assessment label vs their 360 label. Helps TM identify team members with perception gaps. **Value:** Large gaps often predict disengagement or surprise in performance conversations. TM can proactively coach self-awareness before it becomes a problem. | Labels only |
| **Team Label Distribution** | Count of team members at each label level. E.g., "Outstanding: 2, Significant: 5, Moderate: 3, Not Enough: 0, Insufficient Data: 1" **Value:** Identifies team health at a glance. If 80% are "Moderate Impact," the TM has a systemic coaching challenge, not isolated issues. | Counts per label |
| **Historical Trends (Team)** | Team aggregate label across past cycles. Per-member trend (labels). **First cycle:** "Trends will appear after your next completed cycle." | Labels only |
| **Download Team Reports** | Bulk action: download individual PDF reports for all direct reports | — |

### 5.5 Visual Specifications (TM Dashboard — After Publish)

#### 5.5.1 My Results Tab

Same visual specifications as IC Dashboard (Section 4.4). TM views their own results with identical chart types and formats.

#### 5.5.2 My Team Tab

| Section | Chart Type | X-Axis / Dimension | Y-Axis / Value | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Team Overview** | Table with label badges | Columns: Name, Designation, Final Label | N/A (tabular) | Each direct report listed with their name, designation, and a color-coded label badge in the final column | Sortable by name. Label badge = colored pill (e.g., blue pill "Significant Impact"). Not a chart — structured table. |
| **Individual Drill-down** | Expandable row / accordion panel | N/A | N/A | Clicking a team member row expands to show: competency horizontal bar chart, reviewer-category bar chart, self-vs-360 grouped bars, comments list | Same chart formats as IC dashboard for competency and reviewer category. All labels only. |
| **Team Competency Summary** | Radar / spider chart | Competency axes radiating from center | Label positions (inner to outer: Not Enough → Outstanding) | Single shape showing team-level label per competency (derived from team average). Highlights strongest and weakest competencies. | If > 6 competencies, switch to horizontal bar chart. Team average = numeric average of all direct reports' competency scores, mapped to label. |
| **Team Competency Summary (alt)** | Horizontal bar chart | Competency names (Y-axis) | Label categories (X-axis, color-coded) | Team-level label for each competency as a colored bar. Top 3 strengths and bottom 3 areas marked. | Sorted by label strength. Use when > 6 competencies or as a secondary view alongside radar. |
| **Self vs 360 Gap (Per Team Member)** | Grouped bar chart | Team member names (X-axis) | Label categories (Y-axis: Not Enough → Outstanding) | Two bars per team member: Self-assessment label vs 360 label. Gap highlighted by color difference. | Members sorted by gap size (largest gap first). Aligned labels = same color, misaligned = different colors. |
| **Team Label Distribution** | Donut chart | Label categories (segments) | Count of team members (segment size) | Each segment = one label level, sized by count. E.g., Outstanding: 2 (20%), Significant: 5 (50%), Moderate: 3 (30%). | Center of donut shows total team size. Segments colored with label colors. Legend shows label + count + percentage. |
| **Team Label Distribution (alt)** | Horizontal stacked bar chart | Single bar | Count of team members per label | One stacked bar showing label distribution as colored segments | Simpler than donut for small teams. Each segment labeled with count. |
| **Historical Trends (Team)** | Line chart (categorical Y-axis) | Cycle names (X-axis, chronological) | Label categories (Y-axis) | Team aggregate label plotted per cycle as connected points | Same format as IC historical trend. First cycle: single point with message. |
| **Historical Trends (Per Member)** | Multi-line chart | Cycle names (X-axis) | Label categories (Y-axis) | One line per team member showing their label trajectory across cycles. Legend maps line colors to member names. | Lines may overlap. Hover/tooltip reveals member name. Useful for spotting diverging or converging trends. |

### 5.6 Filters (My Team Tab)

| Filter | Functional Requirement |
| --- | --- |
| By Employee | Select specific direct report |
| By Competency | View specific competency labels across team |
| By Label | Filter team members by specific label (e.g., show only "Moderate Impact") |

### 5.7 What TM CANNOT See

| Restriction | Detail |
| --- | --- |
| Numeric scores | Never — for own results or team members |
| Reviewer identities | Never — cannot see who reviewed team members |
| Individual reviewer scores | Only aggregates by reviewer type (as labels) |
| Other teams' data | No access to other TMs' teams |
| Department-wide aggregates | HOD only |
| Org-wide data | Admin only |

**Data scope rule:** TM sees individual detail for **direct reports only**. Does NOT see data for indirect reports (reports of their reports).

---

## 6. HOD Dashboard

**Context:** HOD sees own data + full department data (including all sub-departments) + per-team breakdowns. Three perspectives: reviewee, TM manager, department leader.

> **Multi-Department & Sub-Department Support:** An HOD may manage multiple departments at any level in the hierarchy (see doc 02 §3.9). The dashboard includes a **Department Tree Selector** at the top. **Cascading visibility:** assigning an HOD to a department automatically grants visibility into ALL descendant sub-departments. For example, HOD of "Engineering" sees Engineering + Backend + Frontend + all teams underneath.

### 6.0 Department Tree Selector (Multi-Department HOD)

| Element | Detail |
| --- | --- |
| **Visibility** | Always shown for HOD. Shows as tree (expandable nodes) when department has sub-departments. |
| **Location** | Top of page, below cycle selector, above all content sections. |
| **Options** | "All My Departments" (default) + tree of managed departments with their sub-departments (e.g., "Engineering" → "Backend", "Frontend"). |
| **Default** | "All My Departments" selected on load — shows combined data across all managed departments and all their descendants. |
| **Behavior** | Selecting a parent department shows aggregated data for that department + all sub-departments. Selecting a leaf sub-department shows only that sub-department's data. Tree nodes are expandable/collapsible. |
| **Drill-down** | Clicking a department row in any data table navigates into that department, updating the selector. Breadcrumb trail shows: All → Engineering → Backend → API Team. |
| **Persistence** | Selection persists within the browser session. Resets to "All My Departments" on new login. |
| **Score rollup** | Parent department scores = weighted average of all employees in that department AND all descendant sub-departments. |

### 6.1 During Active Cycle (FORM_ACTIVE)

| Section | Functional Requirement |
| --- | --- |
| **Own Pending Actions** | Same as IC |
| **Department Progress** (if visibility allows) | Hierarchical breakdown: top-level shows each sub-department's completion rate, expandable to see per-team within each sub-department. Department-wide completion percentage rolls up from all descendants. **Status data only.** When "All My Departments" selected, shows per-department progress cards with drill-down into sub-departments. |

### 6.2 During FORM_CLOSED

| Section | Functional Requirement |
| --- | --- |
| **Own Status** | Same as IC |
| **Department Completion Summary** | Hierarchical completion: department-wide → sub-department → team completion counts. If visibility allows: department-level labels may be visible. When "All My Departments" selected, shows per-department summary cards with sub-department breakdown on expand. |

### 6.3 After Publish — My Results Tab

Same as IC published dashboard (Section 4.3). HOD views own 360 results with labels only.

### 6.4 After Publish — My Direct Reports Tab (TMs)

Same structure as TM's team view (Section 5.4), but the "team members" are the TMs who report directly to this HOD. All score formats are labels only.

### 6.5 After Publish — Department Tab

> When "All My Departments" is selected, the Department Tab shows a **cross-department summary** at the top (see §6.5.1), with the ability to drill into each individual department below.

| Section | Functional Requirement | Score Format |
| --- | --- | --- |
| **Department Overview** | All employees in this department AND all sub-departments listed. Each row: name, designation, sub-department (full path breadcrumb), team (TM name), final label (color-coded badge). Sortable by name, sub-department, team, label. Filterable by sub-department via tree dropdown. | Labels only |
| **Sub-Department Breakdown** | Expandable tree view: each sub-department shows its aggregate label, employee count, and completion rate. Click to drill into that sub-department. Scores roll up: parent = weighted avg of all descendants. **Value:** Instantly see which sub-department is underperforming without manually checking each one. | Labels only |
| **Manager-wise View** | Grouped by TM. Each group shows: TM name, team-level label (derived from team average), team members with individual labels. Can scope to specific sub-department. **Value:** Surfaces management effectiveness differences. If Team A consistently outperforms Team B under different TMs, it reveals leadership quality gaps. | Labels only |
| **Department Competency Analysis** | Aggregate competency view across entire department (including all sub-departments). Each competency shows department-level label. Identifies top 3 strengths and bottom 3 areas for improvement. Can scope to a specific sub-department for focused analysis. **Value:** Drives department-level training investment. A department-wide "Moderate" in Leadership signals a structural capability gap requiring targeted development programs. | Labels only |
| **Label Distribution (Department)** | Count of employees at each label level across the department and all sub-departments. Optional: toggle to see breakdown per sub-department as grouped bars. | Counts per label |
| **Self vs 360 Gap Analysis** | Department-wide pattern (including sub-departments): how many employees have self-assessment labels that align vs diverge from their 360 labels. Shows if employees generally over-rate or under-rate themselves. | Labels + counts |
| **Individual Drill-down** | Click any department employee → full breakdown: competency labels, reviewer-category labels, self-vs-360 gap, anonymized comments | Labels only |
| **Comparative View** | Compare any 2 sub-departments or teams within the department tree side-by-side: team labels, competency labels, label distributions. **Value:** Enables equitable resource allocation and identifies management effectiveness patterns. Sub-departments with more "Not Enough Impact" employees may need additional support, restructuring, or leadership coaching. | Labels only |
| **Historical Trends (Department)** | Department aggregate label across past cycles (includes all sub-departments). Per-sub-department trend lines. **First cycle:** current data only with "First cycle" message. | Labels only |
| **Download Department Report** | Generate department summary PDF (includes sub-department breakdown section) | — |

#### 6.5.1 Cross-Department Summary (Multi-Department HOD, "All My Departments" View)

When HOD manages multiple departments and has "All My Departments" selected:

| Section | Functional Requirement | Score Format |
| --- | --- | --- |
| **Department Cards** | One summary card per managed top-level department: department name, sub-department count, total employee count (including descendants), department-level label (color-coded), completion rate. Click card to drill into that department's sub-department tree. | Labels only |
| **Cross-Department Competency Comparison** | Side-by-side competency labels across all managed departments. Identifies competencies where departments diverge. Can expand any department to see sub-department level breakdown. | Labels only |
| **Cross-Department Label Distribution** | Stacked bar chart or side-by-side donuts showing label distribution per managed department (including sub-department employees in parent totals). | Counts per label |
| **Combined Employee List** | All employees across all managed departments and sub-departments in one view. "Department" column shows full path (e.g., "Engineering/Backend/API Team"). Sortable/filterable by department path, sub-department. | Labels only |
| **Cross-Department Historical Trends** | Per-department trend lines across cycles (parent department includes all descendant data). | Labels only |

### 6.6 Visual Specifications (HOD Dashboard — After Publish)

#### 6.6.1 My Results Tab

Same visual specifications as IC Dashboard (Section 4.4). HOD views their own results with identical chart types.

#### 6.6.2 My Direct Reports Tab (TMs)

Same visual specifications as TM's My Team Tab (Section 5.5.2). HOD sees their direct reporting TMs with identical chart types and formats.

#### 6.6.3 Department Tab

| Section | Chart Type | X-Axis / Dimension | Y-Axis / Value | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Department Overview** | Table with label badges | Columns: Name, Designation, Team (TM name), Final Label | N/A (tabular) | All department employees listed with color-coded label badges. Sortable by name, team, label. | Same table format as TM team overview but includes "Team" column. Filter and sort by any column. |
| **Manager-wise View** | Grouped table / accordion | Group header: TM name, Team label | N/A (tabular) | Employees grouped by their TM. Each group shows: TM name, team aggregate label (colored badge), team members listed below with individual labels. | Expandable/collapsible groups. Team-level label badge on group header. |
| **Department Competency Analysis** | Horizontal bar chart | Competency names (Y-axis) | Label categories (X-axis, color-coded) | Department-level label for each competency. Top 3 strengths highlighted with green indicator, bottom 3 areas highlighted with amber indicator. | Sorted by label strength. Department competency average = numeric average of all dept employees' competency scores, mapped to label. |
| **Department Competency Analysis (alt)** | Radar / spider chart | Competency axes radiating from center | Label positions (inner to outer) | Single shape for department-wide competency profile. Visually shows balance or imbalance across competencies. | Best for ≤ 6 competencies. Complementary to bar chart. |
| **Label Distribution (Department)** | Donut chart | Label categories (segments) | Count of employees (segment size) | Each segment = one label level with count and percentage. Center shows total department employee count. | Same format as TM team distribution but for entire department. Colored by label colors. |
| **Label Distribution by Team** | Stacked bar chart | Team names / TM names (X-axis) | Count of employees (Y-axis) | Each team shown as a stacked bar with colored segments for each label level. Allows visual comparison of team distributions. | Useful for comparing which teams have more "Outstanding" vs "Moderate" employees. Bars stacked by label order. |
| **Self vs 360 Gap Analysis** | Horizontal bar chart | Department summary (single view) | Count of employees (Y-axis for each category) | Three categories: "Over-rates self" (self > 360), "Aligned" (self ≈ 360), "Under-rates self" (self < 360). Bar for each with employee count. | "Aligned" = self and 360 map to same label. "Over/Under" = labels differ. Helps HOD assess department-wide self-awareness. |
| **Self vs 360 Gap (Per Employee)** | Grouped bar chart | Employee names (X-axis, scrollable) | Label categories (Y-axis) | Two bars per employee: self-assessment label vs 360 label. Sorted by gap size. | Same format as TM's per-member gap view. Scrollable if many employees. |
| **Comparative View (2 Teams)** | Side-by-side radar charts OR grouped bar chart | Competency axes (radar) or Competency names (Y-axis for bar) | Label positions | Two teams compared: overlaid shapes on radar, or grouped bars with Team A vs Team B per competency. | HOD selects two teams from dropdown. Delta indicators show where teams diverge. |
| **Comparative View — Distribution** | Side-by-side donut charts | Label categories (segments) | Count per label | Two donut charts placed side by side, one per team. Same color scheme, same sizing scale. | Quick visual comparison of team health distributions. |
| **Historical Trends (Department)** | Line chart | Cycle names (X-axis, chronological) | Label categories (Y-axis) | Department aggregate label plotted per cycle. Connected line shows department trajectory. | First cycle: single point. Same format as lower-level trend charts. |
| **Historical Trends (Per Team)** | Multi-line chart | Cycle names (X-axis) | Label categories (Y-axis) | One line per team showing team-level label trajectory across cycles. Legend maps line colors to team names. | Useful for HOD to compare team trajectories over time. |
| **Individual Drill-down** | Expandable panel (same as TM drill-down) | N/A | N/A | Clicking any employee shows: competency bar chart, reviewer-category bar chart, self-vs-360 bars, question drill-down, comments. All labels only. | Same chart formats as IC after-publish dashboard. |

### 6.7 Filters (Department Tab)

| Filter | Functional Requirement |
| --- | --- |
| By Department | Select specific managed department (multi-department HOD only, shown when "All My Departments" is active) |
| By Team / Manager | Select specific TM's team |
| By Role (TM/IC) | Filter by employee role group |
| By Employee | Search and select specific person |
| By Competency | View specific competency across department |
| By Experience | Filter by date of joining range or years of experience |
| By Label | Filter by specific label level |

### 6.8 What HOD CANNOT See

| Restriction | Detail |
| --- | --- |
| Numeric scores | Never — for anyone in any view |
| Reviewer identities | Never |
| Individual reviewer scores | Only aggregates by reviewer type (as labels) |
| Departments not assigned to them | No access to departments the HOD does not manage |
| Org-wide aggregates | Admin only |

**Data scope rule:** HOD sees individual detail for **all employees in their managed department(s)**. The managed departments are defined by the `department_heads` mapping (see doc 02 §3.9). An HOD may manage one or multiple departments. They do NOT see employees in departments they do not manage.

---

## 7. CXO / HR Admin Dashboard

**Context:** Admin sees everything. Largest and most feature-rich dashboard. Unrestricted data access with full numeric + label views.

### 7.1 During LAUNCHED State

| Section | Functional Requirement |
| --- | --- |
| **Cycle Status Card** | Cycle name, state badge (LAUNCHED), launch date, tentative timeline overview |
| **Reviewer Mapping Summary** | Total employees mapped, total reviewer assignments, validation status (any employees missing reviewers). "Edit Mappings" link returns to wizard Step 6. |
| **Timeline Preview** | Gantt-style visualization of upcoming stages with dates |
| **Open Forms Action** | Prominent "Open Forms" button to transition to FORM_ACTIVE. Enabled only when launch date is today or past. |
| **Quick Stats** | Employee count by group, reviewer count by type, total forms that will be generated |

> **Purpose:** The LAUNCHED state dashboard gives Admin a verification window to review the cycle setup before opening forms. Admin can check mappings, timeline, and readiness before making forms live.

### 7.2 During Active Cycle (FORM_ACTIVE + FORM_CLOSED)

Admin monitoring experience is defined in doc 04, Section 5. Summary:

| State | Dashboard Focus |
| --- | --- |
| FORM_ACTIVE | Org-wide progress monitoring: completion rates by department, group, employee. Send reminders. Export progress. **No form content visible (status only).** |
| FORM_CLOSED | All calculated scores visible (numeric + label). Progress stats + override actions (Fill on Behalf, Reopen). Pre-publish review. |

### 7.3 After Publish — Org Overview Tab

| Section | Functional Requirement | Score Format |
| --- | --- | --- |
| **Org 360 Summary** | Total employees reviewed, org average score, org average label, score distribution, participation rate (submitted / assigned). | Numeric + Label (togglable) |
| **Department Comparison** | Hierarchical department tree (expandable). Top level shows root departments. Each row: department name (indented by level), HOD name, sub-department count, employee count (including descendants), average score, average label, label distribution. Expand any department to see sub-departments inline. Sortable by any column within each level. | Numeric + Label |
| **Cross-Department Competency Comparison** | For each competency: which departments/sub-departments are strong (higher labels/scores) and which are weak. Heatmap supports drill-down: click a department cell to expand sub-departments. Identifies org-wide and department-level competency gaps. | Numeric + Label |
| **Org Score Distribution** | Distribution of all employees across the label categories. Admin can toggle to numeric histogram/bell curve view. | Both views available |
| **Top Performers** | Top N employees by score. Configurable N (default: 10). Shows: name, department, designation, score, label. **Admin-only — highly sensitive.** | Numeric + Label |
| **Employees Needing Attention** | Bottom N employees by score OR employees with largest self-vs-360 gaps. Configurable N. **Admin-only.** | Numeric + Label |
| **Self vs 360 Gap (Org-wide)** | Organization-wide self-perception analysis. Per-department gap comparison (expandable to sub-departments): which departments/sub-departments have employees who over-rate vs under-rate themselves. | Numeric + Label |
| **Reviewer Type Breakdown (Org-wide)** | Aggregate scores broken down by reviewer type label (Peer, Reporting Manager, Subordinate, Cross-functional, CXO, Custom). Shows: average score per reviewer type across the entire organization. **Value:** Reveals systematic patterns — e.g., "Peers consistently rate higher than Reporting Managers" or "Cross-functional reviewers are stricter." | Numeric + Label |
| **Reviewer Type × Department Heatmap** | Heatmap with departments on Y-axis (expandable tree — click to show sub-departments) and reviewer types on X-axis. Each cell shows average score from that reviewer type in that department. Parent department cells aggregate all descendants. Identifies departments/sub-departments where specific reviewer types diverge from norms. | Numeric + Label |
| **Reviewer Participation Stats** | Org-wide: total forms assigned, submitted, missed. Department-wise participation rates (expandable to sub-department level). | Counts + percentages |
| **Historical Trends (Org)** | Org average score/label across past cycles. Per-department trend lines (can toggle to see sub-department trends within a department). **First cycle:** current data with "First cycle" message. | Numeric + Label |

### 7.4 Department Drill-down

Click any department in Org Overview → Full department view with sub-department tree, identical to HOD's Department Tab (Section 6.5) **but with full data access.** Breadcrumb navigation shows: Org → Engineering → Backend → API Team. Can drill down to any sub-department level:

| Additional Admin Capability | Detail |
| --- | --- |
| Numeric scores visible | All scores shown as numeric + label (not just labels) |
| Reviewer identities visible | Admin sees who reviewed whom |
| Individual reviewer scores | Each reviewer's individual average visible |
| Comments with attribution | Admin sees which reviewer wrote which comment |

### 7.5 Employee Drill-down

Click any employee from any view → Full individual detail with NO anonymity restrictions:

| Data Point | What Admin Sees |
| --- | --- |
| Final score | Numeric + label |
| Self-assessment score | Numeric + label |
| Competency scores | Numeric + label per competency |
| Reviewer-category scores | Numeric + label per reviewer type |
| Per-reviewer scores | Each reviewer: name, type, individual average score |
| Per-question scores | Average rating per question across all reviewers |
| All comments | Full text with reviewer attribution (name + type) |
| Self vs 360 gap | Numeric comparison |
| Self vs department average | Numeric comparison |

### 7.6 Visual Specifications (CXO/Admin Dashboard — After Publish)

> **Note:** All CXO/Admin charts show numeric values by default. A **single global toggle switch** is located in the dashboard header (next to the cycle selector dropdown). Default: "Numeric + Label." When toggled to "Label Only," ALL charts across ALL dashboard sections switch from numeric Y-axes to categorical label Y-axes, and numeric values on bars/points are replaced by label text. The toggle state persists within the browser session. This is a display preference — it does not affect underlying data.

#### 7.5.1 Org Overview Tab

| Section | Chart Type | X-Axis / Dimension | Y-Axis / Value | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Org 360 Summary** | KPI card row (4 cards) | N/A | N/A | Card 1: Org average score + label (e.g., "3.15 — Significant Impact"). Card 2: Total employees reviewed (count). Card 3: Participation rate (percentage). Card 4: Label distribution mini donut. | Top-of-page summary. Cards are not charts — they are metric displays. Mini donut is a small inline chart within Card 4. |
| **Department Comparison** | Horizontal bar chart (expandable tree) | Department names (Y-axis, sorted by score, indented by level) | Average score (X-axis, numeric scale 1.0–4.0) | Top-level departments as horizontal bars. Click expand icon to show sub-departments as nested bars below. Bar colored by corresponding label. Score value displayed at bar end. Parent scores include all descendants. | Sortable by score, name, or employee count. Clicking a department name drills into department view. Expand icon shows sub-department bars inline. |
| **Department Comparison (alt)** | Grouped bar chart | Department names (X-axis) | Average score (Y-axis, 1.0–4.0) | Vertical bars per department. Bar colored by label. Score value on top. | Use when ≤ 8 departments for readability. For > 8, prefer horizontal bar chart. Shows top-level by default; filter to expand a specific department's sub-departments. |
| **Cross-Department Competency Comparison** | Heatmap (expandable rows) | Competency names (X-axis) | Department names (Y-axis, expandable tree) | Each cell colored by the competency's label color for that department. Cell text shows score (e.g., "3.45"). Color intensity = score strength. Click expand on any department row to show sub-department rows. | Quickly identifies which departments/sub-departments are strong/weak in which competencies. Green-to-red gradient within label color ranges. |
| **Cross-Department Competency (alt)** | Grouped bar chart | Competency names (X-axis) | Score (Y-axis, 1.0–4.0) | Multiple bars per competency (one per department). Color-coded by department. | Useful for comparing 2–4 departments on specific competencies. For all departments, heatmap is clearer. |
| **Org Score Distribution** | Histogram | Score ranges in bins (X-axis, e.g., 1.0–1.5, 1.5–2.0, ..., 3.5–4.0) | Employee count (Y-axis) | Distribution of all employees across score bins. Each bin colored by the label it maps to. Overlay: bell curve / normal distribution line. | Shows shape of org distribution — skewed, bimodal, etc. Label color applied per bin. Admin can toggle to label-based view (see below). |
| **Org Score Distribution (label view)** | Horizontal stacked bar chart (single bar) | Label categories | Employee count per label | One stacked bar showing how many employees fall in each label category. Segments colored by label. | Toggle view — simpler than histogram. Shows proportion at each label. |
| **Top Performers** | Ranked table | Columns: Rank, Name, Department, Designation, Score, Label | N/A (tabular) | Top N employees sorted by score (descending). N configurable (default 10). Each row has color-coded label badge. | Highly sensitive — admin-only. Configurable N. No chart — just ranked list with score/label badges. |
| **Employees Needing Attention** | Ranked table | Columns: Name, Department, Designation, Score, Label, Self-vs-360 Gap | N/A (tabular) | Bottom N employees by score OR employees with largest self-vs-360 gaps. Configurable N and sort criterion. | Admin-only. Flag icon for employees with > 1 label gap between self and 360. Red color coding for lowest scores. |
| **Self vs 360 Gap (Org-wide)** | Grouped bar chart | Department names (X-axis) | Score difference (Y-axis, can be negative for under-raters) | Two bars per department: average self-score vs average 360-score. Or: single bar showing the delta (positive = over-rates, negative = under-rates). | Positive delta = department tends to over-rate. Negative = under-rate. Zero line in middle. Color: green for aligned (small gap), amber for moderate gap, red for large gap. |
| **Self vs 360 Gap (alt)** | Scatter plot | 360 score (X-axis, 1.0–4.0) | Self-assessment score (Y-axis, 1.0–4.0) | Each employee plotted as a dot. Diagonal line = perfect alignment. Dots above line = over-raters, below = under-raters. | Color dots by department. Density patterns reveal org-wide self-awareness trends. Hover shows employee name. |
| **Reviewer Type Breakdown (Org)** | Grouped horizontal bar chart | Reviewer type labels (Y-axis: Peer, RM, Subordinate, Cross-fn, CXO, Custom) | Average score (X-axis, 1.0–4.0) | One bar per reviewer type showing org-wide average score from that type. Bar colored by label. Score at bar end. | Sorted by score. Helps identify systematic reviewer-type biases. Reviewer types with < 5 data points flagged. |
| **Reviewer Type × Department** | Heatmap | Reviewer type labels (X-axis) | Department names (Y-axis) | Each cell colored by label color for that reviewer type's average in that department. Cell text shows score. | Green-to-red gradient. Quickly surfaces departments where specific reviewer types diverge from org norms. |
| **Reviewer Participation Stats** | Stacked bar chart | Department names (X-axis) | Form count (Y-axis) | Each department bar split into: Submitted (green), Missed (red), In Progress (amber at time of FORM_CLOSED). | Shows participation health per department. Total bar height = total assigned forms. |
| **Historical Trends (Org)** | Line chart (numeric Y-axis) | Cycle names (X-axis, chronological) | Average score (Y-axis, 1.0–4.0) | Org average score plotted per cycle. Connected line shows org trajectory. Background bands colored by label ranges. | Y-axis has score scale with label range bands as colored background (e.g., 3.50–4.00 band in green). First cycle: single point. |
| **Historical Trends (Per Department)** | Multi-line chart | Cycle names (X-axis) | Average score (Y-axis, 1.0–4.0) | One line per department showing score trajectory over cycles. Legend maps line colors to departments. | Filterable: admin can select/deselect departments. Same label-range background bands as org trend. |

#### 7.5.2 Department Drill-Down

When Admin clicks into a department from Org Overview, the charts are identical to HOD's Department Tab (Section 6.6.3) **with these differences:**

| Difference | HOD View | Admin View |
| --- | --- | --- |
| Bar chart Y-axis | Label categories (categorical) | Score values (numeric 1.0–4.0) with label markers |
| Table score column | Label badge only | Score number + label badge |
| Heatmap values | Label text only | Score numbers with label colors |
| Additional chart: Per-reviewer breakdown | Not available | Horizontal bar chart per employee showing each reviewer's score (reviewer name on Y-axis, score on X-axis) |

#### 7.5.3 Employee Drill-Down

| Section | Chart Type | X-Axis / Dimension | Y-Axis / Value | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Score Summary Card** | KPI card | N/A | N/A | Final score + label, self-score + label, reviewer count, participation rate | Top of drill-down. Score prominent with label badge. |
| **Competency Scores** | Horizontal bar chart | Competency names (Y-axis) | Score (X-axis, 1.0–4.0) | Bar per competency reaching their average score. Bar colored by label. Score value at bar end. | Sorted by score. Expandable: click competency → per-question view. |
| **Per-Question Scores (nested)** | Horizontal bar chart (indented) | Question text (Y-axis, truncated) | Score (X-axis, 1.0–4.0) | Per-question average score across all reviewers. Bar colored by label. | Appears when competency row is expanded. Sorted by score within competency. |
| **Reviewer Category Scores** | Horizontal bar chart | Reviewer type (Y-axis) | Score (X-axis, 1.0–4.0) | Each reviewer type's aggregate score. Bar colored by label. Count of reviewers in parentheses. | E.g., "Manager (1): 3.20", "Peers (2): 3.27" |
| **Per-Reviewer Scores** | Horizontal bar chart | Reviewer names (Y-axis) | Score (X-axis, 1.0–4.0) | Each individual reviewer's overall average. Reviewer type shown in parentheses. Admin-only. | E.g., "Kshama Patel (RM): 3.20". Sorted by score. |
| **Per-Reviewer Per-Question Matrix** | Heatmap / matrix | Question IDs or text (X-axis) | Reviewer names (Y-axis) | Each cell = reviewer's rating on that question. Cell colored by label color. Grouped by competency columns. | Full scoring matrix visible to Admin. Hover shows question text, rating, label. |
| **Self vs 360 Comparison** | Grouped horizontal bar chart | Competency names (Y-axis) | Score (X-axis, 1.0–4.0) | Two bars per competency: self-score vs 360-score. Delta indicator between bars. | Numeric version of IC's self-vs-360 chart. Shows exact score gap. |
| **Self vs Department Average** | Grouped horizontal bar chart | Competency names (Y-axis) | Score (X-axis, 1.0–4.0) | Two bars per competency: employee score vs dept average. | Same as IC's view but with numeric values. |
| **Comments** | Text list with attribution | N/A | N/A | Each comment shown with reviewer name and type. | Admin sees full attribution. Grouped by reviewer type. |

### 7.7 Filters (Org Overview)

| Filter | Functional Requirement |
| --- | --- |
| By Department / HOD | Select department or HOD |
| By Team / Manager | Select TM |
| By Role (IC/TM/HOD) | Filter by role group |
| By Individual Employee | Search by name or employee ID |
| By Competency | View specific competency across org |
| By Experience | Date of joining range / years of experience |
| By Score Range | Label filter or numeric range filter |
| By Reviewer Count | Minimum/maximum reviewer count |
| By Participation Status | Full participation / partial / no reviewers |

### 7.8 Admin-Only Dashboard Capabilities Summary

| Capability | Detail |
| --- | --- |
| Toggle numeric/label view | Switch between label-only and numeric+label for all dashboard views |
| Reviewer identity access | See who reviewed whom, with names |
| Individual reviewer scores | See each reviewer's average for each reviewee |
| Comments with attribution | See which reviewer wrote which comment |
| Top/Bottom performer lists | Ranked employee lists (sensitive, admin-only) |
| Cross-department comparisons | Full org-wide analytics |
| Reviewer type breakdown | Org-wide scores by reviewer type (Peer, RM, Subordinate, etc.) + reviewer type × department heatmap |
| Comparison Builder | Flexible comparison tool (see Section 8) |
| All report generation | Individual, department, org PDFs + CSV export |
| No scope restrictions | Can drill into any employee, team, department |

---

## 8. Comparison Analytics (CXO/Admin Only)

**Purpose:** Provides Admin with powerful comparison tools to analyze performance data across different organizational dimensions.

### 8.1 Predefined Comparison Views

Quick-access comparison views for the most common analysis patterns:

| View | Entity 1 | Entity 2 | What's Compared |
| --- | --- | --- | --- |
| **Individual vs Department** | Selected employee | Their department average | Overall score, competency scores, label, self-vs-360 gap |
| **Individual vs Team** | Selected employee | Their team average | Overall score, competency scores, label |
| **Individual vs Organization** | Selected employee | Org-wide average | Overall score, competency scores, label |
| **Individual vs Individual** | Employee A | Employee B | Overall score, per-competency scores, reviewer-category scores, label distributions |
| **Team vs Team** | Team A (under TM A) | Team B (under TM B) | Team averages, competency profiles, label distributions, participation rates |
| **Team vs Department** | Selected team | Their department average | Team average vs department average, competency comparison |
| **Department vs Department** | Department A | Department B | Averages, competency profiles, label distributions, participation rates. Supports any level: top-level dept, sub-department, or team. |
| **Sub-Department vs Sub-Department** | Sub-dept A (within same parent) | Sub-dept B (within same parent) | Compare sibling sub-departments: Backend vs Frontend within Engineering. Averages, competency profiles, label distributions. |
| **Department vs Organization** | Selected department (any level) | Org-wide average | Department average (including all descendants) vs org average, competency comparison |

**How Predefined Views Work:**

```
Admin navigates to: Analytics → Comparisons → [Select View Type]
    ↓
System shows: Entity selection interface
    ├── "Individual vs Department": Admin picks an employee → system auto-selects their department
    ├── "Team vs Team": Admin picks two teams from dropdowns
    ├── "Department vs Department": Admin picks two departments
    └── etc.
    ↓
System displays: Side-by-side comparison view
    ├── Overall: Score + Label for each entity
    ├── Competency breakdown: Per-competency scores side by side
    ├── Label distribution: Counts per label for each entity
    ├── Participation: Reviewer completion rates for each entity
    └── Visual indicators: Highlights where entities differ significantly
```

### 8.2 Comparison Builder (Flexible)

**Purpose:** Admin builds custom comparisons beyond the predefined views. Supports any combination of entity types and comparison dimensions.

#### 8.2.1 Entity Types

| Entity Type | Selection Method | What It Represents |
| --- | --- | --- |
| Individual | Search by name / employee ID | One specific employee's scores |
| Team | Select TM from dropdown | All direct reports of a TM (aggregated) |
| Department | Select from department tree (any level — top-level, sub-department, or team) | All employees in that department AND all its descendants (aggregated) |
| Organization | Auto (no selection needed) | All employees in the cycle (aggregated) |
| Custom Group | Select from cycle groups (IC/TM/HOD/custom) | All employees in a specific cycle group (aggregated) |

#### 8.2.2 Comparison Flow

```
Step 1: Select Entity A
    ┌──────────────────────────────────────┐
    │ Entity Type: [Individual ▼]          │
    │ Select: [🔍 Search employee...]      │
    │         → Darshi Parikh selected     │
    └──────────────────────────────────────┘

Step 2: Select Entity B
    ┌──────────────────────────────────────┐
    │ Entity Type: [Department ▼]          │
    │ Select: [Engineering / Backend ▼]    │  ← tree selector, any level
    └──────────────────────────────────────┘

Step 3: Select Comparison Dimensions (multi-select)
    ☑ Overall Score
    ☑ Competency Breakdown
    ☐ Reviewer Category Breakdown
    ☑ Label Distribution
    ☐ Self vs 360 Gap
    ☑ Participation Rate

Step 4: View Results
    Side-by-side comparison with selected dimensions
```

#### 8.2.3 Comparison Dimensions

| Dimension | What's Shown | Availability |
| --- | --- | --- |
| Overall Score | Numeric score + label for each entity | All entity combinations |
| Competency Breakdown | Per-competency scores side by side | All entity combinations |
| Reviewer Category Breakdown | Per-reviewer-type scores (Peer, RM, Subordinate, Cross-fn, CXO, Custom) | All entity combinations (Individual: per-reviewer-type scores; Aggregate entities: avg score from each reviewer type) |
| Label Distribution | Count of employees at each label level | Entity with multiple employees (team, department, org, group) |
| Self vs 360 Gap | Difference between self-assessment and 360 score | Entities with self-feedback data |
| Participation Rate | Reviewer completion rates | All entity combinations |
| Historical Trend Comparison | Side-by-side trend across cycles | All entity combinations (requires 2+ published cycles) |
| Comment Themes | Aggregated comment patterns | Individual, Team, Department |

#### 8.2.4 Supported Comparison Combinations

| Entity A | Entity B | Supported? | Use Case |
| --- | --- | --- | --- |
| Individual | Individual | Yes | Compare two employees head-to-head |
| Individual | Team | Yes | How does this person compare to their team? |
| Individual | Department | Yes | How does this person compare to department average? |
| Individual | Organization | Yes | How does this person compare to org average? |
| Individual | Custom Group | Yes | How does this person compare to their role group? |
| Team | Team | Yes | Compare two TMs' teams |
| Team | Department | Yes | How does this team compare to department average? |
| Team | Organization | Yes | How does this team compare to org average? |
| Department | Department | Yes | Compare two departments |
| Department | Organization | Yes | How does this department compare to org average? |
| Organization | Organization | No | Only one org — no comparison possible |

#### 8.2.5 Comparison Output Format

For each selected dimension, the comparison view shows:

| Output Element | Detail |
| --- | --- |
| Side-by-side display | Entity A on left, Entity B on right |
| Numeric + Label | Scores shown as both numeric and label for Admin |
| Delta indicator | Difference between entities highlighted (e.g., "+0.45" or "1 label higher") |
| Visual emphasis | Significant differences highlighted (engineering/design decision for threshold) |
| Export | "Download Comparison" button — generates a comparison summary (format: engineering decision) |

### 8.3 Visual Specifications (Comparison Analytics)

#### 8.3.1 Predefined Comparison Views — Chart Types

| Comparison Dimension | Chart Type | X-Axis / Dimension | Y-Axis / Value | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Overall Score (side-by-side)** | Two KPI cards side by side | N/A | N/A | Entity A score + label (left card), Entity B score + label (right card). Delta displayed between cards (e.g., "+0.45"). | Delta colored: green if Entity A > B, red if A < B, grey if equal. Arrow indicator for direction. |
| **Competency Breakdown** | Grouped horizontal bar chart | Competency names (Y-axis) | Score (X-axis, 1.0–4.0) | Two bars per competency: Entity A (solid) vs Entity B (striped/lighter). Score at bar end. | Color: Entity A in primary color, Entity B in secondary. Delta annotation on each pair. Competencies sorted by largest gap first. |
| **Competency Breakdown (alt)** | Overlaid radar / spider chart | Competency axes radiating from center | Score (inner to outer: 1.0–4.0) | Two overlaid shapes: Entity A (solid fill, low opacity) vs Entity B (dashed line). | Best for ≤ 6 competencies. Shows overall shape alignment or divergence. Legend identifies entities. |
| **Reviewer Category Breakdown** | Grouped horizontal bar chart | Reviewer type labels (Y-axis: Peer, RM, Subordinate, Cross-fn, CXO, Custom) | Score (X-axis, 1.0–4.0) | Two bars per reviewer type for each entity being compared. Score at bar end. | Available for all entity combinations. For Individual: per-reviewer-type average. For aggregate entities: average score received from each reviewer type across all members. |
| **Label Distribution** | Side-by-side donut charts | Label categories (segments) | Employee count (segment size) | Entity A donut (left) and Entity B donut (right). Same color scheme, same sizing. Center shows total count. | Applicable only when entity has multiple employees (Team, Dept, Org). For Individual entities, shows single label badge instead. |
| **Label Distribution (alt)** | Stacked bar chart (side by side) | Entity names (X-axis: A, B) | Employee count (Y-axis) | Two stacked bars: each showing label distribution. Segments colored by label. | Better than donut for precise count comparison. Percentage labels on segments. |
| **Self vs 360 Gap** | Grouped bar chart | Entity names (X-axis) | Score delta (Y-axis, centered at 0) | Bar per entity showing average self-vs-360 score gap. Positive = over-rates, negative = under-rates. | Zero line in middle. Color: amber for gap > 0.5, green for gap ≤ 0.5. |
| **Participation Rate** | Side-by-side horizontal bar chart | Entity names (Y-axis) | Percentage (X-axis, 0–100%) | Each entity's participation rate as a bar. Bar segmented: Submitted (green) | Missed (red). | Participation = submitted forms / total assigned forms. |
| **Historical Trend Comparison** | Multi-line chart | Cycle names (X-axis, chronological) | Score (Y-axis, 1.0–4.0) | Two lines: Entity A vs Entity B across published cycles. Background bands colored by label ranges. | Available only when 2+ published cycles exist. Shows convergence/divergence over time. |

#### 8.3.2 Comparison Builder — Dynamic Chart Selection

When Admin builds a custom comparison, the chart type is selected automatically based on the comparison dimensions chosen:

| Dimension Selected | Automatic Chart Type | Reason |
| --- | --- | --- |
| Overall Score | KPI cards (side by side) | Simple single-value comparison needs large, clear display |
| Competency Breakdown | Grouped horizontal bar chart (default), radar chart (toggle) | Bar chart handles any number of competencies; radar available as toggle for ≤ 6 |
| Reviewer Category Breakdown | Grouped horizontal bar chart | Categorical comparison of reviewer types |
| Label Distribution | Side-by-side donut charts (default), stacked bar chart (toggle) | Visual proportion comparison |
| Self vs 360 Gap | Bar chart centered at zero | Shows direction and magnitude of gap |
| Participation Rate | Horizontal bar chart | Simple percentage comparison |
| Historical Trend | Multi-line chart | Time series comparison |
| Comment Themes | Word cloud or text summary (side by side) | Qualitative comparison — engineering may implement as keyword extraction |

### 8.4 Comparison Rules

| Rule ID | Rule | Detail |
| --- | --- | --- |
| CMP-01 | Admin/CXO only | Comparison tools are exclusively available to CXO and HR Admin roles |
| CMP-02 | Numeric format | All comparison data shown in numeric + label format |
| CMP-03 | Published data only | Comparisons use data from the current PUBLISHED cycle (or selected cycle if multiple published exist) |
| CMP-04 | "Insufficient Data" handling | Entities with insufficient data are flagged. Comparisons still shown but with a disclaimer. |
| CMP-05 | Individual comparison anonymity | Even in individual vs individual comparison, Admin sees reviewer identities. But this view should never be shared with non-Admin users. |
| CMP-06 | Aggregate calculation | Team/Department/Org aggregates exclude employees with "Insufficient Data" from the average calculation |

---

## 9. Reports & Export

### 9.1 Individual Employee PDF Report

**Who can generate:**

| Role | Scope |
| --- | --- |
| Admin | Any employee |
| HOD | Any employee in their department |
| TM | Direct reports only |
| IC | Their own report (if configured as available for IC in visibility settings) |

#### 9.1.1 Report Contents

| Section | Content | Score Format (IC/TM/HOD report) | Score Format (Admin report) |
| --- | --- | --- | --- |
| **Header** | Employee Name, Designation, Department, Cycle Name, Review Period | — | — |
| **Overall Score** | Final result with visual indicator (color-coded badge) | Label only | Numeric + Label |
| **Self vs 360 Comparison** | Side-by-side: self-assessment vs 360 result per competency | Labels only | Numeric + Label |
| **Self vs Department Average** | Comparison: employee's result vs department average per competency | Labels only | Numeric + Label |
| **Competency Breakdown** | Per-competency results. Identifies strongest and weakest competencies. | Labels only | Numeric + Label |
| **Reviewer Category Breakdown** | Results by reviewer type (Manager, Peer, Subordinate, etc.). No reviewer names. | Labels only | Numeric + Label |
| **Historical Trend** | Past cycles comparison. "First cycle" message if only one cycle exists. | Labels only | Numeric + Label |
| **Comments** | Anonymized reviewer comments, tagged by reviewer type only (e.g., "Peer: Great collaborator"). | Text | Text |
| **Footer** | Generated date, confidentiality notice: "This report is confidential. Distribution without authorization is prohibited." | — | — |

> **Key Rule:** Individual reports generated for/by IC, TM, or HOD roles ALWAYS show labels only — no numeric scores. Admin-generated reports show numeric + label.

#### 9.1.2 Report Anonymity Rules

| Rule ID | Rule | Detail |
| --- | --- | --- |
| RP-01 | Reviewer names NEVER appear in individual reports | Even Admin-generated reports don't show reviewer names in the standard individual report |
| RP-02 | Reviewer TYPE appears in category breakdown | "Manager: Significant Impact", "Peer average: Outstanding Impact" |
| RP-03 | Comments tagged by reviewer type | "Peer: Great work on the project" — not "Darshi Parikh: Great work" |
| RP-04 | Admin-only full-attribution version | Admin can generate a separate "Admin Internal" version with full reviewer names (clearly marked as not for distribution) |
| RP-05 | No numeric in IC/TM/HOD reports | Reports generated for or accessible to IC/TM/HOD contain labels only — consistent with the platform-wide rule |

### 9.2 Department Summary PDF Report

**Who can generate:** Admin (any department), HOD (their own department only)

#### 9.2.1 Report Contents

| Section | Content | Score Format (HOD report) | Score Format (Admin report) |
| --- | --- | --- | --- |
| **Header** | Department Name, HOD Name, Cycle Name, Review Period, Total Employees | — | — |
| **Department Score Summary** | Average result, label distribution (count per label), highest/lowest competencies | Labels + counts | Numeric + Label + counts |
| **Employee Table** | All department employees: Name, Designation, Team (TM name), Final Label | Labels only | Numeric + Label |
| **Manager-wise Breakdown** | Each TM's team: team label, team member labels | Labels only | Numeric + Label |
| **Competency Analysis** | Per-competency average across department. Top 3 and bottom 3 competencies. | Labels only | Numeric + Label |
| **Label Distribution Chart** | Visual distribution of employees across labels | Counts per label | Counts per label + numeric histogram |
| **Self vs 360 Gap Summary** | Department-wide pattern: average self label vs average 360 label | Labels | Numeric + Label |
| **Comments Summary** | Aggregated themes from reviewer comments. E.g., "Communication was mentioned as a strength by 65% of reviewers." Engineering may implement as keyword extraction or top N comments. | Text | Text |
| **Footer** | Generated date, confidentiality notice | — | — |

### 9.3 Organization Summary PDF Report

**Who can generate:** Admin only

#### 9.3.1 Report Contents

| Section | Content |
| --- | --- |
| **Header** | Organization Name, Cycle Name, Review Period, Total Employees, Total Reviewers |
| **Org Score Summary** | Overall average score (numeric + label), label distribution, participation rate |
| **Department Comparison Table** | Each department: Name, HOD, Employee Count, Average Score (numeric + label), Label Distribution |
| **Cross-Department Competency Comparison** | Which competencies are strongest/weakest in which departments |
| **Score Distribution (Org-wide)** | Numeric distribution / bell curve across entire org |
| **Participation Summary** | Total forms assigned, submitted, missed. Department-wise participation rates. |
| **Top Competencies (Org-wide)** | Top 5 and Bottom 5 competencies across the org |
| **Self vs 360 Gap (Org-wide)** | Organization-wide self-perception analysis |
| **Footer** | Generated date, "Strictly Confidential — For CXO/HR Leadership Only" |

> **Note:** Org report always shows numeric + label (it's Admin-only).

### 9.4 Visual Specifications (PDF Reports)

PDF reports include embedded charts rendered as static images. The chart types below apply to all report types.

#### 9.4.1 Individual Employee PDF Report — Charts

| Report Section | Chart Type (in PDF) | Description | IC/TM/HOD Version | Admin Version |
| --- | --- | --- | --- | --- |
| **Overall Score** | Color-coded label badge (large, centered) | Prominent display of final result | Label text + color circle | Score number + label text + color circle |
| **Self vs 360 Comparison** | Grouped horizontal bar chart | Per-competency side-by-side bars: self vs 360 | Label categories on X-axis | Score (1.0–4.0) on X-axis |
| **Self vs Department Average** | Grouped horizontal bar chart | Per-competency: employee vs department average | Label categories | Score (1.0–4.0) |
| **Competency Breakdown** | Horizontal bar chart | Each competency with colored bar to label/score position | Label categories, bar colored by label | Score (1.0–4.0), bar colored by label |
| **Competency Drill-Down (Questions)** | Horizontal bar chart (indented under each competency) | Per-question scores within each competency | Label categories | Score (1.0–4.0) |
| **Reviewer Category Breakdown** | Horizontal bar chart | Bar per reviewer type | Label categories | Score (1.0–4.0) |
| **Historical Trend** | Line chart | Label or score plotted across cycles | Categorical Y-axis (labels) | Numeric Y-axis (1.0–4.0) with label range bands |

#### 9.4.2 Department Summary PDF Report — Charts

| Report Section | Chart Type (in PDF) | Description |
| --- | --- | --- |
| **Department Score Summary** | KPI section (text + badge) | Average score/label, employee count, participation rate |
| **Competency Analysis** | Horizontal bar chart | Per-competency department-level scores/labels. Top 3 and bottom 3 highlighted. |
| **Label Distribution** | Donut chart (HOD) / Histogram (Admin) | HOD: donut with label-colored segments and counts. Admin: numeric histogram with label-colored bins + bell curve overlay. |
| **Employee Table** | Table | All employees with labels (HOD) or scores + labels (Admin) |
| **Self vs 360 Gap** | Grouped bar chart | Average self vs 360 scores. Single comparison bar pair. |

#### 9.4.3 Organization Summary PDF Report — Charts

| Report Section | Chart Type (in PDF) | Description |
| --- | --- | --- |
| **Org Score Summary** | KPI section | Overall score + label, participation rate, total reviewed |
| **Department Comparison** | Horizontal bar chart | Departments on Y-axis, average score on X-axis. Sorted by score. Colored by label. |
| **Cross-Department Competency** | Heatmap | Departments × Competencies grid. Cells colored by label, score values in cells. |
| **Score Distribution** | Histogram with bell curve overlay | Score bins on X-axis, employee count on Y-axis. Bins colored by label ranges. |
| **Participation Summary** | Stacked bar chart | Departments on X-axis, form counts on Y-axis (submitted/missed segments). |
| **Top/Bottom Competencies** | Horizontal bar chart | Top 5 and Bottom 5 competencies by org average. Colored by label. |

### 9.5 CSV Raw Data Export

**Who can generate:** Admin only

| Export Type | Contents |
| --- | --- |
| **Score Export** | All employees: Employee ID, Name, Department, Designation, TM, Role Group, Final Score (numeric), Final Label, Self Score (numeric), Self Label, Per-Competency Scores (numeric + label), Per-Reviewer-Category Scores (numeric + label), Reviewer Count |
| **Response Export** | All individual responses: Reviewee ID, Reviewee Name, Reviewer ID, Reviewer Name, Reviewer Type, Question ID, Question Text, Competency, Rating (numeric), Rating Label, Comment, Submitted At |
| **Completion Export** | All assignments: Reviewee ID, Reviewer ID, Reviewer Name, Reviewer Type, Assignment Status, Submitted At (or blank if missed) |

**Access Control:**

| Rule ID | Rule | Detail |
| --- | --- | --- |
| EX-01 | Admin only | CSV exports are exclusively available to CXO/HR Admin |
| EX-02 | Contains sensitive data | Exports include reviewer identities and numeric scores |
| EX-03 | Audit logged | Every export download is logged in the audit trail with: admin ID, export type, timestamp |
| EX-04 | Published cycles only | CSV export available only for PUBLISHED cycles (and FORM_CLOSED for admin preview) |

### 9.6 Report Generation Access Matrix

| Report Type | IC | TM | HOD | Admin |
| --- | --- | --- | --- | --- |
| Own individual PDF | Configurable (default: Yes) | Configurable (default: Yes) | Configurable (default: Yes) | Yes |
| Team member's individual PDF | No | Yes (direct reports only) | Yes (dept employees) | Yes (any employee) |
| Department summary PDF | No | No | Yes (own dept only) | Yes (any dept) |
| Organization summary PDF | No | No | No | Yes |
| Admin Internal (full attribution) PDF | No | No | No | Yes |
| CSV raw data export | No | No | No | Yes |

---

## 10. Historical Trends (Future-Ready Design)

### 10.1 Design Approach

Historical trend views are designed and built for Phase 1. They show meaningful comparative data only when 2+ PUBLISHED cycles exist. For the first cycle, they show the current data point with a clear empty-state message.

### 10.2 First Cycle Behavior (Empty State)

| View | First Cycle Display |
| --- | --- |
| IC: Historical Trends | "This is your first 360 review cycle. Trends will appear after future cycles are completed." Shows current cycle label as single data point. |
| TM: Team Trends | "Trends will appear after your next completed cycle." Shows current cycle team labels. |
| HOD: Department Trends | Same message. Shows current cycle department labels. |
| Admin: Org Trends | Same message. Shows current cycle org data (numeric + label). |
| Admin: Cycle Comparison | "Only one completed cycle exists. Comparison will be available after the next cycle." |

### 10.3 Multi-Cycle Behavior (2+ Published Cycles)

| View | What It Shows | Score Format (IC/TM/HOD) | Score Format (Admin) |
| --- | --- | --- | --- |
| **Individual Trend** | Employee's final label across all published cycles. Visual: labels plotted per cycle. | Labels per cycle | Numeric + Label per cycle |
| **Team Trend** | Team aggregate label across cycles. Per-member trend. | Labels | Numeric + Label |
| **Department Trend** | Department aggregate across cycles. Per-team breakdown over time. | Labels | Numeric + Label |
| **Org Trend** | Org aggregate across cycles. Per-department trend lines. | N/A (Admin only) | Numeric + Label |
| **Competency Trend** | Specific competency label/score over time (at any scope level). | Labels | Numeric + Label |
| **Cycle-over-Cycle Comparison** | Select 2 cycles. Side-by-side: label distributions, competency comparisons, participation rates. | N/A (Admin only) | Numeric + Label |

### 10.4 Visual Specifications (Historical Trends)

#### 10.4.1 IC/TM/HOD Trend Charts (Labels Only)

| View | Chart Type | X-Axis | Y-Axis | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Individual Trend** | Line chart (categorical Y-axis) | Cycle names (chronological, left to right) | Label categories (evenly spaced: Not Enough → Moderate → Significant → Outstanding) | Employee's final label plotted per cycle as points connected by a line. Each point colored by its label color. | Y-axis has 4 evenly spaced positions for labels. Line style: solid with circle markers. First cycle = single point (no connecting line). |
| **Team Trend** | Line chart (categorical Y-axis) | Cycle names (chronological) | Label categories | Team aggregate label plotted per cycle. | Same format as individual trend but for team-level data. |
| **Per-Member Trends** | Multi-line chart (categorical Y-axis) | Cycle names (chronological) | Label categories | One line per team member showing their label trajectory. Legend maps line colors to member names. | Filterable: TM can select/deselect members. Lines overlap if members share labels. Tooltip shows member name on hover. |
| **Department Trend** | Line chart | Cycle names | Label categories | Department aggregate label per cycle. | Same as team trend format. |
| **Per-Team Trends** | Multi-line chart | Cycle names | Label categories | One line per team in the department. Legend maps line colors to team names. | HOD can select/deselect teams. |
| **Competency Trend** | Multi-line chart | Cycle names | Label categories | One line per competency at the relevant scope level (self, team, dept). | Legend maps line colors to competency names. Filter by competency. |
| **First Cycle Empty State** | Single point on chart | Current cycle name (single X position) | Label category | One point with dashed placeholder line extending right with ghost markers for future cycles. | Message overlay: "Trends will appear after future cycles." Ghost area shows where future data will appear. |

#### 10.4.2 CXO/Admin Trend Charts (Numeric)

| View | Chart Type | X-Axis | Y-Axis | Data Represented | Notes |
| --- | --- | --- | --- | --- | --- |
| **Org Trend** | Line chart (numeric Y-axis) | Cycle names (chronological) | Score (1.0–4.0) | Org average score plotted per cycle. Line with circle markers. Score value annotated at each point. | Y-axis has numeric scale. Background bands colored by label ranges (3.50–4.00 green, 2.50–3.49 blue, etc.). |
| **Per-Department Trends** | Multi-line chart | Cycle names | Score (1.0–4.0) | One line per department. Legend maps line colors to departments. | Same background bands. Filterable. Hover shows dept name + score. |
| **Individual Trend (Admin)** | Line chart (numeric Y-axis) | Cycle names | Score (1.0–4.0) | Employee's final score plotted per cycle with score annotation. Background bands for label context. | Admin sees numeric on Y-axis; can toggle to label view (matches IC/TM/HOD format). |
| **Competency Trend (Admin)** | Multi-line chart | Cycle names | Score (1.0–4.0) | One line per competency. Score values annotated. | Background bands for label ranges. |
| **Cycle-over-Cycle Comparison** | Side-by-side grouped bar chart | Competency names or Label categories (X-axis) | Score or Count (Y-axis) | Two cycle's data shown side by side: competency scores, label distributions, participation rates. | Admin selects 2 cycles from dropdown. Uses same chart types as comparison analytics (Section 8.3). |

### 10.5 Data Matching Across Cycles

| Scenario | Behavior |
| --- | --- |
| Employee existed in both cycles | Show data points for both cycles. Connected in trend view. |
| Employee only in current cycle (new hire) | Trend starts from current cycle. "New in this cycle" indicator. |
| Employee in past cycle but not current | Past data shown. Current cycle shows gap: "Not included in this cycle." |
| Employee changed department between cycles | Show under current department. Past data still accessible in trend. |
| Employee changed role group between cycles | Show under current role. Trend notes: "Role changed in [cycle name]." |
| Competency added/removed between cycles | Only competencies present in both cycles are directly comparable. New competencies show "New" badge. Removed competencies show "Discontinued" badge. |
| Score-to-Label mapping changed between cycles | Labels may differ for the same score across cycles. Trend uses each cycle's own mapping. Note: "Label mapping differs between cycles." |

---

## 11. Privilege Matrix (Complete Reference)

### 11.1 Actions by Role and Cycle State

| Action | IC | TM | HOD | Admin | Cycle State |
| --- | --- | --- | --- | --- | --- |
| Fill self-feedback | Yes (own) | Yes (own) | Yes (own) | Yes (if CXO is a cycle participant — see doc 03 §4.8) | FORM_ACTIVE |
| Fill colleague feedback | Yes (assigned) | Yes (assigned) | Yes (assigned) | Yes (if assigned as a reviewer) | FORM_ACTIVE |
| Save form as draft | Yes | Yes | Yes | No | FORM_ACTIVE |
| Submit form | Yes | Yes | Yes | No | FORM_ACTIVE |
| View own completion counter | Yes | Yes | Yes | Yes | FORM_ACTIVE+ |
| View team completion status | No | Configurable | Configurable | Yes | FORM_ACTIVE+ |
| View dept completion status | No | No | Configurable | Yes | FORM_ACTIVE+ |
| View org completion status | No | No | No | Yes | FORM_ACTIVE+ |
| Send reminders | No | No | No | Yes | FORM_ACTIVE |
| Reopen submitted form | No | No | No | Yes | FORM_ACTIVE, FORM_CLOSED |
| Fill on Behalf | No | No | No | Yes | FORM_CLOSED |
| View own results (label) | No | No | No | Yes | FORM_CLOSED (Admin), PUBLISHED (others) |
| View team results (labels) | No | No | No | Yes | FORM_CLOSED (Admin), PUBLISHED (TM) |
| View dept results (labels) | No | No | No | Yes | FORM_CLOSED (Admin), PUBLISHED (HOD) |
| View org results (numeric) | No | No | No | Yes | FORM_CLOSED+ |
| Review ratings (exclude/override/DNC) | No | No | No | Yes | HR_REVIEW |
| Publish results | No | No | No | Yes | HR_REVIEW |
| Use Comparison Builder | No | No | No | Yes | PUBLISHED |
| Generate own PDF report | Configurable | Configurable | Configurable | Yes | PUBLISHED |
| Generate team PDF reports | No | Yes (direct reports) | Yes (dept) | Yes (any) | PUBLISHED |
| Generate dept PDF report | No | No | Yes (own dept) | Yes (any dept) | PUBLISHED |
| Generate org PDF report | No | No | No | Yes | PUBLISHED |
| Export CSV raw data | No | No | No | Yes | FORM_CLOSED+ |
| See reviewer identities | No | No | No | Yes | All states |
| See numeric scores | No | No | No | Yes | FORM_CLOSED+ |
| See comments with attribution | No | No | No | Yes | FORM_CLOSED+ |
| View audit trail | No | No | No | Yes | All states |

### 11.2 Data Access Scope by Role

| Role | Individual Data Scope | Aggregate Access | Raw Data Access | Score Format |
| --- | --- | --- | --- | --- |
| IC | Self only | None | None | Labels only |
| TM | Self + direct reports | Team aggregate | None | Labels only |
| HOD | Self + managed department(s) employees | Department aggregate(s) + per-team + cross-department (multi-dept HOD) | None | Labels only |
| CXO/Admin | All employees | All aggregates (org, dept, team) | Full (CSV export) | Numeric + Label |

---

## 12. Comparison Matrix: Role Capabilities at a Glance

| Capability | IC | TM | HOD | CXO/Admin |
| --- | --- | --- | --- | --- |
| **Data Scope** | Self | Self + Direct Reports | Self + Managed Department(s) | All Employees |
| **Score Format** | Labels only | Labels only | Labels only | Numeric + Label (togglable) |
| **Own Score Visibility** | Label only | Label only | Label only | Numeric + Label |
| **Others' Score Visibility** | None | Labels (direct reports) | Labels (department) | Numeric + Label (all) |
| **Competency View** | Own (labels) | Own + Team (labels) | Own + Dept (labels) | Org-wide (numeric) |
| **Comments Access** | Own (anonymous) | Own + Team (anonymous) | Own + Dept (anonymous) | All (with attribution) |
| **Reviewer Identity** | Never | Never | Never | Always |
| **Aggregate Analytics** | None | Team-level (labels) | Department-level (labels) | Org-level (numeric) |
| **Cross-scope Comparison** | Self vs Dept avg (labels) | Team member vs team avg (labels) | Team vs dept avg (labels) | Any vs Any (Comparison Builder) |
| **Report Generation** | Own PDF (if configured) | Own + Direct reports' PDFs | Own + Dept PDFs + Dept Summary | All reports + CSV export |
| **Historical Trends** | Own trend (labels) | Own + Team trend (labels) | Own + Dept trend (labels) | Org-wide trend (numeric) |
| **Top/Bottom Performers** | No | No | No | Yes |
| **Label Distribution View** | No | Team distribution | Dept distribution | Org distribution |
| **Self vs 360 Gap Analysis** | Own gap (labels) | Team members' gaps (labels) | Dept-wide gap (labels) | Org-wide gap (numeric) |
| **Filter Capabilities** | None | Employee, competency, label | Team, role, employee, competency, experience, label | All filters + reviewer count + participation |
| **Comparison Analytics** | None | None | None | Predefined views + Comparison Builder |

---

## 13. Business Rules

### 13.1 Dashboard Rules

| Rule ID | Rule |
| --- | --- |
| DB-01 | Each role's dashboard shows data only within their authorized scope |
| DB-02 | IC/TM/HOD dashboards display labels only — no numeric scores anywhere |
| DB-03 | CXO/Admin dashboard shows numeric + label with toggle capability |
| DB-04 | Aggregates (team average, department average) for IC/TM/HOD are derived from numeric averages internally but displayed as mapped labels |
| DB-05 | Employees with "Insufficient Data" are excluded from aggregate calculations but listed with "Insufficient Data" badge |
| DB-06 | If < 50% of employees in an aggregate group have valid scores, the aggregate itself shows "Insufficient Data" |
| DB-07 | Dashboard data is available only after the cycle reaches the appropriate state (PUBLISHED for most views) |
| DB-08 | Visibility configuration from the cycle wizard determines which configurable sections appear |
| DB-09 | HOD managing multiple departments sees all managed departments via department selector (doc 02 §3.9) |
| DB-10 | HOD "All My Departments" view aggregates data across managed departments; single department view filters to that department only |
| DB-11 | Dashboard access is controlled by permissions (doc 06). An employee without `dashboard.view_dept` permission cannot access department views even if they are an HOD in the group assignment |
| DB-12 | Reviewer type breakdown analytics show scores grouped by reviewer type labels (Peer, RM, Subordinate, Cross-fn, CXO, Custom) — available at CXO/Admin level |
| DB-13 | HR_REVIEW state: Admin sees HR Review Dashboard (doc 04 §7.3) instead of the standard FORM_CLOSED view. Rating adjustments are reflected in recalculated scores before publishing |

### 13.2 Report Rules

| Rule ID | Rule |
| --- | --- |
| RT-01 | Reports respect the same scope restrictions as dashboards (TM can only generate for direct reports, etc.) |
| RT-02 | Reports generated for/by IC/TM/HOD roles contain labels only — no numeric scores |
| RT-03 | Admin-generated reports contain numeric + label |
| RT-04 | Admin can generate a separate "Admin Internal" PDF with full reviewer attribution — clearly marked |
| RT-05 | CSV exports are Admin-only and always contain numeric scores + reviewer identities |
| RT-06 | Every report generation and CSV download is logged in the audit trail |
| RT-07 | Reports are available only for PUBLISHED cycles (Admin can preview in FORM_CLOSED) |

### 13.3 Comparison Rules

| Rule ID | Rule |
| --- | --- |
| CR-01 | Comparison analytics are CXO/Admin only |
| CR-02 | All comparison data shown in numeric + label format |
| CR-03 | Comparisons use data from PUBLISHED cycles only |
| CR-04 | "Insufficient Data" entities are flagged but comparisons still generated |
| CR-05 | Aggregates in comparisons exclude "Insufficient Data" employees |
| CR-06 | Reviewer Category Breakdown dimension is available for all entity combinations, not just Individual vs Individual |
| CR-07 | Reviewer type labels used in breakdowns match the labels assigned during cycle creation (Step 4) — Peer, Cross-Peer, Reporting Manager, Direct Report, Subordinate, CXO, Custom |

---

## 14. Edge Cases

### 14.1 Dashboard Edge Cases

| # | Scenario | Behavior |
| --- | --- | --- |
| 14.1.1 | TM has no direct reports in the cycle | "My Team" tab shows: "No team members were included in this cycle." |
| 14.1.2 | HOD's department has no employees in cycle | "Department" tab shows empty state. |
| 14.1.3 | Employee with "Insufficient Data" | Listed with "Insufficient Data" badge (no label, no color). Excluded from averages and distributions. |
| 14.1.4 | Department average when most employees have insufficient data | If < 50% of employees have valid scores: show "Insufficient Data" for department aggregate. |
| 14.1.5 | Employee transferred to new TM between FORM_ACTIVE and PUBLISHED | Results appear under current TM in published view. |
| 14.1.6 | Department restructured between cycles | Current org structure applies for current data. Past cycle data accessible under then-current structure in historical views. |
| 14.1.7 | TM promoted to HOD between cycles | Historical trend shows data under previous role. Current cycle data under current role. "Role changed" indicator. |
| 14.1.8 | Only 1 employee in a team/department | Team/department aggregate = that employee's score. No distribution possible. Note: "Based on 1 employee." |
| 14.1.9 | HOD manages multiple departments | Department selector appears. "All My Departments" shows cross-department summary cards and combined employee list. Per-department drill-down shows standard single-department views. |
| 14.1.10 | HOD removed from a department between FORM_ACTIVE and PUBLISHED | HOD loses access to that department's data in the dashboard. Only currently-assigned departments are visible. Audit trail records the change. |
| 14.1.11 | HOD assigned to a new department mid-cycle | HOD gains access to new department data. If the cycle is already PUBLISHED, HOD can see results for the newly assigned department. |
| 14.1.12 | Reviewer type has < 3 reviewers org-wide | Reviewer type breakdown still shown but flagged: "Based on < 3 reviewers. Results may not be statistically meaningful." |
| 14.1.13 | Ratings adjusted during HR_REVIEW | Dashboard scores reflect post-adjustment values. Original (pre-adjustment) scores are not visible on dashboards — only in HR Review Dashboard (doc 04 §7.3). |
| 14.1.14 | All reviewers of a specific type excluded during HR_REVIEW | Reviewer type breakdown shows "No data" for that type. Aggregate scores recalculated without excluded ratings. |

### 14.2 Report Edge Cases

| # | Scenario | Behavior |
| --- | --- | --- |
| 14.2.1 | Generate report for employee with Insufficient Data | Report generated with "Insufficient Data" label. No score charts. Comments: "No reviews were submitted." |
| 14.2.2 | Generate department report where all employees lack data | Report generated with "No scored employees" message. Participation stats still shown. |
| 14.2.3 | TM tries to generate report for non-direct-report | Access denied: "You can only generate reports for your direct reports." |
| 14.2.4 | HOD tries to generate report for employee in different department | Access denied. |
| 14.2.5 | Admin generates "Admin Internal" report for distribution | Report header clearly states: "ADMIN INTERNAL — NOT FOR DISTRIBUTION. Contains reviewer identities." |

### 14.3 Comparison Edge Cases

| # | Scenario | Behavior |
| --- | --- | --- |
| 14.3.1 | Compare two employees from different cycles | Not supported in Phase 1. Comparison uses current published cycle data only. |
| 14.3.2 | Compare team with only 1 member vs team with 20 | Allowed but flagged: "Team A has 1 member. Comparison may not be statistically meaningful." |
| 14.3.3 | Compare entity with "Insufficient Data" | Comparison generated but flagged: "{entity} has insufficient data. Results may not be reliable." |
| 14.3.4 | Compare reviewer type breakdown for entity with missing reviewer types | Missing types show "No data" placeholder. Comparison still shown for available types. |

---

## 15. Open Questions for Engineering

| # | Question | Context | Impact |
| --- | --- | --- | --- |
| 15.1 | For aggregate labels shown to IC/TM/HOD (e.g., "team average label"), should we compute the average and then map to label, or take the mode (most common label)? | Average-then-map: Team avg 3.1 → "Significant". Mode: 3 employees at "Outstanding", 2 at "Significant" → mode is "Outstanding". Different results. | Dashboard accuracy |
| 15.2 | For the "Comments Summary" in department/org PDF reports, should we implement keyword extraction or just list top N comments? | Keyword/theme extraction adds AI complexity. Listing top comments is simpler. | Report generation |
| 15.3 | For the Top/Bottom Performers admin view, what should N default to? | 5, 10, 20 are common choices. Smaller N reduces sensitivity risk. Should N be configurable per admin session? | Admin dashboard |
| 15.4 | Should score recalculation update dashboards in real-time or require a manual refresh? | Real-time updates are cleaner but more complex. Manual refresh is simpler. | Dashboard UX |
| 15.5 | ~~RESOLVED: Label-based trend charts use categorical Y-axis with evenly spaced label positions (see §10.4.1).~~ | — | — |
| 15.6 | Should the Comparison Builder support saving comparison presets (so Admin can re-run the same comparison quickly)? | Adds convenience but also complexity. | Comparison tool |
| 15.7 | Should department averages include or exclude employees with "Insufficient Data"? | Including them (as 0) skews averages down. Excluding them is more accurate but sample size drops. Recommended: exclude, show sample size. | Analytics accuracy |
| 15.8 | For historical trend matching, should we match by employee ID (stable) or by name (can change)? | Employee ID is the correct identifier. Name changes shouldn't break trends. | Historical trends |

---

## 16. Document Cross-References

| Topic | Document | Section |
| --- | --- | --- |
| Post-launch journey, form filling, admin overrides | 04-Post-Launch-Journey-Design.md | All |
| Score calculation formula (vertical + horizontal) | 04-Post-Launch-Journey-Design.md | Section 4 (§4.2 for formulas, §4.2.6 for worked example) |
| Data visibility rules per state | 04-Post-Launch-Journey-Design.md | Section 6 |
| Score visibility rules (labels vs numeric) | 04-Post-Launch-Journey-Design.md | Section 11.3 |
| Publishing flow | 04-Post-Launch-Journey-Design.md | Section 8 |
| Cycle creation wizard | 03-Cycle-Management-Design.md | Section 4 |
| Visibility configuration (Step 5) | 03-Cycle-Management-Design.md | Section 4.7 |
| Master modules (Rating Scale, Competency) | 03-Cycle-Management-Design.md | Section 3 |
| User management, roles, hierarchy | 02-User-Management-Design.md | All |
| Department head management (HOD multi-dept) | 02-User-Management-Design.md | Section 3.9 |
| Authentication (Email OTP), JWT strategy | 06-Auth-RBAC-Design.md | Sections 1–4 |
| Dynamic RBAC, permission model | 06-Auth-RBAC-Design.md | Sections 5–9 |
| HR Review phase, rating adjustments | 04-Post-Launch-Journey-Design.md | Section 7.3 |
| Rating scale defaults, anonymity rules | 01-Product-Requirements-Document.md | Sections 3.2, 3.4 |

---

## 17. Document History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 1.0 | March 2026 | Product Management | Initial document — split from combined post-launch doc. Covers dashboards, analytics, reports, comparisons, historical trends. |
| 1.1 | March 2026 | Product Management | Added visual chart specifications for all dashboard sections: IC (§4.4), TM (§5.5), HOD (§6.6), CXO/Admin (§7.5), Comparison Analytics (§8.3), Historical Trends (§10.4), PDF Reports (§9.4). Each section specifies chart type, axis definitions, data represented, and notes. Updated key design decision from "functional only" to "functional + visual specifications." |
| 2.0 | March 2026 | Product Management | HOD multi-department support: added department selector (§6.0), cross-department summary views (§6.5.1), updated HOD scope to managed department(s), updated filters and data scope rules. Reviewer type breakdown analytics: added org-wide reviewer type breakdown and reviewer type × department heatmap to CXO/Admin dashboard (§7.3), extended Reviewer Category Breakdown comparison dimension to all entity combinations (§8.2.3). HR_REVIEW state: added rating review action to privilege matrix (§11.1), updated publish action state. Permission-based access: added doc 06 dependency, DB-11 rule. New business rules DB-09–DB-13, CR-06–CR-07. New edge cases 14.1.9–14.1.14, 14.3.4. Updated cross-references with doc 06. |

---

**End of Document**
