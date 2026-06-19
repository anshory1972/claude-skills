---
name: linearization
description: >
  Linearize CGE model equations — transform level-form equations into percentage-change (Johansen-style)
  equations for use in GEMPACK/TABLO. Use this skill whenever the user:
  - pastes a levels equation and wants its linearized form
  - asks how to write a TABLO equation from an algebraic expression
  - asks to derive the percentage-change form of a product, ratio, sum, power, CES, or CET function
  - provides an equation as plain text, LaTeX, image, or PDF
  - wants both the math derivation and the TABLO `.tab` code
  - mentions linearization, log-linearization, percentage-change form, or Johansen-style transformation
  Trigger even if the user does not use the word "linearize" — if they show a levels equation and
  are working in a CGE or GEMPACK context, this skill applies.
---

# Linearization skill — CGE / GEMPACK

## What this skill does

Given a levels equation (plain text, LaTeX, image, or PDF), produce:
1. **Step-by-step mathematical derivation** of the percentage-change form
2. **GEMPACK TABLO code** (`Equation` statement, and optionally `Variable`/`Coefficient` declarations)

---

## FIRST: ask the user which notation convention to use

Before doing any derivation, always ask:

> "Which notation convention should I use?
> 1. **p-rule** — prefix `p_` to the level variable name (e.g., `XTOT` → `p_XTOT`)
> 2. **lowercase rule** — percentage-change variable is the lowercase of the level (e.g., `XTOT` → `xtot`)

Wait for their answer before proceeding. If the user has already specified a convention in the same message as the equation, use it directly without asking.

Apply the chosen convention consistently across both the math derivation and the TABLO code.

---

## Background: percentage-change linearization

In Johansen-style CGE models, all equations are expressed in percentage-change form. If `V` is a
levels variable, its associated percentage-change variable `p_V` satisfies:

```
p_V = 100 * dV / V
```

So `dV = V * p_V / 100`. Parameters have zero differential.

---

## Core linearization rules (Table 18.1, GEMPACK Manual §18.2.2)

All rules below assume associated linear variables are **percentage-change** variables.

| Rule | Levels | → | Percentage-change |
|---|---|---|---|
| Product | `R = C*P*Q` | → | `p_R = p_P + p_Q` |
| Quotient | `R = C*P/Q` | → | `p_R = p_P - p_Q` |
| Power | `R = C*P^D` | → | `p_R = D*p_P` |
| Sum (a) | `R = P + Q` | → | `p_R = (P/R)*p_P + (Q/R)*p_Q` |
| Sum (b) | `R = P + Q` | → | `R*p_R = P*p_P + Q*p_Q` |
| Difference (a) | `R = P - Q` | → | `p_R = (P/R)*p_P - (Q/R)*p_Q` |
| Difference (b) | `R = P - Q` | → | `R*p_R = P*p_P - Q*p_Q` |
| General function | `C = F(A)` | → | `p_C = [F'(A)*A/F(A)]*p_A` |
| Sum over index | `C = SUM(j, A(j))` | → | `C*p_C = SUM(j, A(j)*p_A(j))` |
| Product over index | `C = PROD(j, A(j))` | → | `p_C = SUM(j, p_A(j))` |

`C` and `D` are constants/parameters (their differential is zero).

Form (b) of Sum/Difference is often simpler and is preferred in GEMPACK practice (avoids explicit shares).

---

## CES and CET functions

These are the most complex standard cases. Read `references/ces_cet.md` for full derivations.

**CES demand (cost-minimizing input demands):**

Levels: `X_i = X * [P_i / (SUM_j S_j * P_j^(1-σ))^(1/(1-σ))]^(-σ)`

Linearized (Armington/CES demand, TABLO form):
```
x_i = x - σ * (p_i - p)
```
where `p` is the CES price index (itself linearized as a share-weighted sum of input prices):
```
p = SUM(i, S_i * p_i)        [with shares S_i evaluated at base-period values]
```

