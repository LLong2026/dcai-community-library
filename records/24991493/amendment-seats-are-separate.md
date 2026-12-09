---
title: 'Amendment: the seats are separate, and what separation buys'
summary: 'Amendment to The Testari Project (10.5281/zenodo.24846537) and Bounded delegation
  (10.5281/zenodo.24666331) on seat custody. The record now shows C1 attested by its holder, C2
  held by operator 2, and C3 operator-held, with C1 contested in fact. States the benefits that
  key separation does buy and the independence it still does not buy. Published 2026-12-08, DOI
  10.5281/zenodo.24991462, CC BY-NC-ND 4.0, DCAI community.'
author: 'Leon Calvin Long, II'
date: '2026-12-08'
status: 'published'
amends:
  - '10.5281/zenodo.24846537'
  - '10.5281/zenodo.24666331'
---

# Amendment: the seats are separate, and what separation buys

Leon Calvin Long, II — Squirrel OS Technologies LLC

> **Published 2026-12-08.**
> Concept DOI 10.5281/zenodo.24991461, which always resolves to the newest version.
> Licence CC BY-NC-ND 4.0, community DCAI. The deposited file is the version of record; this page
> records the DOI for the ledger.
> This note amends two published papers on one point of fact. Their deposited bytes are unchanged,
> because a published copy cannot be recalled. Read this note alongside them, not instead of them.
> Doctrine rows behind it: D9, D9-A1 and D9-A2.

***

## 1. What this amends

Two papers state the seat custody of the Conclave in terms that the record no longer supports.

*The Testari Project* says, in its limits section, that C1 and C3 are operator-custodied, so a
2-of-3 certifies that one principal drove three seat identities over the same bytes.

*Bounded delegation* says, describing the single-custodian posture, that one operator holds all
three seat private keys.

Both statements were true when written and both are now too strong in one direction and too weak in
the other. Too strong, because the record now shows the keys in separate hands and a 2-of-3 that can
involve two holders. Too weak, because separation of keys is a real and checkable property that those
papers did not claim the benefit of.

This note corrects the fact and states the benefit. It does not upgrade the independence claim, and
section 4 says why.

## 2. What the record shows

Throughout this note the three holders are labelled operator 1, operator 2 and operator 3 in seat order. The
enrolled key identifiers themselves carry given names, and they are quoted unchanged because a signature
verifies against them. The prose does not carry the names, because a person's name is not needed to check a
signature and does not belong in a record that will be quoted.

Three seat keys exist, and no fourth key exists anywhere in the record.

| Seat | Key id | Fingerprint |
|---|---|---|
| C1 | `c1-mldsa87-ben-20261121` | 20791f3e3405f5f5 |
| C2 | `c2-mldsa87-chris-20261121` | 045247b1b2e3cc1a |
| C3 | `c3-mldsa87-prod-20261103` | 5d748b933da830b5df48c07ac6b79426 |

The enrolment rows carry a holder attestation for each seat, all closed on 2026-12-03. C1's
attestation was verified with both other seats as witnesses and the witness records stored inline.
C2's attestation was signed on 2026-12-03T05:47:20Z by its holder, and that holder's witness of C3
verified the same day. C3's attestation was signed with the operator-held C3 key and is labelled as
operator-held; its human holder is unnamed in the record.

The grants are separate as well. Each is signed by its own seat key, with the scope parsed from the
text that holder signed, active to 2027-02-25, and bounded at 400 acts. C1 has used none of its
budget, C2 has used 10 and C3 has used 1. The record also holds one revoked C3 grant, bounded at 50
acts and used twice, which shows revocation operating on a single seat while the other two stayed
active.

One fact sits outside the registry and must travel with it. The 4 December record states that a
holder emailed both private halves to the operator's own mailbox, which makes C1 operator-custodied
in fact whatever its attestation says. The registry is therefore a floor on custody, never a
measurement of it.

## 3. What separation buys

Separation of keys is a property of the artifacts, and it is checkable without knowing who holds
anything. Seven things follow from it, and each one is visible in the record rather than asserted.

**A single half cannot make a quorum.** One private half produces one signature, and a 2-of-3 counts
distinct enrolled seats. Holding one half is one vote, which is not a quorum.

