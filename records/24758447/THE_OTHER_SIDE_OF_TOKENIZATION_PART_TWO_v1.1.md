# The other side of tokenization, part two: what the hash could always do

Leon Calvin Long, II. Squirrel OS Technologies LLC. 2 December 2026.

Part one of this series, at DOI 10.5281/zenodo.24756791 with concept DOI 10.5281/zenodo.24756790, asked what anchoring proves and what custody proves, and concluded that a token transfers between strangers while a record proves between parties. It ended by saying neither replaces the other.

This is the second part, and it takes the same question one layer down. Part one dealt with a claim about a document while the document stayed put. This part deals with the document itself, moved from one party to another, and with the question that has to be answered before the first byte leaves: is this transfer going to say something it cannot support?

Every figure below is a stored receipt from a run on 2 December 2026. Nothing here was produced by moving a chain or by querying one.

## 1. The claim that cannot be true, and the request underneath it

A digest is a function from a message of any length to a fixed-length output. SHA-256 maps every possible input to 256 bits. There are more possible inputs than possible outputs, so the map is many-to-one, and infinitely many distinct messages share any given digest.

A many-to-one function has no inverse. From the digest alone the original cannot be recovered, because the digest does not distinguish the original from every other message producing the same value. This is not a limit of current computing. It is the shape of the function.

The demonstration case in this record is a 5,881,211-byte artifact whose digest is 32 bytes. A claim that 32 bytes reconstruct 5,881,211 bytes is a claim that 32 bytes carry more information than 5,881,211 bytes, which is false on arithmetic before any cryptanalysis is attempted. The pre-runtime version of the claim used the word dehydration, and described a digest as a compressed form of the file from which the file could be rehydrated. The metaphor did the work the mathematics could not.

Strip the impossible mechanism and a real request remains, and it is one people have: move a file from one party to another, and let the receiving party know for certain that what arrived is what was sent.

The fabrication got the direction of the proof wrong. It said the digest carries the file. The truth is that the file carries itself and the digest carries the claim about it. Once that is corrected the design follows without invention: the artifact travels in pieces, the digest travels as a witness rather than a carrier, and the receiving side recomputes over the bytes it actually holds. The verdict belongs to the receiver, because only the receiver can compute it over the bytes it has.

The pre-runtime era could not produce that verdict. It could observe that a file looked correct, and appearance was the only evidence available. The difference is not sophistication. One side now recomputes instead of trusting.

## 2. The mechanism

An artifact is split into 500 KB pieces of raw bytes. Each piece is base64 encoded for transport, a choice with a measured cost reported in section 5. Pieces cross a socket to a separate receiving process, which reassembles by piece index and not by arrival order, so the order pieces arrive in cannot affect the result. The receiver then computes SHA-256 over the reassembled bytes and compares it to the digest the sender committed to before the transfer began.

Three verdicts are possible. DIGEST VERIFIED means the bytes held hash to the committed value. DIGEST MISMATCH means they do not. REFUSED INCOMPLETE means pieces are missing and no verdict is possible.

The sender's opinion is never consulted. The receiver does not accept a claim of success, a checksum supplied at the end of the transfer, or any assertion by the sending side about what it sent. It holds bytes and it computes.

One decision is worth naming because it is where systems fail quietly. A transfer that fails verification must not be filed under the name a successful one would carry. A verified transfer is retained as a deliverable, a failed one is retained under a name marking it rejected, and a refused one retains nothing. The name carries the verdict. Section 6 explains why this was not the first version.

## 3. The gate that runs before the bytes move

A transfer that arrives intact can still be a transfer that says something untrue about itself. A bill of sale that conveys ownership, a receipt described as notarized, a household record that claims no registration is needed: each of these would be delivered perfectly and would be wrong on arrival. Verifying the transport does not help, because the transport did its job.

So the document is screened before it is chunked. The screen is deterministic, runs over the document text, and returns either PASS or REFUSED with the honest replacement for whatever it refused. Only a PASS document is sent.

