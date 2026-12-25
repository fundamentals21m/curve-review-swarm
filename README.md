# Curve Search and Curve Review Swarm

Three research write-ups on elliptic curves for Bitcoin.

| File | What it is |
|---|---|
| [curve-search.md](curve-search.md) | **Curve Search: Keeping GLV, Chasing the Discriminant.** Eleven curves built and vetted at 256 and 512 bits (keeping secp256k1's 1-multiplication GLV map, escaping the small CM discriminant); why no prime-field curve can have both; an independent verification of rbitcoin's bk383/bk511 BIP; a comparison of standard and proposed curves; full parameters. Also published at https://bitdevs.magicinternetmath.com/content/curve-search |
| [curve-review-swarm.md](curve-review-swarm.md) | **Curve Review Swarm: a proposal.** A distributed AI-agent review of a proposed curve, modelled on [shrincs.review](https://shrincs.review), revised (v2) with lessons from D. J. Bernstein's *Cryptographic competitions* (2024). |
| [p521.md](p521.md) | **P-521: Complete Curve Audit.** Full parameter, primality, SEA + Hasse group-order, seed/`lrand48` provenance and base-point, twist and CM-discriminant factorization, SafeCurves scorecard, encoding/ECDSA and implementation-CVE audit, plus Dec 2026 classical subexponential ECDLP landscape and NIST IR 8547 Final status. Includes machine-verifiable ECPP certificates and a self-contained stdlib Python reproduction script. |

Unreviewed research. The curves here are research results, not recommendations for production use.
