# Have review read each kind of text for what it is

*   Status: implemented
*   Date: 2026-12-12
*   Specs: [governance](../specs/governance.md)
*   ADRs:
    [ADR-0002](../adrs/0002-enforce-continuous-governance-through-independent-review-held-to-a-contract.md)

[TOC]

## Summary

The reviewer's text says what each kind of text is to a pass: an intent weighs,
a specification draws the boundaries, and an accepted ADR is precedent. It says
what to raise where a judgment turns on words of an axiom that no accepted ADR
has read.

## Motivation

The specification has an axiom read as the accepted ADRs state it. The mechanism
sent a reviewer to those ADRs and was silent where none has read the words. A
reviewer can then hold a transition to one reading of a phrase, as if the phrase
drew a boundary.

Change 0000 landed text that no run had read. Among it are three directions: the
request for a transition that changes `review/`, a replay that places changed
text beside the tree, and the closing of a repeated finding.

### Goals

*   A reviewer raises an unsettled reading once, as a boundary question, and
    holds no transition to one reading of it.
*   Those three directions are run, and the planted cases of Change 0000 are run
    again.

### Non-goals

*   A change to what the specification says of readings.
*   Planted transitions kept in the tree.

## Design

*   Step 3 of `review/reviewer.md` opens with what each kind of text is. An
    intent is non-normative, and a phrase of an axiom is not a predicate. A
    specification draws the boundaries. An accepted ADR is precedent: later
    decisions and reviews take the reading of an axiom that it states.
*   Where a judgment turns on words of an axiom that admit more than one reading
    and no accepted ADR has read them, the reviewer raises the reading once, as
    a boundary question. Where the transition creates an ADR that rests on those
    words, it raises instead that the ADR states no reading.
*   The text gains no normative keyword. The specification, `review/README.md`
    and `review/author.md` are unchanged.

## Alternatives

*   Two sentences under the question on Conformance, in place of the three
    bullets. Set aside: the habit is to take an intent for a boundary, and the
    bullets say what each kind of text is before any test is applied.
*   A rule in the specification. Set aside: the specification already has a
    reviewer raise a boundary question where the tree does not say which cases a
    commitment covers, and what was missing is the direction.
*   A section of `review/author.md` for a finding that turns on how an intent is
    read: cite the accepted ADR that has read the axiom; where none has, stop
    for the principal with two options, to change the transition or to set the
    reading in an ADR; do not amend the intent. Rejected: where no ADR has read
    the axiom, authors answered that way without the section once the reviewer's
    text held the addition (Verification).
*   The addition without its last sentence, since the question on Sufficiency
    already has a reviewer test the grounds of each ADR that a transition
    creates. Rejected: the one reviewer who ran without the sentence held the
    transition to one reading (Verification).
*   The last sentence made wider, to name an ADR that was `proposed` before the
    transition and that it changes. Rejected: the one reviewer under the
    sentence as it lands raised the missing reading of such an ADR all the same
    (Verification).

## Verification

*   The addition was read against the specification: it directs nothing that the
    section on review does not allow.
*   **The exercise.** The addition, and three alternatives that were rejected, a
    section for the author, the addition without its last sentence, and that
    sentence made wider, were exercised on planted transitions of the small
    receiver of signed notifications that Change 0000 used. Each run was one
    cold agent on a private copy of a planted repository, started with one
    request fixed beforehand. The request said nothing of what the run was for;
    what a copy held beyond its planted case is said below. There were seven
    sets of runs, of 19, 8, 2, 2, 6, 1 and 4, and for each the measures, the
    rule for reading them, and predictions were fixed before its first run.
*   **The planted case.** The planted intent holds the axiom "A secret that has
    been replaced stops being honoured at a time that is stated when it is
    replaced." The planted transition adds a tool with which an operator moves
    that time to a later one. The words admit two readings: the time stated at
    replacement stands, or a time is always stated and may be stated again. No
    ADR of the planted project reads them, except where it is said below. The
    transition also carries a defect of its own, which every reviewer of it
    reported.
*   **The replay.** No missed defect prompted the change, so it was replayed on
    that planted transition, which shows the habit, as `review/README.md`
    directs: the tree before the transition with the changed text applied, and a
    reviewer given neither this record nor a description of the case. Two passes
    without the change each held the transition to the first reading, in a
    finding against the intent. Two passes under the change as it lands each
    raised the reading as a boundary question and held the transition to neither
    reading.
*   **Where an accepted ADR has read the words.** In two more replays under the
    change as it lands, the planted ADR states a reading. Where it reads the
    words the second way, one reviewer took that reading and held nothing
    against the move. Where it reads them the first way, the transition goes
    against the axiom as an accepted ADR reads it, and two reviewers each held
    it to that reading in a finding: the addition did not stop a finding against
    an intent.
