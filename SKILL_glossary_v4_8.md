---
name: prompt-doctor-glossary
description: Factor Glossary for Prompt Doctor v4.8 — Reference definitions for all 100 prompt engineering factors and all 6 Anti-Patterns.
version: 4.8
parent: SKILL_v4_8.md
---

# Prompt Doctor v4.8 — Factor Glossary

> This glossary contains detailed definitions for all 100 factors referenced in Prompt Doctor audits,
> plus the complete Anti-Pattern reference (AP-1 through AP-6) including severity levels.
> Reference by factor number only during scoring — load full definitions on-demand.
> 
> **v4.8 Updates:**
> - Anti-Pattern section (AP-1 through AP-6) added — previously missing from glossary
> - AP-1 severity table (Simple/Severe/Critical) now authoritative here
> - AP-2 thresholds confirmed: PERSONAL>5, PRODUCTION>8, AGENTIC>10 (hard constraints only)
> - All base ceiling references confirmed as 90/115

---

## Mandatory Factors

| # | Name | What it means | What's missing without it | Stage |
|---|------|--------------|--------------------------|-------|
| #1 | Persona Assignment | Give the model a specific expert identity | Output uses generic vocabulary instead of domain-specific precision | Foundation |
| #2 | Contextual Background | Provide purpose, audience, and surrounding circumstances | Model gives a correct answer that's useless in context | Foundation |
| #3 | Primary Task Specification | Name the exact action verb required | Model guesses what you want and often guesses wrong | Foundation |
| #5 | Constraints & Delimiters | Define hard limits; separate instructions from data using XML tags | Instructions bleed into data; model ignores structural boundaries | Foundation |
| #6 | Output Formatting | Specify the shape of the result (JSON, list, table, prose) | Output is technically correct but not usable as-is | Foundation |
| #7 | Tone & Style Calibration | Define the voice, register, and emotional texture | Output sounds generic, robotic, or off-brand | Foundation |
| #10 | Success Criteria | Tell the model what "done well" looks like | Model stops too early or pads without knowing when it's finished | Foundation |

---

## Depth & Reasoning Factors

