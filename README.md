# 🩺 Prompt Doctor — AI Prompt Evaluation System

> An advanced, rubric-based framework for scoring, diagnosing, and rewriting AI prompts with precision.

---

## 📌 Overview

**Prompt Doctor** is a structured evaluation system (Claude Skill) I designed and built to assess the quality of AI prompts across multiple dimensions. It produces a numeric score, letter grade, detailed diagnostic report, and an improved rewrite — all based on a reproducible, transparent rubric.

This project reflects my deep interest in **prompt engineering**, **LLM behavior**, and **building systematic tools for AI quality assurance**.

---

## ✨ Key Features

- **50-point rubric** covering Foundation, Depth, Quality, and Production dimensions
- **Context-aware scoring** — adapts criteria for Personal, Production, Agentic, and Reasoning prompt types
- **Dependency graph penalties** — catches structural issues where weak foundational elements degrade downstream scores
- **Automatic rewrite** — generates an improved version of the evaluated prompt with a delta comparison table
- **Audit confidence meter** — flags ambiguities in detection (task type, model, language) and adjusts confidence accordingly
- **Grade scale** from ⚠️ RAW to ⭐⭐⭐⭐⭐ ELITE across 7 bands
- **SHOW_WORK transparency block** — full arithmetic shown for every score calculation

---

## 🏗️ System Architecture

```
SKILL_v4_8.md          ← Core evaluation engine (scoring rubric, all 7 steps)
SKILL_glossary_v4_8.md ← Term definitions and scoring scale reference
SKILL_tests_v4_8.md    ← Unit test specifications (8 test suites, 40+ cases)
```

### Evaluation Pipeline (7 Steps)

```
STEP 1: Context Detection     → Identify prompt type, model target, language
STEP 2: Rubric Scoring        → Score all applicable dimensions (0 / 3 / 5)
STEP 3: Dependency Penalties  → Apply two-phase graph penalties
STEP 4: Ceiling Calculation   → Compute base and effective ceilings
STEP 5: Final Score + Grade   → SHOW_WORK block + percentage + star grade
STEP 6: Gap Analysis          → Prioritized improvement list
STEP 7: Rewrite + Delta       → Improved prompt with score comparison table
```

---

## 📊 Scoring Dimensions

| Dimension   | Items | Max Score | Description |
|-------------|-------|-----------|-------------|
| Foundation  | 7     | 35        | Core prompt structure (goal, role, format, etc.) |
| Depth       | 6     | 30        | Context richness, constraints, audience clarity |
| Quality     | 5     | 25        | Tone, examples, edge cases, output spec |
| Production  | 5     | 25        | Reusability, error handling, versioning (Production/Agentic only) |

---

## 🧪 Testing

The system includes **8 unit test suites** covering:

- Percentage formula correctness (base vs. effective ceiling)
- Dependency graph two-phase anchor rules
- Post-halving rounding to valid score set {0, 3, 5}
- Audit confidence deduction stacking
- Context switch gap analysis
- Delta table transitions
- Grade scale boundary conditions
- SHOW_WORK arithmetic verification

---

## 💡 Design Decisions

**Why only scores of 0, 3, or 5?**
The trichotomous scale forces clear judgment: absent, partial, or complete. It eliminates grade inflation and makes scoring reproducible across evaluators.

**Why a dependency graph?**
Prompts have structural dependencies — a missing goal (F1) makes specificity (F2) meaningless. The penalty system reflects this reality rather than treating all dimensions as independent.

**Why separate test file?**
Unit tests are extracted to `SKILL_tests_v4_8.md` to reduce token load during normal evaluation runs while keeping the system fully verifiable on demand.

---

## 🔖 Version

**Current:** v4.8
**Changelog highlights:**
- Cleaned post-halving rounding rules (removed stale v4.7 annotation)
- Added SHOW_WORK block to Step 5 for full arithmetic transparency
- Dynamic AP-1 severity levels (Simple / Severe / Critical)

---

## 👤 Author

Built and designed by **[Your Name]**
- Designed the full rubric, scoring logic, and dependency model
- Implemented and iterated through v4.1 → v4.8
- Wrote all unit test specifications

---

*This project demonstrates skills in: prompt engineering · rubric design · systematic evaluation frameworks · technical documentation · LLM tooling*
