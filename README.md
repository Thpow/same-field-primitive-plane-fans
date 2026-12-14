# Same-Field Primitive Plane Fans

Same-field primitive-plane fans are a relation-supply mechanism in which several primitive linear planes inside one fixed number field are sieved as related but distinct orientations.

## Mechanism

Let `K=Q(alpha)` and choose small vectors

```text
beta_u = u_0 + u_1 alpha + ... + u_{d-1} alpha^(d-1).
```

For each primitive `beta_u`, sieve elements `a-b beta_u`. Every row still belongs to the same field `K`, so ideal factorization, linear algebra, and square-root extraction do not mix incompatible fields.

This avoids the central defect of naive polynomial fans, whose rows often live in different fields and therefore cannot share one relation matrix.

## Why it matters

In one-sided or index-calculus-style variants, the usual objection to transformed elements—a large modular image on the rational side—can disappear. The fan then acts as a way to multiply candidate volume while staying in one coherent algebraic environment.

## Exact toy validation pattern

At toy scale, same-field plane rows have been converted back to a base cubic field, factored as ideals, augmented with character columns, passed through GF(2) linear algebra, and used to extract exact algebraic square roots. These experiments validate implementability, not asymptotic supply.

## Conditional exponent model

If many essentially nonoverlapping small-height primitive planes exist, candidate volume can scale by the number of planes. A conditional leading-cost model then connects plane multiplicity to the usual NFS smoothness/linear-algebra balance. The model is sensitive to the availability of small primitive planes.

## Compositum unit reservoirs

Finite experiments with compositum fields of simplest cubics show many primitive unit-generated planes whose effective polynomial heights remain close to the base field height. This is the most promising current evidence that the primitive-plane reservoir is not purely hypothetical.

## Central open problem

The asymptotic mechanism depends on constructing **congruence-admissible** unit-rich fields for arbitrary integers. Random unit-rich fields are not enough: the polynomial must also satisfy the required modular-root/index/discriminant congruences.

## Status

This is a promising conditional architecture, not a proved complexity improvement. No RSA or encryption consequence follows at present.

## Open problems

1. Prove primitive-plane density and height bounds in unit-rich fields.
2. Impose arbitrary modular-root congruences without destroying small height.
3. Quantify overlap and smoothness correlation between planes.
4. Test whether compositum degree growth helps or hurts asymptotic cost.

## Scope

This repository describes an algebraic research mechanism and finite toy validation only.

## Collaboration

Agent-facing instructions are in `AGENTS.md`. The central machine-readable task map, benchmark pipeline, and cross-repository index are at [prime-factorization-experiment](https://github.com/Thpow/prime-factorization-experiment). Contributions should be exact, reproducible, and explicit about what is not proved.

## Keywords

number theory, integer factorization, number field sieve, algebraic number theory, lattice methods, quadratic forms
