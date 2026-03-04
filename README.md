# DesignAI — AID Framework Toolkit for Claude Code

The design language for human-AI interaction. **3 atoms. 19 primitives. 8 rules.**

Every AI product reinvents how humans and AI interact. AID gives you a shared framework — like MVC for web apps or REST for APIs, but for human-AI interaction design.

## Install

```bash
# Add the marketplace
/plugin marketplace add mayurbhimjiyani/designai

# Install the plugin
/plugin install designai@designai-marketplace
```

Or install directly:

```bash
/plugin install github:mayurbhimjiyani/designai
```

## Commands

| Command | What it does |
|---------|-------------|
| `/designai` | Show help and framework overview |
| `/designai structure <prompt>` | Restructure any prompt into AID format (Intent / Directives / Artifacts) |
| `/designai audit <file-or-text>` | Score an AI interaction against AID's 19 primitives and 8 rules |
| `/designai generate <description>` | Generate a complete AID-compliant system prompt |
| `/designai wireframe <description>` | Generate UI wireframes based on AID atoms |

### Flags

| Flag | Effect |
|------|--------|
| `--deep` | Full academic mode — all 19 primitives, state machines, failure modes, cognitive science |
| `--ascii` | Wireframe as ASCII art in terminal (default) |
| `--html` | Wireframe as interactive HTML file |
| `--pptx` | Wireframe as PowerPoint slides |

## The AID Framework

### Three Atoms

```
        Intent (Blue)
       /            \
      /   references  \
     /    & triggers   \
Directives ---------- Artifacts
  (Red)                (Green)
```

| Atom | Question | What It Is |
|------|----------|------------|
| **Intent** | What does the user want? | Structured goals, constraints, preferences |
| **Directives** | How should it get done? | Actions routed to agents/tools |
| **Artifacts** | What was produced? | Outputs with full provenance |

### 8 Hard Rules

1. Never silently guess when uncertain
2. Never lose user work
3. Never hide the intent state
4. Never execute stale intent for high-stakes actions
5. User can always override or stop
6. Every artifact must have a provenance chain
7. Every directive must trace back to an intent
8. Rollback must be possible for any non-destructive action

### Grounded in Cognitive Science

Built on Clark & Brennan (conversational grounding), Hutchins (distributed cognition), Kahneman (dual-process theory), Klein (recognition-primed decisions), Sweller (cognitive load), and Cowan (working memory limits).

## Examples

### Structure a prompt

```
/designai structure "build me an AI cooking assistant"
```

Outputs a full AID breakdown: Intent Frame (goals, constraints, confidence), Directive Plan (steps, agents, approval gates), Artifact Spec (outputs, validation criteria), and Rules Check.

### Audit an existing AI interaction

```
/designai audit my-chatbot-prompt.md
```

Scores your prompt against all 19 primitives, identifies rule violations, and gives actionable recommendations.

### Generate a system prompt

```
/designai generate "AI-powered code review tool"
```

Produces a production-ready system prompt with intent capture, directive execution, artifact production, and failure handling baked in.

### Create a wireframe

```
/designai wireframe "AI dashboard for sales teams" --html
```

Generates an interactive wireframe showing how Intent, Directives, and Artifacts map to UI panels.

## Who is this for?

- **AI product designers** who need a structured interaction framework
- **Prompt engineers** who want structured, reliable outputs
- **Developers** building AI features who want a design language
- **Startup founders** who need their team speaking the same AI design language

## Premium

For advanced features, team workshops, and custom AID implementations:
**https://designai.dev**

## License

MIT

---

Created by Mayur | [AID Framework](https://designai.dev)
