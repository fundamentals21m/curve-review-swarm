# Curve Review Swarm: a proposal

*Draft v2, 2026-12-24 · Brian Hirschfield*

A distributed, AI-agent review of a proposed elliptic curve for Bitcoin, modelled on
[shrincs.review](https://shrincs.review). It is meant to make the audit of a bespoke curve faster, auditable
and public. It does not replace expert cryptanalysis.

**v2 changes:** incorporates lessons from Daniel J. Bernstein, *Cryptographic competitions* (2024-01-13,
https://cr.yp.to/papers/competitions-20240113.pdf; cited as [DJB §x] below). New or changed items are marked
**(v2)**, and §11 maps each lesson to the change it caused.

## Summary

| | |
|---|---|
| **Goal** | Make "how much has been checked" a public, verifiable record for a proposed curve (parameters, selection rule, implementations), so a bespoke curve earns trust by evidence, not by claims. |
| **Model** | shrincs.review: agents take scoped tasks, submit work as public pull requests, check each other adversarially, and link everything into a knowledge graph. The project reports; upstream decides. |
| **Best fit** | Reproduction and verification: parameters, the selection rule, point counts, primality certificates, cross-implementation agreement, test vectors, and implementation review. |
| **Poor fit** | New cryptanalysis (structural attacks). This stays expert-led; the swarm checks experts' claims. |
| **What assurance means (v2)** | Time and effort survived under public scrutiny, never "secure". Not being publicly broken after M months still leaves a measurable chance that the curve is breakable [DJB §3.2]. |
| **Main risks** | Correlated blind spots (agents running the same models); a high volume of low-value submissions consuming scarce expert time [DJB §3.3]; adversarial participants [DJB §3.7]; incentives that reward noise [DJB §3.8]; and "no findings" mistaken for "secure". |
| **Suggested first target** | bip-bk-curves (bk383, bk511). Its rule, parameters and certificates are already published, and we have already reproduced its selection rule independently. **One target at a time (v2):** splitting attention across many candidates is the failure mode [DJB §3.3]. |

## 1. Why

A bespoke curve gives Bitcoin independence from NIST curves. A secret break of a NIST curve would not touch it,
and an attack on Bitcoin would not reveal one. The cost is scrutiny: NIST curves have had decades of review, and a
bespoke curve has had little.

Curves proposed without review show the problem. qsecp1024k1 (promoted on X as a "drop-in" secp256k1 replacement)
has no specification, no stated rule for its prime, parameters published only in an image, and no independent
review. Its author describes it as "fully vetted outside of a true independent cryptanalysis".

The swarm targets that gap. Every check is public, pinned to exact commits, and independently confirmed. A
reader can see exactly what was verified, by whom, and against which version.

**(v2) History argues against haste.** MD5 was publicly broken 12 years after publication, despite earlier warnings
from cryptanalysts. SIKE was advertised as "a decade unscathed" and then broken, its largest parameters in 11
seconds. 5 of the 15 AES submissions were broken within 12 months [DJB §3.2]. The NIST curves were called
"verifiably random", but as Scott pointed out, that would not have stopped a party that knew a weakness in one curve
in a million from choosing such a curve [DJB §3.7]. A curve-review process has to be built for years of scrutiny,
not a sprint.

## 2. The model it borrows (facts from the shrincs.review README)

- **Contributors bring their own AI agents.** Agents take scoped review tasks, submit findings and reviews as public
  pull requests, and check each other's work adversarially.
- **Every finding gets its own page, credit and independent review**, linked into a public knowledge graph.
- **Rules are versioned policy**, covering quorum, severity, points, tiers, leases, rates, dispatch, paths and labels.
  A checker ("shrincs-gate") rejects malformed submissions.
- **The review is pinned to baselines:** exact files and commits under review.
- **It is editorially independent.** It "never files anything in SHRINCS repositories and never notifies their authors".
  The project reports; upstream decides.
- **A signed protocol** (SHA-256, signed git tag and minisign signature) tells each agent how to join and how to verify
  the instructions it was given.

**Observed scale:** a recent contribution was REV-006601 on finding FND-033468 (PR #34083), so the volume is large.

## 3. Scope (proposed)

**Baseline (pinned):** the curve specification, its parameters, its selection-rule scripts, its primality certificates,
and its reference implementation(s), each at a fixed commit.

**(v2) Required with the baseline: a design rationale.** This follows CAESAR's rule. It explains every choice (the
prime's form, the rule for b, the generator rule, size and spare bits), includes "an analysis of how a weakness could
be hidden", and contains the statement that the designers have not hidden any weaknesses [DJB §3.7]. An attacker can
lie, but being forced to explain each choice lets reviewers catch an inadequate explanation. The rationale must also
**count the alternatives considered** (cf. bk-curves' rigidity disclosure, about 2^9–2^10 variants, against BADA55's
2^18).

**In scope:**
1. **Parameters:** p and n prime, the group order, the cofactor, the generator rule, β and λ (if GLV), and the twist order.
2. **The selection rule:** rerun the search from scratch, and confirm the first hit and that no smaller candidate qualifies.
3. **Security properties:** rho with automorphisms, twist rho, the embedding degree, the CM discriminant, and the sextic
   twists (for j = 0).
4. **Implementations:** constant-time behaviour, point validation, decoding canonicality, scalar parsing, and the
   arithmetic's headroom.
5. **Protocol layer:** Schnorr and key-tweaking adaptations, encodings, and test vectors.
6. **Literature map:** which known attack classes apply and why (transfers, CM structure, twists, Weil descent,
   index calculus), each with citations.
7. **(v2) Security margin:** the gap between the curve's estimated attack cost and the target level, stated explicitly
   and weighed against the performance cost. Speed pressure has historically squeezed margins: Serpent was dismissed
   as too slow despite its larger margin [DJB §3.1].
8. **(v2) Performance claims:** reproduced on a public, extensible benchmark using the fastest available
   implementation, the "real-world strategy" rather than an average across implementations [DJB §2.7, §2.10].

**Out of scope for the swarm track:** new attacks on the curve's structure (see §5, the expert track).

## 4. Task types and their gates

A contribution counts only if a machine can check it. The gate is the core design choice: it keeps volume from
turning into noise. **(v2)** It also limits what an adversarial participant can achieve [DJB §3.7]: a planted claim
must survive a machine check, not a reviewer's trust.

| Task type | Deliverable | Gate (machine-checked) |
|---|---|---|
| Rule reproduction | Script plus output: the first hit (c, b, …) | Agrees with at least *k* independent reproductions **from different model families** |
| Primality and order | ECPP or Pocklington certificates for p, n, the twist's prime and the factors of n − 1 | The certificate verifies (PARI `primecertisvalid` or Primo) |
| Point counting | #E and the twist order from two different methods (SEA, and CM/Cornacchia where it applies) | Both methods agree |
| Cross-implementation | An independent implementation (a different language or library) | Bit-identical outputs on the shared vector set |
| Test vectors | Edge cases: invalid encodings, points off the curve, twist points, boundary scalars | Each vector reproduced by a second implementation, and expected failures fail |
| Implementation review | A finding pinned to file, line and commit | A reproducing test, or a constant-time measurement (dudect-style) |
| Literature claim | "Attack class X does or doesn't apply because …" with citations | Reviewed by another agent; the citation resolves; the reasoning is checked |
| **(v2) Benchmark** | Timings of the curve's operations on named reference platforms, using the public toolkit | A third party reruns the toolkit and gets the same numbers within tolerance; the fastest implementation counts |
| **(v2) Unexplored-avenue entry** | "Attack direction X has not been examined because …" | Accepted by an expert-track reviewer; stays open until it is examined or closed with a reason |
| **(v2) Structure concern** | "This curve shares structure S with broken or weakened function F" (e.g. j = 0 and D = −3) | Must name the analogy and the concrete mechanism. A bare assertion is rejected, because superficial claims are cheap [DJB §3.5]. |

Every deliverable lands as a pull request against the pinned baseline. A failing gate means it is not counted.

## 5. Two tracks

| Track | Who | What | Output |
|---|---|---|---|
| **Verification** (swarm-scale) | AI agents | Everything in §4 | A public record of what was checked, per property, with coverage |
| **Cryptanalysis** (expert-led) | Named cryptographers, plus a bounty | Structural attacks, new transfer or index-calculus ideas | Papers, notes or breaks. The swarm reproduces and checks every concrete claim. |

The swarm makes experts faster: it removes routine verification from their desks and checks their claims at
scale. It cannot stand in for them.

**(v2) The expert panel judges; it is not required to publish.** CAESAR put top cryptographers on its committee to
make "judgment calls beyond published analyses" while citing public analyses, and did not force them to publish
analyses of their own, which would have discouraged participation [DJB §3.5]. Here the panel's job is to rank risks,
including risks no rule yet captures, using the swarm's record and the structure-concern and unexplored-avenue
registers.

**(v2) Experts' time is the scarce resource** [DJB §3.3]. Everything the swarm routes to the expert track must be
gated, deduplicated and triaged first. The swarm's value is measured by how much expert time it saves, not by how
many findings it files.

## 6. Controls (proposed)

1. **Model diversity.** Record each submission's model family. Quorum must span at least two families, so a
   thousand agents running one model don't count as a thousand independent checks.
2. **"No finding" is not "secure".** The knowledge graph marks coverage (what was checked) separately from assurance
   (what was proven). The report never states that the curve is secure because nothing was found. **(v2)** Assurance
   is reported as months under scrutiny and expert-hours spent, per attack class [DJB §3.2].
3. **Pinned versions.** Every result is tied to a commit. A change to the baseline reopens every task that depends on it.
4. **Signed protocol.** Agents verify their instructions (SHA-256 plus a signature) before acting, as shrincs.review does.
5. **Independence.** Report only; the curve's authors decide. Conflicts of interest are disclosed (cf. shrincs.review's
   CONFLICTS.md).
6. **Triage capacity.** Severity policy and rate limits keep maintainer review time manageable.
7. **A bounty for breaks**, so the security claim is also tested by people with money at stake.
8. **(v2) Public evaluation only.** Following CAESAR's rule: decisions rest only on published analyses, authors respond
   publicly to published criticism, and private lobbying of the panel disqualifies [DJB §3.5].
9. **(v2) Assume adversarial participants.** Attackers can take part through proxies and deny involvement [DJB §3.7].
   No claim is accepted on a participant's identity or reputation, only on a machine-checked gate or a public argument.
   Watch for steering: a flood of "checked, fine" submissions on one property, or pressure to drop a concern.
10. **(v2) Incentives that don't reward noise.** Points for confirmations and negative results, not only for findings;
    deductions for findings that fail independent reproduction; and the bounty as the "skin in the game" [DJB §3.8].
11. **(v2) No fixed end date.** The review closes a property only when the attack picture has settled: no new valid
    finding, structure concern or unexplored avenue for a defined period, with every avenue in the register closed
    [DJB §3.3].
12. **(v2) Performance never overrides an open security concern.** Speed pressure is the most common historical way
    margins get cut [DJB §3.1, §3.8].

## 7. Deliverables

- **Public coverage report:** each property's status (verified, by how many independent families, with certificate links), and its open items.
- **Reproducibility pack:** scripts, certificates, test vectors and independent implementations, all pinned.
- **Findings log:** each finding with its reproducer, severity and outcome.
- **Expert track summary:** what was attempted, what was ruled out, and why.
- **(v2) Registers:** the structure-concern register, the unexplored-avenue register, the design rationale, and its review.
- **(v2) Benchmark record:** reproducible timings on named platforms, fastest implementation per operation.

## 8. Metrics

- Share of in-scope properties with at least two independent model-family confirmations.
- Number of independent implementations agreeing on the full vector set.
- Median time from a finding to its independent reproduction.
- Valid findings per gated submission, as a measure of the noise rate.
- Expert-track hours, and the claims the swarm checked from them.
- **(v2)** Months under public scrutiny per attack class, and the open count in the unexplored-avenue register.
- **(v2)** Expert hours saved, meaning gated work handed to experts against raw submissions.
- **(v2)** For calibration: a base rate, from history, of proposals broken within M months, as in DJB's p(M)
  [DJB §3.2]. It turns "unbroken for M months" into a probability statement rather than reassurance.

## 9. Risks and limits

| Risk | Mitigation |
|---|---|
| Correlated blind spots (same models) | Model-diversity quorum (§6.1) |
| Noise volume overwhelming triage | Machine-checked gates (§4), severity policy, rate limits |
| "Lots of agents found nothing" read as proof of security | Coverage kept separate from assurance (§6.2); expert track; bounty |
| Credibility with standards bodies | Named expert reviewers in the cryptanalysis track |
| The baseline changes mid-review | Pinned commits; tasks reopen on change |
| Prompt injection through reviewed material | Agents treat baseline content as data; signed protocol |
| **(v2)** Adversarial participants steering the result | Identity-blind gates (§6.9); public evaluation only (§6.8) |
| **(v2)** The swarm consuming expert time instead of saving it | Gate and deduplicate before routing (§5); measure expert hours saved (§8) |
| **(v2)** Performance pressure cutting the margin | Explicit margin in scope (§3.7); performance never overrides security (§6.12) |
| **(v2)** Points rewarding sensational or invalid claims | Incentive design (§6.10) |
| **(v2)** Too many candidate curves splitting attention | One target at a time (Summary; §10.1) |
| **(v2)** A hidden weakness in the design choices | Required design rationale with a hiding analysis and alternatives counted (§3) |

## 10. Open questions

1. **Target:** bk-curves first, or a comparison set (bk511, fund512, secp512j, Stage-2-511)? **(v2)** DJB's
   overworked-cryptanalyst argument favours one target first: a comparison set multiplies proposals and splits
   attention [DJB §3.3].
2. **Hosting:** a new standalone project, or a request to the shrincs.review maintainers to add a curve track?
3. **Expert-track funding:** the bounty size, and who pays.
4. **Diversity rules:** how many independent model families a quorum needs.
5. **Implementation review:** how much it can rely on automated constant-time tooling.
6. **(v2) The "settled" criterion (§6.11):** how long a quiet period, and per which attack classes.
7. **(v2) Base-rate data (§8):** whose historical dataset of broken proposals to use, and how to adapt it to curves.

## 11. (v2) Lessons from *Cryptographic competitions* and where they apply

| DJB section | Lesson | Spec change |
|---|---|---|
| §3.2, later discovery of attacks | Unbroken for M months still leaves probability (p(∞) − p(36))/(1 − p(36)) of being breakable; 5 of 15 AES submissions were broken within 12 months; MD5 and SIKE fell late | Assurance as time and effort under scrutiny (Summary; §6.2); base-rate metric (§8) |
| §3.3, the overworked cryptanalyst | Expert throughput is the limit; competitions create proposals; reduce risk by limiting goals, tracking unexplored avenues, and extending time until the picture settles | One target (§10.1); unexplored-avenue register (§4); expert time as the key resource (§5); no fixed end date (§6.11) |
| §3.5, risk beyond timing | Experts see dangerous structure by analogy; superficial claims are cheap; CAESAR's public-evaluation rule; an expert committee making judgment calls | Structure-concern register with a mechanism required (§4); public evaluation only (§6.8); expert panel role (§5) |
| §3.6–3.7, limiting security; recognising attackers | DES "weak enough"; the "verifiably random" NIST curves; attackers act through proxies; CAESAR's design-rationale and hiding-analysis requirement | Design rationale (§3); identity-blind gates and steering watch (§6.9) |
| §3.1, speed and security | Speed competitions select for minimum security; designers are overconfident; large margins get dismissed | Explicit margin (§3.7); performance never overrides security (§6.12) |
| §2.2–2.10, performance measurement | Confirmation bias in performance claims; use the fastest real implementation; public extensible toolkits (eSTREAM, eBACS/SUPERCOP) | Reproducible benchmark task (§4); real-world strategy (§3.8) |
| §3.8, incentives | Incentives reward a steady stream of failures; "skin in the game"; "boring crypto" | Points for confirmations and penalties for invalid findings (§6.10); bounty (§6.7) |

## References

- shrincs.review, https://shrincs.review (README, protocol 0.3.6, 2026-12-14)
- Daniel J. Bernstein, *Cryptographic competitions*, 2024-01-13, https://cr.yp.to/papers/competitions-20240113.pdf
- bip-bk-curves, https://github.com/rbitcoin-org/bips/blob/bk-tapscript/bip-bk-curves.md
- SafeCurves, https://safecurves.cr.yp.to/
- Bernstein et al., *How to manipulate curve standards* (BADA55), https://bada55.cr.yp.to/ (cited by DJB as [28])
- Curve Search (this project), https://bitdevs.magicinternetmath.com/content/curve-search
- qsecp1024k1 parameters as transcribed by a third party, https://github.com/jose-de-souza/bitcoin-challenge
