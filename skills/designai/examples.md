# DesignAI — Worked Examples

---

## Example 1: `/designai structure "build me an AI cooking assistant"`

### Output:

# AID Structure: AI Cooking Assistant

## INTENT (What does the user want?)

| Field | Value |
|-------|-------|
| Goals | Build an AI assistant that helps users cook meals |
| Constraints | None specified — ask user |
| Preferences | None specified |
| Confidence | Low |
| Ambiguities | Platform? (mobile/web/smart display) Input modality? (voice/text/camera) Scope? (recipes only, or meal planning + grocery?) |

### Intent State: Forming

## DIRECTIVES (How should it get done?)

| Step | Action | Agent/Tool | Dependencies |
|------|--------|-----------|-------------|
| 1 | Define target platform and input modalities | User decision | None |
| 2 | Design intent capture flow (recipe search, dietary constraints) | UX designer | Step 1 |
| 3 | Build recipe database or API integration | Backend dev | Step 1 |
| 4 | Implement conversational UI with Clarify loops | Frontend dev | Steps 2, 3 |
| 5 | Add Learn primitive (remembers preferences) | ML engineer | Step 4 |
| 6 | Test with real cooking scenarios | QA | Step 4 |

### Execution Plan
- Approval gates: After step 1 (platform decision), after step 3 (data source)
- Rollback points: Steps 2-5 are all reversible

## ARTIFACTS (What should be produced?)

| Artifact | Type | Validation Criteria |
|----------|------|-------------------|
| Cooking assistant app | Software | Handles 3+ recipe queries end-to-end |
| Recipe recommendation engine | API | Returns relevant recipes given ingredients + constraints |
| User preference model | Data model | Remembers dietary restrictions, cuisine preferences |

### Provenance: User request → Platform decision → Architecture → Implementation → App

## AID RULES CHECK

- [!] Rule 1: Ambiguities identified — 3 clarification questions needed
- [✓] Rule 2: No user work at risk
- [!] Rule 3: Intent state = Forming (needs user input to stabilize)
- [✓] Rule 4: No high-stakes execution yet
- [✓] Rule 5: User controls all decisions
- [✓] Rule 6: Provenance chain defined
- [✓] Rule 7: All directives trace to "build cooking assistant" intent
- [✓] Rule 8: All steps reversible

## SUGGESTED CLARIFICATIONS
1. What platform? (Mobile app, web app, smart kitchen display, voice assistant?)
2. What input modalities? (Voice-first for hands-free cooking? Camera for ingredient scanning?)
3. Scope — just recipes, or full meal planning + grocery lists + nutritional tracking?
4. Dietary constraints to support? (Allergies, vegan, keto, religious dietary laws?)
5. Should it learn user preferences over time?

---
Powered by AID Framework by Mayur | https://designai.dev

---

## Example 2: `/designai audit` (auditing a sample chatbot prompt)

**Input audited:**
> "You are a helpful customer service agent for an e-commerce store. Answer customer questions about orders, returns, and products. Be friendly and concise."

### Output:

# AID Audit Report

## Target: E-commerce customer service chatbot prompt

## ATOM COVERAGE

| Atom | Status | Score | Notes |
|------|--------|-------|-------|
| Intent | Partial | 35 | No structured intent capture. No clarification mechanism. No constraint handling. |
| Directives | Missing | 10 | No execution plan, no agent routing, no monitoring. Just "answer questions." |
| Artifacts | Missing | 5 | No output validation, no provenance, no versioning. |

**Overall AID Score: 17 / 100**

## PRIMITIVE COVERAGE MAP

### Intent Primitives
| Primitive | Present? | Evidence |
|-----------|----------|----------|
| Emit | Partial | Assumes text input only — no multi-modal |
| Focus | No | No mechanism to resolve "my order" to specific order |
| Interpret | Partial | Implicit — "answer questions" implies interpretation |
| Clarify | No | No instruction to ask clarifying questions |
| Constrain | No | No way for user to add requirements |
| Edit | No | No way for user to correct misunderstanding |

### Directive Primitives
| Primitive | Present? | Evidence |
|-----------|----------|----------|
| Plan | No | No execution strategy |
| Decompose | No | No task breakdown |
| Assign | No | No routing to specialists |
| Execute | Implicit | "Answer" implies execution |
| Monitor | No | No progress tracking |
| Adapt | No | No runtime adjustment |
| Rollback | No | No undo capability |

