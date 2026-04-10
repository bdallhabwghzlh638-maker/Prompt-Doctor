---
name: prompt-doctor-tests
description: Unit Test Specifications for Prompt Doctor v4.8 — Extracted from main SKILL file to reduce token load. Load this file when verifying implementation correctness or debugging scoring discrepancies.
version: 4.8
parent: SKILL_v4_8.md
---

# Prompt Doctor v4.8 — Unit Test Specifications

> **Purpose:** Use these test cases to verify v4.8 implementation correctness.
> Load on-demand — not required for every evaluation.
> All 7 test suites are extracted from APPENDIX G of v4.7 and updated for v4.8.

---

## Test Suite 1: Percentage Formula (v4.7 — BASE ceiling always)

**Rule:** `percentage = (penalized_total / base_ceiling) × 100`
Effective ceiling is for display only. Never divide by effective ceiling.

| Test | Context | penalized_total | base_ceiling | Expected % |
|------|---------|----------------|--------------|------------|
| 1.1 | PERSONAL | 90 (all 5s) | 90 | 100% |
| 1.2 | PERSONAL | 52 (2×Score3, 1×Score0, 1×N/A) | 90 | 57.8% |
| 1.3 | PRODUCTION | 103 (all 5s) | 115 | 89.6% |
| 1.4 | PERSONAL | 45 | 90 | 50% |
| 1.5 | REASONING, #4 N/A | 60 | 90 | 66.7% |

**v4.8 SHOW_WORK verification:**
For test 1.2, the SHOW_WORK block should display:
```
Ceiling Deductions:
  Score-3 items × 2: 2 items × 2 = 4
  Score-0 items × 5: 1 item  × 5 = 5
  N/A items × 5:     1 item  × 5 = 5
  Total deductions: 14
Effective Ceiling: 90 − 14 = 76 (display only)
Percentage: (52 / 90) × 100 = 57.8%   ← divide by BASE 90, not effective 76
```

---

## Test Suite 2: Dependency Graph Two-Phase (v4.7 — unchanged in v4.8)

**Rule:** ORIGINAL scores are always the anchor. Penalized scores never cascade.

| Test | F1(orig) | F2(orig) | F2(pen) | F2→DEPTH anchor | Notes |
|------|----------|----------|---------|-----------------|-------|
| 2.1 | 0 | 5 | 3 | ORIGINAL F2=5 | Phase 2 uses orig for DEPTH — not penalized 3 |
| 2.2 | 0 | 3 | 2→3 | ORIGINAL F2=3 | 3/2=1.5→3 (rounding); DEPTH uses orig=3 |
| 2.3 | 3 | 5 | 5 | ORIGINAL F2=5 | No penalty: F1≠0 |
| 2.4 | 5 | 5 | 5 | ORIGINAL F2=5 | No penalty |
| 2.5 | 0 | 0 | 0 | ORIGINAL F2=0 → DEPTH penalty | F2=0 triggers DEPTH halving |

**Common mistake to avoid:** Using penalized F2 as anchor for DEPTH.
Correct: DEPTH always looks at original F2, regardless of whether F1 penalized F2.

---

## Test Suite 3: Post-Halving Rounding (v4.8 CLEANED)

**Rule:** Round to nearest valid score in {5, 3, 0}.

| Value | Distance to 5 | Distance to 3 | Distance to 0 | Result | Rationale |
|-------|--------------|--------------|--------------|--------|-----------|
| 1.5 | 3.5 | 1.5 | 1.5 | **3** | Equidistant between 3 and 0 → round up |
| 2.5 | 2.5 | 0.5 | 2.5 | **3** | Nearest is 3 |
| 4.5 | 0.5 | 1.5 | 4.5 | **5** | Nearest is 5 |

> Note: The "← wait" annotation that appeared in v4.7 for the 4.5 case was a stale
> editorial comment. It has been removed in v4.8. The answer is 5, unambiguously.

---

## Test Suite 4: Audit Confidence (v4.7 — dynamic AP-1)

**Rule:** Start at 100%, subtract weights, floor at 40%.

| AP Flags | Severity | Total Deduction | Expected Confidence |
|----------|----------|----------------|---------------------|
| None | — | 0% | 100% |
| AP-1 only | Simple | −10% | 90% |
| AP-1 only | Severe | −25% | 75% |
| AP-1 only | Critical | −40% | 60% |
| AP-2 + AP-3 | — | −10% | 90% |
| AP-1 Critical + AP-5 | — | −50% → floor | **40%** (floor applied) |
| AP-1 Severe + AP-2 + AP-4 | — | −35% | 65% |

**Ambiguity deductions (stacked with AP weights):**
- Task type detection was ambiguous (fallback used): −10%
- Model detection was ambiguous: −10%
- Language detection was 50/50 or Arabizi: −10%
- Prompt >500 words (sampling strategy): −10%

---

## Test Suite 5: Context Switch + Gap Analysis (v4.7)

