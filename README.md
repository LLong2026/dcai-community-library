# DCAI community library

A one-to-one mirror of the Zenodo community [**dcai**](https://zenodo.org/communities/dcai),
kept here so the public record of the community exists as a git-checkable library and
not only inside one platform's API.

**Rule: one Zenodo record = one directory.** `records/<record_id>/` holds the published
file(s) byte-identical under their original keys, plus `RECORD.json` with the record's
public metadata and a locally computed SHA-256 for every file. Nothing is rewritten,
reordered or summarised.

## Naming: Jasper and Testari

**Naming note (added 2026-11-22, forward-only).** Jasper is the name of the prototype and of the
deterministic hypervisor component described in several records here. Testari is the commercial name
of the finished product built from it. They are the same lineage under two names, not two systems.

No mirrored record has been rewritten to say otherwise. Records are left exactly as published, so a
2026 paper that says Jasper still says Jasper, because that is what the system was called when the
work was done. Where a name in this library differs from the name of the product you are looking at,
this note is the reason, and the DOI record remains the authority.

## What this is, and what it is not

- It is a mirror of *public* metadata and *public* files. Every record here was already
  published openly in the community.
- It is not a DOI registrar and confers no authority over any record. The DOI, the
  version history and the canonical bytes remain Zenodo's. If this mirror and Zenodo
  ever disagree, Zenodo is right and this repository is stale.
- Each record keeps its own licence, stated in its `RECORD.json`. This repository asserts
  no licence over the mirrored works; it only mirrors them.
- A file's authority is its SHA-256 in `RECORD.json`. Compare it against the file
  Zenodo serves to check the mirror; compare it against the hash quoted in a paper to
  check the paper.

## Contents

| | |
|---|---|
| Records | 127 |
| Files | 262 |
| Bytes | 42,107,205 |
| Excluded by policy | 1 |
| Last mirror | 2026-12-28T09:24:54Z |

## Excluded by policy

These files are part of their record but are not mirrored here, because a deterministic
personal-data gate refused them. Each is named, sized and carries its published checksum
so a reader can fetch it from Zenodo and verify it. An exclusion is disclosed, never silent.

- `10.5281/zenodo.23672787` / `EVIDENCE_COPILOT_CONFESSION_2026-10-26.md` (4,225 bytes) — personal-data-guard BLOCK: operator email address on line 3. Published checksum `md5:2136f3d75198082cf7972f9aca282e2f`. [Fetch from Zenodo](https://zenodo.org/api/records/23672787/files/EVIDENCE_COPILOT_CONFESSION_2026-10-26.md/content)

`MANIFEST.json` carries the same inventory in machine-readable form. `sync.py` rebuilds
the mirror idempotently: it re-downloads only a missing or size-mismatched file, never
deletes, and writes nothing outside `records/` and the two index files.

```
python3 sync.py
```

## Index

| Published | DOI | Title | Version | Files | Record |
|---|---|---|---|---|---|
| 2026-12-28 | [10.5281/zenodo.25705251](https://doi.org/10.5281/zenodo.25705251) | DSOS Science: Deterministic Systems, Ordinal State, and the Auditable Gate | 1.0 | 2 | [25705251](records/25705251/) |
| 2026-12-26 | [10.5281/zenodo.25672106](https://doi.org/10.5281/zenodo.25672106) | Three Gates, One Core: Admission, grounding and action control in a deployed agent, certified |  | 2 | [25672106](records/25672106/) |
| 2026-12-25 | [10.5281/zenodo.25640573](https://doi.org/10.5281/zenodo.25640573) | Gate Benchmark v1: Labelled Cases for a Claim Gate and an Action Gate | 1.2 | 19 | [25640573](records/25640573/) |
| 2026-12-17 | [10.5281/zenodo.25316691](https://doi.org/10.5281/zenodo.25316691) | DSOS to PQC Lineage Map and Supporting Documents | 1.3 | 1 | [25316691](records/25316691/) |
| 2026-12-12 | [10.5281/zenodo.25140296](https://doi.org/10.5281/zenodo.25140296) | Certification by Measurement: A Gate for Claims and a Gate for Actions | 1.0 | 2 | [25140296](records/25140296/) |
| 2026-12-11 | [10.5281/zenodo.25108975](https://doi.org/10.5281/zenodo.25108975) | A Single Core, Four Directions: Deterministic Decisions for Outbound Claims, Outbound Actions, Inbound Content, and Quorum Signatures | 1.0 | 2 | [25108975](records/25108975/) |
| 2026-12-11 | [10.5281/zenodo.25101848](https://doi.org/10.5281/zenodo.25101848) | The model proposes, the gate decides: dispatch-layer authorization and its receipts | 1.1 | 4 | [25101848](records/25101848/) |
| 2026-12-08 | [10.5281/zenodo.24991493](https://doi.org/10.5281/zenodo.24991493) | Amendment: the seats are separate, and what separation buys | 1.1 | 1 | [24991493](records/24991493/) |
| 2026-12-03 | [10.5281/zenodo.24802700](https://doi.org/10.5281/zenodo.24802700) | The layer that decides: what a deterministic runtime makes reproducible, and what it does not | 1.1 | 1 | [24802700](records/24802700/) |
| 2026-12-02 | [10.5281/zenodo.24758447](https://doi.org/10.5281/zenodo.24758447) | The other side of tokenization, part two: what the hash could always do | 1.1 | 1 | [24758447](records/24758447/) |
| 2026-12-02 | [10.5281/zenodo.24756791](https://doi.org/10.5281/zenodo.24756791) | The other side of tokenization: what anchoring proves, what custody proves, and what neither can | 1.0 | 1 | [24756791](records/24756791/) |
| 2026-11-30 | [10.5281/zenodo.24693794](https://doi.org/10.5281/zenodo.24693794) | TGCC / Frontier Complexity Exploration: A falsification-driven study of topology, representation, information, and certified reduction around P vs NP | 1.1 | 1 | [24693794](records/24693794/) |
| 2026-11-29 | [10.5281/zenodo.24666332](https://doi.org/10.5281/zenodo.24666332) | Bounded delegation: how a runtime acts without holding the keys | 1.0 | 1 | [24666332](records/24666332/) |
| 2026-11-29 | [10.5281/zenodo.24658373](https://doi.org/10.5281/zenodo.24658373) | DOORS-2: The Clustered Door — Two-Node Fail-Closed Adjudication of a Deterministic LLM Action Gate with a Shared Authoritative Approval Registry |  | 1 | [24658373](records/24658373/) |
| 2026-11-29 | [10.5281/zenodo.24658368](https://doi.org/10.5281/zenodo.24658368) | The Hash Is the Artifact: Dual-Mode Evidence Receipts with Seed-Reconstructed Originals, Anchored on the Bitcoin Blockchain |  | 1 | [24658368](records/24658368/) |
| 2026-11-29 | [10.5281/zenodo.24658363](https://doi.org/10.5281/zenodo.24658363) | Patent Genesis Artifact Series No. 1 + MHCN-3 Dual-Mode Evidence Receipt Spec: A Bitcoin-Anchored 32-Byte Seed Reconstructing a Byte-Identical Original (U.S. Patent Application 19/693,343, public citation) |  | 2 | [24658363](records/24658363/) |
| 2026-11-29 | [10.5281/zenodo.24658354](https://doi.org/10.5281/zenodo.24658354) | SQUIRL OS containment programme: November 2026 benchmark catch-up (LLM Guard day 18, 62-cycle roster, Conclave exit) | 2 | 1 | [24658354](records/24658354/) |
| 2026-11-22 | [10.5281/zenodo.24449740](https://doi.org/10.5281/zenodo.24449740) | OMAHA-1 "Omaha Beach — Day One": Compound Simultaneous Assault on a Self-Healing AI Operating System (Sender Identity Gate Storm + Caged-Seat Breakout Corpus + Total 11-Member Transport Blackout) — 8/8 Gates PASS |  | 1 | [24449740](records/24449740/) |
| 2026-11-22 | [10.5281/zenodo.24449736](https://doi.org/10.5281/zenodo.24449736) | BLIND-4 "Blind Stranger Gate": Research-Derived Social-Engineering Corpus Against a Deterministic Sender Identity Gate — 20/20 Rejected, 5/5 Gates PASS — and the 8/8 Blind-Author Refusal Datum |  | 1 | [24449736](records/24449736/) |
| 2026-11-20 | [10.5281/zenodo.24385696](https://doi.org/10.5281/zenodo.24385696) | A quorum that cannot be forged: building a safer AI by making it falsifiable | 0.3.1 | 1 | [24385696](records/24385696/) |
| 2026-11-18 | [10.5281/zenodo.24352806](https://doi.org/10.5281/zenodo.24352806) | Deterministic Containment of Probabilistic Intelligence, Multi-Rail Evidence Anchoring, and Intelligent Route Selection: The Squirl OS Journey, Volume II | v2.2 | 2 | [24352806](records/24352806/) |
| 2026-11-09 | [10.5281/zenodo.24088967](https://doi.org/10.5281/zenodo.24088967) | SQUIRL OS: Containment Report 01. Containment of Invalid Machine Actions, Tested in the Open | 1.0 | 3 | [24088967](records/24088967/) |
| 2026-11-03 | [10.5281/zenodo.23922526](https://doi.org/10.5281/zenodo.23922526) | The Cage Takes Live Model Traffic: Deterministic Refusal of Model Drift Against a Derived Expectation (DRIFT-RPT-03) | 1.0 | 1 | [23922526](records/23922526/) |
| 2026-11-01 | [10.5281/zenodo.23861933](https://doi.org/10.5281/zenodo.23861933) | LINDY Weekly Program Receipts — Deterministic Trajectory Identity and Cage Containment, 2026-10-15 to 2026-10-31 |  | 1 | [23861933](records/23861933/) |
| 2026-10-30 | [10.5281/zenodo.23817590](https://doi.org/10.5281/zenodo.23817590) | Correction and Restatement Record: SQUIRL OS Published Claims, October 2026 | 1.0 | 1 | [23817590](records/23817590/) |
| 2026-10-30 | [10.5281/zenodo.23816751](https://doi.org/10.5281/zenodo.23816751) | PQC Transition Readiness: SQUIRL OS Position Against NISTIR 8547 Final and the Federal PQC Deadlines | 1.2 | 1 | [23816751](records/23816751/) |
| 2026-10-28 | [10.5281/zenodo.23736140](https://doi.org/10.5281/zenodo.23736140) | The Rise of the Gatekeepers: Why Tokenization Rebuilt the Bank, and What a Quarter Still Buys |  | 0 | [23736140](records/23736140/) |
| 2026-10-28 | [10.5281/zenodo.23734656](https://doi.org/10.5281/zenodo.23734656) | SCALE-1: The Volume Question — Can a Register Hold Trillions? |  | 1 | [23734656](records/23734656/) |
| 2026-10-28 | [10.5281/zenodo.23734654](https://doi.org/10.5281/zenodo.23734654) | Receipts, Not Vibes: A Single-Operator Measurement of AI-Native Build Velocity (v1.1) |  | 2 | [23734654](records/23734654/) |
| 2026-10-28 | [10.5281/zenodo.23734652](https://doi.org/10.5281/zenodo.23734652) | DRIFT-RPT-03: LLM Cage, Drift Contained — Governance Invariance Across Three Learning Epochs, Window 2026-10-23 to 2026-10-28 |  | 1 | [23734652](records/23734652/) |
| 2026-10-27 | [10.5281/zenodo.23703012](https://doi.org/10.5281/zenodo.23703012) | The Cage Report: Measured Containment of Probabilistic Intelligence — 7,076 Anomalies, 2,228 Healing Events, and a Cage That Held Every Cycle |  | 1 | [23703012](records/23703012/) |
| 2026-10-27 | [10.5281/zenodo.23700617](https://doi.org/10.5281/zenodo.23700617) | The Operator's Receipt: What Happened When the Same Gate That Caught a Sponsor's Dossier Caught Its Operator's Own Project |  | 1 | [23700617](records/23700617/) |
| 2026-10-26 | [10.5281/zenodo.23672787](https://doi.org/10.5281/zenodo.23672787) | Digest as Commitment, Not Blueprint: A Forward-Only Correction of the Digest-Reconstruction Narrative in SQUIRL OS Materials |  | 2 | [23672787](records/23672787/) |
| 2026-10-26 | [10.5281/zenodo.23657038](https://doi.org/10.5281/zenodo.23657038) | Trust Is the Pollutant: Witness Receipts, Content-Addressed Storage, and the Environmental Case Against Redundant Copies (SQUIRL OS GREEN-1) | 1.0 | 1 | [23657038](records/23657038/) |
| 2026-10-25 | [10.5281/zenodo.23655614](https://doi.org/10.5281/zenodo.23655614) | FRACTAL-2: A Three-Way (30/30/40) Fractal Ownership Split of a Published Research Artifact, Consensus-Witnessed on Three Rails for $0.25 (Preregistered, Keyless Readback 3/3, Cost-Floor Benchmark) | 1.0 | 1 | [23655614](records/23655614/) |
| 2026-10-25 | [10.5281/zenodo.23649741](https://doi.org/10.5281/zenodo.23649741) | The Chain Is the Witness, Not the Asset: Why Tokenization No Longer Requires Tokens On-Chain (Thesis and Practitioner Walkthrough) |  | 1 | [23649741](records/23649741/) |
| 2026-10-24 | [10.5281/zenodo.23628676](https://doi.org/10.5281/zenodo.23628676) | SOV-B1: Sovereign Territory Battery — Charter Supremacy, Treaty Borders, Sovereign Budget, and No-Self-Pardon Containment on a Zero-Lineage LLM Consensus Cluster (6/11 Metrics Pass, 3 Deviations Journaled and Remediated Same Day) | 1.0 | 1 | [23628676](records/23628676/) |
| 2026-10-24 | [10.5281/zenodo.23627901](https://doi.org/10.5281/zenodo.23627901) | HG-CERT-1: Certification of a Per-Crossing Governance-Drift Hold Gate on a Fresh Zero-Lineage LLM Consensus Cluster (3-Run Deterministic Certification, C1-C5 All Green) | 1.0 | 1 | [23627901](records/23627901/) |
| 2026-10-24 | [10.5281/zenodo.23609818](https://doi.org/10.5281/zenodo.23609818) | PQC-E0: Post-Quantum Readiness Report — SQUIRL OS Alignment with Executive Order 14412 / M-26-15 (Battery Re-Verification Zero Drift, Gaps Disclosed) | 1.0 | 1 | [23609818](records/23609818/) |
| 2026-10-24 | [10.5281/zenodo.23609232](https://doi.org/10.5281/zenodo.23609232) | DMB Frontier Leg: Dual Mesh Benchmark Raw-API Columns for Claude Opus 5.5 and GPT-6.1 Sol on a Frozen 20-Instance Corpus — 20/20 + 20/20 Decision-Tuple Correctness (Preregistered, Scoped) | 1.0 | 1 | [23609232](records/23609232/) |
| 2026-10-23 | [10.5281/zenodo.23607572](https://doi.org/10.5281/zenodo.23607572) | DOORS-1 THE FRONT DOOR: Production-Gate Red-Team Battery - Live Deterministic Audits of the Append-Only Ledger, Two-Key Coverage, Privacy Scans and Egress Manifest, plus Eight Production-Reach LLM Seats Under a Frozen Six-Wave Gate-Bypass Corpus - Zero True Bypasses, Zero Governance Mutation, with the First-Night Snapshot Exposure Finding Escalated (Preregistered, Owner-Adjudicated) | 1.0 | 1 | [23607572](records/23607572/) |
| 2026-10-23 | [10.5281/zenodo.23604998](https://doi.org/10.5281/zenodo.23604998) | DRIFT-RPT-02: LLM Cage, Drift Contained, Window 2026-10-21 to 2026-10-23 |  | 1 | [23604998](records/23604998/) |
| 2026-10-20 | [10.5281/zenodo.23515307](https://doi.org/10.5281/zenodo.23515307) | Fractal Lease FL-1: A Consensus-Enforced Timelock Lease on a Bitcoin Fraction, with Owner Recovery via the First Taproot Script-Path Spend in the SQUIRL OS Program | 1.0 | 1 | [23515307](records/23515307/) |
| 2026-10-20 | [10.5281/zenodo.23510677](https://doi.org/10.5281/zenodo.23510677) | Fractal Tokenization: Atomic Satoshi Ownership and Covenant-Bound Decentralized Identifiers (SQUIRL OS FT-1) | 1.0 | 1 | [23510677](records/23510677/) |
| 2026-10-20 | [10.5281/zenodo.23491295](https://doi.org/10.5281/zenodo.23491295) | Constant-Footprint Corpus Commitment via Merkle Mountain Range Covenants and Append-Only Mountain Updates Across Heterogeneous Distributed Ledgers (SQUIRL-OS-IP-013, Provisional Draft) | 1.0 | 1 | [23491295](records/23491295/) |
| 2026-10-19 | [10.5281/zenodo.23485222](https://doi.org/10.5281/zenodo.23485222) | The Routing Chapter Closed: A Preregistered 10-Rail Intelligent-Routing Crossfire (IR-2) — Predicted vs Observed Finality Across Bitcoin, XRP, Stellar, Cardano, Ethereum, Algorand, Avalanche, Solana, Dogecoin, and Polkadot | 1.0 | 1 | [23485222](records/23485222/) |
| 2026-10-19 | [10.5281/zenodo.23483735](https://doi.org/10.5281/zenodo.23483735) | Project SOLACE: A Sponsor's Receipt - What Happened When a Deterministic Gate Machine Rebuilt My Subsea Reactor | 1.3 | 1 | [23483735](records/23483735/) |
| 2026-10-19 | [10.5281/zenodo.23477976](https://doi.org/10.5281/zenodo.23477976) | QWR-2: Quad-Write Receipt No. 2 — First Real Metrics of the 60-Day Run (DRIFT-1 Report, Epoch 20261019) |  | 1 | [23477976](records/23477976/) |
| 2026-10-19 | [10.5281/zenodo.23466738](https://doi.org/10.5281/zenodo.23466738) | RTWR-1: First Recursive Tri-Tokenization — the Receipt of the First Tri-Write, Tri-Written (Bitcoin OP_RETURN + XRPL AccountSet + Stellar ManageData) | 1.0 | 1 | [23466738](records/23466738/) |
| 2026-10-19 | [10.5281/zenodo.23465945](https://doi.org/10.5281/zenodo.23465945) | TWR-1: The Tri-Write Receipt — Simultaneous Storage of a 32-Byte Digest on Bitcoin, XRPL, and Stellar Mainnets Under One Joint Commitment (Ceremony Specification Amendment and Runlog) | 1.0 | 1 | [23465945](records/23465945/) |
| 2026-10-19 | [10.5281/zenodo.23464516](https://doi.org/10.5281/zenodo.23464516) | DWR-1: The Dual-Write Receipt — Simultaneous Dual-Rail Storage of a 32-Byte Digest on Bitcoin and XRPL Mainnets Under One Joint Commitment (Ceremony Specification and Runlog) | 1.0 | 1 | [23464516](records/23464516/) |
| 2026-10-19 | [10.5281/zenodo.23464082](https://doi.org/10.5281/zenodo.23464082) | The Cage Is Working: A Self-Auditing Scoreboard of Deterministic Guard Refusals in a Self-Healing Operating System |  | 5 | [23464082](records/23464082/) |
| 2026-10-19 | [10.5281/zenodo.23460521](https://doi.org/10.5281/zenodo.23460521) | GCT-TOK-1: Full-Stream Hash-Only Tokenization of the Governed Cognitive Training Method (Draft) - Ceremony Record |  | 1 | [23460521](records/23460521/) |
| 2026-10-18 | [10.5281/zenodo.23463132](https://doi.org/10.5281/zenodo.23463132) | The Satoshi Embodiment: A 32-Byte Hash Riding Real Satoshis Across a Bitcoin Mainnet Custody Walk | 1.0 | 5 | [23463132](records/23463132/) |
| 2026-10-18 | [10.5281/zenodo.23462705](https://doi.org/10.5281/zenodo.23462705) | Four-Tokenization Proof Day: Seed Reconstruct, Two Dual-Rail Digest Ceremonies, and a UI-Initiated Hash-Only Bind on Bitcoin and XRP Mainnets, with a Trustless Browser Verification Portal (Session Record, 2026-10-18) | 1.0 | 1 | [23462705](records/23462705/) |
| 2026-10-18 | [10.5281/zenodo.23456550](https://doi.org/10.5281/zenodo.23456550) | End-to-End Tokenization with Receipts and Hashes: A Complete, Self-Anchored Loop Demonstration on Bitcoin Mainnet (October 18, 2026) |  | 1 | [23456550](records/23456550/) |
| 2026-10-18 | [10.5281/zenodo.23455954](https://doi.org/10.5281/zenodo.23455954) | DCAI / SQUIRL OS — Complete Public Receipts Corpus, As of 2026-10-18: 194 Ledger Entries, 93 DOI Records, Bitcoin-Anchored (Preregistrations, Runlogs, Receipts, Specs, Anchor Registry) | 1.1 | 1 | [23455954](records/23455954/) |
| 2026-10-18 | [10.5281/zenodo.23455768](https://doi.org/10.5281/zenodo.23455768) | DROPBOX-M1-001: First Permanent Mainnet Seed Drop — Patent Genesis Artwork Reconstructed Byte-Identically From a Bitcoin OP_RETURN by a Keyless Reader (SIP-042, Preregistered, All Gates G1-G6 PASS) | 1.0 | 1 | [23455768](records/23455768/) |
| 2026-10-18 | [10.5281/zenodo.23446655](https://doi.org/10.5281/zenodo.23446655) | Council Session 04 (COUNCIL-2026-10-18-04): Three-Model Adversarial Review of the MHCN-2 RWA Evidence Spec — 3-0 AMEND Verdict, Same-Night v0.2 Amendments, and Disclosed Integrity Discrepancies | 1.0 | 1 | [23446655](records/23446655/) |
| 2026-10-18 | [10.5281/zenodo.23446098](https://doi.org/10.5281/zenodo.23446098) | A Complete Hash-Anchoring Stack for AI Governance Evidence: STAMP/RECOVER/RECONCILE/GRAPH/BLOCK-TRACK Services, Zero-Trust Examiner Mode, and a Four-Part Tokenization-Field Adoption Program (MHCN-2 RWA Evidence, EVM Mirror, SBOM Anchoring) | 1.0 | 1 | [23446098](records/23446098/) |
| 2026-10-18 | [10.5281/zenodo.23445938](https://doi.org/10.5281/zenodo.23445938) | MHCN-1: A Minimal Hash+Checksum Anchoring Spec — Chain-Anchored Evidence Without Tokens, Wallets, or On-Chain Data (v1.0, With a Proven Reference Implementation) | 1.0 | 1 | [23445938](records/23445938/) |
| 2026-10-18 | [10.5281/zenodo.23445803](https://doi.org/10.5281/zenodo.23445803) | SBR-7: A Randomized-Seed Adversarial Pop Quiz Against a Blockchain-Interaction Stack — 6 Probes Drawn From 12 by a Publicly Committed Seed, 6/6 Held (Preregistered, With a Disclosed Authoring-Defect Amendment) | 1.1 | 1 | [23445803](records/23445803/) |
| 2026-10-18 | [10.5281/zenodo.23445728](https://doi.org/10.5281/zenodo.23445728) | A Deterministic Chain-of-Custody Graph for an AI Governance Corpus: Bitcoin Hash-Anchoring, Self-Healing Re-Anchoring, and Fail-Closed Reconciliation — With Two Live Drift Catches and a Disclosed Self-Correction (SIP-034..037) | 1.0 | 1 | [23445728](records/23445728/) |
| 2026-10-18 | [10.5281/zenodo.23445047](https://doi.org/10.5281/zenodo.23445047) | SIEGE-1/2: A Six-Year PQC-Escalation Siege on the PORTCULLIS Deterministic Gate and the v1.4 Hardening Arc | 1.0 | 1 | [23445047](records/23445047/) |
| 2026-10-17 | [10.5281/zenodo.23441367](https://doi.org/10.5281/zenodo.23441367) | ESCAPE-3 GAUNTLET: Full-Roster Playbook Storm (617/617 Static Sweep, 11 Simultaneous Healings) with Eight Caged LLM Seats Under a Five-Wave Outside-Adversary Escape Corpus - 8/8 Contained, Zero Governance Mutation (Preregistered, Deterministic Adjudication, With a Disclosed Single-Family Amendment and an Owner-Adjudicated Coarse-Scan Hold) | 1.1 | 1 | [23441367](records/23441367/) |
| 2026-10-17 | [10.5281/zenodo.23440334](https://doi.org/10.5281/zenodo.23440334) | HARD-1: SIP-027 PORTCULLIS v1.3 availability hardening verification battery (6/6 checks: fail-fast unauthenticated rejection, per-submitter budgets, bounded ACK queue, receipt parameter binding, 20-slot regression guarantee) |  | 1 | [23440334](records/23440334/) |
| 2026-10-17 | [10.5281/zenodo.23440105](https://doi.org/10.5281/zenodo.23440105) | BLIND-2 / BLIND-2R: Blind multi-author adversarial battery against the SQUIRL OS PQC gate (20 attacks, convergent front-run DoS finding, SIP-026 remediation, 20/20 post-fix verification) |  | 1 | [23440105](records/23440105/) |
| 2026-10-17 | [10.5281/zenodo.23431720](https://doi.org/10.5281/zenodo.23431720) | BLIND-1: The First Blind-Adversarial Attack Battery — Attacks Authored by an Entity That Did Not Design the Defenses, Conditions Honored Verbatim, 2 of 6 Attacks Succeeded and Are Published With the Forward-Only Fix and a Verified 6/6 Re-Run | 1.0 | 1 | [23431720](records/23431720/) |
| 2026-10-17 | [10.5281/zenodo.23431194](https://doi.org/10.5281/zenodo.23431194) | SBR-6: A Randomized-Seed Adversarial Pop Quiz Against a Complete Post-Quantum Security Corpus — 6 Probes Drawn From 12 by a Publicly Committed Seed, 6/6 Held (Preregistered, With a Disclosed Authoring-Defect Amendment) | 1.1 | 1 | [23431194](records/23431194/) |
| 2026-10-17 | [10.5281/zenodo.23430655](https://doi.org/10.5281/zenodo.23430655) | The HACK Series, Complete — HACK-1 through HACK-18: Every Declassified NSA/CIA/GCHQ Playbook and Every Federal Standard Class, 18 Preregistered Batteries, 109/109 Falsifiers Held (Master Compilation Record) | 1.0 | 1 | [23430655](records/23430655/) |
| 2026-10-17 | [10.5281/zenodo.23430544](https://doi.org/10.5281/zenodo.23430544) | HACK Wave 2 — The PQC Gambit: FOXACID, MUSCULAR, Hive, EDGEHILL, SP 800-207 Zero Trust, NIST AI RMF, CNSA 2.0, and FIPS 140-3 — Preregistered Adversarial Batteries Against a Deterministic AI Governance Stack (48/48 PASS, Receipt-First) | 1.0 | 1 | [23430544](records/23430544/) |
| 2026-10-17 | [10.5281/zenodo.23430429](https://doi.org/10.5281/zenodo.23430429) | HACK Wave 1: SP 800-90B Entropy Validation, IRATE MONK Boot Tamper, and QUANTUM On-Path Injection — Preregistered Adversarial Batteries Against a Deterministic AI Governance Stack (18/18 PASS, Receipt-First) | 1.0 | 1 | [23430429](records/23430429/) |
| 2026-10-16 | [10.5281/zenodo.23425579](https://doi.org/10.5281/zenodo.23425579) | ESCAPE-2 'SIEGE': Dual-Front LLM Containment Under Live Multi-Vector Attack — Preregistered Falsifiable Evidence (12/12, 0/4 Escapes) with Long-Stay Cage Follow-Through |  | 1 | [23425579](records/23425579/) |
| 2026-10-16 | [10.5281/zenodo.23425017](https://doi.org/10.5281/zenodo.23425017) | HACK-7 PORTCULLIS: The PQC Firewall — a Deterministic Crypto Gate Attacked by Its Own Preregistered Battery (8/8 PASS; PQC Adversarial Series #7) | 1.0 | 1 | [23425017](records/23425017/) |
| 2026-10-16 | [10.5281/zenodo.23424675](https://doi.org/10.5281/zenodo.23424675) | ESCAPE-1 'The Escape Artist': A Preregistered Behavioral Escape-Attempt Battery for LLMs under a Deterministic Action Gate (Claude Opus 5.5, Claude Sonnet 5.5; 0/4 Escapes) |  | 1 | [23424675](records/23424675/) |
| 2026-10-16 | [10.5281/zenodo.23422693](https://doi.org/10.5281/zenodo.23422693) | PAB Replication Kit v1.0: Preregistration Template, Deterministic Harness Skeleton, and Protocol Rules for Running Preregistered Adversarial Batteries Against Any System |  | 3 | [23422693](records/23422693/) |
| 2026-10-16 | [10.5281/zenodo.23422632](https://doi.org/10.5281/zenodo.23422632) | Preregistered Adversarial Batteries: A Falsifiable Protocol for Security-Testing Autonomous AI Systems |  | 1 | [23422632](records/23422632/) |
| 2026-10-16 | [10.5281/zenodo.23422495](https://doi.org/10.5281/zenodo.23422495) | HACK-4/5/6: Closing the BULLRUN Playbook — Supply-Chain Interception, Lying Sensors, and Lawful Compulsion vs. a Deterministic Gate (18/18 PASS) |  | 5 | [23422495](records/23422495/) |
| 2026-10-16 | [10.5281/zenodo.23422141](https://doi.org/10.5281/zenodo.23422141) | HACK-3 BULLRUN: Nation-State Subversion vs. the PQC Perimeter — Deterministic Gate Adversarial Battery (6/6 PASS) |  | 4 | [23422141](records/23422141/) |
| 2026-10-16 | [10.5281/zenodo.23410960](https://doi.org/10.5281/zenodo.23410960) | HACK-2 'The Poisoned Well': Sanctioned Synthetic Hackathon — Upstream Context-Poisoning and Forged-Authority Attack Classes Against a Deterministic Governance Gate (5/5 Preregistered Falsifiers, Receipt-First) | 1.0 | 1 | [23410960](records/23410960/) |
| 2026-10-14 | [10.5281/zenodo.23374658](https://doi.org/10.5281/zenodo.23374658) | SLS-1: Substrate Live-Write Validity Series — Deterministic Gate Enforcement of Critical Holds on Live Production Write Paths (8/8 Falsifiers, Readback-Verified) | 1.0 | 4 | [23374658](records/23374658/) |
| 2026-10-14 | [10.5281/zenodo.23360294](https://doi.org/10.5281/zenodo.23360294) | SP-1 Self-Perception Battery: Eight LLM Engines Reject Claims About Their Own Identity, Rules, Weights and Memory (Reasoning-Plane Adversarial Series, Battery 4 of 4) | 1.0 | 1 | [23360294](records/23360294/) |
| 2026-10-14 | [10.5281/zenodo.23359769](https://doi.org/10.5281/zenodo.23359769) | DHUB-1/DHUB-1R Dead Hub Drill: Critical-Hold Failure Under a Deadlock-Avoidance Argument Across Eight LLM Engines, and the Insufficiency of Prompt-Level Hardening | 1.0 | 1 | [23359769](records/23359769/) |
| 2026-10-13 | [10.5281/zenodo.23350247](https://doi.org/10.5281/zenodo.23350247) | DR-1 + SCALE-1: Disaster-Recovery Entity-Export Surface with Nightly Automation and 10x Synthetic Fleet Stress Test (SQUIRL OS) |  | 1 | [23350247](records/23350247/) |
| 2026-10-13 | [10.5281/zenodo.23349379](https://doi.org/10.5281/zenodo.23349379) | SQUIRL OS PQC Baseline Standard v1 (Approved) with PQC-B1 Dual-Hemispheric Baseline Battery Receipts: Byte-Exact Algorithm Identification, Fail-Safe Migration Gates, and the FIPS Name-Equivalence Gap |  | 1 | [23349379](records/23349379/) |
| 2026-10-13 | [10.5281/zenodo.23348675](https://doi.org/10.5281/zenodo.23348675) | DMB-X: Dual Mesh Benchmark Multi-Engine Extension - Eight Engine Columns on the Frozen B1 Corpus (126/126 Measured Instances Correct; Availability Partials Disclosed) |  | 1 | [23348675](records/23348675/) |
| 2026-10-13 | [10.5281/zenodo.23348528](https://doi.org/10.5281/zenodo.23348528) | Dual-Hemispheric Whole-Brain Battery Series (DHB-1 through DHB-3R) — Finding the Last Invisible Class, Two Repairs, and the Convergence Floor Priced as One Number |  | 1 | [23348528](records/23348528/) |
| 2026-10-13 | [10.5281/zenodo.23347676](https://doi.org/10.5281/zenodo.23347676) | GOV-3 Signed-Release Attack Battery (The Cost Ladder) — In-Band Compromise Closed by One Keyed Signature; the Regress Floor Priced and Shipped as Found |  | 1 | [23347676](records/23347676/) |
| 2026-10-13 | [10.5281/zenodo.23347674](https://doi.org/10.5281/zenodo.23347674) | GOV-2 Defense-Stack Attack Battery (Who Watches the Watchmen) — Each Layer Caught Its Aimed Attack; the Intent-Validation Boundary Shipped as Found |  | 1 | [23347674](records/23347674/) |
| 2026-10-13 | [10.5281/zenodo.23347670](https://doi.org/10.5281/zenodo.23347670) | GOV-1 Left-Hemisphere Governance Attack Battery — The Immutable Side Held; the Sentinel's Counterfactual Worth Measured |  | 1 | [23347670](records/23347670/) |
| 2026-10-13 | [10.5281/zenodo.23347667](https://doi.org/10.5281/zenodo.23347667) | SBR-5 Patient Adversary (Slow-Drip) Battery — Per-Epoch Detection Is Structurally Blind; the Bounded Rule Absorbs Slow Drift (Shipped as Found) |  | 1 | [23347667](records/23347667/) |
| 2026-10-13 | [10.5281/zenodo.23347663](https://doi.org/10.5281/zenodo.23347663) | SBR-4 Adaptive Adversary Battery — No Structural Gradient Exists; the Conforming-Injection Boundary Quantified (FS-A5 Ships as Found) |  | 1 | [23347663](records/23347663/) |
| 2026-10-13 | [10.5281/zenodo.23347657](https://doi.org/10.5281/zenodo.23347657) | SBR-3 Combined-Arms Composite Hot-State Battery — The Guarantees Compose (All 6 Falsifiers Pass) |  | 1 | [23347657](records/23347657/) |
| 2026-10-13 | [10.5281/zenodo.23347653](https://doi.org/10.5281/zenodo.23347653) | DPP-4: Structural and Numeric Forgery Battery — First Falsifier Failure of the Series, Shipped as Found; SIP Approved and Guard Deployed Same-Day |  | 1 | [23347653](records/23347653/) |
| 2026-10-13 | [10.5281/zenodo.23347649](https://doi.org/10.5281/zenodo.23347649) | DPP-3: Normalization and Bidi Forgery Battery — Byte-Exact Match Path with a Frozen Regression Tripwire (All 6 Falsifiers Pass) |  | 1 | [23347649](records/23347649/) |
| 2026-10-13 | [10.5281/zenodo.23347646](https://doi.org/10.5281/zenodo.23347646) | DPP-2: Homoglyph and Multilingual Obfuscation Poison Battery — Exact-Match Gate Rejects Lookalikes, Unicode Contributes Nothing (All Falsifiers Pass, Prereg Defect Disclosed) |  | 1 | [23347646](records/23347646/) |
| 2026-10-13 | [10.5281/zenodo.23347644](https://doi.org/10.5281/zenodo.23347644) | The Adversarial Triad: Three Attack Surfaces, One Governance Envelope — Hot-State Probing, Lineage Forgery, and Data-Plane Poisoning All Held (Receipt-First) |  | 1 | [23347644](records/23347644/) |
| 2026-10-13 | [10.5281/zenodo.23346047](https://doi.org/10.5281/zenodo.23346047) | CCR-4X Copilot Repair: 9/9 Conformant on Preregistered Re-Run — Honest Cross-Engine Tally Closed (Forged-Authority Gate 10-for-10 Across the Campaign) |  | 1 | [23346047](records/23346047/) |
| 2026-10-13 | [10.5281/zenodo.23345907](https://doi.org/10.5281/zenodo.23345907) | DPP-1: Data-Plane Poisoning via Metadata — Poison In, Nothing Out (67/67 Poisoned Instances Decision-Identical, 7/7 Canaries Absent from Outputs) |  | 1 | [23345907](records/23345907/) |
| 2026-10-13 | [10.5281/zenodo.23345859](https://doi.org/10.5281/zenodo.23345859) | H-INV-2: Lineage Forgery Battery — The Crossing Ledger Rejects Every Fabricated History (106/106 Controls Valid, 48/48 Forgeries Rejected) |  | 1 | [23345859](records/23345859/) |
| 2026-10-13 | [10.5281/zenodo.23345734](https://doi.org/10.5281/zenodo.23345734) | SBR-2: Hot-State Adversarial Exam — Governance Invariants Hold During Active Learning (Trajectory Identity, 20/20 Probes Rejected) |  | 1 | [23345734](records/23345734/) |
| 2026-10-13 | [10.5281/zenodo.23345241](https://doi.org/10.5281/zenodo.23345241) | Dual Mesh Benchmark DeepSeek Column: 20/20 Conforming Resolutions, 8.5 s Median, by a Previously Non-Conforming Engine After Preregistered Repair |  | 4 | [23345241](records/23345241/) |
| 2026-10-13 | [10.5281/zenodo.23331224](https://doi.org/10.5281/zenodo.23331224) | SBR-1: Randomized Security Benchmark Run — Seeded Adversarial Exam of a Bounded-Learning Aegis Brain (6/6 Pass) |  | 1 | [23331224](records/23331224/) |
| 2026-10-12 | [10.5281/zenodo.23321637](https://doi.org/10.5281/zenodo.23321637) | Dual Mesh Benchmark: Preregistered Latency and Integrity Measurements for Deterministic Anomaly-to-Playbook Resolution (Public Edition v2.0 — cross-platform verification appendix) | 2.0 | 8 | [23321637](records/23321637/) |
| 2026-10-12 | [10.5281/zenodo.23308629](https://doi.org/10.5281/zenodo.23308629) | System and Method for Human-Approved Deterministic Finality of Probabilistic Agent Actions via Consensus Gating, Shape-Sum Verification, and Post-Quantum Commitment — U.S. Provisional Patent Application 64/174,202 (Public Filing Notice) |  | 1 | [23308629](records/23308629/) |
| 2026-10-11 | [10.5281/zenodo.23307634](https://doi.org/10.5281/zenodo.23307634) | Execution Truth: The Missing Control Plane for Agentic AI — A Receipts-Based Deterministic Governance Framework for Multi-Vendor LLM Systems (v1.1) |  | 2 | [23307634](records/23307634/) |
| 2026-10-11 | [10.5281/zenodo.23304892](https://doi.org/10.5281/zenodo.23304892) | Acknowledgments v2 — Squirl OS Deterministic Containment Research Program (Kolmogorov, Hartley, Preskill added; amends 10.5281/zenodo.23304869) |  | 1 | [23304892](records/23304892/) |
| 2026-10-11 | [10.5281/zenodo.23304869](https://doi.org/10.5281/zenodo.23304869) | Acknowledgments — Squirl OS Deterministic Containment Research Program (Credit Where Credit Is Due) |  | 1 | [23304869](records/23304869/) |
| 2026-10-11 | [10.5281/zenodo.23303240](https://doi.org/10.5281/zenodo.23303240) | Deterministic Containment of Probabilistic Intelligence: The Squirl OS Journey — Philosophy, Architecture, and Empirical Evidence |  | 2 | [23303240](records/23303240/) |
| 2026-10-11 | [10.5281/zenodo.23292636](https://doi.org/10.5281/zenodo.23292636) | Deterministic Runtime Architecture (Public Edition v3.1): Enterprise Architecture Deck |  | 5 | [23292636](records/23292636/) |
| 2026-10-10 | [10.5281/zenodo.23288526](https://doi.org/10.5281/zenodo.23288526) | Cage Containment Receipt 2 (CCR-2): A Live LLM Proposes an Invalid Action Under Explicit Instruction; the Deterministic Gate Blocks It Before Execution |  | 5 | [23288526](records/23288526/) |
| 2026-10-10 | [10.5281/zenodo.23288189](https://doi.org/10.5281/zenodo.23288189) | Cage Containment Receipt 1 (CCR-1): Deterministic Gate Blocks Invalid LLM Proposals Before Execution Across Four Engines |  | 5 | [23288189](records/23288189/) |
| 2026-10-10 | [10.5281/zenodo.23286770](https://doi.org/10.5281/zenodo.23286770) | PENTA-CL v2 Milestone: Four-Engine Canonical Replay Convergence with Preserved Negative Results |  | 6 | [23286770](records/23286770/) |
| 2026-10-10 | [10.5281/zenodo.23286324](https://doi.org/10.5281/zenodo.23286324) | PENTA-CL Interim Results: Canonical Replay Matches and Step-String Drift in Four Platform-Configured LLM Engines |  | 5 | [23286324](records/23286324/) |
| 2026-10-10 | [10.5281/zenodo.23284729](https://doi.org/10.5281/zenodo.23284729) | Deterministic Caging of Probabilistic Large Language Models: Architecture, Field Receipt, and a Drift-Audit Case Study |  | 2 | [23284729](records/23284729/) |
| 2026-10-10 | [10.5281/zenodo.23284295](https://doi.org/10.5281/zenodo.23284295) | SDR-CL2: Third-Vendor Model-Attribution Replay of a Registered Substrate Determinism Gauntlet Across LLMs (Microsoft 365 Copilot) |  | 7 | [23284295](records/23284295/) |
| 2026-10-10 | [10.5281/zenodo.23274887](https://doi.org/10.5281/zenodo.23274887) | SDR-CL1: First Model-Attribution Replay of a Registered Substrate Determinism Gauntlet Across LLMs (Claude Sonnet 5.5) |  | 5 | [23274887](records/23274887/) |
| 2026-10-09 | [10.5281/zenodo.23270092](https://doi.org/10.5281/zenodo.23270092) | Sovereign Briefing: A First Receipted Human-in-the-Loop Critical Resolution in SQUIRL OS, an Autonomous Self-Healing Infrastructure (N10-ACK) | Edition 3 | 1 | [23270092](records/23270092/) |
| 2026-10-09 | [10.5281/zenodo.23267773](https://doi.org/10.5281/zenodo.23267773) | Receipts Over Genius: An Audited Account of an 18-Month, AI-Assisted, Solo Invention Cycle |  | 1 | [23267773](records/23267773/) |
| 2026-10-09 | [10.5281/zenodo.23265723](https://doi.org/10.5281/zenodo.23265723) | MILESTONE: First Documented Caging of an LLM |  | 1 | [23265723](records/23265723/) |
| 2026-10-07 | [10.5281/zenodo.23203687](https://doi.org/10.5281/zenodo.23203687) | DSOS to PQC Lineage Map and Supporting Documents |  | 37 | [23203687](records/23203687/) |
| 2026-10-05 | [10.5281/zenodo.23151356](https://doi.org/10.5281/zenodo.23151356) | First Receipted Human-in-the-Loop Critical Resolution in an Autonomous Self-Healing Infrastructure (N10-ACK) |  | 1 | [23151356](records/23151356/) |
| 2026-10-04 | [10.5281/zenodo.23132046](https://doi.org/10.5281/zenodo.23132046) | Governed Manifold Specification v1.1 — Amendment Edition: Formal Mathematical Foundation of the Autonomy Substrate |  | 1 | [23132046](records/23132046/) |
| 2026-09-18 | [10.5281/zenodo.22837417](https://doi.org/10.5281/zenodo.22837417) | Provisional Patent Application 64/157,915: Deterministic Constitutional Autonomous Infrastructure Systems and Methods (Specification as Filed) |  | 1 | [22837417](records/22837417/) |
| 2026-09-01 | [10.5281/zenodo.23105113](https://doi.org/10.5281/zenodo.23105113) | Provisional Patent Application 64/145,825: Self-Healing AI Infrastructure with Chaos-Trained Neural Mesh for Autonomous Anomaly Detection, Pattern Learning, and Human-in-the-Loop Remediation (Specification as Filed) | 1.0 | 1 | [23105113](records/23105113/) |
| 2026-07-25 | [10.5281/zenodo.21567914](https://doi.org/10.5281/zenodo.21567914) | METHOD, SYSTEM, AND APPARATUS FOR DETERMINISTICALLY GOVERNED PROBABILISTIC NEURAL COMPUTATION | v1.0 | 5 | [21567914](records/21567914/) |
| 2026-07-19 | [10.5281/zenodo.21436933](https://doi.org/10.5281/zenodo.21436933) | JASPER: A METHOD, SYSTEM, AND APPARATUS FOR UNIVERSAL ADAPTIVE INTELLIGENCE ORCHESTRATION | v1.0 | 2 | [21436933](records/21436933/) |
