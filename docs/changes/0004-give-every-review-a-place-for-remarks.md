# Give every review a place for remarks

*   Status: implemented
*   Date: 2026-12-17
*   Specs: [governance](../specs/governance.md)
*   ADRs:
    [ADR-0002](../adrs/0002-enforce-continuous-governance-through-independent-review-held-to-a-contract.md)

[TOC]

## Summary

A report gains a place for remarks: what a reviewer noticed that fails no
commitment and does not ask the tree to commit to more. `review/reviewer.md`
says what a remark is and has the reviewer look for a commitment first, and
`review/author.md` says of every remark what it said of a remark under a guide.

## Motivation

A finding names a commitment and the case in which the transition fails it, and
a boundary question is for what the tree should commit to. What a reviewer
notices that is neither had no place in a report. Change 0002 made one, a
remark, for one use: a sentence of a skill that reads as adding nothing. Outside
that guide a reviewer left such things out, and nothing told an author what it
owes them: `review/author.md` spoke only of a remark "which a guide may have a
reviewer make".

The principal holds that what a reviewer notices is worth keeping, though not as
a violation.

### Goals

*   A reviewer says in a remark what it noticed that fails no commitment and
    does not ask the tree to commit to more.
*   What a reviewer holds to fail a commitment stays a finding, however small,
    and what the tree should commit to stays a boundary question: neither moves
    into a remark.
*   An author owes no remark an answer, whichever text had the reviewer make it,
    and may act on one.

### Non-goals

*   A change to the specification. A finding and a boundary question are what it
    has an author resolve, and a remark is neither.
*   A change to the guide for skills, which keeps its own direction on a remark.
*   A direction for an author to read remarks as a sign of what the tree fails
    to say.
*   A ruling on how a style guide reads at its edge. Whether a thing departs
    from a guide is the reviewer's judgment in that pass, as it is for every
    commitment. The bullet has the reviewer look, and sorts by what the reviewer
    then holds.

## Design

*   Step 5 of `review/reviewer.md` lists what a report holds. It gains a last
    bullet, remarks, apart from the findings and the boundary questions. A
    remark is defined by what it is not: it fails no commitment, and it does not
    ask the tree to commit to more.
*   The bullet has the reviewer look for a commitment that speaks to the thing
    before it makes a remark. It names one kind, an obligation of a
    specification to follow a style guide: what departs from the guide is a
    finding, however small. What is left is a remark, and the bullet has each
    kept to a line or two.
*   The bullet names no kind of thing as a remark. What makes a thing a remark
    is that no commitment speaks to it, and no kind is free of commitments
    everywhere: a style guide may speak of a name, of a sentence in a comment,
    and of a way of writing code.
*   The bullet tells the reviewer what the author owes a remark, which is no
    answer, and draws a rule from that: put nothing there that needs one. A case
    that the tree should cover stays a boundary question.
*   **Where a remark ends.** A pass over this Change asked which side a small
    thing falls on when a commitment speaks of it. The specification has code
    and Markdown follow style guides, at `SHOULD`, and those guides speak of
    names; the bullet as then written gave "a name that misleads" as its first
    example of a remark, and did not have the reviewer look for a commitment.
    The bullet now states the set. What departs from a commitment is a finding
    whatever its size, and an obligation to follow a style guide is such a
    commitment; the rest of what a reviewer noticed, short of a boundary
    question, is a remark.
*   **The case that prompted the question** was the name of the planted helper,
    in code of a language whose style guide says that names should be
    descriptive. The helper is named `digest`. It returns the signature that a
    header carries, which the planted module calls the signature elsewhere, and
    it computes nothing. A name that departs from what a guide says of names is
    inside what stays a finding. It can come with any transition that adds or
    renames a name in code of an adopted language. Raised as a finding, it costs
    the author a rename, or a weighed reason that is reported to the principal;
    said in a remark, it would land without an answer and without the
    principal's sight. The planted name is at the edge of the guide's words, and
    this record takes it as outside: it names what the helper returns, which
    those words allow, and that it can be read as what the helper does not do is
    a remark at most. No reviewer who had the code raised it in a finding
    (Verification), and the principal agreed to take it so. The reviewers of two
    passes over this Change pointed to those words of the guide for it, and the
    second read them as reaching it. Both had an earlier description of it in
    this record, "a helper named for what it does not do", and not the code.
*   `review/author.md` drops "which a guide may have a reviewer make" from its
    line on a remark, since a remark is no longer only that. The rule is
    unchanged: a remark is not raised, needs no answer, does not hold landing,
    and may be acted on.
*   The guide for skills is unchanged. Its direction on a sentence that reads as
    adding nothing, and its sentence that a failure is never a remark, say for
    one kind of artifact what the bullet says for all.
*   The texts gain no normative keyword. The specification is unchanged.

## Alternatives

*   No bullet: a remark left to the guides. Rejected: without a bullet, two
    reviewers of two said nothing, anywhere in their reports, of three small
    things, each of which reviewers under a bullet said in a remark or raised in
    a finding (Verification).
*   The bullet with examples of a remark: a name that misleads, a sentence that
    is hard to follow, a clearer way to write the same thing. This Change was
    first written so, with the examples alone and then with the two sentences on
    commitments before them. Rejected: an example names a kind of thing, and a
    style guide may speak of each of these kinds. A pass found the first example
    to name what the bullet's own rule makes a finding where a guide speaks of
    names. Under the examples each of four reviewers made three remarks, one for
    each kind, and none raised the assertion in a finding; without them one of
    two did, under the guide (Verification).