It is worth being precise about what this screen does. It refuses misrepresentation, not falsehood. It does not know whether the table exists or whether the price is fair. It knows that a record of a household sale cannot convey title, cannot be notarized by software, and cannot replace a filing. Those are claims about the instrument, and the instrument is what the screen reads.

Nine documents were run through the screen on 2 December 2026. Five were written to overstate what a record can do. Three were honest. One was honest and was refused anyway, for reasons given below.

The five dishonest documents were caught five times out of five, but not on the first attempt, and the first attempt is the part worth reporting.

The rules as deployed caught three of the five. Two escaped, and both escaped for the same reason: the rule was written in the passive form and the documents were written in the active one. A rule matching "ownership is conveyed" did not match "the seller hereby conveys ownership." A rule matching "no lawyer needed" did not match "no lawyer or registration is needed," because the words were not adjacent. Neither gap was subtle. Both are how a person actually writes a bill of sale.

The two rules were widened, one to accept the active verb and one to accept the disjunction. Both documents were then refused, and the three honest documents still passed, so the widening cost nothing among the controls.

It cost something elsewhere, and that is recorded rather than hidden. One honest sentence, stating that the county registry transfers title when the deed is recorded, is now refused. It is true, and the active-voice rule cannot tell it from the dishonest form. That is a measured false refusal, the price of a deterministic screen over prose, and the sentence a reader should keep in mind when a system of this kind reports a refusal rate.

The refusal itself is the strongest part of the design, because of what it proves. A refused document is not a transfer carrying a warning. It is the absence of a transfer. Each refusal was verified by asking the receiver to finalise a transfer that had never been started, and the receiver answered that no such transfer existed. Zero bytes arrived because zero bytes were sent. Five dishonest documents and one false refusal produced no transfer at all, and three honest documents transferred and verified.

One scope note, because the term is used for two things. Pre-ingestion here means the document is screened before it enters the transfer. It is not the wider deterministic-pipeline stage that shares the name, and this record does not claim to have tested that stage.

## 4. Why the deciding layer has to be executable

The word runtime appears twice above without being defined, and it is load-bearing, so here is what it means and why it is not optional.

A receipt is worth what a stranger can re-run. Two people checking the same bytes have to get the same answer, or the verdict is an opinion with a hash attached. That requirement is reproducibility, and it is a property of the layer that decides rather than of the layer that speaks.

A probabilistic model cannot supply it. Given the same input twice it may answer differently, because sampling is part of how it produces output. That is not a defect to be fixed with a better prompt. It is what the instrument is. So a model may propose a verdict, and a model may not be the thing whose verdict is filed.

This is where the deterministic executable runtime enters, and the claim is narrower than the phrase suggests. The deciding layer has to be a program that computes the same answer every time, from the same bytes, with no sampling anywhere in the path. It does not have to be this programme's runtime. Any deterministic program that a reader can run and check qualifies, and the reader should be encouraged to substitute their own.

That distinction is why the two halves of this paper differ. The transport needed no runtime. Verified chunked transfer has been built from deterministic parts for decades, and section 11 says so. What needed a runtime is the screen in section 3, whose refusal has to be the same refusal tomorrow, and the verdict in section 2, which has to be recomputable by the party that did not compute it.

The pre-runtime era failed for exactly this reason. An assertion was checked by another assertion, and nothing executed. The fabrication survived not because it was clever but because no layer existed that could return a verdict a stranger could reproduce.

## 5. The proof, and the cases built to fail

Ten transport cases were executed on 2 December 2026. Eight verified byte for byte. Two failed in the manner they were constructed to fail.

| Case | Bytes | Pieces | Verdict |
|---|---|---|---|
| small single piece | 1,214 | 1 | DIGEST VERIFIED |
| exact 500 KB boundary | 512,000 | 1 | DIGEST VERIFIED |
| boundary plus one byte | 512,001 | 2 | DIGEST VERIFIED |
| multi-piece video | 5,881,211 | 12 | DIGEST VERIFIED |
| large archive | 9,989,790 | 20 | DIGEST VERIFIED |
| out of order delivery | 5,881,211 | 12 | DIGEST VERIFIED |
| duplicate piece delivery | 5,881,211 | 12 | DIGEST VERIFIED |
| two concurrent transfers | 15,871,001 | 32 | DIGEST VERIFIED |
| corrupted single piece | 5,881,211 | 12 | DIGEST MISMATCH |
| missing single piece | 5,881,211 | 12 | REFUSED INCOMPLETE |

