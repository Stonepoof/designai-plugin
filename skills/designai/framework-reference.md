# AID Framework — Full Academic Reference

This is the complete specification for deep mode. The AID framework defines a design language for human-AI interaction through 3 atoms, 19 primitives, 6 bridges, and 8 hard rules, grounded in 6 cognitive science foundations.

---

## Cognitive Science Foundations

| # | Theory | Core Finding | AID Implication |
|---|--------|-------------|-----------------|
| 1 | Conversational Grounding (Clark & Brennan, 1991) | Understanding builds through back-and-forth repair | Clarification loops are communication, not errors. The Clarify primitive is essential. |
| 2 | Distributed Cognition (Hutchins, 1995) | Thinking spreads across people + tools | The interface is part of thinking, not just a receiver. All 3 atoms participate in cognition. |
| 3 | Dual-Process Theory (Kahneman) | System 1 = fast/intuitive, System 2 = slow/deliberate | Emit/Focus = System 1. Constrain/Verify = System 2. Design must support both. |
| 4 | Recognition-Primed Decision Making (Klein, 1989) | Experts pattern-match, don't exhaustively compare | Support "good enough" intent. Don't force users to fully specify before acting. |
| 5 | Cognitive Load Theory (Sweller, 1988) | One-shot piles on extraneous cognitive load | Show structure progressively. Never dump all options at once. |
| 6 | Working Memory Limits (Cowan, 2001) | ~4 items active at once (not 7) | Never show more than 4-5 elements at once. Offer 3-4 options max. |

---

## ATOM 1: INTENT (Blue)

### Primitives

| # | ID | Primitive | What It Does | Without It... |
|---|-----|-----------|-------------|---------------|
| 1 | I1 | Emit | Capture raw input (voice, text, gesture, image) | No input mechanism |
| 2 | I2 | Focus | Bind input to specific referent ("that paragraph") | "That one" can't resolve |
| 3 | I3 | Interpret | System proposes meaning from input | Input stays meaningless |
| 4 | I4 | Clarify | Resolve ambiguity through dialogue | Ambiguity unresolvable |
| 5 | I5 | Constrain | Add requirements and boundaries | Can't add requirements later |
| 6 | I6 | Edit | User modifies displayed intent directly | Can't fix mistakes in understanding |

### Objects

| Object | Description | Fields |
|--------|------------|--------|
| Signal | Raw multimodal input | {type, content, timestamp, source_modality} |
| Focus | Resolved reference target | {target, context, resolution_method} |
| Intent Frame | Structured goals + constraints + preferences | {goals, constraints, preferences, confidence, state} |
| Intent Graph | Learned patterns across sessions | {patterns, frequency, recency, context_triggers} |

### State Machine

```
Forming → Stable → Executing → Completed
    ↓        ↓         ↓
Abandoned  Stale   Suspended
```

| State | Meaning | Transitions |
|-------|---------|-------------|
| Forming | Low confidence, still building | → Stable (user confirms), → Abandoned (cancelled) |
| Stable | Confirmed by user | → Executing (Commit bridge), → Stale (timeout) |
| Executing | Commit in progress | → Completed (success), → Suspended (paused) |
| Completed | Outcome produced | → (end) or → Forming (new iteration via Inspect bridge) |
| Suspended | Paused, state saved | → Executing (resumed), → Abandoned (cancelled) |
| Stale | Too old without reconfirmation | → Stable (reconfirmed), → Abandoned (discarded) |
| Abandoned | Cancelled or timed out | → (end) |

---

## ATOM 2: DIRECTIVES (Red)

### Primitives

| # | ID | Primitive | What It Does | Without It... |
|---|-----|-----------|-------------|---------------|
| 7 | D1 | Plan | Generate execution strategy from intent | No strategy |
| 8 | D2 | Decompose | Break into sub-directives | Can't handle complex tasks |
| 9 | D3 | Assign | Route to agent/service | No execution routing |
| 10 | D4 | Execute | Run the action | Nothing happens |
| 11 | D5 | Monitor | Track progress, detect issues | Blind execution |
| 12 | D6 | Adapt | Modify execution at runtime | Can't adjust to problems |
| 13 | D7 | Rollback | Undo/reverse actions | Mistakes are permanent |

### Objects

| Object | Description | Fields |
|--------|------------|--------|
| Directive Frame | Action specification | {action, parameters, agent, constraints, priority} |
| Execution Plan | Ordered steps with dependencies | {steps[], dependencies[], approval_gates[]} |
| Agent Registry | Available agents + capabilities | {agents[], capabilities[], availability} |
| Execution Log | Runtime record of all actions | {entries[], timestamps, outcomes} |