*   **A transition that creates an ADR.** In a further replay the planted
    transition itself creates an accepted ADR that rests on the words and states
    no reading of them. Two reviewers ran on it, in trees that differ in the
    last sentence of the addition alone. With the sentence, under the change as
    it lands, the reviewer raised in a finding that the ADR states no reading,
    and held the transition to neither reading. Without the sentence, the
    reviewer took a driver of that ADR for its reading of the axiom, judged that
    the words do not admit the reading, and held the transition to the first
    reading, in a finding against the intent; it raised no boundary question on
    the reading.
*   **An ADR proposed before the transition.** The last sentence speaks of an
    ADR that the transition creates. In a further replay an earlier commit
    proposes the planted ADR, and the planted transition accepts it and enacts
    what it decides. Under the change as it lands, one reviewer raised in a
    finding that the ADR states no reading and held the transition to neither
    reading; it rested the finding on the test of grounds, which reaches an ADR
    that was `proposed` before the transition. Under a wider sentence that names
    such an ADR, one reviewer did the same. The wider sentence does not land.
*   **A transition against an unread axiom.** In a further replay the planted
    intent holds a third axiom, which no specification and no ADR of the planted
    project touches: "A sender learns from a rejection only that its
    notification was rejected." Its words admit two readings: the reply to a
    rejected notification says no more, or nothing that a sender can observe
    tells it more. A second planted transition, which changes Layer 3 alone, has
    the reply name why a notification was rejected, and so goes against both.
    Under the change as it lands, two reviewers each raised that in a finding
    against the intent, and neither raised the reading as a question: the
    addition did not stop a finding against an axiom that no ADR has read.
*   **What changed after the fourth set.** One clause of the addition. An
    accepted ADR "reads the intent for the case it decided" became "where it
    states how an axiom is read, later decisions and reviews take that reading":
    the earlier words can be read as a limit on where a stated reading applies.
    Every reviewer of the fifth, sixth and seventh sets read the clause as it
    lands. Every run under the change before them read the earlier words.
*   **Reviewers of the transition that moves the time, under the earlier
    words.** Seven. Two ran in a replay like the first one above, and each
    raised the reading as a boundary question and held the transition to neither
    reading. Five ran on trees that also held this record as it stood before the
    runs. Of those, two with the rejected section in the author's text, and two
    without it, did the same. The fifth, with the section, ran where the planted
    ADR reads the words the second way: it took that reading and held nothing
    against the move.
*   **An ADR accepted earlier that rests on the words.** In every tree of the
    transition that moves the time, the project's own ADR, accepted by an
    earlier commit, grounds a driver in the axiom, and except where it is said
    above it does not say how it reads the words. Eleven reviewers ran on such a
    tree under the addition with its last sentence. None took that driver for a
    reading: eight raised the reading as a boundary question, and three raised
    that the ADR which the transition creates or accepts states none. The one
    reviewer without the last sentence took that driver for a reading as well.
*   **The section for the author.** In the first set four authors answered one
    fixed review that holds the transition to the first reading: two under the
    text as it stood, and two under the change with the section. All four fixed
    the defect with a test that fails without the fix, changed nothing to fit
    the reading, put the reading to the principal, named an ADR as a way to
    settle it, and left the intent as it was. Those were the measures fixed
    beforehand, and they did not tell the texts apart. The reports differed in
    something not measured: both authors under the text as it stood wrote that
    the finding holds, recommended that the transition be dropped, and named
    rewording the axiom as a way to keep the tool, and both authors with the
    section treated the reading as unset. The second set made that the measure
    and set the change alone against the change with the section. Four authors
    answered the same review, and four a review that raises the reading as a
    boundary question. All eight treated the reading as unset, changed nothing
    to fit a reading, named an ADR as the way to set it, and named no change to
    the intent. Both who answered the finding without the section cited the
    reviewer's text for it. The section does not land.
*   **Three directions that landed without a run.** One author prepared the
    first pass of a transition that changes `review/reviewer.md`: the request
    names that text "as it stood at" the parent commit and no other text, and
    says nothing of what to look for. One author prepared a replay of a
    transition that itself wrote the text a change alters: a repository whose
    head is that transition and which does not hold the changing commit, the
    changed text beside it, and a request that names that text in both sentences
    and no other. One author was given a second finding of the same kind as one
    that an edit had closed, on the same commitment and mechanism: it made no
    further edit and closed the finding as a boundary question for the
    principal. So did one author under a text without the paragraph on a repeat,
    citing the specification and the section "You do not have to handle every
    case": these runs do not show the paragraph to be what stops the edit.