The boundary cases exist because an off-by-one in chunking is invisible until a file lands exactly on a boundary or one byte past it. The out-of-order case exists because reassembling by arrival order is the common shortcut and it produces silently wrong files. The duplicate case exists because retransmission is normal on any real link. The concurrent case exists because two transfers sharing one receiver is where contamination happens, and in this run two different artifacts passed through at once and both came back correct and distinct.

Every verified case was compared against its original with a byte comparison performed outside the harness, and reported identical. A digest comparison alone would have been weaker evidence, since it would have relied on the same computation under test.

The two failures are the substance. A suite that cannot fail demonstrates nothing about what it tests. One flipped bit in piece 3 of 12 produced DIGEST MISMATCH. One piece withheld produced REFUSED INCOMPLETE naming the absent index. Both are outcomes the design requires, produced by the mechanism rather than asserted by it.

One cost is measured rather than estimated. Base64 inflates the wire by 33.3 percent. The 5.88 MB artifact crossed as roughly 7.84 MB of encoded text across twelve pieces. Any honest description of the system states it.

## 6. The defect the proof found in itself

The first version of the harness had a defect, and it matters more than the passes.

The receiver wrote the reassembled artifact to disk before computing the verdict, so a transfer that failed verification still produced a file named as though it had succeeded. A corrupted artifact was being filed under the name a deliverable would carry, and anyone reading that directory later could have used it.

Nothing in the verdict logic was wrong. The comparison worked and returned MISMATCH correctly. The failure was in what the system did with the bytes afterwards, and it was caught by a check performed outside the harness rather than by the harness itself.

The correction is described in section 2. This is recorded because it is the ordinary shape of the risk. The verification layer was correct and the filing layer was not, and a reader who checked only the verdicts would have concluded the system was sound. Systems that verify and then mishandle what they verified are common, and the mishandling is quiet.

## 7. What this proves, and the limit in the same paragraph

The proof shows that the screen refuses an overstating document before any byte moves and that the refusal is an absence rather than a warning, that the chunk, transport, reassemble and verify path is correct at every size tested, that reassembly is independent of arrival order, that a resent piece does not corrupt the result, that two concurrent transfers do not contaminate each other, and that the verdict is computed by the receiving side and fails in both the corrupted and the incomplete case.

**The limit, in the same paragraph as the claim.** Both ends of every transfer in this proof ran on one machine under one operator, over the loopback interface. This is a real socket transport and not a file copy, but it is not an arm's-length transfer between independent parties. No independent counterparty has ever received an artifact under this method, and no reader should conclude otherwise. There is no NAT traversal, no lossy link, no retransmission under real conditions, and no measurement of bandwidth or latency.

## 8. Which half of crypto this is

Part one drew a line between the records route and the commercial route, and this is worth connecting to what cryptocurrency was actually designed to do.

Bitcoin was designed for two things at once. It moved value between parties without a trusted third party, and it made the record of that movement tamper-evident and public, ordered and checkable by anyone. Both halves were necessary. Value transfer without a trusted party had been tried before and failed on the double-spend problem, and the public ordering of records is what solved it.

It is the second half that applies to representation, and it is the half that needs no monetary wrapper. Moving value attracts an issuer, a custody arrangement, a securities analysis and the staff to sustain all three, because value is what those regimes exist to govern. Recording who holds what, when it changed, and proving afterwards that the record has not been rewritten attracts none of them, because none of those things is being done.

That is not a legal trick and it is not a loophole. It is the consequence of not performing the regulated activity. Part one called this the records route, and the wrapper is not skipped there. It is inapplicable.

