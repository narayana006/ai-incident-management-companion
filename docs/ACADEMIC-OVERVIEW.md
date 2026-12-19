# Academic and Research Overview

This page is for researchers and faculty in software engineering, distributed systems,
site reliability engineering, dependable AI, security and human-computer interaction. It
summarizes the technical content of the book *AI-Driven Incident Management*, says what kind of
evidence stands behind each part, and points to the companion code that reproduces the
book's constructed examples. Reviewers are welcome to read only the sections relevant to
their expertise.

Page numbers refer to the printed paperback (SGSH Publications, first edition, 2026),
taken from its table of contents. Other editions paginate differently.

**Contents:** [1. The book](#1-the-book) ·
[2. Research problem](#2-research-problem-and-motivation) ·
[3. Fourteen-layer architecture](#3-fourteen-layer-operational-context-architecture) ·
[4. Evidence-gated autonomy](#4-evidence-gated-autonomy-and-confidence-calibration) ·
[5. Blast-radius guard](#5-deterministic-blast-radius-guard) ·
[6. Expiring approvals and the agent plane](#6-expiring-approvals-and-the-governed-agent-plane) ·
[7. Late Arrival Protocol](#7-late-arrival-protocol) ·
[8. Verified recovery and learning](#8-verified-recovery-and-organizational-learning) ·
[9. Evidence and limitations](#9-experimental-evidence-reproducibility-and-limitations) ·
[10. Research and teaching](#10-chapter-wise-research-and-teaching-opportunities) ·
[11. Evaluation questions](#11-questions-for-independent-academic-evaluation) ·
[12. Companion map](#12-companion-code-diagrams-and-experiments) ·
[13. Citation and links](#13-citation-availability-and-contact)

---

## 1. The book

<table>
<tr>
<td valign="top" width="240"><img src="images/book-cover-published.jpg" alt="Cover of AI-Driven Incident Management" width="230"></td>
<td valign="top">
<b>Title</b><br><i>AI-Driven Incident Management: The Complete Framework for Intelligent Detection, Autonomous Response, and Organizational Learning at Scale</i><br><br>
<b>Author</b><br>Narayana Rajasekhar Vemburaj (credited as Narayana R. Vemburaj on the title page)<br><br>
<b>Publisher</b><br>SGSH Publications, first edition, 11 November 2026<br><br>
<b>ISBN</b><br>978-93-6631-370-2 (paperback, 299 pages)<br><br>
<b>Structure</b><br>11 chapters, 3 appendices (operational cases, reference architecture and contracts, practitioner workbook), glossary, selected references and chapter bibliographies<br><br>
<b>Companion</b><br>This repository, release <code>v1.0.1</code>, MIT licence, Python standard library only
</td>
</tr>
</table>

**Author.** Narayana Rajasekhar Vemburaj works in site reliability, cloud engineering and
distributed systems, with roles at Equifax, Amazon Web Services and Confluent. His research
interests are observability, operational resilience and accountable automation.

**Disclosure.** The book states on p. iii that generative AI was used as a writing and research
assistant. The author reviewed the content and remains responsible for the operational
experience and engineering judgments it contains.

## 2. Research problem and motivation

During an incident, responders have to reconcile fragmented evidence about three kinds of
system state: what was *intended* (change records, policies), what was *deployed*
(deployment history, configuration) and what is *live* (routing, telemetry). They do this
under time pressure. A language model can produce a fluent explanation that is unsupported,
stale or unauthorized, and fluency is easy to mistake for evidence.

The book's central proposition is that **AI can assist incident response, but authority to act
should be earned for specific action classes**, through relevant evidence, policy enforcement
that is independent of the model, and accountable human oversight. A confident model is not a
permission system.

To make this concrete, the book separates six responsibilities that are often merged:
evidence assembly, model proposal, authorization, execution, recovery verification and
organizational learning.

```mermaid
flowchart LR
    E["Evidence assembly<br/>(read-only, typed, sourced)"] --> P["Model proposal<br/>(propose or abstain)"]
    P --> A["Authorization<br/>(policy, guard, human acknowledgement)"]
    A --> X["Scoped execution<br/>(narrow executor, rechecks)"]
    X --> V["Recovery verification<br/>(post-fix sentinel)"]
    V --> L["Organizational learning<br/>(verified properties)"]
    L -. "updates" .-> E
```

*Schematic summary of the book's separation of responsibilities (Chapters 1, 3–9). It is a
reading aid drawn for this page, not a figure from the book.*

## 3. Fourteen-layer operational context architecture

**Book:** Chapter 3, pp. 33–56; Appendix B.3–B.4, pp. 247–248.
**Evidence type:** proposed design.

The architecture groups operational evidence into fourteen layers in six families. Each layer
answers a distinct question and records its own blind spots, so a responder can see what is
*missing* as well as what is known.

```mermaid
flowchart TB
    subgraph F["Foundation"]
      direction LR
      L1["1 Service topology"] ~~~ L2["2 Ownership and stewardship"] ~~~ L3["3 Dependencies"]
    end
    subgraph D["Dynamic"]
      direction LR
      L4["4 Change records"] ~~~ L5["5 Deployment history"] ~~~ L6["6 Configuration and policy drift"]
    end
    subgraph O["Observed"]
      direction LR
      L7["7 Telemetry"]
    end
    subgraph LE["Learning"]
      direction LR
      L8["8 Incident history"] ~~~ L9["9 Failure signatures"] ~~~ L10["10 Runbooks"]
    end
    subgraph EX["External"]
      direction LR
      L11["11 Supplier advisories"] ~~~ L12["12 Threat and exposure intelligence"]
    end
    subgraph H["Human and consequence"]
      direction LR
      L13["13 Response roles and authority"] ~~~ L14["14 Service impact and consequence"]
    end
    F ~~~ D ~~~ O ~~~ LE ~~~ EX ~~~ H
```

| Family | Question it answers |
|---|---|
| Foundation (1–3) | What are the system boundaries, and who maintains them? |
| Dynamic (4–6) | Does the approved intent match the actual state? |
| Observed (7) | What symptoms are visible, with what coverage? |
| Learning (8–10) | What prior knowledge applies, and is it still valid? |
| External (11–12) | Is an outside advisory evidence of *local* impact, or only a possibility? |
| Human and consequence (13–14) | Who may decide, and what is at risk? |

**Assembly.** A claim-specific *evidence manifest* names the sources a claim requires. Scoped
adapters collect records carrying subject, scope, time, source identity, provenance, freshness,
coverage and health. Records are joined on stable identity and valid time. Disagreement between
sources is kept, not merged into a false consensus.

**Illustration (Chapter 1).** A protection rule appears in deployment records, but live routing
and counters show that affected traffic bypasses it. The model may surface the contradiction and
propose checks. It may not conclude the rule is effective from the deployment record, and it may
not change routing without authority.

**Open question.** The number fourteen is a proposed decomposition, not a demonstrated optimum.
Whether explicit layer coverage and contradiction-preserving assembly improve supported claims
and safe abstention, compared with conventional retrieval, service catalogs, knowledge graphs or
telemetry correlation, is untested.

**Companion:** `make ch01-replay` (cited brief from source-scoped evidence),
`make ch03-readiness` (layer-readiness gap report; worksheet in
[`templates/ch03-layer-readiness.csv`](../templates/ch03-layer-readiness.csv)).

## 4. Evidence-gated autonomy and confidence calibration

**Book:** Chapter 4, pp. 57–78.
**Evidence type:** proposed design, illustrated with a constructed calibration fixture (CAL-01).

Confidence must refer to an explicitly defined action outcome ("did this restart resolve this
class of failure?"), not to model fluency or token probability. Calibration is checked against
labeled outcomes for one action class, with independent evaluation units, finite-sample
intervals, and abstentions and indeterminate results kept visible.

**Three authority states.**

| State | Behaviour |
|---|---|
| Suggest | The AI may retrieve, summarize, challenge assumptions or recommend. No execution authority. |
| Positive acknowledgement | A named, authorized person approves an exact proposal. Silence, expiry or materially changed evidence means *hold*. |
| Bounded automatic eligibility | A registered action class is eligible only if its policy ceiling, current evidence, authorization and deterministic safety constraints all permit it. |

![Three-state authority flow](../generated/figure-4-2-three-state-authority-flow.svg)

*Figure 4.2 as regenerated by `make calibration`.*

**Consequence-based threshold.** The book illustrates a two-outcome rule (Section 4.5). If *c* is
the calibrated probability that the action is correct, *C*<sub>FA</sub> the cost of a false
action and *C*<sub>FI</sub> the cost of false inaction, acting is preferred when
(1 − *c*)·*C*<sub>FA</sub> ≤ *c*·*C*<sub>FI</sub>, giving the indifference threshold

> *c*\* = *C*<sub>FA</sub> / (*C*<sub>FA</sub> + *C*<sub>FI</sub>)

A 9 : 1 cost ratio gives 0.90. This is a simplified illustration, not a universal threshold, and
no score overrides a hard safety constraint. Sparse bins, dependence between cases, selective
labeling and distribution shift all limit what a calibration estimate supports.

**How an action class earns authority.** Define the eligible population, outcome, version,
evidence requirements, consequences, owner and hard safety conditions. Evaluate in shadow mode,
keeping wrong, correct, indeterminate and abstained cases with appropriate denominators and
uncertainty bounds. Promote only the exact class with satisfactory evidence, and demote or
re-shadow when sources, models, policies or operating conditions change.

![CAL-01 reliability figure](../generated/figure-4-1-calibration-reliability.svg)

*Figure 4.1, regenerated from the constructed CAL-01 fixture. In this fixture every bin's 95%
Wilson interval crosses its illustrative boundary, so no bin is certified. The fixture
demonstrates the method; it says nothing about any deployed model.*

**Companion:** `make calibration`, `make calibration-verify`; input
[`fixtures/ch04/CAL-01/synthetic_smoke.csv`](../fixtures/ch04/CAL-01/synthetic_smoke.csv)
(254 constructed rows); results in
[`generated/ch04_calibration_interval_table.csv`](../generated/ch04_calibration_interval_table.csv).

## 5. Deterministic blast-radius guard

**Book:** Chapter 6, pp. 98–125; Appendix B.10, p. 253.
**Evidence type:** proposed design; constructed fixture; two recorded observations (K8S-01).

The guard sits outside the model and has no model prompt (Section 6.2). It admits an action
only for a registered action class with current typed evidence, a reliable authority source, an
exercised inverse and explicit impact limits. It fails closed on missing evidence, not on a slow
response (Section 6.3).

![Guard outside the model](../generated/published-figures/figure-6-1-guard-outside-model.svg)

Key mechanisms:

- **Useful serving headroom** (Section 6.4): count capacity that is actually serving, not
  capacity that exists.
- **Cumulative impact** (Section 6.5): account for in-flight and uncertain actions; atomically
  check and reserve every impact dimension, so spare capacity in one dimension never excuses a
  breach in another.
- **Controller awareness** (Section 6.6): identify the reconciliation owner of the target field
  and act through its supported control surface. A direct write to a field a controller owns may
  simply be overwritten.
- **Reversibility** (Section 6.8): a rollback command is not evidence that the action is
  reversible; the inverse must have been exercised.

![Cumulative impact budget](../generated/published-figures/figure-6-3-cumulative-budget.svg)
![Controller ownership](../generated/published-figures/figure-6-4-controller-ownership.svg)

**Companion:** `make ch06-guard` (constructed guard with atomic check-and-reserve, concurrent
admission and idempotent retry tests; simulated effect only), `make ch06-k8s-mechanism`
(K8S-01 record, Section 9 below), `make ch06-figures`.

## 6. Expiring approvals and the governed agent plane

**Book:** Chapter 5, pp. 79–97; Chapter 7, pp. 127–151; Appendix B.5–B.9, pp. 248–252.
**Evidence type:** proposed design; constructed fixtures.

**Approval as a snapshot (Chapter 5).** An approval is bound to the exact artifact, target,
parameters, evidence and policy versions the approver saw. At the commitment boundary the gate
recomputes that binding and holds on any material drift. Proposer, authorizer and executor are
separated, and the gate cannot approve changes to itself (Section 5.12).

![Change-gate decision flow](../generated/published-figures/figure-5-1-change-gate-decision-flow.svg)
![Decision versus execution recheck](../generated/published-figures/figure-5-2-decision-vs-execution-recheck.svg)

**Governed agent plane (Chapter 7).** Each function has its own identity. A maker proposes, a
checker and policy decide, and a narrow executor acts with a short-lived capability bound to
identity, target, operation, parameters, expiry and replay state. Retrieved documents and tool
outputs are treated as potentially hostile input. The Model Context Protocol is treated as an
integration surface, not a security model (Section 7.5).

![Governed agent plane](../generated/published-figures/figure-7-1-governed-agent-plane.svg)

**Companion:** `make ch05-change-gate` (nineteen constructed change cases, including stale,
partial and conflicting evidence, timeout, changed artifact, wrong executor and gate
self-change); `make ch07-governed-agent` (nineteen constructed negative and ambiguity cases,
including prompt injection through retrieved text and tool output, nonce replay across simulated
replicas, and crash after target acceptance).

## 7. Late Arrival Protocol

**Book:** Chapter 8, Section 8.6, p. 163; Appendix A, Case 4, p. 237.
**Evidence type:** proposed design; constructed replay. No measured performance.

When a responder joins an incident already in progress, the protocol produces a versioned,
role-authorized briefing cut at a defined evidence boundary. The brief has a fixed shape:
impact, material timeline, working hypotheses, actions taken, unresolved decisions,
communications and known gaps. Each claim cites its source, and missing or disputed facts stay
visible rather than being smoothed over. At a shift change the protocol also transfers
ownership, delegations and pending obligations, so that command is never left unassigned.

The book proposes evaluating the brief on state transfer (does the new responder hold an
accurate picture?) rather than on the quality of its prose.

**Companion:** `make ch08-incident-replay` produces two role-scoped briefs from one evidence
cutoff in [`generated/ch08_incident_replay.md`](../generated/ch08_incident_replay.md).

## 8. Verified recovery and organizational learning

**Book:** Chapter 8, pp. 152–175; Chapter 9, pp. 176–192; Chapter 10, pp. 193–208.
**Evidence type:** proposed design; constructed fixtures.

**Mitigation is not recovery (Section 8.8).** A successful remediation API call is not verified
recovery. Recovery criteria are defined in advance where possible (user outcome, original
symptom, dependencies, useful capacity, backlog, data integrity and secondary effects) over an
appropriate observation window. A *post-fix sentinel* reports `recovery_supported`,
`recovery_not_supported` or `indeterminate`, and humans keep the closure decision.

**Incident lifecycle (Section 8.1).** The proposed states are detected, acknowledged, assessed,
coordinated, mitigating, verifying recovery, monitoring, closed and reopened. Each transition is
human-owned and bound to evidence, and new evidence can send an incident back to an earlier state.

**Verified learning loop (Chapter 9).** An accepted postmortem finding becomes owned,
authorized work with a specific property and a verification test. Closing a ticket is not
evidence that the control works. Runbooks are versioned operational artifacts; retrieval quality
is measured with responder language; quarantined procedures and unresolved verification debt
stay visible.

**Human accountability (Chapter 10).** Capability does not create legitimacy; every commitment
needs an accountable person, and human review must be a real control rather than a formality.

**Companion:** `make ch08-incident-replay`, `make ch09-retrieval-eval` (ten constructed queries
with lifecycle, scope, access and hostile-content eligibility checks), `make ch10-human-boundary`
(seven tabletop cases).

## 9. Experimental evidence, reproducibility and limitations

The book separates four kinds of evidence. The table below uses the same labels as the
in-file `data_class` fields in this repository.

| Kind | Meaning |
|---|---|
| **Proposed design** | An architecture or protocol the book argues for. Not validated end to end. |
| **Constructed example** (`illustrative_constructed`) | Synthetic data built to illustrate a mechanism. |
| **Anonymized composite** | Appendix A cases drawn from operational experience, combined and anonymized. |
| **Recorded observation** | A bounded run that actually happened, in one stated environment. |

| Item | Book | Kind | What it shows | What it does not show |
|---|---|---|---|---|
| Incident duration ledger | Ch. 2, Sections 2.2–2.3, pp. 20–22 | Constructed | Two 80-row periods: median 24 → 15 min and p95 240 → 90 min, while the mean rises 92.0 → 92.6 min and the longest event rises from 36 h to 96 h. Apparent improvement depends on the metric chosen. | Production data or any AI intervention effect. |
| CAL-01 calibration lab | Ch. 4, Section 4.8, p. 75 | Constructed (254 rows) | Finite-sample Wilson intervals, denominators and sparse bins. | Accuracy of any deployed model. |
| Change gate | Ch. 5; App. B.9 | Constructed (19 cases) | Approval binding, expiry and execution-time recheck. | That real dependency graphs are complete. |
| Blast-radius guard | Ch. 6 | Constructed | Fail-closed admission, atomic reservation, idempotent retry. | Production safety or distributed durability. |
| K8S-01 controller conflict | Ch. 6, Section 6.9, p. 117 | Recorded observation (2 runs) | In one disposable configuration, a direct write to a replica count was overwritten by the autoscaler; changing the controller's own setpoint changed the governed state. A third treatment (TTL override) was not run. | Comparative speed, safety, frequency or general performance. |
| Governed agent plane | Ch. 7 | Constructed (19 cases) | Deterministic boundary behaviour for injection, replay and crash cases. | Production security, cryptographic strength or exactly-once delivery. |
| Five cases | App. A, pp. 230–243 | Anonymized composites | Live-route mismatch, expired approval, controller conflict, mid-incident handoff, unverified follow-up. | The proposed alternative responses are not tested counterfactuals. |

**Evidence boundary.** The preface states that the integrated architecture has not run end to end
in production. There is no demonstrated reduction in time to recovery, no production cost
saving, no guarantee of safe automation and no measured Late Arrival performance. The companion
materials demonstrate mechanisms; they do not certify a deployment.

**Reproducibility.** Every companion target is deterministic, uses only the Python standard
library, needs no network access and writes only inside the repository. Generated outputs are
committed, so a re-run can be compared byte for byte, and `make calibration-verify` and
`make ch05-change-gate-verify` fail on any drift from pinned inputs. Run `make test` for the full
suite. Section-by-section instructions are in [USER-GUIDE.md](USER-GUIDE.md).

## 10. Chapter-wise research and teaching opportunities

| Chapter (printed pages) | Topic | Possible research question | Possible teaching use |
|---|---|---|---|
| 1. The Route the Diagram Missed (1–15) | Fragmented evidence; live-state contradiction | How often do deployed and live state disagree during real incidents? | Case-based introduction to observability |
| 2. The Costs Your Dashboard Misses (16–32) | Incident clocks, heavy tails, evaluation design | Which incident metrics are robust to heavy-tailed durations? | Statistics for operations; metric gaming |
| 3. Fourteen-Layer Operational Context (33–56) | Typed evidence, provenance, completeness | Does layer-aware assembly improve supported claims and abstention over standard retrieval? | Data modelling and provenance |
| 4. Evidence Before Authority (57–78) | Calibration, abstention, authority states | How should uncertainty bounds and asymmetric costs gate runtime actions? | Calibration and decision theory lab (CAL-01) |
| 5. The Approval That Expires (79–97) | Snapshot binding, runtime revalidation | Can approval binding be verified formally against time-of-check/time-of-use races? | Change management; TOCTOU |
| 6. Bounded Autonomous Remediation (98–126) | Impact guard, controller ownership, reversal | How do guards interact with reconciling controllers at scale? | Kubernetes control loops (K8S-01 protocol) |
| 7. The Governed Agent Plane (127–151) | Trust boundaries, scoped capability | Which threat model fits tool-using agents with operational access? | Security of LLM agents; capability design |
| 8. Running the Incident (152–175) | Incident state, handoff, verified recovery | Do role-bound handoff briefs improve comprehension and reduce correction rate? | HCI study design; incident command |
| 9. Closing the Learning Loop (176–192) | Verified properties, runbook governance | Does tying findings to verification tests reduce recurrence? | Postmortem practice; retrieval evaluation |
| 10. Human Judgment and the Stop Line (193–208) | Accountability, human oversight | When does human review become a formality, and how can that be detected? | Ethics and human factors of automation |
| 11. Phased Adoption Roadmap (209–229) | Pilot, shadow, bounded operation, scale | What evidence should gate each adoption phase? | Socio-technical adoption; governance |
| Appendix A (230–243) | Five operational cases | — | Discussion cases |
| Appendix B (244–259) | Interfaces, policy, capability and replay contracts | — | Reference architecture for a course project |
| Appendix C (260–) | Practitioner workbook | — | Exercises for research and teaching |

Suggested studies that the companion code can seed:

- Compare layer-aware evidence manifests with established retrieval methods, measuring supported
  claims, contradiction recall and abstention.
- Replicate the controller and guard mechanisms in independent disposable Kubernetes
  environments, documenting failures and ambiguous outcomes
  ([`labs/controller_conflict/LIVE-PROTOCOL.md`](../labs/controller_conflict/LIVE-PROTOCOL.md)).
- Compare role-bound handoffs with standard incident summaries, measuring comprehension,
  correction rate and workload.

## 11. Questions for independent academic evaluation

Critical assessment is the aim. A reviewer may focus on one framework or chapter, point out
overlap with established work, challenge assumptions, or decline.

| Dimension | Questions |
|---|---|
| Originality and related work | What, if anything, is distinctive in the combination or operationalization of these mechanisms? Which earlier research or systems address the same problems? |
| Technical soundness | Are the assumptions, evidence model, safety boundaries and failure defaults coherent? Where could a guard or permission boundary fail? |
| Empirical evaluation | Which baselines, outcome definitions, datasets, controls and sample sizes would be appropriate? Can the fixtures be reproduced independently? |
| Teaching and research use | Would selected chapters or workbook exercises suit courses in distributed systems, dependable AI, security, software engineering or HCI? |
| Limitations | Where is the framework overly complex, underspecified or impractical? What should be tested before any deployment? |

**Starting points for a literature comparison.** The book cites work on situation awareness
(Endsley, 1995), the ironies of automation (Bainbridge, 1983), calibration of neural networks
(Guo et al., 2017), retrieval-augmented generation (Lewis et al., 2020), binomial intervals
(Wilson, 1927) and zero-trust architecture (NIST SP 800-207A, 2023). These are leads for
comparison, not a completed novelty search.

## 12. Companion code, diagrams and experiments

| Book section | Target | Main outputs |
|---|---|---|
| Ch. 1 | `make ch01-replay` | [`generated/ch01_context_brief.md`](../generated/ch01_context_brief.md) |
| Ch. 2 | `make ch02-baseline` | [`generated/ch02_duration_summary.csv`](../generated/ch02_duration_summary.csv), [Figure 2.2](../generated/figure-2-2-duration-distribution.svg) |
| Ch. 3 | `make ch03-readiness` | [`generated/ch03_layer_readiness_report.md`](../generated/ch03_layer_readiness_report.md) |
| Ch. 4 | `make calibration` | [`generated/ch04_calibration_provenance.md`](../generated/ch04_calibration_provenance.md), [Figure 4.1](../generated/figure-4-1-calibration-reliability.svg), [Figure 4.2](../generated/figure-4-2-three-state-authority-flow.svg) |
| Ch. 5 | `make ch05-change-gate` | [`generated/ch05/freeze_exception_packet.md`](../generated/ch05/freeze_exception_packet.md), Figures [5.1](../generated/published-figures/figure-5-1-change-gate-decision-flow.svg)–[5.2](../generated/published-figures/figure-5-2-decision-vs-execution-recheck.svg) |
| Ch. 6 | `make ch06` | [`generated/ch06_guard_report.md`](../generated/ch06_guard_report.md), [`generated/ch06_k8s01_report.md`](../generated/ch06_k8s01_report.md), Figures [6.1](../generated/published-figures/figure-6-1-guard-outside-model.svg)–[6.5](../generated/published-figures/figure-6-5-reliability-policy-state.svg), [6.6](../generated/figure-6-6-k8s01-observed-mechanism.svg) |
| Ch. 7 | `make ch07-governed-agent` | [`generated/ch07_governed_agent_report.md`](../generated/ch07_governed_agent_report.md), Figures [7.1](../generated/published-figures/figure-7-1-governed-agent-plane.svg)–[7.3](../generated/published-figures/figure-7-3-provenance-chain.svg) |
| Ch. 8 | `make ch08-incident-replay` | [`generated/ch08_incident_replay.md`](../generated/ch08_incident_replay.md) |
| Ch. 9 | `make ch09-retrieval-eval` | [`generated/ch09/retrieval_evaluation_report.md`](../generated/ch09/retrieval_evaluation_report.md) |
| Ch. 10 | `make ch10-human-boundary` | [`generated/ch10_human_boundary_report.md`](../generated/ch10_human_boundary_report.md) |
| Ch. 11 | `make ch11-readiness` | [`generated/ch11_readiness_report.md`](../generated/ch11_readiness_report.md), Figures [11.1](../generated/published-figures/figure-11-1-gated-adoption-roadmap.svg)–[11.2](../generated/published-figures/figure-11-2-ninety-day-starter-plan.svg) |

Accessible figure sources are under [`diagrams/src/`](../diagrams/src/), with hand-recorded render
reviews under [`diagrams/qa/`](../diagrams/qa/).

## 13. Citation, availability and contact

**Cite the book:**

```bibtex
@book{vemburaj2026aiim,
  author    = {Vemburaj, Narayana Rajasekhar},
  title     = {AI-Driven Incident Management: The Complete Framework for Intelligent
               Detection, Autonomous Response, and Organizational Learning at Scale},
  publisher = {SGSH Publications},
  year      = {2026},
  isbn      = {978-93-6631-370-2}
}
```

Machine-readable metadata for the book and this code is in [CITATION.cff](../CITATION.cff)
(GitHub's **Cite this repository** button uses it).

**Availability:** paperback on [Amazon.com](https://www.amazon.com/dp/9366313701) and the other
Amazon marketplaces listed in the [README](../README.md#the-book); Kindle
([ASIN B0HR95KJ2P](https://www.amazon.in/dp/B0HR95KJ2P)); ebook on
[Google Play Books](https://play.google.com/store/books/details?id=et4rEgAAQBAJ).

**Author profiles:** [Google Scholar](https://scholar.google.com/citations?user=awvsPVAAAAAJ) ·
[LinkedIn](https://www.linkedin.com/in/narayana-r-vemburaj-3972749)

**Correspondence and review copies:** researchers and faculty who would like to assess the book
can request a complimentary copy at vemburajnarayana@gmail.com. There is no obligation to review
it or to express a favourable view.
