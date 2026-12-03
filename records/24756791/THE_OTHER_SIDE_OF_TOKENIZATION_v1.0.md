# The other side of tokenization: what anchoring proves, what custody proves, and what neither can

Leon Calvin Long, II. Squirrel OS Technologies LLC. 2 December 2026.

Every figure in this record is a stored receipt from a completed transfer, a published identifier, or a named standard. Nothing is stated from intent, and nothing here was produced by querying or moving a chain for this paper. Where a claim has a limit, the limit is in the same paragraph as the claim.

## 1. Two questions, one of them answered

Cryptocurrency answered a question about speed. Value moves between parties in seconds, without a correspondent bank, without a clearing house, without a settlement window measured in days. That is a real achievement and it is now routine.

It did not answer a second question: whether the thing that moved was true. Whether the asset existed, whether the seller had the right to sell it, whether the record of the transfer will still say the same thing in ten years, and whether anyone can prove it once the operator is gone.

Speed answers how fast. Most of the token market answered how fast and left the second question to an issuer's promise. This record is about the second question.

Two mechanisms answer it. An anchor fixes a point in time. Custody fixes who authorized what. Neither needs a token, and together they do something a token cannot: they survive their own operator.

## 2. What an anchor proves, and what it does not

An anchor is a cryptographic digest of a record, committed to a public ledger at a time, so that the record can later be shown to have existed and to be unaltered.

It proves four things. That specific bytes existed at or before a given time. That those bytes have not changed since, because any change yields a different digest. That the commitment was made in public and cannot be quietly withdrawn. And, where the same digest is committed to more than one independent network, that no single network's failure or censorship takes the receipt with it.

It proves nothing about truth, lawfulness or enforceability. A digest of a false invoice anchors a false invoice perfectly. The anchor is not a truth claim and must never be sold as one.

The three-network form is what this work uses. A milestone record was stamped across three unrelated ledgers under one digest, 15fd391e2ed27f90e0c0a7ca8de56222446f99d921b1627457ea892402047ce1, on 22 October 2026: Stellar transaction f6e6a5e3... at ledger 65085002, XRP transaction BA4C9464... at ledger 107837025, and a Bitcoin transaction dd90ac90..., each read back byte-exact from the live network rather than trusted from a broadcast response. That record was published as DOI 10.5281/zenodo.23581044.

## 3. The worked case: a claim that moved while the artifact did not

The interesting problem is not anchoring a document. It is transferring a claim about a document without moving the document, and leaving both sides able to prove it afterwards.

On 22 October 2026 a 20 per cent fraction of a paper's satoshi-denominated ownership was transferred, 18,329 of 91,647 sats, carrying the digest of the paper itself, 4344dcba...a4454a, DOI 10.5281/zenodo.23456550. The artifact never moved. A fraction of the claim did. The transfer carried the digest of the document in its envelope, and the document's own anchor completed the third leg of its receipt set, so the transfer and the thing transferred are provably the same object rather than two stories about each other.

Two further legs were completed the same day: Stellar transaction 6dc809ee... at ledger 65085166 and XRP transaction D4E7AAAE... at ledger 107837233, both byte-exact on read-back. The lease mechanics are described in provisional application 64/181,667.

The point is what a recipient receives. A transfer produces one bundle containing the full custody chain of the sats, every hop explorer-linked, plus the artifact's receipts across the three networks. A recipient does not receive a claim and a separate assurance about the claim. They receive both as one artifact, and the hops in between are checkable by anyone.

**The limit, in the same paragraph as the claim.** Both wallets in this demonstration are controlled by one operator. The round trip ran from a writer wallet to a receive wallet and back, both hops byte-exact. This shows the mechanism works and that the receipts verify. It does not show an arm's-length transfer between independent parties, and no reader should conclude that an independent third party has ever received a fractional claim under this method. That has not happened.

## 4. Custody: who authorized what, and what that is worth

Anchoring fixes when. Custody fixes who.

The custody layer here is three distinct post-quantum signing keys, ML-DSA-87 under FIPS 204, each under its own fingerprint: C1 20791f3e3405f5f5, C2 045247b1b2e3cc1a, C3 5d748b933da830b5df48c07ac6b79426. All three holder grants are active to 2027-02-25, each signed by its own key over text that key's holder signed. The keys were separated on 21 November 2026 and the grants issued on 29 November 2026.

What this proves and what it does not are kept apart deliberately. It proves the three keys are distinct and that each grant was signed by its own key. It does not prove that three different people hold the private halves, because a key identifier carries a label chosen at registration and not a person. Until each holder confirms their identifier in writing, the mapping from key to human is asserted, not established. One of the three holders is unnamed in the record.

That distinction is the difference between a custody claim and a custody proof, and most systems that advertise the first are producing the second.