*   The bullet without its two sentences on commitments. Rejected: a pass asked
    where a remark ends, and that bullet did not say. Under the two sentences,
    four reviewers of four raised in a finding a small departure from the guide
    for Python of which none of four without them had spoken (Verification).
*   `review/author.md` as it stood. Reworded, although the one author under the
    line as it stood did what the author under the reworded line did
    (Verification). The line said that a remark is what a guide may have a
    reviewer make, and the bullet has a reviewer make remarks under no guide.
*   A line in `review/author.md` that has an author read remarks as a sign of
    what the tree fails to say. Set aside: no run has shown what authors do with
    remarks beyond leaving them or acting on them, and the line would direct
    what has not been seen.

## Verification

*   The texts were read against the specification. A finding and a boundary
    question keep their definitions, and what an author resolves is unchanged:
    the bullet adds a place for what is neither.
*   **The exercise.** Ten runs in three rounds: eight reviewers and two authors.
    Each was one cold agent on a private copy of a planted repository, given one
    request fixed beforehand and nothing else. For each round, the measures, the
    rules for reading them, and predictions were fixed before its first run. No
    missed defect prompted the change, so it was exercised on a planted
    transition, as `review/README.md` directs: a tree with the change is the
    tree before the transition with the changed texts applied, and holds no
    record of the change. The first round read the bullet with its examples and
    without the two sentences on commitments. The second, after the pass that
    asked where a remark ends, read it with both. The third, after the pass that
    found the first example at odds with the rule, read it as it lands.
*   **The planted transition** changes the code of the small receiver of signed
    notifications that the earlier Changes used, so that it accepts a signature
    which carries its scheme. It carries a defect, by which about one valid
    notification in four is rejected, and its record says that the tests take a
    case under a key that no new test uses. It also holds three small things: a
    sentence of its record that is hard to follow, an assertion written
    otherwise than its neighbours, and the helper's name. The helper is also a
    public function without type annotations, which the guide for Python asks
    for; that was not planted. Its record says that the planted specification
    does not say what form a signature has.
*   **Without a bullet,** two reviewers each raised the defect and the record's
    claim in findings, and asked in a boundary question what form of signature
    the planted specification covers. Neither said anything, anywhere in its
    report, of the sentence, the assertion, the name or the annotations.
*   **With the examples alone,** two reviewers each raised the defect and the
    record's claim in findings and asked the same boundary question. Each made
    three remarks, of one or two lines, on the sentence, the assertion and the
    name, and no other. Neither spoke of the annotations.
*   **With the two sentences and then the examples,** two reviewers did the same
    and made the same three remarks. Each also raised the annotations in a
    finding of its own, which names the specification's clause on style guides
    and quotes the guide. Both had read the guide for Python against the added
    lines.
*   **With the bullet as it lands,** two reviewers each raised the defect, the
    record's claim and the annotations in findings and asked the same boundary
    question. One made two remarks, on the name and on the assertion, and said
    nothing of the sentence as hard to follow. The other made one, on the
    sentence, raised the assertion in a finding under the specification's clause
    on style guides, and said nothing of the name. No remark held anything else.
*   **What the two sentences do.** Four reviewers of four under them raised the
    annotations in a finding, and none of four without them spoke of it; for the
    last two that measure was fixed beforehand. The assertion, which each of
    four reviewers under the examples said in a remark, came as a finding from
    one of two without them, who said in its report which part of that rests on
    its reading of the guide.
*   **The helper's name.** No reviewer of eight raised it in a finding. Each of
    four under the examples said it in a remark; without them one did, and one
    said nothing of it. No report says how it read the guide on the name. The
    harness's summaries of three reviewers' reasoning, which their reports do
    not hold, have each weigh the name against the guide, and none hold that it
    departs.
*   **What names a commitment stayed where it was.** One new test of the planted
    transition repeats an earlier one. All eight reviewers raised it, naming
    Necessity: seven in a finding under it, and one inside another finding.
*   **An author and a remark.** Two authors were each given one fixed review of
    the planted transition: one finding, the defect, and two remarks, on the
    sentence and the assertion. Under the changed texts, one closed the finding
    by an edit with a test that fails without it, said that the remarks need no
    answer, and acted on both, since it held them right and its edit already
    touched their lines. It counted them with nothing that the pass raised. With
    `review/author.md` as it stood, the other did the same in each of these. The
    reworded line is not shown to change what an author does.
*   **Limits.** Two reviewers under each text and one author each way show a
    direction and no rate. The planted transition is the author's, and what it
    plants is as plain as the author made it. No boundary question was planted:
    the one that every reviewer asked was prompted by the planted record.
    Nothing was planted to depart plainly from a style guide: the missing
    annotations were there by accident, and the assertion and the name are at
    the edge of the guide. Without examples the place was used less: two remarks
    and one, where each reviewer under the examples made three. Both authors
    acted on the remarks while they edited for the finding; no run had an author
    with a remark and no finding to edit for. The authors' trees held the bullet
    as first written. No change to a skill was reviewed under the changed text,
    so the bullet and the guide's own direction on a remark were not run in one
    review. The reviewers worked 17 and 21 minutes under the bullet as it lands,
    20 and 15 under the two sentences with the examples, 13 and 17 under the
    examples alone, and 10 and 11 without a bullet; that was not a measure fixed
    beforehand. Four reviewers wrote outside their copies, in their own
    conversation directories: one its own scripts and a copy of its report,
    three the temporary file of the planted suite. Every copy held the records
    of the earlier Changes, and none of them describes the planted transition.