| Scenario | From | To | Expected Gap Output |
|----------|------|----|---------------------|
| 5.1 | PERSONAL | PRODUCTION | Gap Analysis lists #8, #49, #50 with scores; AP-2 re-checked at threshold 8 |
| 5.2 | PRODUCTION | AGENTIC | AP-2 threshold changes 8→10; re-count hard constraints |
| 5.3 | STANDARD | REASONING | #4 becomes N/A; ceiling −5; flag if #4 was present |
| 5.4 | REASONING | STANDARD | #4 becomes applicable; assign score 0/3/5 |

**v4.8 note on 5.1:** `#8 Reuse/compression` is N/A for PERSONAL (one-time use). When
switching to PRODUCTION, it becomes applicable. Evaluate in original prompt → assign score.

---

## Test Suite 6: Delta Table (v4.7 — all transitions)

| old_score | new_score | Expected delta | Typical scenario |
|-----------|-----------|----------------|-----------------|
| 0 | 5 | +5 | Gap fully fixed in STEP 6 |
| 0 | 3 | +3 | Gap partially fixed |
| 3 | 5 | +2 | Partial element completed |
| 3 | 0 | −3 | Regression (rare) |
| 5 | 3 | −2 | Regression (rare) |
| 5 | 0 | −5 | Full regression (very rare) |
| N/A | 5 | +5 | Context switch gain |
| N/A | 3 | +3 | Context switch partial gain |
| 5 | N/A | −5 | Context switch loss |
| 3 | N/A | −3 | Context switch loss |

**Rule:** Negative deltas only appear in regression checks and context switches.
In normal rewrites, all deltas must be ≥ 0.

---

## Test Suite 7: Grade Scale (v4.7 — equal 10% bands)

| Percentage | Expected Grade |
|------------|---------------|
| 95% | ⭐⭐⭐⭐⭐ ELITE |
| 90% | ⭐⭐⭐⭐⭐ ELITE |
| 85% | ⭐⭐⭐⭐☆ PROFESSIONAL GRADE |
| 80% | ⭐⭐⭐⭐☆ PROFESSIONAL GRADE |
| 73% | ⭐⭐⭐☆☆ GOOD — targeted improvements needed |
| 70% | ⭐⭐⭐☆☆ GOOD — targeted improvements needed |
| 62% | ⭐⭐☆☆☆ FUNCTIONAL — significant gaps |
| 60% | ⭐⭐☆☆☆ FUNCTIONAL — significant gaps |
| 55% | ⭐☆☆☆☆ WEAK — major reconstruction needed |
| 50% | ⭐☆☆☆☆ WEAK — major reconstruction needed |
| 49% | ⚠️ RAW — rebuild from scratch |
| 30% | ⚠️ RAW — rebuild from scratch |

---

## Test Suite 8: SHOW_WORK Verification (v4.8 NEW)

Use these cases to verify that the SHOW_WORK block in STEP 5 is arithmetically correct.

### Case 8.1 — PERSONAL, perfect score
```
F1=5 F2=5 F3=5 F4=5 F5=5 F6=5 F7=5   → Foundation = 35/35
Depth: 6 items all Score 5             → Depth = 30/30
Q1=5 Q2=5 Q3=5 Q4=5 Q5=5             → Quality = 25/25
Production: N/A

Dependency Penalties: none (no anchor = 0)
Raw Total = 90
Penalized Total = 90
Deductions: 0
Base Ceiling = 90 / Effective = 90
Percentage = (90/90)×100 = 100% → ⭐⭐⭐⭐⭐ ELITE
```

### Case 8.2 — PRODUCTION, mixed scores with one penalty
```
F1=0 F2=5 F3=5 F4=5 F5=3 F6=5 F7=5  → Foundation raw = 28/35
Depth: 6 items, avg Score 3           → Depth raw = 18/30
Q1=5 Q2=3 Q3=0 Q4=5 Q5=5            → Quality = 18/25
P1=5 P2=3 P3=5 P4=0 P5=5            → Production = 18/25

Dependency Penalties:
  F1(orig)=0 → F2(dep): F2 raw=5 → halved → 2.5 → rounds to 3 (penalized)
  F5(orig)=3 ≠ 0 → F6: no penalty
  F2(orig)=5 → DEPTH Audience: no penalty (F2 orig=5, not 0)
  F4(orig)=5 → F3: no penalty
  Q5(orig)=5 → Q2: no penalty
  F7(orig)=5 → Q4: no penalty
  F3(orig)=5 → P2: no penalty
  P4(orig)=0 → DEPTH Vault: set to 0 (AGENTIC only — N/A here)

Raw Total = 28+18+18+18 = 82
Penalized Total = 82 − (5−3) = 80   ← F2 went from 5→3, difference = 2

Deductions for display:
  Score-3 items: F5=3, DEPTH(6 items at 3)=6×2, Q2=3, P2=3 → (1+6+1+1)×2 = 18
  Score-0 items: F1=0, Q3=0, P4=0 → 3×5 = 15
  Total deductions = 33
Base Ceiling = 115 / Effective = 115−33 = 82

Percentage = (80/115)×100 = 69.6% → ⭐⭐☆☆☆ FUNCTIONAL
```

---

*Prompt Doctor v4.8 Unit Test Specifications*
*© 2026 — Reference document for SKILL_v4_8.md*
