---
id: OPS-FRM-001
title: Compound Engineering — 4-Phase Framework (40/20/20/20)
tags: [framework, planning, workflow, execution, documentation, SOPs]
date: 2026-06-04
related: [OPS-ONB-001, OPS-DEL-001]
---

# Compound Engineering — 4-Phase Framework

For any task bigger than 1 day. Time split: Plan 40%, Work 20%, Review 20%, Document 20%.

---

## The 4 Phases

### Phase 1: PLAN (40%)
Understand the actual problem before touching execution. Cover:
1. Goal in one sentence
2. Success criteria (specific, measurable)
3. What could go wrong
4. Dependencies
5. Order of operations

**Prompt for Claude:**
> "We're using compound engineering on this task. We're in the PLAN phase. Goal: [task]. Help me understand this problem completely before any execution. Don't write any execution yet. Just plan."

**Red flag:** If planning feels fast, it's incomplete.

---

### Phase 2: WORK (20%)
Execute the approved plan. No improvising. If you hit a problem with the plan, stop and replan — don't patch mid-execution.

**Prompt for Claude:**
> "PLAN is approved. Now we're in WORK phase. Execute the plan. No deviations. If you find a problem with the plan, stop and tell me."

**Red flag:** If work takes more than 20% of total time, the plan was wrong.

---

### Phase 3: REVIEW (20%)
Read output cold. Find what's broken before it ships.

Catch: what's missing, what's weak, what a smart skeptic would reject, what the client/market would push back on.

**Prompt for Claude:**
> "Work is done. Now we're in REVIEW phase. Read what we produced cold. Find: what's missing, what's weak, what would a smart skeptic catch, what would the client reject. Don't sugarcoat."

**Red flag:** "It looks good" is not a review.

---

### Phase 4: DOCUMENT (20%)
Write the learning to `.brain/`. Cover: what the task was, approach taken, what worked, what didn't, what you'd do differently, the reusable principle.

**Prompt for Claude:**
> "Review is done. Now we're in DOCUMENT phase. Write a chunk for the brain covering: what was the task, approach, what worked, what didn't, what I'd do differently, the reusable principle. Save to .brain/learnings/[YYYY-MM-DD]-[task].md"

**Red flag:** Skipping this means redoing the same research in 3 months.

---

## When To Use

**Yes:** New client onboarding, launching ad funnels, new SOPs, hiring decisions, pricing changes, any project >1 day

**No:** Email replies, quick campaign fixes, 30-minute tasks

---

## Anti-Patterns

- Skipping Plan → 1-day projects become 4-day projects
- Skipping Document → redo the same work 6 weeks later
- Treating Review as a formality → ship broken work
- Padding Work → stop, replan, restart

---

## Real Example (Med Spa Onboarding)

- **Plan (3h):** goal = launched in 7 days, risks = pixel fail / creative misses / owner slow to approve, order = kickoff → assets → tracking → creative → QA → launch
- **Work (90m):** execute as planned
- **Review (90m):** pixel firing? CAPI working? Match rate >70%? 5+ creative angles? LP <3s load?
- **Document (90m):** compounded semaglutide angle hit, LP form too long dropped 40% traffic → save to `.brain/onboarding-learnings/`

---

*The 40/20/20/20 split is the floor. For huge projects, make Plan even bigger.*
