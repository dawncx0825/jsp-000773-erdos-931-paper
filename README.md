# Erdős problem 931

**Xiru An** ([@dawncx0825](https://github.com/dawncx0825)) · 15 December 2026

[Read the paper](Erdos-931.pdf) · [LaTeX source](Erdos-931.tex)

Fix k ≥ ℓ ≥ 3. Only finitely many ordered pairs of disjoint blocks of
consecutive positive integers, the earlier of length k and the later of
length ℓ, have products with the same prime divisors. The statement
allows adjacent blocks. It asks for finiteness for each fixed pair of
lengths. It does not give a classification or an effective bound.

| Part | Pages | What to check |
|---|---|---|
| §1 | 2–3 | The solution set and the reduction theorem |
| §2 | 3–10 | Radical inequalities, exceptional curves, real parameters and restrictions on pole orders |
| §3 | 10–13 | Equal lengths, including the two triples and the endpoints 5/4 and 4/3 |
| Appendix D | 13–29 | Unequal lengths, the uniform cutoffs and finite certificate families |
| Theorem D.5.1 | 29 | Assembly of the full finiteness statement |
| Corrections and completed steps | 29–30 | Comparison with the cited source and references |

## Provenance

The proof strategy and finite data are due to Peilin Liu. See the
[main note](https://github.com/peilinliu66-dev/number-theory-notes/blob/1cc7ace8ca2f4c33eba378d5360543f47472cc1d/JSP-000773.md)
and [appendices and data](https://github.com/peilinliu66-dev/number-theory-notes/tree/1cc7ace8ca2f4c33eba378d5360543f47472cc1d/Erdos-931).
The reduction here uses results from the
[OpenAI Lean library](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean).
Claude and OpenAI Codex assisted substantially with the mathematical
work, exposition, Lean development and certificate checks.

The paper documents the reduction used in this formalization. It
explains the weighting at both poles, the parity of central Taylor rows,
bounds for projection, and lifting a rank lower bound through integer
minors. In the triples calculation both local series are expanded.
The endpoint checks separate classes with tied exponents. The paper
credits earlier work without asserting priority over that work.

## Reproduction

Run `tectonic Erdos-931.tex` to build the PDF. The companion
[Lean project](https://github.com/dawncx0825/jsp-000773-erdos-931-lean)
includes the proof, inputs, generators and verification instructions.
Its kernel checks concern the formal theorem. They do not verify the
wording of this exposition or all intermediate claims in the cited notes.

[Proof and verification at the corresponding Lean commit](https://github.com/dawncx0825/jsp-000773-erdos-931-lean/tree/ca6f672c0cc866417ea855b7bd82f9da4e2d4237/verification)