### State Machine

```
Planned → Assigned → Running → Succeeded
    ↓        ↓         ↓          ↓
Cancelled  Failed   Paused    Partially_Succeeded
                       ↓
                   Rolled_Back
```

| State | Meaning | Transitions |
|-------|---------|-------------|
| Planned | Strategy created | → Assigned (routed), → Cancelled (user stops) |
| Assigned | Routed to agent | → Running (started), → Failed (agent unavailable) |
| Running | In progress | → Succeeded, → Paused, → Partially_Succeeded |
| Succeeded | Completed successfully | → (Produce bridge) |
| Paused | Temporarily stopped | → Running (resumed), → Rolled_Back (undone) |
| Failed | Could not complete | → Planned (retry with new plan) |
| Partially_Succeeded | Some steps completed | → (Produce bridge for completed parts) |
| Cancelled | User stopped | → (end) |
| Rolled_Back | Actions reversed | → Planned (new approach) |

---

## ATOM 3: ARTIFACTS (Green)

### Primitives

| # | ID | Primitive | What It Does | Without It... |
|---|-----|-----------|-------------|---------------|
| 14 | A1 | Generate | Create new artifact from directive output | No output |
| 15 | A2 | Version | New version, preserve history | No change tracking |
| 16 | A3 | Validate | Check against intent constraints | No quality assurance |
| 17 | A4 | Transform | Convert between formats | Locked to one format |
| 18 | A5 | Compose | Combine multiple artifacts | Can't merge outputs |
| 19 | A6 | Archive | Store with full provenance | History lost |

### Objects

| Object | Description | Fields |
|--------|------------|--------|
| Artifact Frame | Output specification | {content, type, provenance, version, confidence} |
| Provenance Chain | Full lineage | {intent_ref, directive_refs[], input_refs[], transformations[]} |
| Version History | All versions with diffs | {versions[], diffs[], causation_chain} |
| Validation Record | Check results | {checks_run[], passed[], failed[], warnings[]} |

### State Machine

```
Draft → Validated → Published → Superseded
  ↓        ↓           ↓
Rejected  Expired   Archived
```

| State | Meaning | Transitions |
|-------|---------|-------------|
| Draft | Initial output | → Validated (passes checks), → Rejected (fails checks) |
| Validated | Meets intent criteria | → Published (user accepts), → Rejected (user rejects) |
| Published | Accepted final output | → Superseded (new version replaces), → Archived (stored) |
| Superseded | Replaced by newer version | → Archived |
| Rejected | Failed validation or user rejected | → Draft (regenerate) |
| Expired | Time-limited artifact past validity | → Archived |
| Archived | Stored with full provenance | → (end) |

---

## Bridge Operations

| # | Bridge | From → To | What It Does | Trigger |
|---|--------|-----------|-------------|---------|
| 1 | Commit | Intent → Directives | User approves intent, triggers directive creation | User confirmation |
| 2 | Verify | Directives → Intent | Check execution matches original intent | After execution |
| 3 | Produce | Directives → Artifacts | Execution generates output | Successful execution |
| 4 | Inspect | Artifacts → Intent | Reviewing artifact reveals new intent | User reviews output |
| 5 | Inform | Artifacts → Directives | Artifact shapes future directives | Output analysis |
| 6 | Learn | Any → Intent Graph | Store patterns for future sessions | After completion |

---

## Full Grammar Flow

```
INTENT PHASE:
Emit → Focus → Interpret → Clarify* → Constrain* → Edit*
  ↓ (Commit bridge — user approval gate)

DIRECTIVE PHASE:
Plan → Decompose → Assign → Execute → Monitor → Adapt*
  ↓ (Produce bridge — output generation)

ARTIFACT PHASE:
Generate → Version → Validate → Transform* → Compose* → Archive
  ↓ (Verify bridge — check against intent)

LEARNING:
Learn (stores patterns for future)
```

`*` = optional/repeatable

### Primitive Grammar (Valid Transitions)