**The blast radius of a compromise is one seat.** A lost or leaked half yields one vote and no more.
Revocation is per seat, and the revoked C3 grant in the record shows the mechanism working while the
other seats kept their standing.

**A disputed crossing narrows to two named seats.** The record names which two seats signed, so a
question about a crossing becomes a question about two holders rather than about the system as a
whole. That is a smaller question, and it is answerable by the people named.

**Failure is independent per seat.** A flipped byte in one seat's key material breaks that seat's
verification and leaves the others untouched. A substituted registered key is refused, an edited
enrolment record is refused, and a key outside the enrolment has no standing at all. Four refusals,
each scoped to one seat.

**Authority is delegated rather than assumed.** Each grant's scope is parsed from the text the holder
signed, so a seat acts inside a written scope that the holder granted, not inside a scope the system
inferred.

**Enrolment cannot happen silently.** Each enrolment carries the other two seats as witnesses, so a
seat cannot be added without two existing seats recording that they saw it.

**A seat can change hands without re-issuing the system.** The seat id stays stable and the holder
label travels alongside it, which is the property that makes delivery of an instance possible at all:
a delivered copy carries its own seats, and the vendor keeps no copy of a customer instance's private
halves.

## 4. What separation does not buy

The correction above changes the fact of custody. It does not change the shape of the limit, and this
section is the part that must not be dropped when the rest is quoted.

**Separate keys are not separate people.** Custody is not a field. No artifact records who holds a
private half, so no crossing can carry that fact. The attestations are documents about people, and a
document is evidence, not a control.

**C1 is contested in fact.** If both halves of C1 reached the operator's mailbox, then a 2-of-3 over
C1 and C2 may still be one hand, and the attestation naming operator 1 does not undo that. Until a crossing
is signed by C1 on the holder's own machine with no copy in operator custody, C1 counts as contested.

**A pair including C3 is not independent.** C3 is operator-held, so any quorum containing it has the
operator as one of its two signers. Say which pair signed before calling a crossing independent.

**Consensus certifies bytes, not truth.** A 2-of-3 establishes that two registered keys signed the
same bytes. It says nothing about whether the bytes are correct.

**Everything before the split is single-custodian.** Crossings produced before 2026-11-29 were made
while one principal held all three keys, and the label single_custodian_research governs them. One
statement never covers both periods.

## 5. The benefit that survives the contest

Even with C1 contested, separation has changed what a crossing means, and the change is worth stating
plainly rather than conceding.

Before the split, a 2-of-3 was an anonymous hand producing three signatures. Now a crossing carries
two named seats with distinct fingerprints, distinct grants, distinct budgets and distinct witnesses.
If the operator holds a copy of C1, collusion has a name and a date instead of being invisible. The
arrangement is also reversible: operator 1 can sign from his own machine, and from the first crossing
he signs without a surrendered copy, C1 stops being contested in fact and starts being a holder.

That is a smaller claim than independent agreement, and it is a larger one than the papers currently
make. It is the claim this amendment asks to be used.

## 6. What would settle the question

Three things, in order of what they would prove.

A crossing signed by C1 and C2 where neither private half has ever been in operator custody. That
converts the attestations into a fact about a crossing rather than a fact about a document.

A named human holder for C3. Until then the seat that the operator certainly holds is also the seat
with no name attached, which is the least defensible combination in the record.

One outside party running a set neither side has seen. No amount of internal structure substitutes
for that, and it is the same gap the two amended papers already name.

## 7. References

Long, L. C. *The Testari Project: what it took to build a gate that can be checked.* 2026-12-04.
DOI 10.5281/zenodo.24846537. Amended on seat custody by this note.

Long, L. C. *Bounded delegation: how a runtime acts without holding the keys.* 2026-11-29.
Concept DOI 10.5281/zenodo.24666331, version DOI 10.5281/zenodo.24666332. Amended on seat custody by
this note.

Long, L. C. *A quorum that cannot be forged.* DOI 10.5281/zenodo.24385596. Not amended: it already
records C1 and C2 as held by their holders from 2026-11-29 onward.

Conclave doctrine rows D9 (single-custodian research posture), D9-A1 (the 2026-11-29 split) and
D9-A2 (custody attested, C1 contested in fact), held in the Conclave box registry.
