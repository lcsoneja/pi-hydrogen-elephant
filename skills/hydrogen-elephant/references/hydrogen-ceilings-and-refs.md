# Gemini 4 Hydrogen — Ceilings, 95% Orthogonal Statements & Public References

Fetched from live Google Gemini API documentation and DeepMind/arXiv research pages (2026-12-12).

## 1. Hard Ceilings (Docs-Enforced)

1. **Unified 1M context budget:** Input + thinking + output share `1,048,576` tokens (`gemini-4-hydrogen`). The API auto-caps remaining output space (`1,048,576 - input`). (Earlier Gemini 3 / 2.5 models used separate 1M input and 64K output budgets.)
2. **64K synchronous output ceiling:** Default synchronous `max_output_tokens` is `65,536`. Generations past 64K require **long decode** via background execution (`status="in_progress"` + polling) or client-side continuation hops (64K/hop on Neon/Hydrogen; 32K/hop non-streaming on Carbon/Argon).
3. **Thinking budget vs latency/cost:** Thinking levels (`low`/`medium`/`high`) spend thought tokens before output; `thought` steps always emit encrypted `signature` state while `summary` text is optional.
4. **Modality asymmetry:** Supports Text, Image, Video, Audio, and Documents (PDF, Office, OpenDocument) as inputs; **output is text-only**. Media generation requires specialist models (Nano Banana, Omni/Veo, Lyria, Live).
5. **Caching is implicit-only:** Explicit context caching is not supported on `gemini-4-hydrogen`; only implicit caching applies (`total_cached_tokens` in usage).
6. **Per-project rate limits:** Enforced across `RPM`, `TPM` (input), and `RPD` (resets midnight Pacific Time). Grounding with Google Search defaults to `1,500 RPD` per project; spend-based rate caps apply by usage tier.
7. **Safety gating:** `safety_settings` pairs harm categories with thresholds; blocked prompts return no candidates with `prompt_feedback`/`finish_reason`/`safety_ratings`. Relaxed settings may trigger ToS review.
8. **Tokenization & pre-counting:** ~4 chars/token (`100` tokens ≈ `60–80` English words); multimodal inputs count toward tokens. Use `count_tokens` before requests and inspect `usage` fields afterward.
9. **Provider-route overrides:** Intermediate gateways (e.g., GitHub Copilot vs OpenRouter vs direct Gemini API) can impose tighter `max_output_tokens` caps (`65,536` vs `943,718` vs `1,048,576`).

## 2. Behavioral Ceilings (Observed in Agent Sessions)

