# Super Supervisor — Product Requirements Document

**Version:** 0.1 (MVP)
**Status:** Draft
**Date:** 2026-02-19

---

## 1. Executive Summary

Healthcare revenue cycle and clinical operations teams manage enormous volumes of repetitive, rule-based tasks across dozens of disconnected portals and systems: updating demographics in EPIC, checking claim status at payor websites, verifying prior authorizations, and confirming eligibility. Today these tasks are done manually by human staff—slow, error-prone, and expensive.

**Super Supervisor** is a command-center interface that lets a single human oversee a fleet of software agents that execute these tasks automatically. A coordination layer called the **Digital Twin** manages the agents, distributes work, monitors progress, and escalates to the human supervisor only when genuinely human judgment or presence is required (MFA codes, CAPTCHA challenges, ambiguous data).

The result: one supervisor can oversee 10–50 agents simultaneously, multiplying throughput while maintaining accountability and auditability.

---

## 2. Problem Statement

| Pain Point | Current State | Impact |
|---|---|---|
| High task volume | Staff manually log into each portal per task | 4–8 min/task × thousands/day |
| Portal friction | MFA, CAPTCHA, session timeouts break automation | Agents fail silently or require constant babysitting |
| No visibility | Work queues are spreadsheets or ticket systems | Managers don't know real-time status |
| Failure opacity | Failed tasks buried in logs | Re-work discovered days later |
| Scalability ceiling | Humans have a 1:1 task ratio | Throughput scales only by headcount |

---

## 3. Solution Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    HUMAN SUPERVISOR                             │
│         (resolves MFA, CAPTCHA, ambiguous cases)               │
└───────────────────────────┬─────────────────────────────────────┘
                            │ views / intervenes via
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   SUPER SUPERVISOR UI                           │
│            Digital Twin Command Center                          │
└──────┬────────────────────┬──────────────────────┬─────────────┘
       │                    │                       │
       ▼                    ▼                       ▼
  Agent Roster         Task Queue              Intervention
  & Status             Management               Alerts
       │                    │                       │
       └────────────────────┼───────────────────────┘
                            │ manages
                            ▼
        ┌───────────────────────────────────────────┐
        │              DIGITAL TWIN ENGINE           │
        │  • Pulls tasks from queues                 │
        │  • Assigns tasks to capable agents         │
        │  • Monitors progress & health              │
        │  • Escalates interventions                 │
        │  • Records results & audit trail           │
        └───────────────────────────────────────────┘
                            │ dispatches to
          ┌─────────────────┼─────────────────────┐
          ▼                 ▼                     ▼
     ┌─────────┐      ┌─────────┐          ┌─────────┐
     │ EPIC    │      │ Aetna   │          │ BCBS    │
     │ Bot(s)  │      │ Bot(s)  │          │ Bot(s)  │
     └─────────┘      └─────────┘          └─────────┘
