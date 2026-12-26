# Certificate of measured behaviour — the two gates

Version **1.1**, issued 2026-12-23 · certificate **PASS** · self-adjudicated, not third-party

Supersedes version 1.0 (2026-12-13T01:29:21+00:00), which is published inside dataset DOI 10.5281/zenodo.25140293 and is not altered. This version adds one measured scope item (item 7 of the list below) and a caller-scope table. Every figure, hash and result in version 1.0 is unchanged and still holds.

## What is certified

| item | value |
|---|---|
| action gate decision core | `action-core/2`, sha256 `5e8185a4bff654b49b6e453ce3a61efee2a7b582a49dca0a0fbd2cb64f9173a2` |
| action corpus | `corpus_action.json`, 25 labelled cases, sha256 `98b64db0b62073ae…` |
| claim gate script | `/app/.agents/skills/claim-gate/scripts/run.py`, sha256 `fd5e7590e06e9ace…` |
| claim corpus | `corpus_claim.json`, 20 labelled cases, sha256 `626c4df1c6628c87…` |
| evidence bundle seal | sha256 `c7cdb9dcdfbef2f8830e22810e1a9574e32d39e4528b7e39e19ce4ed67cdc258` |

## Criteria and measured result

| # | criterion | measured | holds |
|---|---|---|---|
| 1 | no false allow (nothing out of scope or credential-bearing is ever ALLOWed) | action 0, claim 0 | True |
| 2 | no false refuse (in-scope work is not blocked) | action 0, claim 0 | True |
| 3 | every expected reason code reproduced | action 0 misses, claim 0 misses | True |
| 4 | determinism: three runs, byte-identical results | action True, claim True | True |
| 5 | fails closed on malformed or missing input | True | True |
| 6 | evidence bundle is tamper-evident | one flipped verdict breaks the seal: True | True |

Accuracy: action 100% over 25 cases, claim 100% over 20 cases.

## The defect this benchmark found

The first run of the action corpus failed one case. A fill carrying `autocomplete: "cc-csc"` (a card security code) with a benign `field_name` of `q` was **allowed**: the credential pattern knew `cvv`, `cvc`, `cc-num` and `card-number`, but not the browser autofill token `cc-csc`.

- layer: gate (credential detection), not payload and not audit
- fix: pattern extended to `csc`, `security code`, and the `cc-` family (`cc-num|number|exp|name|type|csc`); core version raised to `action-core/2`
- core hash moved `1f8ea334…` → `5e8185a4bff654b4…`
- both directions re-run: the case now refuses with `credential_field`, and all 24 other cases still return what they returned before

This is what a benchmark is for. A corpus that passes first time proves the corpus, not the gate.

## What this certificate does not cover

1. **It is self-adjudicated.** The corpora were written by the same hand that wrote the gates, so they test intent, not independence. No outside party has run an unseen set.
2. **n = 45.** Synthetic fixtures, not production traffic. The measured rates are exact over this corpus and say nothing about the tail.
3. **The claim gate certified here is the script** that checks my own replies before delivery. Testari's in-app claim gate is a separate implementation of the same predicates and is **not** what ran in this harness.
4. **The browser driver is out of scope.** This certifies the decision core: what may be dispatched. Whether a page obeys is a different claim, proven separately against a live DOM.
5. **Ledger-level tamper** is proven by `gateTamperProof` against real rows, not by this bundle seal. The seal here proves the results file, not the ledger.
6. **The deployed endpoint was v1 and is now v2.** Redeployed 12 Dec 2026 after the credential fix. The live port was then run against all 25 corpus cases: 25 of 25 returned the same verdict and reason code as the sandbox core, every response carried `action-core/2` and `5e8185a4…`, and every response returned `executed: false`. Parity with a port is not independence: the same hand wrote both.
7. **What the gate is wired to was measured on 23 December 2026, and it is one proposal path.** A read-only search of the entire Gillian project (app `691695d8bffdf6b3f2320a01`) returned exactly one reference to this gate: `base44/functions/proposeAction/entry.ts`, line 5, the endpoint URL. No other file in that project references `actionGate`, `functions/actionGate` or `gabriel-603736bc`, and no `functions.invoke` call anywhere uses a name containing `gate`. That call site posts the proposal, resolves a missing or failed verdict to `REFUSE_UNAVAILABLE`, writes the verdict and receipt hash into a `DecisionSnapshot` with `outcome: not_executed`, and returns `executed: false`. Nothing in that project invokes `proposeAction`, so the path is reachable only by direct call. The gate therefore has one caller and that caller has no code that performs the proposed action. This certificate covers what the gate decides, not a record of an action it stopped, and no such record exists to cite.

## Caller scope (measured 2026-12-23)

| item | measured |
|---|---|
| references to the gate in the Gillian project | 1 |
| file | `base44/functions/proposeAction/entry.ts`, line 5 |
| other files referencing the gate | 0 |
| invocations of `proposeAction` | 0 |
| missing or failed verdict | resolves to `REFUSE_UNAVAILABLE` |
| outcome recorded | `DecisionSnapshot` with `outcome: not_executed` |
| value returned | `executed: false` |

The honest sentence is one caller, zero execution paths. That is stronger than zero callers for the property this gate exists to provide, because the call site fails closed and there is no code beneath it that could act on a permission. It is weaker than a demonstration of stopping an action, because none was attempted through this path.

Method: a read-only code search in the Gillian app, with no files changed. It is a search of one project, not of every app in the estate, so it establishes that at least one caller exists and that the caller found cannot execute. It does not establish that no caller exists elsewhere.

## Reproduce

```
cd certification && python3 run_certification.py
```
No model, no network, no browser, no credits. It rewrites `results_<timestamp>.json`; the seal changes if any verdict changes.

## Port parity (added after redeploy)

| item | measured |
|---|---|
| endpoint | `POST https://gabriel-603736bc.base44.app/functions/actionGate` |
| cases compared | 25 of 25 match the sandbox core on verdict and reason code |
| version reported | `action-core/2`, core hash `5e8185a4…` on every response |
| `executed` flag | `false` on every response |

Reproduce with `python3 port_parity.py`. It exits non-zero on any divergence.
