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

## STEP 1 — Ask which notation convention to use

Before doing any derivation, ask:

> "Which notation convention should I use?
> 1. **p-rule** — prefix `p_` to the level variable name (e.g., `XTOT` → `p_XTOT`). Always safe, no naming conflicts.
> 2. **lowercase rule** — percentage-change variable is the lowercase of the level (e.g., `XTOT` → `xtot`). Requires care — see naming rules below."

If the user has already specified a convention in the same message as the equation, use it directly without asking.

---

## STEP 2 — Identify term types in the equation

Work through every term in the equation and classify it. Ask the user to confirm if unsure.

### Rule 1: Exponents are always parameters
Any term appearing as an **exponent** (power) is always a parameter — it has no percentage-change form and drops out as a multiplier.

Example: in `XTOT = ATOT * XCAP^ALPHA * XLAB^BETA`, the terms `ALPHA` and `BETA` are parameters.

### Rule 2: Ask for remaining terms
For every non-exponent term, ask: **"Is this term a variable or a coefficient/parameter?"**

A variable changes endogenously in the model and gets a percentage-change form.
A coefficient/parameter is fixed at base-period values and has zero differential.

### Rule 3: For each variable, ask if it is nominal/value, quantity, or price

This matters only under the **lowercase rule** (p-rule is always safe):

| Term type | Description | Level coefficient | Pct-change variable | Conflict risk? |
|---|---|---|---|---|
| **Nominal/value** | Expenditure flow (price × quantity) | `V` prefix, e.g., `VXCOM` | `w` prefix, e.g., `wxcom` | None — `VXCOM` ≠ `wxcom` |
| **Quantity** | Physical quantity | No level in model equations | Lowercase, e.g., `xcom` | None |
| **Price** | Price index or unit price | No level in model equations | Lowercase, e.g., `pcom` | None |

Quantity and price terms are treated the same way — their level values do not appear directly in model equations alongside their pct-change forms, so there is no naming conflict with the lowercase rule.

**Why nominal terms need special treatment:** GEMPACK is case-insensitive, so `XCOM` and `xcom` are the **same identifier**. In the immediate form of sum/difference rules, base-period level values appear as coefficients alongside pct-change variables. If both have the same name (differing only in case), GEMPACK cannot distinguish them.

The `V`/`w` convention for nominal terms solves this: `VXCOM` (coefficient) and `wxcom` (variable) are genuinely different names even in a case-insensitive system.

---

## Naming conventions for coefficients and aggregates

### V prefix — base-period value coefficients
Regardless of whether a variable is a quantity or nominal/value, **base-period monetary/value coefficients always use the `V` prefix**.

| Element | Example |
|---|---|
| Base-period value coefficient (indexed) | `VCAP(i)`, `VLAB(s)` |
| Base-period value coefficient (scalar) | `VGDP` |
| Quantity pct-change variable | `xcap(i)`, `xcap_i` |
| Nominal pct-change variable | `wxcom` |

Shares are always computed from value coefficients:
```
SCAP(i) = VCAP(i) / VCAP_I
```

### _<INDEX> suffix — aggregation over an index
A trailing `_<INDEXLETTER>` (uppercase) on a coefficient name means it is the **sum/aggregate over that index**. The index letter matches the summation index used in the equation.

| Suffix | Meaning | Example |
|---|---|---|
| `_I` | aggregated over index `i` | `VCAP_I = SUM(i,IND, VCAP(i))` |
| `_J` | aggregated over index `j` | `VCAP_J = SUM(j,IND, VCAP(j))` |
| `_S` | aggregated over index `s` | `VLAB_S = SUM(s,SEC, VLAB(s))` |
| `_U` | aggregated over index `u` | `VOUT_U = SUM(u,USE, VOUT(u))` |

Always declare aggregate coefficients explicitly before use:
```tablo
Coefficient VCAP_I ;
Formula     VCAP_I = SUM(i,IND, VCAP(i)) ;
```

---

## STEP 3 — Apply linearization rules

### Core rules (GEMPACK Manual §18.2.2)

