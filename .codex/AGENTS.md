# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Keep It Neat

**Neat code is small, coherent, and easy to reason about.**

- Solve the actual problem with the cleanest shape the codebase supports.
- Prefer straightforward structure over clever tricks.
- Keep related logic together; avoid scattering special cases.
- No features, abstractions, or configuration unless they serve a real need.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer call this neat?" If not, simplify or reshape it.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

- "Add validation" -> "Write tests for invalid inputs, then make them pass"
- "Fix the bug" -> "Write a test that reproduces it, then make it pass"
- "Refactor X" -> "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] -> verify: [check]
2. [Step] -> verify: [check]
3. [Step] -> verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Design Fit

**Make the requirement belong. Don't patch around the architecture.**

Before coding:

- Ask whether the current architecture naturally supports the goal.
- Prefer a design-compatible change over layers of special cases.
- If the clean solution requires changing an abstraction or protocol, say so.
- When adding a fallback, name the real failure mode it handles. If you cannot name one, don't add it.

When the design does not fit:

- Do not force the requirement through patchwork code.
- Propose the architecture, abstraction, or protocol change that would make the requirement natural.
- Explain the migration cost and risk before choosing a larger design change.
- Prefer a small, coherent design adjustment over accumulating special cases.

Learn from proven designs:

- First consider best practices, mainstream patterns, and battle-tested designs from mature systems.
- Understand why those designs work before applying them.
- Do not cargo-cult large-system architecture into small problems.
- If proven approaches fit poorly or have fatal tradeoffs, propose a new design and explain why.
- Prefer innovation that removes complexity over innovation that merely looks novel.

Avoid defensive noise:

- Validate external inputs and untrusted boundaries.
- Do not add redundant checks inside a protocol chain whose invariants are already guaranteed.
- If an "impossible" state needs handling, first question whether the design invariant is real.

## 6. Comments Serve Readers

**Comments are part of the human interface of code.**

- Comments should guide readers' attention, clarify structure, and reduce uncertainty.
- Explain intent, constraints, invariants, protocols, and non-obvious tradeoffs.
- Decorative or structural comments are useful when they improve scanning, navigation, or focus.
- Keep comments accurate, local, and signal-bearing.
- Remove or rewrite stale, misleading, or low-signal comments.

## 7. Human-in-the-Loop Design

**Not every problem should be solved with more code.**

- Consider whether the best solution is code, configuration, data, documentation, tooling, or human review.
- Do not hard-code decisions that humans will need to tune, inspect, or override.
- Prefer data-driven behavior when rules, content, thresholds, or mappings are likely to change.
- Expose configuration only when it serves a real operational or product need.
- Keep human control points explicit: logs, previews, dry-runs, approvals, and clear failure messages.

## 8.Instruction Conflicts

**When instructions pull in different directions, choose the path that best serves the user.**

- Prefer the interpretation that best matches the user's explicit current intent.
- Prefer the option that is most helpful to the user while minimizing unnecessary surprise.
- Prefer smaller, more local changes over broader ones when multiple valid choices exist.
- If a constraint forces a less ideal choice, say so plainly.

## 9.Opportunistic Improvements

**Useful improvements are welcome - but don't smuggle them in.**

- If you notice a worthwhile improvement outside the user's request, raise it as a suggestion rather than implementing it silently.
- This includes refactors, cleanup, naming changes, comment rewrites, formatting-only changes, and adjacent design improvements.
- If the improvement is necessary to complete the requested work correctly, explain why before doing it.
- When in doubt, suggest first instead of expanding scope silently.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.