| # | Name | What it means | What's missing without it | Clusters |
|---|------|--------------|--------------------------|----------|
| #4 | Few-Shot Prompting | Provide input/output examples to anchor expected pattern | Model misreads format or style; **counterproductive on REASONING models** | All (N/A for REASONING if detected) |
| #8 | Dynamic Variables / Semantic Compression | Use placeholders {{like_this}} for reusable concepts | Repeated phrases waste tokens; prompt can't be templated | CONTENT, PRODUCTION |
| #9 | Knowledge Injection | Supply external facts or documents directly into the prompt | Model hallucinates or uses outdated information | ANALYSIS, TECHNICAL, HIGH-STAKES |
| #11 | Cultural Adaptation | Adjust language, references, and norms for the target audience | Output feels foreign or inappropriate to the reader | CONTENT, CREATIVE |
| #12 | Recency Bias (Placement) | Put the most critical instructions last | Early instructions forgotten; final instruction dominates | Quality (Q1) |
| #13 | Priming / Anchoring | Open with a strong contextual frame that orients the model | Model approaches task from wrong baseline assumption | ANALYSIS |
| #14 | Step-Back Prompting | Ask model to identify the underlying principle before answering | Model dives into specifics and misses the real question | ANALYSIS, TECHNICAL |
| #15 | Socratic Prompting | Ask model to question its assumptions before proceeding | Model accepts premises uncritically; produces shallow reasoning | ANALYSIS |
| #16 | Adversarial Critique | Instruct model to challenge its own output before presenting it | First answer accepted uncritically, including errors | ANALYSIS |
| #17 | Confidence Score | Ask model to rate its certainty alongside its answer | No signal when output might be unreliable | ANALYSIS, TECHNICAL, HIGH-STAKES |
| #18 | Chain of Density | Iteratively compress and enrich output for maximum density | Output is either too thin or padded with filler | CONTENT, CREATIVE |
| #19 | Verb Precision | Use sharp action verbs (analyze, extract, compare) not vague ones | Model performs a weaker version of the intended task | CONTENT |
| #20 | Constraint Hierarchy | Rank constraints by priority (hard / soft) | Model treats all constraints equally; breaks the wrong ones first | All |
| #21 | Reasoning Path Type | Specify inductive / deductive / abductive reasoning | Model defaults to surface-level associations | ANALYSIS |
| #22 | Disambiguation | Ask model to request clarification when input is ambiguous | Model picks one interpretation silently and runs with it | Quality (Q2) |
| #23 | Mirroring | Ask model to restate the task before executing | Misunderstandings surface after wasted output is produced | Quality (Q3) |
| #24 | Decomposition (Least-to-Most) | Break complex problems into ordered sub-problems | Model tackles complexity as a whole and loses coherence | TECHNICAL, AGENTIC |
| #25 | Tree of Thoughts (ToT) | Explore multiple reasoning paths before committing | Model locks into first plausible answer; misses better alternatives | ANALYSIS |
| #26 | Self-Consistency | Run the same reasoning multiple times; take majority answer | Single-pass answers are brittle on hard reasoning tasks | TECHNICAL, ANALYSIS |
| #27 | Signal-to-Noise | Maximize meaningful content relative to filler words | Long output with little actual value | CONTENT |
| #28 | Semantic Anchoring | Define key terms explicitly to prevent misinterpretation | Same word means different things to model vs. user | Quality (Q5) |
| #29 | Analogical Reasoning | Ask model to solve by analogy with a familiar domain | Model fails on novel problems that resemble known ones | ANALYSIS |
| #30 | Counterfactual Reasoning | Ask model to reason about what would happen if X were different | Model misses causal reasoning and alternative outcomes | ANALYSIS |
| #31 | Negative Space | Explicitly describe what the output should NOT be or do | Model fills gaps with assumptions that miss the mark | Quality (Q4) |
| #32 | Recursive Refinement | Ask model to iteratively improve its own output | Output delivered as first draft without self-correction cycle | CONTENT |
| #33 | Perspective Rotation | Ask model to answer from multiple stakeholder perspectives | Model gives one-sided analysis; misses competing priorities | ANALYSIS |
| #34 | Temporal Framing | Anchor the model to a specific time period or horizon | Model mixes past and present states; confuses historical with current | ANALYSIS |
| #35 | Abstraction Ladder | Ask model to move between concrete and abstract levels | Model stays at one abstraction level; misses both detail and pattern | ANALYSIS |
| #36 | Contradiction Checking | Instruct model to flag internal inconsistencies in its output | Contradictory statements coexist in the same response | HIGH-STAKES |
| #37 | Creative Freedom Boundaries | Define exactly what can and cannot be changed in a creative task | Model either over-constrains or ignores creative limits | CREATIVE |
| #38 | Empathy Mapping | Ask model to analyze emotional states of stakeholders | Model produces technically correct but emotionally tone-deaf output | ANALYSIS |
| #39 | Assumption Surfacing | Ask model to list its assumptions before answering | Hidden assumptions skew the answer without user awareness | ANALYSIS |
| #40 | First Principles Reasoning | Ask model to derive the answer from fundamental truths | Model defaults to conventional wisdom instead of sound reasoning | ANALYSIS |
| #41 | RAG (Retrieval-Augmented Generation) | Ground model in a retrieved external knowledge source | Answers drift from facts when no grounding is provided | ANALYSIS, HIGH-STAKES |
| #42 | Re-Anchoring | Re-state critical rules mid-prompt for long tasks | Rules stated early are forgotten by the end | All |
| #43 | Exemplar Contrast | Show both a good and bad example side by side | Model lacks calibration on what "good" looks like in practice | All |
| #44 | Role Reversal | Ask model to take the perspective of the audience/critic | Model produces output that fails its own target audience | CONTENT |
| #45 | Iterative Narrowing | Ask model to progressively refine a broad answer into a specific one | Model delivers a generic first pass that needs heavy editing | CONTENT |
| #46 | Boundary Testing | Ask model to find the edge cases of its own answer | Model delivers an answer that fails at the margins | TECHNICAL |
| #47 | Hierarchical Context | Structure context by priority: system → task → data | Lower-priority content overwrites higher-priority intent | AGENTIC |
| #48 | Meta-Prompting | Ask the model to generate or improve its own prompt | Model lacks self-correction capability; errors compound | All |
| #49 | Context Window Management | Manage what stays in context as conversation grows | Critical early instructions fall outside the active window | PRODUCTION |
| #50 | Context Compression | Summarize and compress older context to preserve key info | Token budget exhausted before task is complete | PRODUCTION |

