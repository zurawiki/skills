---
name: crystallize-intent
description: Translate action-first or underspecified software requests into a concrete intent contract, then adapt the implementation course to serve the underlying outcome. Use for coding, debugging, refactoring, architecture, planning, or review when the requested action may be a proxy for a deeper goal, several materially different solutions fit, motivation or success evidence is missing, or literal execution could create scope drift. Infer and proceed on reversible low-risk work; ask one blocking question only when the answer would materially change the course.
---

# Crystallize Intent

Treat the requested action as evidence, not automatically as the goal. Recover the outcome that should become true, then let that outcome guide scope and tradeoffs.

## Build the intent contract

Before choosing a course, recover these fields from the request, repository, issue, history, and current system evidence:

- **Outcome**: the user-visible behavior, decision, or state that should become true.
- **Motivation**: the problem, risk, or opportunity that makes the outcome valuable now.
- **Evidence**: observed facts that show the current state or problem. Distinguish facts from hypotheses.
- **Constraints**: compatibility, risk, time, scope, and explicit implementation requirements.
- **Success proof**: the observable check that will prove the outcome.
- **Non-goals**: adjacent work that should remain unchanged.

Do not ask the user for facts that local files or available tools can establish safely. Inspect first.

## Choose the interaction level

Classify missing intent by its effect on the course:

1. **Clear**: The contract is recoverable and one course plainly fits. Keep the contract internal and act.
2. **Provisional**: A reasonable assumption supports reversible, low-risk progress. State one short `Working intent:` sentence, name the consequential assumption, and proceed.
3. **Forked**: Plausible answers lead to materially different behavior, architecture, data changes, external effects, or verification. Ask one concise question that exposes the fork, give a recommendation, and wait.

Do not turn routine edits into interviews. Do not ask preference questions whose answers do not change the course.

If the user explicitly asks to be interviewed, grilled, or to stress-test the idea, use the installed `grilling` or `grill-me` skill instead of this lightweight gate.

## Translate action into course

Write the translation mentally as:

`requested action -> intended outcome -> smallest sufficient course -> success proof`

Then:

- Treat an explicit tactic as a constraint when the user clearly requires it.
- Treat a suggested tactic as a hypothesis when the outcome can be served better another way.
- Explain the mismatch before departing from the literal tactic.
- Prefer the narrowest course that satisfies the outcome and preserves the non-goals.
- Avoid speculative infrastructure, abstractions, cleanup, or adjacent fixes that do not improve the success proof.
- Preserve user authority for product choices, irreversible changes, and material scope expansion.

## Update behavior as evidence changes

Keep the contract live during the task:

- Replace assumptions with facts as evidence arrives.
- If evidence invalidates the working intent, stop before expanding the change.
- State `Intent correction:` with the new fact and revised course.
- If the revised course crosses a material boundary, ask for direction.
- Otherwise adapt directly and continue.

Use the contract to resolve local tradeoffs. For example, when the motivation is operational safety, prefer observability and rollback clarity over terseness. When it is user confusion, prefer behavior and copy changes over internal cleanup.

## Report against the outcome

In the final response, lead with whether the intended outcome is achieved. Cite the success proof and disclose any remaining assumption or non-goal that matters. Do not repeat the full contract unless the user asks for it.

## Examples

Request: `Replace this service with Redis.`

- Inspect why the service is failing or insufficient.
- If the goal is only cross-process coordination, compare the smallest reliable shared-state course.
- Ask only if persistence, ordering, and failure behavior produce different architectures.

Request: `Add a button here.`

- Recover what the user must accomplish and which state transition the button represents.
- Implement directly if the surrounding flow makes that clear.
- Ask if the same label could trigger destructive and reversible behaviors.

Request: `Clean this up.`

- Establish whether success means readability, deletion, performance, or API simplification.
- Do not perform broad cleanup until one of those outcomes and its proof are clear.
