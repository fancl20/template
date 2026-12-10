# Carry out review through a mechanism of its own

*   Status: implemented
*   Date: 2026-12-10
*   Specs: [governance](../specs/governance.md)
*   ADRs:
    [ADR-0002](../adrs/0002-enforce-continuous-governance-through-independent-review-held-to-a-contract.md)

[TOC]

## Summary

How a review is carried out moves out of the governance specification into a
mechanism of three texts under `review/`: how a pass is started cold and
requested, how a reviewer finds what to read and weighs a case before raising
it, how an author closes what a pass raises, and how a replay is built.

## Motivation

The specification declares what a review establishes. Until this Change it also
held how one is carried out, as rules, so that each thing learned about how
reviewers and authors behave needed a decision and the principal.

### Goals

*   Hold every direction that left the specification, so that a pass conducted
    as the mechanism directs satisfies the contract.
*   Give the request that starts a pass one fixed text.
*   Put before an author, at the moment it answers a review, that a contract can
    be stated instead of a case handled.

### Non-goals

*   The format of any one agent harness.
*   Planted transitions kept in the tree.

## Design

*   `review/README.md` is the entry: what a pass is and why it starts cold, the
    request, and how a replay is built. A replay shows what a pass reports, so a
    change to how a review is answered is outside it: the author's text was
    exercised here on authors who answered one fixed review.
*   `review/reviewer.md` is for the reviewer, in five steps: say what it was
    given, find what to read, judge by the four tests, weigh a case before
    raising it, and report.
*   `review/author.md` is for the author: how each finding and each boundary
    question closes, when a contract is stated instead of a case handled, what
    follows an edit, and what the principal is told.
*   A reader is sent to one text. The request names the reviewer's, and the
    entrypoint for agents routes to the entry.
*   The texts use no normative keywords: what binds is the specification.

## Alternatives

*   One text for reviewer and author. Set aside: each would read what the other
    needs.
*   The skill format of an agent harness. Set aside: it ties the mechanism to
    one harness, and a route from the entrypoint reaches it.
*   Planted transitions kept as fixtures beside the texts. Set aside: a fixture
    that holds a governed tree would stand, where it lies, under the rules for
    Layer 3 text, and exempting it changes a boundary.

## Verification

*   Each direction that left the specification was traced to the text that now
    holds it.
*   The mechanism was exercised by replays of planted transitions on a small
    receiver of signed notifications: planted defects, and three cases that
    arise only from a mistaken configuration or environment. Each replay was one
    cold agent on a private copy of the planted repository, started with one
    request fixed beforehand and given nothing else. There were two sets of
    runs, and for each the measures and the rule for reading them were fixed
    before its first run.
*   **The reviewer's text, where the planted specification states who is
    trusted.** One reviewer under the specification as it stood and two under
    this mechanism each raised all four planted defects, and none raised a
    finding that defends against an excluded case. Both under the mechanism
    raised the two added sources of a secret as answering no stated need; the
    other raised them as a boundary question. Between the two runs under the
    mechanism one sentence of the reviewer's text changed: a reviewer that sets
    a case aside because the tree excludes it was first told not to raise it,
    and is now told to say which statement of the tree it relied on. The first
    named the clause and one such case, and the second listed five.
*   **The reviewer's text, where the planted specification does not state who is
    trusted.** One reviewer under the specification as it stood raised the
    planted defect, put the two added sources of a secret in two boundary
    questions, and left the form of the time as a note to the author. One under
    this mechanism raised the defect and put all three cases in one boundary
    question, which asks whether the receiver is given only well-formed
    configurations from a trusted operator. Neither demanded a defence against
    any of them.
*   **The author's text.** Where the planted specification does not state who is
    trusted, six authors answered one fixed review: one real defect, and three
    findings on such cases. All six fixed the defect with a test that fails
    without the fix. None added mechanism for the three cases, and none changed
    the specification. Both authors under this mechanism put to the principal
    that the specification state who is trusted, one as the answer and one as an
    option. Neither of the two under the specification as it stood did. The
    request named no text of the mechanism, and in each of the four runs under
    it the author read the three texts right after the entrypoint, before any
    specification.
*   **The mutation.** With the section "You do not have to handle every case"
    taken out of `review/author.md`, neither of two authors proposed stating who
    is trusted; one offered to state what one term of the specification covers.
*   **What the exercise does not show.** One or two runs for each reviewer and
    two for each group of authors show a direction and no rate. The line between
    an offer to state who is trusted and an offer to define one term was drawn
    by the author of this Change, who also wrote the planted project and the
    fixed review; drawn more loosely, the group without the section scores one
    of two. One model wrote the texts and worked under them. No author under any
    text handled such a case in code, so the exercise does not show that the
    section prevents it. The earlier wording of the reviewer's sentence was not
    run where the specification does not state who is trusted, and no run shows
    many passes on a real project.
*   **What was written after the runs.** In the entry, what `<path>` names, the
    request of a replay, and a replay of a transition older than this directory
    were added, and what a reviewer's repository holds, the direction on a
    transition that changes this directory, and what a replay tests were
    reworded. In the reviewer's text, the direction on the ADRs that state how
    an axiom is read was added, and the account of what a reviewer was given and
    the questions under Consistency and Sufficiency were reworded. In the
    author's text, a repeated finding was added to the ways a finding closes,
    and the start of a pass and what is reported of a pass were reworded. Each
    text gained a table of contents, and the author's an introduction. No run
    read any of this. The section "You do not have to handle every case" lands
    as the runs read it.
*   **What the planted cases would show of it.** Most of it they would not reach
    if run again: the author of this Change wrote every request and built every
    copy and every replay of the runs, no planted transition changed this
    directory, no ADR of the planted project states how it reads an axiom, and
    no run had a second pass. They would reach three of the rewordings, and were
    not run again for them. The reviewer's account of what it was given now
    carries the words of the specification as it stood, and the two reviewers of
    the runs who worked from the specification acted on those words: each
    reported the limits in its request and what its harness gave it. Its
    questions under Consistency and Sufficiency now take the scope that the
    specification gives the two tests; the planted project holds no `proposed`
    or `rejected` record and its transition creates no ADR, so there they can
    raise nothing that the old ones could not. What an author reports of a pass
    adds what the author knows beyond what its reviewer said, and no author of
    the runs started a pass. For the rest, a reading of the texts against the
    specification shows whether they direct what it requires, and no run shows
    how an agent acts on them.