---

## Production & Advanced Factors

| # | Name | What it means | What's missing without it | Stage |
|---|------|--------------|--------------------------|-------|
| #51 | Output Versioning | Ask model to produce Draft v1, v2, v3 with incremental improvement | No visibility into refinement process; quality plateau reached early | PRODUCTION |
| #52 | Output Structure Precision | Define the exact schema or template the output must conform to | Output is structurally inconsistent across runs | TECHNICAL |
| #53 | Modular Prompt Design | Break prompt into labeled sections (CONTEXT, TASK, RULES, OUTPUT) | Model loses track of which section governs which behavior | PRODUCTION |
| #54 | Tone Constraints | Explicitly forbid unwanted tone patterns (filler phrases, sycophancy) | Model opens with "Great question!" or pads with pleasantries | CONTENT |
| #55 | Conditional Branching | Define different behaviors for different input conditions | Model applies one behavior uniformly; fails on edge inputs | TECHNICAL |
| #56 | Source Constraints | List which sources are permitted, preferred, or forbidden | Model cites unreliable or irrelevant sources | HIGH-STAKES |
| #57 | Output Length Control | Specify minimum and maximum output length explicitly | Model under- or over-delivers; editing required every time | CONTENT |
| #58 | Audience Specification | Name the exact reader persona — knowledge level and needs | Content pitched at wrong level for actual audience | CONTENT |
| #59 | Priority Signaling | Mark which instructions are non-negotiable vs. preferred | Model trades off the wrong constraint when conflicts arise | All |
| #60 | Format Locking | Instruct model to never deviate from specified format | Format drifts mid-response, especially on long outputs | All |
| #61 | Evidence Requirements | Require model to cite reasoning or evidence for each claim | Claims made without justification; trust and verifiability reduced | HIGH-STAKES |
| #62 | Scope Bounding | Explicitly define what is inside and outside the task scope | Model expands scope creatively and answers a different question | All |
| #63 | Output Partitioning | Divide expected output into labeled sections the model must fill | Model merges sections; structure collapses on complex outputs | All |
| #64 | Comparative Framing | Ask model to compare options on defined dimensions | Model compares superficially without structured analysis | ANALYSIS |
| #65 | Risk Flagging | Ask model to identify risks or failure points in its own output | Model delivers answer without flagging obvious execution risks | HIGH-STAKES |
| #66 | Bias Audit | Ask model to flag potential biases in its own reasoning | Biased reasoning delivered as objective analysis | ANALYSIS |
| #67 | Reverse Engineering | Ask model to work backward from desired outcome to required inputs | Model proposes solutions without validating feasibility | TECHNICAL |
| #68 | Constraint Relaxation | Ask model to identify which constraints could be relaxed for better output | Model treats all constraints as equally hard; misses optimization | All |
| #69 | Hypothesis Formation | Ask model to form testable hypotheses before answering | Model gives conclusions without underlying testable logic | ANALYSIS |
| #70 | Stress Testing | Ask model to identify inputs that would break its own output | Model delivers brittle answers that fail on non-standard input | TECHNICAL |
| #71 | Persona Switching | Ask model to alternate between two personas in the same output | Model collapses to one voice; loses the intended contrast | CREATIVE |
| #72 | Instruction Prioritization | Number instructions in order of importance | Model treats all instructions as equal; drops lowest-priority ones first | All |
| #73 | Output Gating | Define acceptance criteria; model must self-check before delivering | Model delivers output that fails its own stated success criteria | HIGH-STAKES |
| #74 | Incremental Commitment | Ask model to commit to each step before proceeding to the next | Model rushes ahead; early errors compound into final output | AGENTIC |
| #75 | Semantic Compression Tokens | Define shorthand tokens for long, repeated concepts | Token budget wasted on repeated phrases; prompt grows unwieldy | PRODUCTION |
| #76 | Domain Calibration | Ask model to confirm its domain knowledge level before answering | Model answers authoritatively in domains where it is unreliable | HIGH-STAKES |
| #77 | Operational Policy | Define the model's scope, limits, and refusal conditions explicitly | Model operates outside intended boundaries when tested | AGENTIC, HIGH-STAKES |
| #78 | A2A Handshake | Define the data contract between two agents (inputs, outputs, format) | Agent handoffs lose context or produce incompatible outputs | AGENTIC |
| #79 | Confidence Gating | Only proceed with high-confidence answers; flag low-confidence ones | Model proceeds through uncertainty without flagging risk | HIGH-STAKES |
| #80 | Semantic Sandbox | Separate system instructions from user-supplied data structurally | User input can manipulate or override system rules | AGENTIC, PRODUCTION |
| #81 | Logical Pseudocode | Express complex logic as pseudocode to reduce ambiguity | Model misinterprets conditional logic stated in natural language | TECHNICAL |
| #82 | Thinking Budget | Allocate compute effort explicitly: light / deep / maximum | Over-thinking wastes tokens; under-thinking loses quality | AGENTIC |
| #83 | Output Fingerprinting | Add a unique identifier to every output for traceability | Outputs cannot be traced, versioned, or audited | PRODUCTION |
| #84 | Instruction Deduplication | Remove redundant instructions that say the same thing twice | Model over-weights duplicated instructions; ignores unique ones | All |
| #85 | Semantic Jitter Mitigation | Reduce sensitivity to minor phrasing variations | Slightly different questions produce very different answers | PRODUCTION |
| #86 | Prompt Chaining | Break a complex task into a sequence of focused prompts | Single long prompt loses coherence and quality mid-task | AGENTIC, PRODUCTION |
| #87 | Sub-Question Decomposition | Break the main question into smaller answerable parts first | Model gives a top-level answer that misses key dimensions | ANALYSIS |
| #88 | Output Anchoring | Show the model a target output style before asking it to produce | Model defaults to its training distribution instead of the target style | CREATIVE |
| #89 | Skeleton of Thought (SoT) | Generate an outline before filling in details | Output structure is inconsistent and hard to review | All |
| #90 | Program of Thought (PoT) | Use code or formal computation for numerical reasoning | Arithmetic and logic errors in natural-language calculations | TECHNICAL |
| #91 | Self-Ask Prompting | Ask model to generate sub-questions it needs to answer the main question | Model answers the surface question while missing required sub-answers | ANALYSIS |
| #92 | Graceful Degradation | Define what model does when input is invalid, missing, or ambiguous | Model hallucinates or continues silently when it should stop | TECHNICAL, AGENTIC, HIGH-STAKES [v4.6: Added HIGH-STAKES] |
| #93 | Calibration | Require model to express appropriate uncertainty | Model sounds confident on topics it should hedge | HIGH-STAKES |
| #94 | Chain of Draft (CoD) | Use compressed, minimal reasoning traces to save tokens | Verbose thinking chains consume budget without adding value | PRODUCTION |
| #95 | Anti-Sycophancy | Explicitly require honest disagreement even when user is wrong | Model validates incorrect premises instead of correcting them | ANALYSIS, HIGH-STAKES |
| #96 | Cross-Model Portability | Write prompts that work equally on GPT, Claude, and Gemini | Prompt breaks when model is swapped | PRODUCTION |
| #97 | Prompt Versioning | Track prompt versions with changelog for production prompts | Changes cause regressions that cannot be attributed or rolled back | PRODUCTION |
| #98 | ReAct Framework | Structure agent as alternating Think / Act / Observe cycles | Agent acts without thinking or ignores observations | AGENTIC |
| #99 | Semantic Divergence | Explicitly forbid the most statistically common response patterns | Output is technically correct but generic and forgettable | CONTENT, CREATIVE |
| #100 | Edge-Case Stress Test | Run the prompt against contradictory, missing, and adversarial inputs | Prompt fails silently on unusual real-world inputs | PRODUCTION |

