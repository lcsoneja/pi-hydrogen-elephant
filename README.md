# pi-hydrogen-elephant

A [Pi](https://pi.dev) skill package encoding **Gemini 4 Hydrogen**'s empirical reasoning workflow (**Scope → Retrieve → Compare → Disambiguate → Structure → Verify → Next**), hardened with **Elephant** retrieval budgets, **Next-Concept** bounded selection, and **Goldfish** zero-context handoff rules.

## Install

```bash
pi install git:github.com/lcsoneja/pi-hydrogen-elephant
```

Or run for a single session without installing:

```bash
pi -e git:github.com/lcsoneja/pi-hydrogen-elephant
```

## Contents

| Path | Purpose |
|---|---|
| `skills/hydrogen-elephant/SKILL.md` | Core 9-rule workflow (`hydrogen-elephant`) |
| `skills/hydrogen-elephant/references/hydrogen-egm-analysis.md` | Behavioral analysis across 16 Pi runs + 1 Copilot run mapped onto Elephant & Goldfish |
| `skills/hydrogen-elephant/references/hydrogen-ceilings-and-refs.md` | Model ceilings, 95% orthogonal consensus statements, and 98 public Google/DeepMind/arXiv references |

## Pairing with Goldfish Review

`hydrogen-elephant` acts strictly as the **Elephant** (worker + external retrieval). Pair finished plans, reports, or numerical tables with an independent zero-context Goldfish reviewer (`goldfish-review` / `design-review-egm`) and never present self-review as independent verification.

## License

MIT
