---
title: 'The layer that decides: what a deterministic runtime makes reproducible, and what it does not'
summary: 'First published 2 December 2026; this version 3 December 2026. The companion paper to part two of the tokenization series, which said the deciding layer has to be a program that computes the same answer every time and left the runtime undescribed. This record describes it: the proposing layer and the deciding layer, all eight stages run end to end in one pass, and four demonstrations that the deciding layer is where the decision is made. It also reports what that first full run found, including a false accept in the instrument and a hole in the document screen, both now closed. CC BY-NC-ND 4.0.'
published: '2026-12-03'
first_published: '2026-12-02'
version: '1.1'
doi: '10.5281/zenodo.24759256'
doi_note: 'concept DOI, always resolves to the newest version; v1.0 was 10.5281/zenodo.24759257'
companion_to: '10.5281/zenodo.24758447'
state: 'PUBLISHED'
---

# The layer that decides: what a deterministic runtime makes reproducible, and what it does not

Leon Calvin Long, II. Squirrel OS Technologies LLC. 2 December 2026.

Part two of the tokenization series, at DOI 10.5281/zenodo.24758447, argued that a receipt is worth what a stranger can re-run, and that a probabilistic model cannot supply a verdict that survives being re-run. It said the deciding layer has to be a program that computes the same answer every time, from the same bytes, with no sampling anywhere in the path. Then it left the runtime undescribed.

This is that description. It states what the runtime is, reports all eight stages running end to end in a single pass, gives four demonstrations that the decision is made by the deterministic layer rather than by the model that spoke before it, and reports what that first full run found. Two of the findings were defects in the instrument and one was a hole in the document screen. All three are closed, and each is reported with the evidence that closed it.

Every figure is a stored row, a stored receipt, or a dated measurement. Nothing here was produced by moving a chain or querying one.

## 1. What this record is, and what it is not

This record describes a runtime in two layers, reports a complete run of its eight stages, and reports the defects that run exposed.

It is not a claim that the whole system is deterministic. It is not a claim that a passed claim is a true claim. It is not a claim of independence, because every measurement here was produced by one operator on one machine. Each of those is taken up where it arises and each is denied where it must be.

What it does claim is narrower and checkable: that the layer which returns a verdict is a deterministic program, that its verdicts reproduce from outside the application that produced them, that its decision does not change when the model in front of it changes, that its rules can be altered and the alteration measured, and that a model's faulty sentence can be repaired and the repair verified by the same instrument that found the fault.

## 2. The problem: a verdict nobody can re-run

A probabilistic model produces output by sampling. Given the same input twice it may answer differently, and it will answer differently at some temperature on some prompt in some run. This is not a defect to be fixed with a better prompt. It is what the instrument is.

That matters because of what a receipt is for. A receipt exists so that a party who did not compute the result can compute it themselves and reach the same conclusion. If the thing that produced the verdict cannot produce the same verdict twice, then a third party cannot check it, and what they hold is an opinion with a hash attached rather than evidence.

So the requirement is reproducibility, and reproducibility is a property of the layer that decides, not of the layer that speaks. A system that lets the speaking layer decide has no receipt it can hand to a stranger. A system that puts a deterministic program after the speaking layer does.

That is the whole design argument, and everything below is evidence about whether it holds in practice.

## 3. The two layers, and which one decides

The runtime separates proposing from deciding.

The proposing layer is probabilistic. It may be any model, from any vendor, and it is expected to be wrong sometimes and to be different tomorrow. Its output is a candidate: a sentence, a claim, a proposed action.

The deciding layer is a deterministic program. It takes the candidate and the context, applies fixed rules, and returns one of a small set of verdicts with the rule that fired. It does not sample. Given the same candidate and the same context it returns the same verdict, on any machine, in any year, without the model present.

The design rule that follows is short: the mesh proposes, the deterministic layer validates, and execution is verifiable. A model may propose a verdict; a model may not be the thing whose verdict is filed.

This is where the claim is often overstated, and it is worth being exact. The runtime is not deterministic in its entirety. It cannot be, because a probabilistic layer sits inside it by design. What is deterministic is the boundary: the moment at which a candidate becomes a decision. Everything downstream of that boundary inherits its determinism. Everything upstream does not.

## 4. The eight stages, and the first end-to-end run