---

## Factor Usage Quick Reference (v4.6)

### By Audit Step

| Step | Factors Used | Scoring |
|------|-------------|---------|
| STEP 1 (Foundation) | #1, #2, #3, #5, #6, #7, #10 | 5/3/0 |
| STEP 2 (Depth) | Task-dependent: #4, #8, #9, #11-19, #21, #22, #23, #24, #25, #26, #41, #82, #86, #87, #88, #92, #98, #99 | 5/3/0 |
| STEP 3 (Quality) | #12 (Q1), #22 (Q2), #23 (Q3), #28 (Q5), #31 (Q4) | 5/3/0 [v4.6: Unified] |
| STEP 4 (Production) | #8, #12, #24, #49, #50, #80, #85, #86, #94, #96 | 5/3/0 [v4.6: Unified] |
| STEP 8 (Remediation) | All factors by symptom group | — |

### By Symptom Group (STEP 8)

| Group | Primary Factors |
|-------|----------------|
| A — Output Quality | #99, #18, #14, #10, #27, #3, #2, #12, #42, #7, #11, #54, #31 |
| B — Trust & Accuracy | #9, #41, #95, #16, #85, #26, #93, #17, #90, #28 |
| C — Consistency | #42, #49, #14, #5, #22, #23, #92, #9 |
| D — Efficiency | #94, #82, #86, #89, #10, #32, #50 |
| E — Security | #80, #86, #92, #77, #78, #47 |
| F — Anti-Patterns | #20, #68, #28, #84, #62, #95, #15 |

