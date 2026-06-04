## Agentic AI Governance Framework

This page summarizes a practical 4-pillar governance approach for agentic AI systems, aligned to Singapore IMDA-style principles.

---

## Overview

Agentic AI systems can plan and execute actions with limited human intervention. Governance should ensure these systems are safe, accountable, and trustworthy while still enabling innovation.

The four pillars are:

1. Assess and Bound Risks
2. Human Accountable
3. Technical Controls
4. End-User Responsibility

---

## Pillar 1: Assess and Bound Risks

### Objective
Identify potential harms early and constrain the AI agent before deployment.

### What to implement
- Define agent scope: what it can do, where it can operate, and what data/tools it can access.
- Perform risk assessment by impact area:
  - safety
  - legal/regulatory
  - privacy/security
  - financial
  - reputational
- Classify use cases by risk tier (low, medium, high).
- Set hard boundaries:
  - approval thresholds
  - transaction/action limits
  - blocked actions and prohibited domains
  - time/location/system constraints
- Define fail-safe paths:
  - automatic stop conditions
  - human takeover
  - rollback and incident response playbooks

---

## Pillar 2: Human Accountable

### Objective
Ensure a named human remains accountable for outcomes, even when AI acts autonomously.

### What to implement
- Assign clear accountable owners for each agent or use case.
- Define decision rights:
  - who approves deployment
  - who monitors operations
  - who can override, pause, or shut down
- Require human approval for high-impact decisions.
- Maintain decision and action logs for auditability.
- Establish escalation paths and on-call ownership.

---

## Pillar 3: Technical Controls

### Objective
Embed safeguards directly into system design and operations.

### What to implement
- Enforce least-privilege access and strict permission scopes.
- Add policy guardrails on tool use and action execution.
- Use pre-deployment and continuous testing:
  - scenario testing
  - adversarial testing
  - red-team exercises
- Enable continuous monitoring:
  - logging and traceability
  - anomaly detection
  - alerting
- Provide containment mechanisms:
  - emergency kill switch
  - rate limits and circuit breakers
- Apply secure engineering practices:
  - dependency management
  - patching
  - secrets management
  - change control

---

## Pillar 4: End-User Responsibility

### Objective
Make users informed participants in safe AI usage.

### What to implement
- Clearly disclose when users are interacting with AI.
- Explain capabilities, limitations, and prohibited usage.
- Provide guidance for verifying critical outputs.
- Offer reporting and feedback channels for harmful or incorrect behavior.
- Require escalation to human decision-makers for high-risk or uncertain cases.

---

## One-Page Implementation Checklist

- [ ] Agent scope documented and risk-tiered.
- [ ] Hard boundaries configured and tested.
- [ ] Named accountable owner assigned.
- [ ] Human-in-the-loop points defined for high-impact actions.
- [ ] Guardrails, permissions, and tool restrictions enforced.
- [ ] Monitoring, alerting, and kill switch operational.
- [ ] User disclosures and usage guidance published.
- [ ] Incident response and escalation workflows tested.
- [ ] Audit logs retained and review cadence established.

---

## Suggested Governance Cadence

- Weekly: operational review of alerts, incidents, and overrides.
- Monthly: risk re-assessment for model or workflow changes.
- Quarterly: red-team exercises and control effectiveness review.
- On change: mandatory re-approval for major capability expansion.

---

## Practical Outcome

When implemented together, these four pillars create a balanced model:
- innovation is enabled,
- risk is constrained,
- humans remain accountable,
- users are informed and protected.