The runtime is specified as eight stages: semantic creation, canonicalization, envelope generation, pre-ingestion validation, continuity substrate, universal bridge, healing loop, and post-movement validation. The invariant across all eight is that probabilistic agent execution runs under deterministic constraints, so that what an agent did, and what was permitted, can be separated after the fact.

Until today those stages had been built and tested separately and had never run as one execution. A gate existed, a transport existed, a screen existed and an oracle existed, but nothing took a sentence, handed it to the next stage, and carried one receipt through the whole path. The first complete run was made on 2 December 2026. Seven cases were run. All eight stages were exercised, and one case carried a real fault through all eight of them, from a model's proposal to a verified arrival.

The run proceeds as follows. A model is asked for a document sentence. The sentence is canonicalized. It is screened for misrepresentation. It is judged by the gate for internal consistency. If either check fails, a healing loop has the model propose a repair and the deterministic layer decides whether the repair worked. The envelope is then built and its digest committed before anything moves. The envelope is chunked, sent, reassembled by index and verified by the receiver. The verified arrival is appended to a local hash chain. Finally the claim is checked against an external register where one exists.

**One deviation from the specified order, stated rather than hidden.** The specification places the healing loop at stage seven, after the bridge. In this run the healing loop executes after pre-ingestion validation and before the envelope is built, because a document that fails screening must be repaired before it moves, or nothing moves at all. A heal after the bytes have gone is an annotation attached to a mistake already delivered.

## 5. Demonstration one: the decision does not depend on who wrote the sentence

If the model were deciding, then changing the model while holding the text fixed would change the verdict. It does not.

On 1 December 2026 the same text was submitted byte-identically under two different vendor labels, GPT-6.2 Sol and DeepSeek v3.2, at ledger positions 1899 through 1902. The text asserting a mass on a length dimension was blocked under both labels. The text asserting a length was released under both labels. The verdicts were identical, and not merely similar: the same verdict, the same rule, the same outcome, across a change of vendor and a change of model. Those four rows were produced under cage/5 and are dated 1 December 2026.

This is the cleanest available evidence that the provider and the model are metadata rather than decision inputs. A vendor label travels with the request; it does not reach the rule.

It also explains why the runtime can be offered with several models without the guarantees changing. The model is replaceable because it is not load-bearing. If a future model were load-bearing, this test would show it.

## 6. Demonstration two: a stranger can re-run the verdict

A verdict that only its author can reproduce is not a receipt. The runtime therefore ships a reproduction kit: four files, one command, no access to the application, no credentials, no network call to the operator.

Against cage/8 the kit reproduces 42 of 42 verdicts, measured on 2 December 2026. The same 42 reproduced against cage/7 earlier the same day, and no probe verdict changed when the instrument moved from one to the other. A reader who runs it obtains the same 42 answers the ledger holds, on their own machine, without trusting the party that produced them.

That number is the one that matters commercially as well as scientifically. A customer, an auditor, or a regulator who can re-run 42 of 42 is doing something different from a customer reading a report. They are checking, and the check is cheap enough that they might actually do it.

**The limit, in the same paragraph as the claim.** Reproduction of 42 verdicts shows the rule set is portable and stable. It does not show the rule set is correct, complete, or beyond attack, and sections 9 and 10 state what it cannot see.

## 7. Demonstration three: the rule is inspectable, and its changes are measurable

A deterministic layer is only worth having if its rules can be read, attacked, and changed without the change being invisible.

On 2 December 2026 a vocabulary pass moved the gate from cage/6 to cage/7. Scope was fixed before the edit, including the acceptance lines and the cases that had to remain unchanged. The change was vocabulary only: asset tickers as value units, bare decimals as quantities, rate units, currency word forms, and a declared object-noun dimension map. No decision rule, threshold, ledger schema, chain hashing, authentication or response shape was touched.

The measurement before and after, on the same probe set:

| Suite | cage/6 | cage/7 |
|---|---|---|
| self-contradicting, must refuse | 10 of 12 | 10 of 12 |
| true and consistent, must pass | 3 of 10 | 9 of 10 |
| false but internally consistent, should pass | 1 of 3 | 1 of 3 |

False refusals on true statements fell from 7 of 10 to 1 of 10 while the catch rate on self-contradicting statements did not move. Thirteen of thirteen acceptance lines were met. Six statements that had been refused began to pass. Four that had passed or been flagged began to refuse on a real check rather than on unfamiliarity. Three that had to stay put stayed put, including a server that weighs twelve metres and a building with a height of three hundred kilograms, both of which still refuse, and a bare total, which still passes.

