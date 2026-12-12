# Hydrogen × Next-Concept × Elephant-Goldfish Analysis

Scope: 16 genuine `gemini-4-hydrogen` runs in Pi + 1 read-only Copilot session (sanitized summary).
Method: mined session logs for `model_change → gemini-4-hydrogen` + assistant `thinking` traces, plus one Copilot read-only spreadsheet audit.
Evidence quality: strong for thinking style (verbatim `thinking` blocks); moderate for outcomes (tool call counts, generated plan artifacts `OBJECTIVES.md`/`PLAN.md`). Limits: some Hydrogen `thinking` blocks are empty (provider redaction); Copilot `reasoningOpaque` is encrypted and analyzed from final `content` and tool calls only.

## 1. The Next-Concept Model (Bounded Selector)

The Next-Concept pattern defines a **bounded selector**, not an autonomous tutor:

- **Inputs from a vetted packet only:** Goal + versioned Curriculum/Options + prerequisite edges + dated Evidence + finite Candidates + Rubric (balancing goal relevance, prerequisite readiness, demonstrated gaps, explicit preference, and effort).
- **Deterministic filter first:** code checks prerequisites, drops unavailable/mastered items, and preserves uncertain cases. The selector never computes the prerequisite graph.
- **One `choice` decision** over remaining options with typed result + probabilities. **Abstain** (`review_prerequisite` / `short_diagnostic` / `learner_choice` / `insufficient_evidence`) if invalid, prerequisite-violating, or top options are too close under a locally calibrated policy (never a universal cutoff).
- **Main LLM owns explanation + override surface;** selector probability ≠ mastery probability. **Update state only at meaningful decision points** from observed results—never re-query unchanged state.

## 2. Hydrogen Behavior Across Sessions (Sanitized Summary)

| Session task type | Scale (thinks / texts / tool calls) | Observed execution pattern |
|---|---|---|
| Long multi-turn embedded voice-agent iteration | 3252 / 1917 / 3863 | Scope-first read of instructions/chats → session mining, memory recall, iterative doc refinement |
| Plan & handoff improvement | 1808 / 543 / 2005 | Diffed plan + handoff documents against hardware/latency evidence |
| Session continuation & archive audit | 1744 / 866 / 1721 + 209 plan | Batched memory search, workspace listing, and archive docs |
| Hardware buy-vs-cloud decision | 1076 / 566 / mixed bash + reads | Evaluated prompt sufficiency first; listed missing budget/spend breakdown instead of blind yes/no |
| Electron desktop app architecture | 1012 / 359 / 1178 | Artifact-driven build with heavy batched tool execution |
| Two-file operational comparison audit | 499 / 356 / 478 | Audited actual-vs-planned comparison semantics across workspace files |
| Spreadsheet comparison check (Pi) | 294 / 58 / 293 | Listed directory → inspected schema → verified comparison definitions |
| Redundant extension triage | 240 / 123 / 258 | Full extension inventory + performance bottleneck check |
| Metric glossary audit | 179 / 153 / 138 | Audited operational metric definitions across inputs |
| Skill availability check | 103 / 47 / 86 | Checked registered skills; stated missing capability honestly |
| Terminal-slowness triage | 99 / 33 / 78 | Inspected active tools/extensions to isolate bottlenecks |
| Skill authoring task | 76 / 9 / 68 | Checked authoring guidelines before creating new skill |
| Concept explainer | 39 / 22 / 25 | Concise overview; avoided over-teaching |
| Command settings inspection | 39 / 3 / 95 | Checked slash-command availability before answering |
| Embedded voice-agent objective plan (deep dive) | 20 / 5 / 44 | Scoped directory + parent → 5 daily logs + memory recall → `OBJECTIVES.md`/`PLAN.md` with exit gates; corrected 1M context vs provider output cap |
| Large spreadsheet audit (Copilot Ask, read-only) | — / 1 note / glob+view | Listed files → hit 4.2 MB file-size view limit → stopped with honest read-only limitation, no hallucinated parse |

## 3. Hydrogen's Reasoning Loop

**Loop (repeats every turn): Scope → Retrieve → Compare → Disambiguate → Structure → Verify → Next.**

1. **Scope-first opener.** First thought names current folder + parent + expected specs (`I'm currently examining [cwd] and its parent…`). No plan language before 1–2 reads.
2. **Retrieval in Elephant order.** Workspace listing + `memory_search` + daily logs + handoff/unresolved/plan files, then provenance expansion. Searches first and reads passages, but tends to read uncapped session files in huge runs—requiring an explicit 4K token cap.
3. **Compare current vs prior.** Links active workspace to prior session IDs and handoff files before proposing edits.
4. **Disambiguate intent and tooling.** Weighs concrete options and constraints (`framework A vs framework B`, `written plan vs tool action`, `prompt sufficiency`) before writing.
5. **Structure into artifacts with exit gates.** Emits structured objective/plan tables (`ID | Responsibility | Objective | Exit Gate`) followed by a numbered menu of next actions.
6. **Batched tool execution.** Uses parallel async batches (`Promise.all`) for reads; stops cleanly when tool mode is read-only or file size exceeds limits.
7. **Provider-limit precision.** Separates unified context windows (`1,048,576`) from provider-route `max_output_tokens` caps (e.g., Copilot 65.5K vs OpenRouter 943.7K) rather than conflating output cap with session continuity.
8. **Thinking cadence.** Short bold header + 1–2 first-person sentences + explicit next step; concrete, zero padding.

## 4. Mapping onto the Elephant & Goldfish Model

| Framework role | Hydrogen alignment | Evidence / gap |
|---|---|---|
| **Elephant — external memory** | Strong | Daily/session/handoff retrieval, explicit exit gates, file verification |
| **Elephant — intent & arbitration** | Strong | Logs user directives cleanly; surfaces blockers before editing |
| **Elephant — Next-Concept packet** | Strong (implicit) | Maps goals, constraints, options, and rubrics into one next decision |
| **Goldfish — fresh zero-context review** | Missing by default | Zero independent reviewers spawned in mined runs; self-correction cannot break shared blind spots |
| **Goldfish — findings, human decides** | Partial | Provides numbered menus, but rarely tracks formal accept/reject/defer findings logs |

**Operational conclusion:** Hydrogen is a natural **Elephant** worker. Treat every artifact it produces as unverified draft work until reviewed by a fresh-context **Goldfish** (`goldfish-review` / `design-review-egm`) with no forked conversation history.

## 5. Limits

- Mined counts (16 Pi runs + 1 Copilot run) verify thinking style and tool cadence, not end-task correctness against other models.
- Some provider `thinking` blocks were redacted/empty; Copilot `reasoningOpaque` payloads are encrypted and were not read.
- Internal Hydrogen classifier calibration thresholds remain undocumented externally.