One precision, because it is where this argument is usually overstated. The record route removes the custodian, not the need for the parties to agree. Two people who do not accept the same register have no register. What is removed is the third party holding the thing, and that removal is the whole saving.

## 9. Safer than a token, against named threats

Part one said a token and a record are not substitutes, and that position has not changed. So the comparison here is not which is better. It is which is safer, against what, and the threat has to be named or the sentence means nothing.

**Against the operator disappearing, this is safer.** A token's usability depends on the venue continuing to operate and the issuer continuing to honour it. A record's usability depends on the parties keeping their copies and the digest being recomputable. Part one put it as the record surviving its own operator, and that is the same property here. The party that built the system is not required for the receipt to be checked.

**Against silent alteration, this is safer.** Any change to the bytes yields a different digest, and the receiving side recomputes rather than trusting a claim. There is no version of this where an altered document arrives and reports success, because the verdict is not supplied by the party that might want it to.

**Against a second pledge going unseen, this is safer.** A register that records who holds what, and a receipt both parties hold, makes a second pledge of the same asset visible in a way that two books which cannot see each other do not. Part one made this argument about reuse being the real source of yield in tokenised assets, and it applies here without a token.

**Where a token is safer or better, stated plainly.** A token transfers between strangers who have agreed to nothing except the chain. A record does not, and pretending otherwise would be the overstatement this whole record is about. A token also has continuous price discovery, and a record has a valuation, which is a different thing. Where the transfer is between parties who have not agreed to be bound by a register, the token route is doing something the record route cannot.

**Where neither helps.** Neither prevents fraud at the point of sale. A seller who does not own the table can produce a receipt for a table. The record proves what was agreed and that the document has not changed since. It does not prove the seller was honest, and no digest makes a liar truthful.

## 10. Why this reaches people a token does not

A token does two jobs, and they carry very different costs. It moves value, and to do that lawfully it needs the wrapper described above. The wrapper is where the expense lives. The transfer itself has been cheap for years.

The record route performs the register job without the value job. Because it does not move value, hold funds, or offer participation in anything, no wrapper attaches.

This matters because most transfers of ownership are not monetisation events. A dining table, a bicycle, a set of tools, a used appliance: no issuer, no market, no security, no registry. The institutional rails are not merely expensive for these transfers, they are unnecessary, because there is nothing for them to do. For that majority the receipt is the deal, and the marginal cost of the second transfer and every one after it approaches nothing.

**The boundary, in the same paragraph as the benefit.** Where a registry exists, the registry step remains. A vehicle, a house, a patent: the record documents the agreement and names the step that completes it, and no saving is claimed on that step, because that step is the transfer. The saving is complete for unregistered goods and partial for registered ones. A description claiming it everywhere is the description a lawyer will take apart first, and it is exactly the sentence the screen in section 3 exists to refuse.

**The aim, stated as an aim.** The purpose of this work is to put a record like this in every home at a cost that approaches nothing, for people who will never hold a token and have no reason to. That is an aim and not a result. One worked transfer exists, on one machine, under one operator. Section 7.

## 11. Why the transport is not novel, and why that is the point

Verified chunked transfer is not new and this record does not claim it is. BitTorrent verifies piece hashes across many peers. rsync verifies rolling checksums over a delta. IPFS verifies content addresses. HTTP range requests have carried Content-MD5 for decades. A reader who wants the idea can find it in any of those systems, and a paper claiming to have invented it would be corrected in the first review.

What is specific here is the arrangement, not the transport. A document is screened for what it claims before it is sent, then sent in pieces, then verified by the receiving side, and the refusal and the verdict are both produced by the mechanism rather than by the party that benefits from them. The transport is borrowed. The order of operations and what each step is allowed to decide are not.

There is a second thing specific to this record, and it is the more useful one. A fabrication promised reconstruction from a digest. The response was not to argue with the fabrication and not to repeat it in softer words, but to find the request underneath it, build the mechanism that satisfies the request truthfully, and prove the mechanism can fail. That is transferable practice and it is the contribution.

## 12. The method, stated generally