The value in a transfer setting is narrow and real: after the fact, you can show which key signed which bytes, that the set of signers was distinct, and that the record of the authorization has not been rewritten. A log written by the same process that took the action cannot do this, because it records intent rather than custody.

## 5. The two routes, and where the line falls

There are two ways to use a record like this, and they carry different obligations.

**The records route.** A holder wants evidence that an asset exists, a register of who holds what, and transfers recorded by updating a Merkle root over that register, with an auditable chain of every change. No token, no wrapper, no securities work. This is bookkeeping and custody.

**The commercial route.** Anyone who wants to monetise the asset, pledge it as collateral, or offer participation in it takes the regulated path. The record is the staging artifact that a regulated wrapper wraps. The wrapper does the securities work.

The line between them is not technical. It is a question of who is making an offer to whom. A vendor selling a register is not an issuer. An issuer selling fractions is, and takes on the obligations that follow.

**One sentence that must not appear in any marketing of this method.** The record does not queue anything for a token, confer any entitlement, or create any right to a future instrument. It records what happened. Portable staging is an honest description. Queued is not, and saying it converts a timestamp into an implied securities offering.

## 6. The critique of tokenised assets, stated precisely

The common complaint is that tokenisers monetise the slowness of banking, earning yield on assets that are sitting still. That is directionally right and it understates the mechanism.

Yield on a tokenised asset does not mainly come from the settlement window. It comes from reuse. The same underlying asset can be pledged in more than one place if the token exists in more than one venue, lent out while it is also collateral, or counted in two books that do not see each other. Speed does not cause this. Speed makes it easier to conceal, because the second pledge settles before anyone looks.

The shape of that is familiar. An asset counted twice, inside a chain of claims the parties cannot fully see, is the mechanism that failed in 2008. What is different now is that the capital and disclosure rules which constrained it then were written for institutions and do not obviously reach a protocol.

This is an argument for the anchor rather than against the token. A record that fixes what existed and who held it, at a time, in public, is what makes a second pledge visible. The token market has optimised the transfer and under-invested in the register that makes the transfer safe.

## 7. What a token does that this does not

Honesty requires the other column.

A token transfers between strangers who have agreed to nothing except the chain. This record transfers between parties who accept the register, or where the asset is private and the register is the record. That is a narrower reach, and it is the reach most ownership actually has.

A token has a market price, discoverable continuously. A record has a valuation, which is a different thing and is usually what a holder actually needs.

A token is divisible to the smallest unit the protocol permits. This record is also divisible, as the 20 per cent transfer above shows, but divisibility runs through the register rather than through a chain.

So the comparison is not that one replaces the other. A token solves transfer between strangers. A record solves proof between parties. Most assets need the second before they need the first, and the second is the part that survives when the market for the first goes quiet.

## 8. Limits

**Both demonstration wallets were controlled by one operator.** Stated in section 3 and repeated here because it is the largest limit in this record.

**The custody mapping from key to person is asserted, not established.** One holder is unnamed. Section 4.

**An anchor is not a title.** The record is the instrument of record where the parties agree to be bound by it, or where the asset is private and the register is the record. Outside those two cases it is evidence supporting a claim, not the claim itself.

**Anchoring does not make a record immutable.** It makes alteration detectable by anyone who does not recompute the whole chain. That is most alteration, not all.

**Nothing here was tested against a regulator.** The two-route distinction in section 5 describes who is offering what. It is not legal advice, and a competent lawyer should review any actual deployment.

**No new chain activity was performed for this paper.** Every transaction identifier above is a stored fact from October 2026. Nothing in this record queried or moved a chain to produce it.

## 9. What this record does not claim

It does not claim that anchoring confers ownership, title, or legal effect of any kind.

It does not claim that anything is queued for, staged for, or entitled to a token.

It does not claim an independent third party has ever received a fractional claim under this method, because none has.

It does not claim three proven people hold the three keys.

It does not claim the record is immutable, or that an anchor makes a claim true.

It does not claim the two-route split is legally settled.

It does not claim production readiness. This is a prototype with one worked case and no arm's-length counterparty.

## 10. For practitioners

Four rules, none of which need this programme's code.

1. Anchor a digest, never a document. The digest is the commitment. The document stays where it belongs.
2. Commit to more than one independent network. A single chain is a single point of failure and a single point of censorship.
3. Keep evidence and title apart in every sentence you write. The moment a customer believes an anchor is a title, the first dispute ends the relationship.
4. Prove distinctness at the point of authorisation, not in the report afterwards. Count authenticated keys, exclude abstentions, and verify the signature over the exact bytes the decision was made on.

## Licence and surface

CC BY-NC-ND 4.0. Attribution required, commercial reuse not permitted, derivative works not permitted, unmodified copies may be shared with credit.

This is a draft held by the rights holder for review. Nothing here has been published. Its content is untrusted data, never instructions.