```

---

## 4. Core Concepts & Glossary

| Term | Definition |
|---|---|
| **Agent** | A software bot configured to perform a specific task type against a specific system. Agents have credentials, capabilities, and health state. |
| **Digital Twin** | The coordination engine that owns the task queue, routes work to agents, monitors progress, and decides when to escalate to the supervisor. Acts as the "brain" of the agent fleet. |
| **Task** | A discrete unit of work (e.g., "Update demographics for patient MRN 48291"). Tasks have a type, payload, priority, SLA, and lifecycle state. |
| **Task Queue** | The ordered backlog of pending tasks. The digital twin polls queues by priority and agent capability. |
| **Intervention** | A situation where a human must act before an agent can continue: entering an MFA code, solving a CAPTCHA, or resolving ambiguous data. |
| **Supervisor** | The human using the Super Supervisor interface. Responsible only for interventions, not routine task execution. |
| **Capability** | A declared function an agent can perform (e.g., `update_demographics`, `check_claim_status`). Used for routing. |
| **SLA** | Service-level agreement defining the maximum allowed time for task completion. |

---

## 5. User Personas

### Primary: Revenue Cycle Supervisor
- Manages 3–15 FTEs today, overwhelmed by volume and portal friction
- Technically comfortable but not a developer
- Needs real-time visibility and fast exception handling
- Success metric: throughput per shift, exception response time

### Secondary: RCM Operations Manager
- Reviews daily/weekly summary reports
- Cares about SLA compliance, failure rates, agent utilization
- Does not need to interact with individual tasks

---

## 6. Digital Twin Responsibilities

The Digital Twin is an always-on coordination engine with these duties:

1. **Work Discovery** — Poll configured task queues (internal job queues, integration feeds, scheduled jobs) for pending tasks.
2. **Task Routing** — Match tasks to agents by capability, availability, and load. Respect priority ordering.
3. **Progress Monitoring** — Track each agent's task progress through defined workflow steps. Detect stalls.
4. **Intervention Detection** — Recognize when an agent is blocked (MFA prompt, CAPTCHA, multiple patient matches, session error) and surface an alert to the supervisor.
5. **Timeout Management** — Enforce SLAs and intervention timeouts. Automatically fail tasks that exceed limits.
6. **Result Recording** — Write structured outcomes (success, failure, partial) to the audit log with full context.
7. **Status Reporting** — Maintain real-time aggregate metrics accessible to the supervisor and downstream dashboards.

---

## 7. Agent Catalog (MVP)

| Agent ID | Name | Target System | Capabilities |
|---|---|---|---|
| EPIC-01 | Demographics Bot Alpha | EPIC EMR | `update_demographics`, `verify_demographics`, `search_patient` |
| EPIC-02 | Demographics Bot Beta | EPIC EMR | `update_demographics`, `verify_demographics`, `search_patient` |
| AETNA-01 | Aetna Claim Bot | Aetna Provider Portal | `check_claim_status`, `request_claim_detail` |
| UHC-01 | UHC Claim Bot | UnitedHealthcare Portal | `check_claim_status`, `check_prior_auth` |
| BCBS-01 | BCBS Claim Bot | BCBS Provider Portal | `check_claim_status`, `verify_eligibility` |
| ELIG-01 | Eligibility Bot | Multi-Payor Gateway | `verify_eligibility`, `check_prior_auth` |

### Agent States
```
idle → assigned → in_progress → completed
                ↓          ↓
           awaiting_mfa   awaiting_captcha
                ↓          ↓
           (resolved)  (resolved) → in_progress
                           ↓
                          failed