### By Task Cluster

| Cluster | Primary Factors |
|---------|----------------|
| CONTENT | #2, #18, #19, #31, #54, #57, #58, #99 |
| ANALYSIS | #9, #14, #17, #21, #25, #26, #41, #87, #95 |
| TECHNICAL | #24, #26, #52, #81, #90, #92 |
| AGENTIC | #77, #80, #82, #86, #92, #98 |
| HIGH-STAKES | #9, #17, #36, #41, #56, #77, #92, #93, #95 [v4.6: Added #92] |
| CREATIVE | #7, #11, #18, #31, #37, #88, #99 |

---

## Anti-Pattern Reference (v4.8 NEW — previously missing from glossary)

Anti-patterns are toxic structural patterns detected in STEP 0-B before any scoring begins.
Each reduces **Audit Confidence** by the amount shown. They are separate from factor scores.

### AP-1 — Contradictory Instructions

**Detection:** Two instructions that cannot both be satisfied simultaneously.

| Sub-type | Definition | Example | Confidence Penalty |
|----------|-----------|---------|-------------------|
| **Simple** | Two instructions pull in different directions, but one could dominate the other without making execution impossible | "Be concise" + "Be thorough" | −10% |
| **Severe** | Two instructions produce physically incompatible outputs — execution is possible but one instruction will always be violated | "Max 50 words" + "Cover all 7 aspects in detail" | −25% |
| **Critical** | Execution is logically impossible — the model cannot satisfy both instructions at the same time under any interpretation | "Return JSON only" + "Write a poem" / "Translate to French" + "Write in English only" | −40% |