**CET supply allocation:**
Mirror of CES with elasticity of transformation `ω` (usually negative or expressed as positive):
```
x_i = x + ω * (p_i - p)
```

---

## How to linearize: procedure

### Step 1 — Identify variable types
- Which symbols are **variables** (get percentage-change forms)?
- Which are **parameters / coefficients** (treated as constants, zero differential)?

### Step 2 — Apply rules top-down
Break the expression into its arithmetic components, apply the matching rule from the table above.
For complex expressions, work inside-out: linearize the innermost sub-expression first.

**Example: `A = B*C + D`**
```
A*p_A = B*C*(p_B + p_C) + D*p_D      [Sum(b) + Product rule]
```

### Step 3 — Simplify using base-period values
The coefficients `B`, `C`, `D`, `A` in the linearized equation are evaluated at **base-period
(pre-simulation) values**. In TABLO these become `Coefficient` values read from the database.

### Step 4 — Write TABLO code

---

## TABLO output format

### Equation only (minimal)
```tablo
Equation E_varname
  # description #
  (all,i,SET)  p_R(i) = p_P(i) + p_Q(i) ;
```

### With paired Formula (recommended for sum/aggregation equations)
Always keep Formula and Equation in sync — if you add a term to the Formula, add it to the Equation too (GEMPACK Manual §18.6).

```tablo
Formula (Initial) V0GNE = V3TOT + V2TOT + V5TOT ;

Equation E_x0gne
  V0GNE * x0gne = V3TOT*x3tot + V2TOT*x2tot + V5TOT*x5tot ;
```

### Naming conventions
- Levels variables: `UPPERCASE` (e.g., `XC`, `PC`, `V0IMP`)
- Percentage-change variables: `lowercase` (e.g., `p_xc`, `xc`, `p0imp`)
- Coefficients (base-period values): `UPPERCASE` (e.g., `DVCOMIN`, `S0IMP`)
- Equation labels: prefix `E_` followed by the variable name (e.g., `E_x0imp`)

---

## Output to produce

For every user request, produce **both**:

1. **Math derivation** — show the steps clearly, using the rule names from Table 18.1. Write in standard mathematical notation (fractions, subscripts). Use LaTeX if the user provided LaTeX input; otherwise use plain readable notation.

2. **TABLO code** — a complete `Equation` block, including:
   - The equation label (`E_varname`)
   - A comment string (`# ... #`) describing the equation
   - Set qualifiers `(all,i,SET)` if the equation is indexed
   - Correct TABLO syntax (semicolon at end, correct use of `SUM`)

If the user only asks for one (math or TABLO), produce only that. Default is to produce both.

---

## Common patterns in CGE models

| Equation type | Typical linearization |
|---|---|
| Market clearing: `XCOM = XH + SUM(j, XC(j))` | `XCOM*p_XCOM = XH*p_XH + SUM(j, XC(j)*p_XC(j))` |
| Demand from value: `X = DV / P` | `p_X = p_DV - p_P` |
| Price index (Paasche): `V = SUM(i, P(i)*Q(i))` | `V*p_V = SUM(i, P(i)*Q(i)*(p_P(i)+p_Q(i)))` |
| Zero-profit: `P*X = SUM(i, PI(i)*XI(i))` | `p_P + p_X = SUM(i, SI*(p_PI(i)+p_XI(i)))` (share-weighted) |
| Leontief: `X(i) = a(i)*Z` | `p_X(i) = p_Z` (parameter `a(i)` drops out) |

---

## Notes and cautions (from GEMPACK Manual §18.5)

- Linearization is exact only at base-period values. Multi-step solution (Euler/Gragg) improves accuracy.
- The simulation must **start from values satisfying the levels equations**; otherwise substitution of levels back into linearized coefficients is invalid.
- Percentage-change variables measure the change **between pre- and post-simulation values** of the coefficient.
- When in doubt, put the **levels equation directly in TABLO** (`Formula & Equation`) and let TABLO differentiate it automatically — this avoids hand-linearization errors.
