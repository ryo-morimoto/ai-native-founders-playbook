# Initial Pattern Language Draft

This is a first pass at the pattern language that will drive the plugin design.

## Pattern template

Each pattern should be documented with:

- **Problem** — what failure mode appears in AI-native startups?
- **Context** — when does the pattern apply?
- **Forces** — why is the problem hard now?
- **Solution** — what should the founder/agent do?
- **Agent implementation** — what workflow can an agent run?
- **Artifacts** — what persistent outputs should be produced?
- **Human gate** — what must remain a human decision?
- **Related patterns** — what comes before or after?

## Core patterns

### 1. Founder as Orchestrator

The founder’s role shifts from individual contributor to orchestrator of agents, tools, workflows, and a small team.

### 2. Don’t Build Before Evidence

AI makes building deceptively cheap. The plugin should block or challenge building until problem evidence, target user specificity, alternatives, and disconfirming evidence exist.

### 3. Structured Devil’s Advocate

For every consequential hypothesis, ask the agent to build the strongest case against it.

### 4. Specific Hypothesis over Vague Observation

Convert broad observations into testable hypotheses with persona, context, pain, trigger, cost, and current workaround.

### 5. Past Behavior Interviewing

Customer discovery should ask what people actually did last time, not whether they would use a hypothetical product.

### 6. Competitor Threat Mapping

Map direct competitors, indirect competitors, potential acquirers, and adjacent entrants. Ask why each could win.

### 7. MVP as Evidence Machine

The MVP is not the first full product. It is the smallest working product that generates evidence about activation, retention, payment, or referral.

### 8. Zero-Friction Scope Creep Guard

New features require evidence gates because AI removes the normal cost friction that used to constrain scope.

### 9. Persistent Context First

Before coding, create durable project context: product purpose, user, non-goals, architecture principles, accepted tradeoffs, dependencies to avoid, testing/security expectations.

### 10. Agentic Technical Debt Control

Regularly audit AI-generated code for structural weakness, test gaps, security gaps, architectural drift, and undocumented decisions.

### 11. Metrics Before Launch

Define activation, retention, Day 7, Day 30, payment, referral, and false-positive traction patterns before the first user arrives.

### 12. Three-Cycle Pivot Diagnostic

After three weak iteration cycles, diagnose whether to adjust positioning, change product, pivot, or return to Idea.

### 13. Founder Bottleneck Audit

Inventory recurring tasks, decisions, approvals, and workflows routed through the founder; classify them as automate, delegate, AI-with-review, or founder-only.

### 14. Institutional Context Capture

Scale requires moving founder-held judgment and domain knowledge into documented, auditable, transferable context.

### 15. Data Flywheel and Workflow Lock-in

Defensibility comes from domain depth, proprietary workflow data, integrations, automations, and switching costs.
