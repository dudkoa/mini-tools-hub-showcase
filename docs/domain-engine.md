# Domain Engine — Mortgage Calculator

## Design Philosophy

The calculation engine is a set of **pure functions** with zero side effects and zero I/O. It receives a typed input, produces a typed result. All external data (FX rates, reference rates) must be pre-resolved and passed in — the engine never reads global state.

This makes the engine:

- Fully testable (no mocks needed)
- Deterministic (same input → same output, always)
- Safe to call from any context (server, browser, test, agent API)

---

## 11 Documented Invariants

Every design decision is captured as a numbered invariant in `assumptions.ts`. These serve as the contract between the engine and the rest of the system.

| #   | Invariant               | Summary                                                                                                                   |
| --- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| I1  | Principal Calculation   | `principal = toByn(price) - toByn(downPayment)`. If ≤ 0 → zero-credit branch                                              |
| I2  | Currency Conversion     | Each amount converts to BYN using rates from the scenario's embedded reference context. Never reads global state.         |
| I3  | FX Placeholder Guard    | Placeholder FX values (not real rates) trigger a non-blocking notice. Result is still produced but marked as degraded.    |
| I4  | Period Model            | 1 or 2 contiguous periods. Total term = sum of period lengths. Period 2 begins on the calendar month after period 1 ends. |
| I5  | Effective Rate          | Manual: `annualRatePct`. Formula: `refinancingRatePct + bankMarginPct`. Monthly rate = annual / 100 / 12.                 |
| I6  | Annuity (1-period)      | Standard formula: `A = P × r / (1 - (1+r)^-n)`. When r = 0: `A = P/n`.                                                    |
| I7  | Annuity (2-period)      | At period 2 start: recompute annuity from remaining principal + remaining months + new rate.                              |
| I8  | Differentiated Payments | Constant principal portion = `initialPrincipal / totalMonths` for every row. Interest on live remaining balance.          |
| I9  | Precision & Rounding    | Full IEEE-754 internally. Final row drains annuity rounding drift. Differentiated mode absorbs only sub-cent noise.       |
| I10 | Zero-Credit Branch      | `principalByn == 0` returns a first-class `EngineResult.kind === "zero-credit"`. Not a UI special case.                   |
| I11 | Month Progression       | Row _i_ anchored to `startMonth + (i-1)`. December → January rolls the year.                                              |

---

## Input / Output Contract

### Input

```typescript
interface EngineInput {
  principalByn: number; // Loan amount in BYN (after FX, after down payment)
  periods: Period[]; // 1 or 2 periods
  startMonth: number; // 1-12
  startYear: number;
  repaymentMethod: 'annuity' | 'differentiated';
}

interface Period {
  lengthMonths: number;
  effectiveAnnualRatePct: number;
}
```

### Output (normal credit)

```typescript
interface EngineResult {
  kind: 'normal-credit';
  schedule: ScheduleRow[]; // Monthly breakdown
  summary: Summary; // Aggregate metrics
}

interface ScheduleRow {
  month: number;
  year: number;
  totalPayment: number;
  principalPayment: number;
  interestPayment: number;
  remainingDebt: number;
}

interface Summary {
  totalPayments: number;
  totalInterest: number;
  firstMonthPayment: number;
  lastMonthPayment: number;
  effectiveRate: number;
  // ...more metrics
}
```

### Output (zero credit)

```typescript
interface ZeroCreditResult {
  kind: 'zero-credit';
  // No schedule, all-zero summary
}
```

---

## Architecture Layers

```
User input (UI form)
  └─► EditingState (rich form state with validation)
        └─► Scenario (domain entity, persistable)
              └─► EngineInput (via mapping adapter)
                    └─► Engine (pure calculation)
                          └─► EngineResult (schedule + summary)
```

Each layer has clear responsibility:

- **EditingState** — UI concerns (input parsing, mode switching, validation)
- **Scenario** — domain truth (what the user intends to calculate)
- **Mapping** — adapter that resolves FX, computes principal, builds EngineInput
- **Engine** — math only, invariants enforced

---

## Why This Matters

The layered architecture means:

1. **Bugs are localized.** A calculation error is always in the engine. A state bug is always in editing/persistence. They never mix.

2. **The agent API reuses the same engine.** When an LLM calls `/api/agent/mortgage`, it goes through the same mapping → engine → URL encoding pipeline. One source of truth.

3. **Testing is straightforward.** Engine tests don't need DOM, mocks, or async setup. Just `input → output` assertions.

4. **New repayment methods** (balloon, interest-only, etc.) would be added to the engine without touching UI state management.
