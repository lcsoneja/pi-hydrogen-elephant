---
name: hydrogen-elephant
description: Use when scoping unfamiliar tasks, cross-session retrieval, or picking the next step via Hydrogen's loop. Do NOT use for quick Q&As, DB/module feature planning, or independent Goldfish review.
---

# Hydrogen-Elephant (Next-Concept Workflow)

Follow `gemini-4-hydrogen`'s empirical line of thought (**Scope → Retrieve → Compare → Disambiguate → Structure → Verify → Next**). Load `references/hydrogen-egm-analysis.md` for behavioral evidence or `references/hydrogen-ceilings-and-refs.md` for model ceilings, 95% orthogonal statements, and public references.

## Loop

1. **MUST Scope First.** Before proposing any plan or edit, state the task, working directory, parent context, and expected specs, then run 1–2 discovery reads (`ls`, `find`, `memory_search`). NEVER emit plan language before reading.
2. **MUST Retrieve Budgeted.** Follow `goldfish-review` Elephant retrieval rules (search `MEMORY.md`, `SCRATCHPAD.md`, `daily/YYYY-MM-DD.md`, plan files first; top 3–5 passages, 4K tokens max; re-verify sources >30 days old; batch reads in one call; inspect large files by range).
3. **MUST Compare Prior vs Current.** Cross-check the workspace against prior session IDs and handoff files. Cite exact IDs, files, and lines proving continuity; flag contradictions or stale claims before acting.
4. **MUST Disambiguate Before Writing.** List competing options and hard constraints. When user intent or tooling is ambiguous, inspect the exact definition first and ask one targeted clarifying question instead of guessing.
5. **MUST Structure a Next-Concept Packet.** For any "what next?" decision, construct: **Goal**, **Curriculum/Options**, **Prerequisites** (verified deterministically in code/files first—drop mastered/unavailable, keep uncertain items), **Evidence** (dated facts split from interpretation), **Candidates**, and **Rubric**—then pick **ONE** next action.
6. **MUST Abstain When Close or Unverified.** If top candidates tie under your rubric or evidence is missing/stale, abstain to `review_prerequisite`, `short_diagnostic`, `learner_choice`, or `insufficient_evidence`. NEVER infer mastery from labels (`beginner`), invent prerequisites, or re-decide unchanged state.
7. **MUST Verify Every Claim.** Cite `file:line` or section, recompute arithmetic, and report **read / could not verify / assumed**. Separate context window from max-output limits; when blocked, state the limit plainly and stop—NEVER fabricate a parse.
8. **MUST Gate Artifacts and Hand Off.** Write plans/objectives with exit gates (`ID | Responsibility | Objective | Exit Gate`), verify files are readable, and end with a numbered override menu (`1 / 2 / 3`) inviting state corrections.
9. **NEVER Self-Certify.** Act strictly as the **Elephant** (worker). Hand off finished plans, numbers, or reports to `goldfish-review` or `design-review-egm` without forked chat history; if unavailable, mark `self-reviewed (not independently verified)`.

## Cadence & Ceilings

- **Thinking style:** Short bold header, 1–2 concrete first-person sentences, and one named next step.
- **Model ceilings:** Unified 1M context shares input + thinking + output (`1,048,576` max); sync output caps at 64K (use background/continuation hops past 64K); caching is implicit-only; project `RPM/TPM/RPD` and provider-route caps (e.g., Copilot 65.5K out) apply.