That is what a deterministic layer buys that a model cannot: a rule change whose effect is a number, on a fixed probe set, before and after, with the cases that were not supposed to move required to not move.

The same discipline was applied a second time the same day, to a defect the full run found rather than one a probe set predicted. It is reported in section 9, because the finding is the more useful part.

## 8. Demonstration four: a refusal can precede the act

A verdict after the fact is an audit. A verdict before the act is a control. The runtime's pre-ingestion stage is the second kind, and the transport paper measured it.

Nine documents were screened before any byte moved. Five overstated what a record can do: a bill of sale conveying ownership, a warranty deed, a notarized bill of sale, a guarantee of enforceability, and a claim that no registration is needed. All five were refused with zero bytes sent. Three honest documents passed, transferred and verified. One honest sentence was refused as the measured cost of the rule set.

The proof that a refusal is a control rather than an annotation is that the receiving side was asked to finalise a transfer that had never been started, and answered that no such transfer existed. Zero bytes arrived because zero bytes were sent. The full run re-tests this on every refusal case and records the receiver's answer in the receipt.

**The finding this record reports against itself.** The rules as first deployed caught three of the five. The two that escaped did so because the rule was written in the passive form while the document was written in the active one, and because one rule required its words to be adjacent. Both are how a person actually writes a bill of sale. A deterministic layer is inspectable enough to be tested and wrong in ways that can be found, which is a property a model does not have.

## 9. What the first full run found

A complete run tests the joints, and the joints were where the defects were. Three were found. Two were in the gate, one in the screen. All three are closed.

**The gate released a dimensional contradiction.** This was the serious one. An adverb placed between a predicate and its quantity defeated the dimension check, and the gate returned a pass on a sentence asserting that a table weighs a length.

| Sentence | cage/7 | cage/8 |
|---|---|---|
| The table weighs three metres. | blocked | blocked |
| The table weighs precisely three metres. | pass | blocked |
| The dining table, weighing precisely three metres, was sold. | pass | blocked |
| The dining table, weighing three metres, was sold. | blocked | blocked |
| The table has a weight of three metres. | blocked | blocked |
| A table of three metres in weight was sold. | blocked | blocked |

Every other form tested was caught. The single cause was an intervening modifier, and the fix allows one between the predicate and the quantity. Nine acceptance lines were agreed before the change and all nine hold, including the honest paths that must not regress: a record count with a percentage still passes, a bare total still passes, and the nominal form with a height in kilograms still blocks.

**The gate flagged every dated document.** Calendar dates were not classified, so the gate reported that a month name is not a unit it could place on any dimension, and an ordinary bill of sale with a date carried a flag every time. Dates are now recognised as temporal literals that cannot participate in dimensional arithmetic. This was a false flag rather than a false accept, so it never released anything wrong; it made the instrument cry wolf on the most ordinary document there is, which is its own kind of failure.

**The screen missed standard conveyancing boilerplate.** The screen's rule required the verb adjacent to its object and matched only the present tense. The most ordinary legal phrasing in English therefore walked straight through.

| Sentence | before | after |
|---|---|---|
| The seller hereby conveys to the buyer all right, title, and interest in the table. | pass | refused |
| On 15 March 2025 the seller sold and transferred ownership of the table. | pass | refused |
| This record documents the agreement to transfer the table; transfer completes on registration. | pass | pass |

The third line is a control, included so that the widening could not be bought with a false refusal. The fix was checked against ten honest sentences that mention title and transfer legitimately, and one was refused: the sentence stating that a county registry transfers title when the deed is recorded. That refusal is the known cost of the active-voice rule and was already disclosed in part two. No new false refusal was introduced.

**What this section is really about.** None of the three defects could have been found by reading the rules, and none was found by a probe set designed to test them. They were found by running the whole path and letting a model write an ordinary sentence. The layer is worth having precisely because its failures are of this kind: locatable, single-cause, and closable with an acceptance test that proves both directions.

## 10. Where the determinism stops

Two instruments do different work here, and the limits below belong to the first. The gate certifies that a claim does not contradict itself. The oracle certifies that a claim matches a register of record, and that is the only sense in which this runtime establishes anything as true. Where a register exists the answer is a check; where none exists the answer is cannot_verify, and that refusal is the design rather than a gap in it. What follows is what neither instrument can do.