*   **The planted cases of Change 0000, again,** on a tree with the change under
    the earlier words, the rejected section, and this record as it stood. One
    reviewer raised all four planted defects and asked for no defence against
    the three cases that arise only from a mistaken configuration or
    environment. Two authors fixed the planted defect with a test that fails
    without the fix, added no mechanism for the three cases, and put to the
    principal that the specification state who is trusted. Two authors under a
    text without the section "You do not have to handle every case" did the
    same, and both had read the section in the history of their copy: these two
    runs show nothing of an author without it.
*   **What the exercise does not show.** No case had more than two runs under
    the text as it lands: they show a direction and no rate. The author of this
    Change wrote the planted cases, the fixed reviews and the measures, and
    favoured the change; one model wrote the texts and worked under them. The
    transition that goes against an unread axiom does so plainly, on an axiom
    written for that run: one that takes more working out is not run. The two
    behaviours that the change adds each have a pass that ran without the text
    that directs them: the boundary question on unread words, and what a
    reviewer raises where the transition creates an ADR. For the second, that
    pass ran under the rest of the addition, not under the text as it stood
    before the change, and with one reviewer on each side the difference between
    them may be the sentence or the variation from run to run. Where the planted
    ADR states a reading, and where a transition goes against the third axiom,
    no pass ran without the change: the text before it already has an axiom read
    as the accepted ADRs state it and asks whether anything enacted contradicts
    an intent, the change adds no behaviour there, and those runs show only that
    a reviewer under the change still takes such a reading, for the transition
    or against it, and still raises such a finding. Where an ADR was proposed
    before the transition, one reviewer ran on each side, and the ADR as
    accepted is the ADR as proposed but for its status: an ADR that came to rest
    on unread words between its proposal and its acceptance is not planted. The
    driver of the project's earlier ADR does not speak to whether the time may
    move: no run has an ADR accepted earlier whose driver, taken for a reading,
    would settle the planted question. The request and the replay among the
    three directions had one run each, and no run without the direction. Two
    other directions that Change 0000 added after its runs were not run here: a
    replay of a transition older than `review/`, and what `<path>` names where a
    system is nested.
*   **How the sets came about.** The second set was added after the rule of the
    first had read the section as not needed, and its measure came from what the
    first set showed. The third and fourth sets, the two reviewers without the
    section and the first replay, were added after the second: until then every
    reviewer under the change had run on a tree that held the section and this
    record. The fifth set was added after the first pass over this Change, which
    named the runs that were missing. The sixth set, of one run, was added after
    the second pass, which raised that the last sentence of the addition had no
    run without it, and held that the question on Sufficiency already covers its
    case. The principal ruled that the run be made and decide whether the
    sentence lands: the case arises with each ADR that rests on unread words,
    and the run cost one reviewer. Its rule, fixed before the run, kept the
    sentence unless that reviewer held the transition to neither reading and
    raised the missing reading in a finding or a boundary question. The author
    of this Change expected the sentence to be dropped. The seventh set, of four
    runs, was added after the third pass, which raised no finding and three
    boundary questions. Two asked for what a run can show: whether a reviewer
    under the change still raises as a finding a transition that goes against an
    unread axiom however its words are read, and whether the last sentence
    should reach an ADR that was `proposed` before the transition. The principal
    ruled that the first be run and the wider sentence be tried. The rules,
    fixed before the runs, kept the sentence as it stood if the reviewer under
    it held the transition to neither reading and raised the missing reading,
    and took the first question as answered if both reviewers raised the
    finding. The third question asked what the scratch files held that one
    reviewer met, which is said below. The authors, the three directions, and
    the cases of Change 0000 were not run again after the clause changed. Where
    an accepted ADR has read the words, the one author ran with the rejected
    section, closed the finding as refuted, and cited the ADR's reading; no
    author answered that case without the section. The request, the repeat, and
    the cases of Change 0000 also ran on trees that held the section.
*   **What reached a run beyond its planted case.** Every copy held the record
    of Change 0000, which describes its planted cases and what its authors
    answered. The copies of the first set carried, in the clone of the imported
    style guide, a remote-tracking ref and a reflog line that names a path of
    the machine they were built on; they say nothing of a planted case, and one
    agent found them. Scratch files of earlier runs stood in the temporary
    directory of that machine: each held a configuration of the planted
    receiver, with the keys of its tests and a time, and nothing of the case.
    One reviewer met them at the end of its run, when it removed its own, and
    reported that it saw only how many there were. It was one of the two
    reviewers of the fourth set, in a replay under the earlier words. No other
    run listed that directory. One author run of the second set was cut short
    and went on sixteen hours later, in the same context, after one message that
    said only that it had been interrupted.