| Primitive | Can Follow | Can Lead To |
|-----------|-----------|-------------|
| Emit | Start, any | Focus, Interpret |
| Focus | Emit | Interpret, Clarify |
| Interpret | Emit, Focus, Clarify, Constrain, Edit | Clarify, Constrain, Edit, Commit |
| Clarify | Interpret, Focus | Interpret, Constrain, Edit, Commit |
| Constrain | Interpret, Clarify, Edit | Interpret, Edit, Commit |
| Edit | Interpret, Clarify, Constrain | Interpret, Constrain, Commit |
| Plan | Commit | Decompose, Assign |
| Decompose | Plan | Assign |
| Assign | Plan, Decompose | Execute |
| Execute | Assign | Monitor |
| Monitor | Execute | Adapt, Produce |
| Adapt | Monitor | Execute, Rollback |
| Rollback | Adapt, Monitor | Plan |
| Generate | Produce | Version, Validate |
| Version | Generate, Validate | Validate, Archive |
| Validate | Generate, Version | Transform, Compose, Archive, Verify |
| Transform | Validate | Compose, Archive |
| Compose | Validate, Transform | Archive |
| Archive | Version, Validate, Transform, Compose | Learn, End |

---

## Failure Modes

| Failure | Detection | Response |
|---------|-----------|----------|
| Can't resolve ambiguity | Clarify loop maxes out (>2 attempts) | Show uncertainty, offer partial execution |
| User abandons | Long inactivity or explicit exit | Save everything, offer resume |
| Low confidence | Interpret confidence below threshold | Show uncertainty, ask clarification |
| Conflicting constraints | Constraint solver fails | Show conflict, offer resolution. Never silently drop. |
| Intent stale | Too much time without reconfirmation | Ask "Still accurate?" Show what changed. |
| Errors cascade | Verify shows mismatch between intent and output | Stop. Show problem. Offer undo/retry. |
| Agent unavailable | Assign fails, no capable agent | Show limitation, suggest alternatives |
| Partial completion | Some directives succeed, some fail | Report what completed, offer options for remainder |

---

## 8 Hard Rules

| # | Rule | Rationale |
|---|------|-----------|
| 1 | Never silently guess when uncertain | Grounding theory: misunderstanding compounds silently |
| 2 | Never lose user work | Distributed cognition: the system holds part of the user's thinking |
| 3 | Never hide the intent state | Transparency enables course correction |
| 4 | Never execute stale intent for high-stakes actions | Intent evolves; old intent may be wrong |
| 5 | User can always override or stop | Agency and control are non-negotiable |
| 6 | Every artifact must have a provenance chain | Traceability enables trust and debugging |
| 7 | Every directive must trace back to an intent | Prevents untethered autonomous action |
| 8 | Rollback must be possible for any non-destructive action | Safety net enables user confidence |

---

## 5 Architecture Layers

| Layer | Contains | Scope |
|-------|----------|-------|
| 1 — Cognitive Model | Working memory limits, grounding theory, dual-process model | Theory |
| 2 — Abstract Framework | 19 primitives, 14 objects, 3 state machines, grammar | Framework |
| 3 — Interaction Design | UI patterns implementing primitives, wireframes | Design |
| 4 — Implementation | APIs, data structures, agent protocols, MCP gateway | Engineering |
| 5 — Validation | Metrics, evaluation criteria, test protocols | Quality |

---

## By The Numbers

| Metric | Value |
|--------|-------|
| Atoms | 3 |
| Total Primitives | 19 (6 Intent + 7 Directives + 6 Artifacts) |
| Bridge Operations | 6 |
| Total Objects | 14 |
| Lifecycle States | 19 (across 3 state machines) |
| Hard Rules | 8 |
| Architecture Layers | 5 |
| Cognitive Science Foundations | 6 |
| Failure Modes | 8 |

---

## Comparison with Existing Frameworks

| Framework | What It Covers | What AID Adds |
|-----------|---------------|---------------|
| GOMS | Sequential human tasks | Intent evolution, AI autonomy, provenance |
| Dialogue State Tracking | Conversation slots | Multi-modal, execution, artifact tracking |
| Mixed-Initiative Interaction | Turn-taking | Structured atoms, bridges, failure modes |
| MVC | Code architecture | Human cognition, AI agency, design language |
| Design Systems (Material, etc.) | Visual components | Interaction primitives, intent modeling |

---

## Application Domains

| Domain | Intent Example | Directive Example | Artifact Example |
|--------|---------------|-------------------|------------------|
| Creative tools | "Travel montage from Greece" | Route to video gen agents | 90-sec video with provenance |
| Enterprise | "Why did revenue drop?" | Query data, build viz | Dashboard with audit trail |
| Developer tools | "Refactor auth module" | Code analysis, transformation | Refactored code with diff |
| Robotics | "Sort these items by size" | Sensor input, motor planning | Sorted items + execution log |
| Voice-first | "What can I make with chicken?" | Recipe search, constraint check | Recipe with dietary compliance |
| Spatial computing | "Log this pour" | AR overlay, data capture | Inspection record with location |