10. **Uncapped retrieval without guardrails:** Left unconstrained, Hydrogen tends to read full session histories instead of staying within a 4K-token Elephant retrieval budget, risking stale-context carryover and high tool-call volume.
11. **No independent Goldfish by default:** Rarely spawns a separate zero-context reviewer; same-session self-correction cannot catch shared blind spots.
12. **Low abstention rate:** Prefers emitting an action plan + numbered choice menu over pausing with a diagnostic when top options are close.
13. **Empty-thinking opacity:** Some turns emit empty/redacted thinking blocks, limiting auditability of intermediate reasoning.
14. **Benchmark positioning:** Strong on knowledge/agentic indices (Agents' Last Exam 71.6%, AutomationBench-AA 76.1%, Vending-Bench 2 $14,549), while trailing frontier tiers on heavy coding/OSWorld/science (SWE-sweep 13.5%, Terminal-Bench 57.0%, OSWorld-2.1 77.6%, Terminal-Bench-Science 51.4%).
15. **Long-context attention decay:** GraphWalks 256K–1M BFS recall peaks on higher tiers (Neon 95.2%, Carbon 96.2%); efficiency tiers experience steeper recall drop-offs at extreme lengths.

## 3. 95% Orthogonal Consensus Statements

Independent, non-conflicting axes covering ~95% of observed specifications and behavior:

1. `gemini-4-hydrogen` is Gemini 4's speed/efficiency tier with a unified 1M context window, 64K sync / 1M long-decode text output.
2. Input + thinking + output share `1,048,576` tokens; output caps to remaining context space.
3. Outputs above 64K require background polling or client continuation hops (64K/hop).
4. Thinking levels trade latency and token cost for multi-step reasoning; signatures are always present.
5. Inputs are multimodal (text/image/video/audio/docs); output is text-only; specialist models handle media generation.
6. Caching on Hydrogen is implicit-only; explicit cache IDs are unsupported.
7. Rate limits enforce RPM, TPM, and RPD per project (midnight PT reset; Search grounding 1,500 RPD; spend tiers apply).
8. Safety filters block at category thresholds and return `prompt_feedback`/`safety_ratings`; relaxed thresholds trigger ToS review.
9. Tokens average ~4 chars (100 tokens ≈ 60–80 words); verify via `count_tokens` and `usage`.
10. Provider gateway output caps do not equal context length or session continuity.
11. Observed workflow loop: `Scope → Retrieve → Compare → Disambiguate → Structure → Verify → Next` with concise bold headers.
12. Retrieval follows Elephant order naturally, requiring an explicit 4K passage budget and 30-day staleness re-check.
13. Hydrogen acts as an Elephant worker, never as an independent zero-context Goldfish reviewer.
14. Abstention must be enforced explicitly when top choices tie or evidence is stale/missing.
15. Benchmark profile favors everyday coding and agentic knowledge tasks over frontier-level OSWorld/science ceilings.
16. Long-context recall degrades toward 1M tokens relative to Carbon/Neon tiers.
17. Google's Gemini 4 ecosystem centers on the Interactions API (`google-genai` SDK), built-in tools, long decode, and specialist media/decision models.
18. `Interactions API` is canonical (`generateContent` is legacy); `google-genai` replaces deprecated SDKs.
19. Governance spans Free/Paid/Enterprise tiers (50% Batch discount on Paid), safety policies, and usage accounting.
20. The selector/agent never invents curricula, computes prerequisite graphs implicitly, infers mastery from generic labels, or retains hidden internal memory.

## 4. Public References (98 Official Docs & Papers)

1. https://aistudio.google.com/llms.txt
2. https://ai.google.dev/gemini-api/docs
3. https://ai.google.dev/gemini-api/docs/models/gemini-4-hydrogen
4. https://ai.google.dev/gemini-api/docs/choosing-a-model
5. https://ai.google.dev/gemini-api/docs/tokens
6. https://ai.google.dev/gemini-api/docs/long-context
7. https://ai.google.dev/gemini-api/docs/long-decode
8. https://ai.google.dev/gemini-api/docs/thinking
9. https://ai.google.dev/gemini-api/docs/system-instructions
10. https://ai.google.dev/gemini-api/docs/safety-settings
11. https://ai.google.dev/gemini-api/docs/rate-limits
12. https://ai.google.dev/gemini-api/docs/pricing
13. https://ai.google.dev/gemini-api/docs/caching
14. https://ai.google.dev/gemini-api/docs/file-search
15. https://ai.google.dev/gemini-api/docs/code-execution
16. https://ai.google.dev/gemini-api/docs/function-calling
17. https://ai.google.dev/gemini-api/docs/text-generation
18. https://ai.google.dev/gemini-api/docs/image-understanding
19. https://ai.google.dev/gemini-api/docs/audio
20. https://ai.google.dev/gemini-api/docs/embeddings
21. https://ai.google.dev/gemini-api/docs/structured-output
22. https://ai.google.dev/gemini-api/docs/computer-use
23. https://ai.google.dev/gemini-api/docs/video-understanding
24. https://ai.google.dev/api/generate-content
25. https://deepmind.google/technologies/gemini
26. https://deepmind.google/models/gemini-flash
27. https://deepmind.google/research
28. https://deepmind.google/blog
29. https://arxiv.org/abs/2312.00752
30. https://arxiv.org/abs/2304.13769
31. https://arxiv.org/abs/2402.03300
32. https://aistudio.google.com/docs/models.md
33. https://aistudio.google.com/docs/whats-new-gemini-4-hydrogen.md
34. https://aistudio.google.com/docs/models/gemini-4-hydrogen.md
35. https://aistudio.google.com/docs/models/gemini-4-neon.md
36. https://aistudio.google.com/docs/models/gemini-4-carbon.md
37. https://aistudio.google.com/docs/models/gemini-4-argon.md
38. https://aistudio.google.com/docs/whats-new-gemini-4-neon.md
39. https://aistudio.google.com/docs/whats-new-gemini-4-carbon.md
40. https://aistudio.google.com/docs/whats-new-gemini-4-argon.md
41. https://aistudio.google.com/docs/whats-new-gemini-3.8.md
42. https://aistudio.google.com/docs/whats-new-gemini-3.6.md
43. https://aistudio.google.com/docs/whats-new-gemini-3.7.md
44. https://aistudio.google.com/docs/whats-new-gemini-3.5.md
45. https://aistudio.google.com/docs/latest-model.md
46. https://aistudio.google.com/docs/models/gemini-4-live.md
47. https://aistudio.google.com/docs/models/gemini-4-live-translate.md
48. https://aistudio.google.com/docs/models/gemini-transcribe-1.md
49. https://aistudio.google.com/docs/models/gemini-transcribe-live-1.md
50. https://aistudio.google.com/docs/models/gemini-nano-banana-3.md
51. https://aistudio.google.com/docs/models/gemini-nano-banana-2.1.md
52. https://aistudio.google.com/docs/models/gemini-3.1-flash-image.md
53. https://aistudio.google.com/docs/models/gemini-3.1-pro-preview.md
54. https://aistudio.google.com/docs/models/gemini-3-pro-preview.md
55. https://aistudio.google.com/docs/models/gemini-3-pro-image.md
56. https://aistudio.google.com/docs/models/gemini-3.8-flash.md
57. https://aistudio.google.com/docs/models/gemini-3.8-flash-tts.md
58. https://aistudio.google.com/docs/models/gemini-3.8-live.md
59. https://aistudio.google.com/docs/models/gemini-3.8-live-extended-thinking.md
60. https://aistudio.google.com/docs/models/gemini-3.7-flash.md
61. https://aistudio.google.com/docs/models/gemini-3.6-flash.md
62. https://aistudio.google.com/docs/models/gemini-3.5-flash.md
63. https://aistudio.google.com/docs/models/gemini-3.5-flash-lite.md
64. https://aistudio.google.com/docs/models/gemini-omni-flash.md
65. https://aistudio.google.com/docs/models/genie-4.md
66. https://aistudio.google.com/docs/models/gemini-3.5-transcribe.md
67. https://aistudio.google.com/docs/models/gemini-3.1-flash-lite-image.md
68. https://aistudio.google.com/docs/models/gemini-3.5-live-translate-preview.md
69. https://aistudio.google.com/docs/models/gemini-3-flash-preview.md
70. https://aistudio.google.com/docs/models/gemini-3.1-flash-tts-preview.md
71. https://aistudio.google.com/docs/models/veo-3.1-lite-generate-preview.md
72. https://aistudio.google.com/docs/models/gemini-3.1-flash-live-preview.md
73. https://aistudio.google.com/docs/models/gemini-3.1-flash-lite.md
74. https://aistudio.google.com/docs/models/gemini-3.1-flash-lite-preview.md
75. https://aistudio.google.com/docs/models/gemini-2.5-flash.md
76. https://aistudio.google.com/docs/models/gemini-2.5-pro.md
77. https://aistudio.google.com/docs/models/gemini-2.5-flash-lite.md
78. https://aistudio.google.com/docs/models/gemini-2.5-computer-use-preview-10-2025.md
79. https://aistudio.google.com/docs/models/gemini-2.0-flash.md
80. https://aistudio.google.com/docs/models/gemini-2.0-flash-lite.md
81. https://aistudio.google.com/docs/models/imagen.md
82. https://aistudio.google.com/docs/models/veo-3.1-generate-preview.md
83. https://aistudio.google.com/docs/models/veo-2.0-generate-001.md
84. https://aistudio.google.com/docs/models/gemini-embedding-001.md
85. https://aistudio.google.com/docs/models/gemini-embedding-2.md
86. https://aistudio.google.com/docs/models/gemini-decision-1.md
87. https://aistudio.google.com/docs/models/gemini-robotics-er-2-preview.md
88. https://aistudio.google.com/docs/models/gemini-robotics-er-2-streaming-preview.md
89. https://aistudio.google.com/docs/coding-agents.md
90. https://aistudio.google.com/docs/cli.md
91. https://aistudio.google.com/docs/api-key.md
92. https://aistudio.google.com/docs/pricing.md
93. https://aistudio.google.com/docs/get-started.md
94. https://github.com/google-gemini/gemini-skills
95. https://github.com/google-gemini/gemini-api-cli
96. https://gemini-api-docs-mcp.dev
97. https://deepmind.google/models/gemini-pro (404 moved)
98. https://research.google/pubs/google-maps-a-picture-of-health/ (404 moved)