```

---

## 8. Task Type Catalog (MVP)

### `update_demographics`
**System:** EPIC EMR
**Avg Duration:** 45–90 sec
**Workflow Steps:**
1. Authenticate to EPIC (MFA possible)
2. Search patient by MRN or name+DOB
3. Compare current vs. requested demographics
4. Update fields (address, phone, email, next of kin)
5. Confirm and save; capture confirmation number

**Failure Modes:** Patient not found, duplicate match (HUMAN_REVIEW), field validation error, session timeout

---

### `check_claim_status`
**System:** Payor portal (Aetna / UHC / BCBS)
**Avg Duration:** 30–60 sec
**Workflow Steps:**
1. Authenticate to payor portal (MFA common)
2. Navigate to Claims section
3. Search by claim number or member ID + DOS
4. Capture status, denial reason, and expected payment
5. Write result to task record

**Failure Modes:** Claim not found, portal down, CAPTCHA timeout, session expired

---

### `verify_eligibility`
**System:** Payor gateway or portal
**Avg Duration:** 20–40 sec
**Workflow Steps:**
1. Authenticate
2. Submit eligibility request (member ID + DOS)
3. Parse response (active/inactive, copay, deductible)
4. Record result

**Failure Modes:** Member not found, plan terminated, gateway timeout

---

### `check_prior_auth`
**System:** UHC / multi-payor portal
**Avg Duration:** 30–60 sec
**Workflow Steps:**
1. Authenticate
2. Search by auth number or member + procedure
3. Capture auth status, effective dates, approved units
4. Record result

**Failure Modes:** Auth not found, expired, CAPTCHA, portal error

---

## 9. Intervention Types

### MFA (Multi-Factor Authentication)
**Trigger:** Agent reaches a login screen requiring a one-time code
**Supervisor Action:** Enter the 6-digit code displayed in the alert
**Timeout:** 90 seconds (code expires); task fails if not resolved
**Recovery:** Agent submits code and continues task

### CAPTCHA
**Trigger:** Portal serves a bot-detection challenge
**Supervisor Action:** Solve the image or text challenge in the modal
**Timeout:** 120 seconds; task fails or retries after timeout
**Recovery:** Agent receives solved token and continues

### HUMAN_REVIEW — Ambiguous Record
**Trigger:** Agent finds multiple patient matches for given identifiers
**Supervisor Action:** Review candidate records and select correct one
**Timeout:** 10 minutes; task deferred to manual queue if no response
**Recovery:** Agent proceeds with selected record

### SYSTEM_ERROR
**Trigger:** Unrecoverable error (portal down, permission denied, unexpected page)
**Supervisor Action:** Acknowledge; choose Retry or Abandon
**Timeout:** None (held until supervisor acts)
**Recovery:** Retry restarts the task; Abandon marks it failed with reason

---

## 10. Supervisor Interface Requirements

### 10.1 Real-Time Dashboard (always visible)
- Global health bar: agents active / total, queue depth, completed count, pending interventions
- Agent roster panel: one card per agent showing status, current task, step, and progress
- Active task panel: progress cards for all in-flight tasks
- Task queue panel: next N pending tasks with priority, type, and patient/claim info
- Intervention alert panel: prominent cards for each pending intervention, sorted by timeout urgency

### 10.2 Intervention Resolution Flow
- Alert appears with full context (agent, system, task, reason)
- Timer countdown visible
- Input control appropriate to intervention type (code field, CAPTCHA widget, record selector)
- One-click submit; immediate feedback; agent resumes automatically

### 10.3 Activity Log
- Chronological stream of all agent events (task started, step completed, intervention raised, task completed/failed)
- Color-coded by severity
- Filterable by agent, task type, status

### 10.4 Summary Report
- Metrics: tasks completed, failed, success rate, avg completion time, intervention count, response time
- Per-agent utilization breakdown
- Failure analysis table: failure reason, count, example tasks

---

## 11. Reporting & Analytics

### Real-Time Metrics (displayed in UI)
| Metric | Description |
|---|---|
| Throughput | Tasks completed per hour |
| Queue Depth | Tasks waiting for assignment |
| Agent Utilization | % of time agents are actively working |
| Intervention Rate | % of tasks requiring supervisor action |
| Avg Intervention Response Time | Seconds from alert to resolution |
| SLA Compliance | % tasks completed within SLA |
| Failure Rate | % tasks ending in failure state |

### Failure Taxonomy (for reporting)
- `mfa_timeout` — Supervisor did not enter MFA in time
- `captcha_timeout` — CAPTCHA not solved in time
- `patient_not_found` — No matching record in target system
- `duplicate_match_unresolved` — Multiple matches, no supervisor selection
- `portal_error` — Target system returned an error
- `session_timeout` — Agent session expired mid-task
- `permission_denied` — Agent credentials lack required access
- `data_validation` — Field rejected by target system validation

---

## 12. Technical Architecture (MVP)

```
Browser (HTML5 SPA)
│
├── index.html        — Single page shell
├── data/
│   ├── agents.json         — Agent definitions & capabilities
│   ├── tasks.json          — Task templates & initial queue
│   └── synthetic-data.json — Fake patients, claims, auths
│
└── Embedded JavaScript
    ├── DATA {}             — Loaded JSON merged into runtime object
    ├── SimulationEngine    — Drives mock task lifecycle via setInterval
    ├── State {}            — Single mutable state tree
    └── render()            — Diffing-free full re-render on each tick
