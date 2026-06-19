# CES and CET Linearizations

## CES (Constant Elasticity of Substitution)

### Levels form — CES aggregator

```
Z = A * [SUM(i, delta(i) * X(i)^(-rho))]^(-1/rho)
```

where:
- `Z` = composite output/input
- `X(i)` = inputs
- `delta(i)` = distribution parameters (sum to 1)
- `rho` = substitution parameter, `rho = (1 - sigma) / sigma`
- `sigma` = elasticity of substitution = `1 / (1 + rho)`
- `A` = shift parameter (often 1)

### Cost-minimizing demand (derived from CES)

The standard result from cost minimization gives input demands:

**Levels:**
```
X(i) / Z = [delta(i) * PZ / P(i)]^sigma
```

where `PZ` is the CES price index.

**Linearized demand:**
```
x(i) - z = -sigma * (p(i) - pz)
```
or equivalently:
```
x(i) = z - sigma * (p(i) - pz)
```

**CES price index (linearized):**
```
pz = SUM(i, S(i) * p(i))
```
where `S(i) = P(i)*X(i) / SUM(j, P(j)*X(j))` are cost/value shares at base period.

### TABLO code — CES demand

```tablo
Coefficient (all,i,SRC) S0(i)  # Value shares in CES nest #;
Formula     (all,i,SRC) S0(i) = V0(i) / SUM(j,SRC,V0(j));

Equation E_pz
  # CES price index #
  pz = SUM(i,SRC, S0(i) * p(i)) ;

Equation E_x
  # CES demand for input i #
  (all,i,SRC) x(i) = z - SIGMA * (p(i) - pz) ;
```

Note: `SIGMA` is a scalar parameter (the elasticity of substitution). It has no percentage-change
form since it is a parameter, not a variable.

### Alternative: Armington demand (two-level CES)

Upper level chooses composite `Z` at price `PZ`.
Lower level allocates across sources `i` with elasticity `sigma`:

```
x(i) = z - sigma * (p(i) - pz)
pz = SUM(i, S(i) * p(i))
```

This is the standard Armington structure used in GTAP and most trade CGE models.

---

## CET (Constant Elasticity of Transformation)

### Levels form

```
Z = A * [SUM(i, delta(i) * X(i)^(phi))]^(1/phi)
```

where `phi = (1 + omega) / omega` and `omega` = elasticity of transformation (positive, > 1 typically).

### Revenue-maximizing supply allocation (derived from CET)

```
X(i) = Z * [delta(i) * P(i) / PZ]^omega
```

**Linearized:**
```
x(i) = z + omega * (p(i) - pz)
```

**CET price index (linearized):**
```
pz = SUM(i, S(i) * p(i))
```
where `S(i)` are revenue shares.

### TABLO code — CET supply

```tablo
Coefficient (all,i,DST) SR(i)  # Revenue shares in CET nest #;
Formula     (all,i,DST) SR(i) = V0(i) / SUM(j,DST,V0(j));

Equation E_pz_cet
  # CET revenue price index #
  pz = SUM(i,DST, SR(i) * p(i)) ;

Equation E_x_cet
  # CET supply allocation to destination i #
  (all,i,DST) x(i) = z + OMEGA * (p(i) - pz) ;
```

---

## Sign convention note

- CES: substitution → `x(i) = z - sigma*(p(i) - pz)`  (demand goes DOWN when own price goes UP)
- CET: transformation → `x(i) = z + omega*(p(i) - pz)` (supply goes UP to destination with higher price)

`sigma > 0`, `omega > 0` (both defined as positive elasticities).