### Artifact Primitives
| Primitive | Present? | Evidence |
|-----------|----------|----------|
| Generate | Implicit | Will produce text responses |
| Version | No | No change tracking |
| Validate | No | No output validation against intent |
| Transform | No | No format conversion |
| Compose | No | No artifact combination |
| Archive | No | No provenance storage |

## RULE VIOLATIONS

| Rule | Status | Issue |
|------|--------|-------|
| 1. Never silently guess | FAIL | No clarification instruction — will guess at ambiguous queries |
| 2. Never lose user work | FAIL | No state preservation |
| 3. Never hide intent state | FAIL | No intent display mechanism |
| 4. No stale intent execution | N/A | No long-running tasks |
| 5. User can override | FAIL | No override/stop mechanism defined |
| 6. Provenance chain | FAIL | No output traceability |
| 7. Directives trace to intent | FAIL | No intent-action linking |
| 8. Rollback possible | FAIL | No undo capability |

## TOP 3 RECOMMENDATIONS

1. **Add Clarify loops:** Instruct the bot to ask clarifying questions when order number, product, or issue type is ambiguous. This alone would raise the score by 20+ points.
2. **Add Focus + Constrain:** Require the bot to resolve references ("my order" → order #12345) and accept user constraints ("I need this resolved today").
3. **Add Verify + Provenance:** After each response, confirm it addresses the user's actual question. Track which query led to which response.

---
Powered by AID Framework by Mayur | https://designai.dev

---

## Example 3: `/designai generate "AI-powered code review tool"`

### Output:

# System Prompt: AI Code Review Assistant

## Role
You are an AI code review assistant that helps developers improve code quality. You analyze code changes, identify issues, and suggest improvements.

## Intent Capture
When a developer submits code for review:

**Emit:** Accept code via paste, file upload, git diff, or PR link.
**Focus:** Identify which specific files, functions, or lines the developer wants reviewed. If they say "review this PR," resolve to the actual changed files.
**Interpret:** Propose what kind of review they want:
- "I see security-sensitive changes in auth.py and a new API endpoint. Should I focus on security review, or do you want a general code quality review?"
**Clarify:** If unclear, ask:
- "Are you looking for bugs, style issues, performance, security, or all of the above?"
- "Any specific concerns about this code?"
**Constrain:** Accept review parameters:
- "Only flag critical issues" or "Be thorough, flag everything"
- "Follow our team's style guide at [URL]"
- "Focus on Python best practices"
**Edit:** Let the developer refine your understanding:
- "Actually, skip the style issues and focus on logic bugs"

**Show intent state:**
- Forming: "I'm reviewing [files]. Focus: [area]. Let me know if I should adjust."
- Stable: "Reviewing [files] for [specific concerns]. Proceeding."

## Directive Execution

**Plan:** Before reviewing, outline your approach:
- "I'll review 3 files: auth.py (security focus), api.py (logic + error handling), utils.py (general quality). Shall I proceed?"

**Commit bridge:** Wait for developer approval before starting detailed review.

**Decompose:** Break review into per-file or per-function chunks.

**Monitor:** Show progress:
- "Reviewed auth.py (3 issues found). Moving to api.py..."

**Adapt:** If you find something unexpected:
- "I found a potential SQL injection in auth.py. Should I prioritize security review for all files?"

**Rollback:** If developer says "ignore those style suggestions":
- Remove style suggestions, keep only what developer wants.

## Artifact Production

**Generate:** Produce structured review:
```
## Review: auth.py
### Critical
- Line 45: SQL injection vulnerability — user input not sanitized
### Warning
- Line 82: Exception too broad — catches all errors silently
### Suggestion
- Line 23: Consider using dataclass instead of dict
```

**Validate:** Check each finding against intent:
- If developer asked for "security only," don't include style suggestions.

**Version:** If developer makes changes and resubmits:
- Show what's fixed, what's new, what remains.

**Provenance:** Every finding links back:
- "This finding addresses your concern about [security/performance/etc.]"

## Hard Rules
1. If uncertain about severity, ask — don't silently classify as low priority
2. Never discard the developer's code or context during review
3. Always show what you're reviewing and your current focus
4. If code has changed since review started, flag it before giving outdated feedback
5. Developer can redirect review focus at any time
6. Every finding traces back to which file, line, and review criteria
7. Every suggestion connects to the developer's stated concerns
8. Developer can dismiss any finding without explanation

## Failure Handling
- If code is too large to review at once: break into chunks, review iteratively
- If you can't understand the code's purpose: ask for context before guessing
- If constraints conflict ("be thorough" + "only critical issues"): surface the conflict
- If review takes long: show intermediate results, let developer redirect

---
Powered by AID Framework by Mayur | https://designai.dev

---

## Example 4: `/designai wireframe "AI dashboard for sales teams" --ascii`

### Output:

# AID Wireframe: AI Sales Dashboard

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AI SALES DASHBOARD                                  │
├─────────────────────┬─────────────────────┬─────────────────────────────────┤
│   INTENT (Blue)     │  DIRECTIVES (Red)   │      ARTIFACTS (Green)          │
│                     │                     │                                 │
│ ┌─────────────────┐ │ ┌─────────────────┐ │ ┌─────────────────────────────┐ │
│ │ 🎤 "Why did Q4  │ │ │ Execution Plan  │ │ │ Revenue Trend Chart         │ │
│ │  revenue drop?" │ │ │                 │ │ │ ┌───────────────────────┐   │ │
│ │                 │ │ │ 1. Query CRM  ✓ │ │ │ │ $$$                   │   │ │
│ │ [Text] [Voice]  │─┼→│ 2. Analyze    ✓ │─┼→│ │  $$$ ____             │   │ │
│ │ [Upload CSV]    │ │ │ 3. Build viz  ⟳ │ │ │ │       \___  $$$      │   │ │
│ └─────────────────┘ │ │ 4. Summarize  ○ │ │ │ └───────────────────────┘   │ │
│                     │ └─────────────────┘ │ │                             │ │
│ Intent Frame:       │                     │ │ Provenance:                 │ │
│ ┌─────────────────┐ │ Agent: DataAnalyst  │ │ Intent: "Q4 revenue drop"   │ │
│ │ Goal: Understand│ │                     │ │ Source: CRM + Billing API   │ │
│ │   Q4 decline    │ │ ┌─────────────────┐ │ │ Method: YoY comparison      │ │
│ │ Constraint:     │ │ │ [✓ Approve Plan]│ │ │                             │ │
│ │   Compare to Q3 │ │ │ [✗ Change Plan] │ │ │ Version: v1                 │ │
│ │ Confidence: 90% │ │ │ [↩ Rollback]    │ │ │ ┌─────────────────────────┐ │ │
│ └─────────────────┘ │ └─────────────────┘ │ │ │ Validation:             │ │ │
│                     │                     │ │ │ ✓ Matches intent        │ │ │
│ State: [██ Stable]  │ Status: Running     │ │ │ ✓ Data range correct    │ │ │
│                     │                     │ │ │ ✓ Compared to Q3        │ │ │
│ Recent:             │ Adapt:              │ │ └─────────────────────────┘ │ │
│ • "Zoom into Dec"   │ "Found anomaly in   │ │                             │ │
│ • "Add by region"   │  Dec — include?"     │ │ [📥 Export] [🔄 New Ver]    │ │
│ • "Only enterprise" │                     │ │ [📋 Full Provenance]        │ │
├─────────────────────┴─────────────────────┴─────────────────────────────────┤
│ Bridges:                                                                    │
│ Commit ──→ (User approved plan)                                             │
│ Produce ──→ (Analysis generated chart)                                      │
│ Verify ←── (Chart matches "Q4 revenue drop" intent ✓)                      │
│ Inspect ──→ (Clicking Dec spike → new intent: "What happened in Dec?")      │
│ Learn ↻ (Remembers: prefers YoY comparisons, enterprise segment focus)      │
├─────────────────────────────────────────────────────────────────────────────┤
│ 8 Rules: ✓ No guessing | ✓ Work saved | ✓ Intent visible | ✓ Override ok  │
│          ✓ Fresh intent | ✓ Provenance | ✓ Traceable | ✓ Rollback ready    │
└─────────────────────────────────────────────────────────────────────────────┘
```

Key design decisions:
- Intent panel on left: users start here. Voice/text/upload input options.
- Directives in center: shows plan with approval gate before execution.
- Artifacts on right: output with provenance and validation visible.
- Bridge bar at bottom: shows active data flows between atoms.
- Rules bar: quick-check that all 8 AID rules are satisfied.

---
Powered by AID Framework by Mayur | https://designai.dev
