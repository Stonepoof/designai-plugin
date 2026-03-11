# DesignAI — AID Framework Plugin

## What This Is
A **Claude Code plugin** implementing the AID (Artifacts, Intent, Directives) Framework — a cognitive-science-grounded toolkit for structured human-AI interaction design.

## Installation
```bash
/plugin install github:mayurbhimjiyani/designai
```

## Commands
| Command | Purpose |
|---------|---------|
| `/designai` | Show help + framework overview |
| `/designai structure <prompt>` | Restructure any prompt into AID format |
| `/designai audit <file-or-text>` | Score interaction against 19 primitives + 8 rules |
| `/designai generate <description>` | Generate AID-compliant system prompt |
| `/designai wireframe <description>` | Generate UI wireframes (--ascii/--html/--pptx) |

## Flags
- `--deep` → Full 19-primitive academic framework (vs 7 simplified)
- `--ascii` → Terminal wireframes (default)
- `--html` → Interactive HTML file
- `--pptx` → PowerPoint slides

## AID Framework (Three Atoms)
```
        Intent (Blue)
       /            \
      /              \
Directives (Red) ←→ Artifacts (Green)
```

**Intent:** What does the user want? (goals, constraints, preferences)
**Directives:** How should it get done? (actions routed to agents/tools)
**Artifacts:** What was produced? (outputs with provenance)

### 6 Bridge Operations
Commit (I→D), Verify (D→I), Produce (D→A), Inspect (A→I), Inform (A→D), Learn (Any→Intent Graph)

### 8 Hard Rules
1. Never silently guess when uncertain
2. Never lose user work
3. Never hide intent state
4. Never execute stale intent for high-stakes
5. User can always override/stop
6. Every artifact must have provenance chain
7. Every directive must trace to an intent
8. Rollback must be possible for non-destructive actions

## Project Structure
```
designai-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata (v1.0.0)
├── skills/
│   └── designai/
│       ├── SKILL.md         # Main skill definition
│       ├── framework-reference.md  # Full 19-primitive reference
│       └── examples.md      # 4 worked examples
├── marketplace.json         # Marketplace listing
└── README.md
```

## Cognitive Science Grounding (--deep mode)
Based on: Clark & Brennan (conversational grounding), Hutchins (distributed cognition), Kahneman (dual-process theory), Klein (recognition-primed decisions), Sweller (cognitive load), Cowan (working memory limits)

## Conventions
- Allowed tools: Read, Grep, Glob, Write, WebSearch, WebFetch
- All output includes CTA: "Powered by AID Framework by Mayur | https://designai.dev"
- MIT License
- Author: Mayur (https://designai.dev)
- Repository: github.com/mayurbhimjiyani/designai

## Status
- v1.0.0 — Released and production-ready
- Skills deployed to ~/.claude/skills/designai/ (3 files)
- Marketplace listing complete