All rules assume associated linear variables are **percentage-change** variables.

| Rule | Levels | → | Percentage-change |
|---|---|---|---|
| Product | `R = C*P*Q` | → | `p_R = p_P + p_Q` |
| Quotient | `R = C*P/Q` | → | `p_R = p_P - p_Q` |
| Power | `R = C*P^D` | → | `p_R = D*p_P` |
| Sum (share form) | `R = P + Q` | → | `p_R = (P/R)*p_P + (Q/R)*p_Q` |
| Sum (immediate form) | `R = P + Q` | → | `R*p_R = P*p_P + Q*p_Q` |
| Difference (share form) | `R = P - Q` | → | `p_R = (P/R)*p_P - (Q/R)*p_Q` |
| Difference (immediate form) | `R = P - Q` | → | `R*p_R = P*p_P - Q*p_Q` |
| General function | `C = F(A)` | → | `p_C = [F'(A)*A/F(A)]*p_A` |
| Sum over index | `C = SUM(j, A(j))` | → | `C*p_C = SUM(j, A(j)*p_A(j))` |
| Product over index | `C = PROD(j, A(j))` | → | `p_C = SUM(j, p_A(j))` |

`C` and `D` are constants/parameters (zero differential).

### Sum/Difference: which form to use?

Always offer **both forms**. Flag the following:

- **Share form** is always safe under both notation conventions. The ratio `P/R` is a dimensionless share declared as a separate named coefficient — no naming conflict possible.
- **Immediate form** is safe under the **p-rule** (always). Under the **lowercase rule**, it is safe only if nominal/value terms follow the `V`/`w` naming convention. If any nominal term does not follow this convention, warn the user and recommend either the share form or renaming the coefficient with a `V` prefix.

---

## STEP 4 — Write TABLO code

### Equation only (minimal)
```tablo
Equation E_varname
  # description #
  (all,i,SET)  p_R(i) = p_P(i) + p_Q(i) ;
```

### With paired Formula (for sum/aggregation equations)
Always keep Formula and Equation in sync — adding a term to one requires adding it to the other (GEMPACK Manual §18.6).

```tablo
Formula (Initial) VXGNE = VX3TOT + VX2TOT + VX5TOT ;

Equation E_wxgne
  # Expenditure aggregate — immediate form #
  VXGNE * wxgne = VX3TOT*wx3tot + VX2TOT*wx2tot + VX5TOT*wx5tot ;
```

### Naming conventions summary

| Element | p-rule | lowercase rule |
|---|---|---|
| Pct-change variable (quantity) | `p_XCOM` | `xcom` |
| Pct-change variable (price) | `p_PCOM` | `pcom` |
| Level coefficient (nominal/value) | `VXCOM` | `VXCOM` |
| Pct-change variable (nominal/value) | `p_XCOM` | `wxcom` |
| Parameter/coefficient | `ALPHA`, `SIGMA` | `ALPHA`, `SIGMA` |
| Equation label | `E_p_xcom` | `E_xcom` or `E_wxcom` |

---

## CES and CET functions

These are the most complex standard cases. Read `references/ces_cet.md` for full derivations.

**CES demand (Armington):**
```
x(i) = x - SIGMA * (p(i) - pz)
pz = SUM(i, S(i) * p(i))          [S(i) = value shares at base period]
```

**CET supply allocation:**
```
x(i) = x + OMEGA * (p(i) - pz)
pz = SUM(i, S(i) * p(i))
```

---

## Output to produce

For every request, produce **both** by default:

1. **Math derivation** — show steps with rule names. Use LaTeX if user provided LaTeX; otherwise plain notation.
2. **TABLO code** — complete `Equation` block with label, comment, set qualifiers, correct syntax.

If the user asks for only one, produce only that.

---

## Notes and cautions (GEMPACK Manual §18.5)

- Linearization is exact only at base-period values. Multi-step solution (Euler/Gragg) improves accuracy.
- Simulation must start from values satisfying the levels equations.
- When in doubt, put the levels equation directly in TABLO (`Formula & Equation`) and let TABLO linearize it automatically.