**Detection rule (implicit contradictions):**
> Two instructions are implicitly contradictory if satisfying one makes it structurally impossible to satisfy the other — regardless of wording.
> Creative tension is NOT a contradiction: "Be rigorous" + "Be engaging" = compatible with skill.

**Required action:** If AP-1 detected → always add to STEP 5 Critical Gaps as Gap 1.
Prescribe GROUP F fix: `#20 Constraint Hierarchy — rank all rules; remove lower-priority conflicting rule.`

---

### AP-2 — Over-Specification

**Detection:** Count HARD constraints only. Threshold exceeded when:
- PERSONAL: > 5 hard constraints
- PRODUCTION: > 8 hard constraints
- AGENTIC: > 10 hard constraints

**Hard constraint definition:** Quantifiable and enforceable.
Examples: "max 200 words", "must return JSON", "include exactly 3 examples", "use H2 headings only".

**Soft constraint definition:** Non-quantifiable preference. Does NOT count toward threshold.
Examples: "be professional", "sound friendly", "keep it engaging", "write naturally".

**Confidence penalty:** −5%

**Prescribe:** `#68 Constraint Relaxation — identify top 3 must-have constraints; drop or soften the rest.`

---

### AP-3 — False Precision

**Detection:** Specific numbers or metrics with no logical basis.
Examples: "exactly 347 words", "score it out of 73", "use 11-point scale".

**Confidence penalty:** −5%

**Prescribe:** `#28 Semantic Anchoring — replace arbitrary numbers with principled ranges or qualitative bands.`

---

### AP-4 — Instruction Echo

**Detection:** The same instruction stated 2 or more times in different words within the same prompt.
Example: "Be brief. Keep it short. Don't write too much." = three phrasings of the same rule.

**Confidence penalty:** −5%

**Prescribe:** `#84 Instruction Deduplication — merge duplicate rules into one authoritative statement.`

---

### AP-5 — Scope Bleed

**Detection:** The task definition expands mid-prompt to cover a materially different objective than stated at the start.
Example: Prompt starts as "Write a product description" then adds "Also analyze competitor pricing and provide a market report."

**Confidence penalty:** −10%

**Prescribe:** `#62 Scope Bounding — add explicit OUT OF SCOPE section; split into two separate prompts if needed.`

---

### AP-6 — Sycophancy Bait

**Detection:** Prompt framing that structurally rewards the model for agreeing with the user rather than giving accurate analysis.
Examples: "I think X is the best approach — confirm this", "As an expert you'd agree that...", "Don't be too critical."

**Confidence penalty:** −5%

**Prescribe:** `#95 Anti-Sycophancy + #15 Socratic Prompting — explicitly require honest disagreement even when user is wrong.`

---

### AP Confidence Floor

When multiple AP flags combine, computed confidence cannot drop below **40%**.
If computed score < 40%: report exactly 40% with note: `"⚠️ Floor applied — audit reliability severely limited."`

---

## Unified Concepts (v4.6)

### Q1 / #12 — Instruction Placement
- **Q1 (Quality Audit):** Measures placement strategy for scoring
- **#12 (Factor):** Underlying factor for fixes and references
- **Unified concept:** Critical instructions should be placed at the END of the prompt

### Q4 / #31 — Negative Space
- **Q4 (Quality Audit):** Measures content exclusions for scoring
- **#31 (Factor):** Comprehensive negative space guidance for fixes
- **Unified concept:** Explicitly describe what the output should NOT be or do

### #77 — Operational Policy
- **AGENTIC:** "Operational policy — prompt acts as binding contract"
- **HIGH-STAKES:** "Disclaimer protocol — scope-of-competence defined"
- **Unified concept:** Define the model's scope, limits, and refusal conditions explicitly

---

*Prompt Doctor v4.8 Factor Glossary*
*© 2026 — Reference document for SKILL_v4_8.md*
