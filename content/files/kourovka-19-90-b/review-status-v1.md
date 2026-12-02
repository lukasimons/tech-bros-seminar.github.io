# AI review of the class-two skew brace manuscript

**Version 1 · AI generated · 30 November 2026.** The mathematical claim is an affirmative answer to Kourovka 19.90(b) and a negative answer to 14.43. Independent AI review found no mathematical gap in the submitted proof. Human review is pending. No public conversation link was supplied for this version.

## Material reviewed

An AI reviewer independent of the originating proof read the five-page manuscript dated 24 November 2026. The following SHA-256 digests identify the files examined.

| File | SHA-256 |
| --- | --- |
| TeX source | `d7d9525071c21cea6fbc0695f329b378c91f322e2d526cefe070a4dac03c0d01` |
| Compiled PDF | `1b3f9bfbbe476ca47b223758c80627bc41bf5d6b7ccc975cbb5df2df5d050337` |

## What the reviewer checked

1. In the five-dimensional matrix Lie algebra over the field of two elements, the reviewer checked all ten unordered basis brackets, the perfect three-dimensional subalgebra, the complementary subalgebras of classes one and two, and closure under matrix squaring.
2. The square-zero commutator relation distinguishes disjoint from overlapping supports. Collecting generators by support size gives existence of the ordered form. Comparing the least degree of disagreement gives uniqueness. That uniqueness identifies both embedded subgroups and makes their intersection trivial. The finite order formula then gives exact factorization.
3. Commutators double the minimum support size in each derived step. Splitting any sufficiently large support into two disjoint parts proves the reverse inclusion. Perfectness supplies a nonzero coefficient at each admissible depth, giving derived length $1+\lfloor\log_2 n\rfloor$. A commutator of length $n$ on distinct variables also realizes the claimed nilpotency class.
4. Factorizations remain unique in the nested union because any two candidate factorizations occur together in a finite stage. The brace multiplication transports the direct-product law. The additive group contains finite subgroups of unbounded derived length. The same family rules out a bound depending only on the two factor classes in 14.43.
5. The reviewer checked the retractions to finite stages, the class and exponent claims, the restricted PBW statement, and the hypotheses of the finite and two-sided exclusions. No change to the manuscript was requested.

At $n=2$, an independent enumeration found $64$ elements in the elementary abelian factor and $512$ in the class-two factor. Their $32{,}768$ products were distinct and equalled the full set of ordered group coordinates. This finite check tests the first nonabelian stage. The argument for unboundedness is the derived-series proof in the manuscript.

## Attribution and verification status

Petravchuk constructed the Lie algebra decomposition. Didry constructed the group functor. Smoktunowicz and Vendramin supplied the brace construction from exact factorization. The manuscript applies these results to keep the two factor classes fixed while the group derived length grows. The audit does not establish priority for that application. Lean, Lake and Elan were unavailable in the release environment, and no machine-checked formal proof accompanies version 1.

## Reproduce the finite check

This standalone Python 3 program uses only the standard library. Save it as `audit-stage2.py` and run `python3 -B audit-stage2.py`.

```python
"""Check the Lie brackets and the n=2 exact factorization over F_2.

Run with Python 3.8+ in its ordinary mode (with assertions enabled).
"""

from functools import lru_cache
from itertools import product


def matrix_unit(i, j):
    """A 3-by-3 binary matrix occupies nine bits in row-major order."""
    return 1 << (3 * (i - 1) + j - 1)


@lru_cache(maxsize=None)
def multiply(a, b):
    result = 0
    for i in range(3):
        for j in range(3):
            entry = 0
            for k in range(3):
                entry ^= ((a >> (3 * i + k)) & 1) & ((b >> (3 * k + j)) & 1)
            result |= entry << (3 * i + j)
    return result


def bracket(a, b):
    return multiply(a, b) ^ multiply(b, a)


def span(*generators):
    elements = {0}
    for x in generators:
        elements |= {y ^ x for y in elements}
    return elements


def stage_two_coordinates(space):
    # The ordered product (1+x*t1)(1+y*t2)(1+z*t1*t2) has coefficients
    # x, y and z+xy. The identity matrix is the implicit constant term.
    return {(x, y, z ^ multiply(x, y)) for x, y, z in product(space, repeat=3)}


def stage_two_product(g, h):
    # Coefficient multiplication in F_2[t1,t2]/(t1^2,t2^2).
    x, y, z = g
    a, b, c = h
    return x ^ a, y ^ b, z ^ c ^ multiply(x, b) ^ multiply(y, a)


def main():
    e = matrix_unit
    E, F = e(1, 2) ^ e(2, 3), e(2, 1) ^ e(3, 2)
    H, P, Q = e(1, 1) ^ e(3, 3), e(1, 3), e(3, 1)
    basis = [E, F, H, P, Q]
    expected = {(0, 1): H, (0, 2): E, (1, 2): F, (3, 4): H,
                (1, 3): E, (0, 4): F}
    for i in range(5):
        for j in range(i + 1, 5):
            assert bracket(basis[i], basis[j]) == expected.get((i, j), 0)

    S, L = span(E, F, H), span(*basis)
    u1, u2 = H ^ E ^ P, H ^ F ^ Q
    U, V = span(u1, u2), span(P, H, Q)
    assert S == span(*(bracket(x, y) for x, y in product(S, S)))
    assert U & V == {0} and {u ^ v for u, v in product(U, V)} == L
    assert (len(U), len(V), len(L)) == (4, 8, 32)
    assert all(multiply(x, x) in X for X in (L, U, V) for x in X)
    assert all(multiply(x, x) == x for x in (u1, u2))

    A, B, G = map(stage_two_coordinates, (U, V, L))
    products = {stage_two_product(a, b) for a, b in product(A, B)}
    assert (len(A), len(B), len(G)) == (64, 512, 32768)
    assert products == G and len(products) == len(A) * len(B)
    assert A & B == {(0, 0, 0)}
    print("Lie checks passed: 10 brackets, perfection, direct sum, restricted closure.")
    print(f"Stage n=2: |A|={len(A)}, |B|={len(B)}, |G|={len(G)}.")
    print(f"All {len(products)} factor products are distinct and exhaust G.")


if __name__ == "__main__":
    main()
```