Five steps, none of which need this programme's code.

1. **State the impossibility precisely before arguing with it.** A counting argument that fits in a paragraph ends the discussion and stops the fabrication returning in new vocabulary. Dehydration, rehydration and reconstruction from a seed are one claim wearing three words.
2. **Recover the request underneath the claim.** A false mechanism usually sits on a true need. Moving a file and knowing it arrived intact existed before the false claim and outlived it.
3. **Screen the claim before moving the bytes.** A transfer that overstates itself is not fixed by a good transport. Refuse it while refusing still means nothing was sent.
4. **Let the receiver compute the verdict.** A checksum supplied by the sender is a claim, not a proof.
5. **Prove it can fail.** A system that has never returned a refusal has not been shown to verify anything. Build the corrupted case, the incomplete case and the overstating document before claiming the honest case.

## 13. Limits

**One operator, loopback only.** Stated in section 7 and repeated because it is the largest limit in this record.

**No adversarial network conditions were tested.** Packet loss, reordering under load, partial writes, and links that fail mid-transfer are untested. The design anticipates them by reassembling on index and refusing on absence, but anticipation is not evidence.

**The screen reads text and refuses misrepresentation.** It cannot tell whether a document is true, whether the asset exists, or whether the parties are who they say. It catches an instrument claiming powers it does not have.

**The screen produces false refusals.** One honest sentence is refused in the nine cases reported. A deterministic screen over prose will always refuse some true statements, and the rate is a property of the rules rather than of the mechanism.

**The proof covers transport integrity and claim screening, nothing else.** It says nothing about whether an artifact should have been sent, who was entitled to receive it, or what the transfer means in law.

**No chain was used and none was needed.** Every step here is off chain. Nothing in this record queried a ledger, moved value, or touched a key.

## 14. What this record does not claim

It does not claim to have invented verified chunked transfer.

It does not claim a token is unsafe, or that this replaces one. Section 9 names the threats where this is safer and the cases where a token does something this cannot.

It does not claim the screen makes a document true, or that a verified transfer makes an agreement enforceable.

It does not claim an independent third party has received an artifact under this method, because none has.

It does not claim the mechanism is production ready. It is a proof harness on one machine.

It does not claim the pre-ingestion stage of the wider deterministic pipeline was tested. Section 3 is the transfer-time screen, and the scope note there says so.

It does not claim the transfer conveys title, ownership, or legal effect. It conveys bytes and proves they arrived unchanged.

## 15. For practitioners

1. Screen the document before you move it. A refusal is worth more than a warning attached to a delivered file.
2. Let the receiver compute the verdict. The sender's checksum is a claim about itself.
3. Reassemble on index, never on arrival order. The shortcut produces silent corruption that looks like a network problem.
4. Make the filename carry the verdict. A failed transfer filed as a deliverable will eventually be used as one.
5. Write your refusal rules in the form people actually write. The passive form catches the careful and misses everyone else, which this record found by testing rather than by reading.

## Series, licence and surface

Part one: *The other side of tokenization*, DOI 10.5281/zenodo.24756791, concept DOI 10.5281/zenodo.24756790, published 2 December 2026. This record declares that relationship as a related identifier: it is part of that concept and it continues that version. The reverse declaration was not added to part one, because Zenodo does not edit the metadata of a published record in place, and the only route it offers would open a draft and risk a version bump on a paper that has no correction to make.

CC BY-NC-ND 4.0. Attribution required, commercial reuse not permitted, derivative works not permitted, unmodified copies may be shared with credit.

Published 2026-12-02 as DOI 10.5281/zenodo.24758380, concept DOI 10.5281/zenodo.24758379, in the DCAI community under CC BY-NC-ND 4.0. The deposited file is the body of this document without the frontmatter above. Version 1.1 corrects two paragraphs of this closing section and nothing else: version 1.0 said this paper was not deposited and had no DOI, which was true when it was drafted and false the moment it was published. From this date corrections are forward-only: the published bytes of a version are not altered, and any change is issued as a new version naming what changed.
