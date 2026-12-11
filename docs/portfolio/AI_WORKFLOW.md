# Human-Supervised AI Workflow

## Roles and accountability

I direct the project vision, requirements, creative decisions, scope and final acceptance. ChatGPT assists with conceptual analysis, alternatives, documentation planning, review and preparation of isolated changes. Codex is used for authorized local development tasks when appropriate, and is planned as a coding collaborator during future game implementation.

AI output is treated as a contribution to evaluate, not an automatically approved decision. I retain responsibility for reviewing changes and deciding when work is ready.

## Conceptual collaboration cycle

```text
Owner: requirements and scope
             |
             v
AI: analysis and proposals
             |
             v
Owner: review and approval
             |
             v
Controlled change preparation
             |
             v
Validation and targeted review
             |
             v
Owner: acceptance and version control
```

This is a general illustration, not a private agent instruction set. Tool selection depends on the task: documentation work does not automatically require a local coding agent. Git actions and release decisions remain under the owner's control.

## Why this approach

Separating exploration, approval and execution reduces the chance that an AI suggestion silently becomes a requirement. It also makes it easier to identify what was actually checked and what remains uncertain. The tradeoff is review effort; the level of verification should be proportional to the scope and risk.

## Related public documentation

- [Showcase home](../../README.md)