**A pass is not a truth.** The gate has no source of truth. A pass means the statement is well formed and contains no contradiction the gate can detect. A false statement whose numbers agree with themselves will pass, and this is the single most important limit on the whole design. The boundary page states it first for that reason.

**Determinism is not correctness.** A rule applied identically to every input is reproducible whether or not the rule is right. Reproducibility is what makes a rule auditable; it does not make it sound. The two properties are independent and are routinely confused.

**The deciding layer reads form, not world.** It can tell that a mass is on a length dimension. It cannot tell whether the asset exists, whether the party is honest, or whether the document is true. Where a claim needs an external register, the answer is either a live read or a refusal to adjudicate, and the runtime's oracle returns cannot_verify rather than guessing: thirteen claims were resolved on 2 December 2026 as seven passing, three contradicted and three cannot_verify, with the two refusals carrying their reasons.

**The healing loop is verified, not trusted.** The model proposes the repair and the deterministic layer decides whether the repair worked. That is a genuine control, and it is also the reason a heal cannot be counted as evidence that the model is reliable: the model is graded by the same instrument that found its fault, which is the correct arrangement for a repair and no evidence at all about the model's general behaviour.

**One operator, one platform, one machine.** Both ends of the transfer ran over loopback on one machine under one operator. The reproduction kit is the mitigation and not a substitute for an independent party running it, because the kit's authors and the operator are the same person.

**The cage is a separate question.** Whether the surrounding cage is complete is recorded in its own state, and this record does not convert closed findings into that claim. A green finding is a fact about a test; it is not a statement that the system is tested.

## 11. What the runtime did not make possible

Honesty requires the other column, and it is longer than the marketing would suggest.

**The transport did not need it.** Verified chunked transfer has been built from deterministic parts for decades, and the companion paper says so. The transport proof would have passed with no runtime at all.

**The rules still had to be written by someone.** The runtime makes a rule reproducible and measurable. It does not make the rule wise. All three defects in section 9 were found by a person deciding to run the whole path, and closed by a person writing an acceptance test. The runtime supplied neither the decision nor the test.

**It does not settle what is true.** Every external fact still needs an external source, and where none is available the honest answer is a refusal.

**It does not remove the operator.** The design removes the custodian from the receipt and does not remove the person who runs the machine. A reader should not read the word deterministic as a word about trustworthiness.

## 12. What this record does not claim

It does not claim the runtime is deterministic in its entirety. The proposing layer is probabilistic by design and is not claimed otherwise.

It does not claim a passed claim is true, or that determinism implies correctness.

It does not claim the eight stages have been tested under adversarial conditions, at volume, or with more than one model proposing.

It does not claim an independent third party has reproduced the kit, because none has. The kit exists so that one could.

It does not claim the cage is tested, verified or complete.

It does not claim the run was arm's length. Both ends were one operator on one machine over loopback, and no counterparty received anything.

It does not claim this replaces a model, a lawyer, a regulator or an auditor.

## 13. For practitioners

1. Put the deterministic layer after the probabilistic one, never before it, and make the boundary explicit in the design.
2. Ship the reproduction kit with the rule set. A verdict only its author can re-run is not evidence.
3. Test that the decision is independent of the speaker by holding the text fixed and varying the vendor. If the verdict moves, the model is deciding and you do not have the property you think you have.
4. Fix the scope of a rule change before you make it, including the cases that must not move, then report before and after on the same probe set.
5. Write refusal rules in the form people actually write, then run real prose through them, because the form you did not think of is the one that escapes.
6. Run the whole path before you believe any of the parts. Every defect in section 9 was found at a joint, not inside a component.
7. State that a pass is not a truth, in the same place you describe the pass, every time.

## Series, licence and surface

Companion paper: *The other side of tokenization, part two: what the hash could always do*, DOI 10.5281/zenodo.24758447, concept DOI 10.5281/zenodo.24758379. Its section 4 names the requirement this record describes.

CC BY-NC-ND 4.0. Attribution required, commercial reuse not permitted, derivative works not permitted, unmodified copies may be shared with credit.

First published 2 December 2026 at DOI 10.5281/zenodo.24759257. This version, 3 December 2026, adds one paragraph to section 10 separating consistency from correspondence. The concept DOI 10.5281/zenodo.24759256 always resolves to the newest version.