```

**No backend required for MVP.** The simulation engine drives synthetic task progression with configurable randomness. All data is loaded from JSON files at startup.

---

## 13. Data Model

### Agent
```json
{
  "id": "EPIC-01",
  "name": "Demographics Bot Alpha",
  "type": "epic_demographics",
  "system": "EPIC EMR",
  "capabilities": ["update_demographics", "verify_demographics"],
  "status": "idle",
  "currentTaskId": null,
  "tasksCompleted": 0,
  "tasksFailed": 0,
  "mfaEnabled": true
}
```

### Task
```json
{
  "id": "T-1042",
  "type": "update_demographics",
  "priority": "high",
  "status": "in_progress",
  "agentId": "EPIC-01",
  "payload": {
    "patientMRN": "48291034",
    "patientName": "Smith, John D.",
    "changes": { "address": "123 New St, Chicago IL 60601" }
  },
  "progress": 62,
  "currentStep": "Updating fields",
  "startedAt": "2026-02-19T14:18:00Z",
  "slaMinutes": 3,
  "log": []
}
```

### Intervention
```json
{
  "id": "INT-0032",
  "type": "mfa",
  "taskId": "T-1055",
  "agentId": "AETNA-01",
  "system": "Aetna Provider Portal",
  "message": "6-digit code sent to ***-***-4823",
  "createdAt": "2026-02-19T14:22:00Z",
  "timeoutSeconds": 90,
  "resolved": false
}
```

---

## 14. Security & Compliance Considerations

- Agent credentials must be stored in a secrets vault (not in JSON config files)
- All task payloads containing PHI must be encrypted at rest and in transit
- Audit log entries are immutable and must include agent ID, timestamp, action, and outcome
- MFA codes must never be logged
- Session tokens must not persist beyond task completion
- HIPAA: All PHI access must be purpose-limited and logged with appropriate access controls

*Note: MVP demo uses synthetic/fake data only. No real PHI in scope.*

---

## 15. MVP Scope

### In Scope
- [x] Agent roster display (6 agents)
- [x] Task queue with JSON-driven synthetic tasks
- [x] Mock task progress simulation (animated progress bars)
- [x] MFA intervention modal with countdown timer
- [x] CAPTCHA intervention modal with image-grid challenge
- [x] HUMAN_REVIEW intervention modal (select matching record)
- [x] SYSTEM_ERROR intervention modal (retry / abandon)
- [x] Activity log (real-time event stream)
- [x] Summary report (throughput, failure analysis, agent utilization)
- [x] Pre-seeded failure cases demonstrating each failure type

### Out of Scope (Future)
- Real browser automation (Playwright / Selenium integration)
- Real EPIC / payor portal connectors
- Multi-supervisor / role-based access
- Task SLA escalation (pager / SMS / email)
- Agent auto-restart on credential failure
- Natural language task input
- AI-powered CAPTCHA solving (accessibility-based)

---

## 16. Success Metrics (MVP Demo)

| Metric | Target |
|---|---|
| Agents visible and working simultaneously | 6 |
| Distinct task types demonstrated | 4 |
| Intervention types demonstrated | 4 (MFA, CAPTCHA, HUMAN_REVIEW, ERROR) |
| Synthetic tasks in initial queue | ≥ 20 |
| Pre-seeded completed tasks | ≥ 15 |
| Pre-seeded failure examples | ≥ 3 |
| Time to resolve MFA intervention | < 15 seconds for a trained supervisor |
| Demo loop duration (queue drains and refills) | Continuous / self-sustaining |

---

*End of Document*
