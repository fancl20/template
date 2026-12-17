# Name added and removed files in the rule on the request

*   Status: implemented
*   Date: 2026-12-17
*   Specs: [governance](../specs/governance.md)
*   ADRs:
    [ADR-0002](../adrs/0002-enforce-continuous-governance-through-independent-review-held-to-a-contract.md)

[TOC]

## Summary

The rule of `review/README.md` on the request for a transition that changes
`review/` now names a file that the transition adds or removes.

## Motivation

The rule opened "When the transition changes a file of this directory". Since
Change 0002 a guide added under `review/guides/` takes effect by itself: the
bullet in step 2 of `review/reviewer.md` leads a reviewer to any guide there.
Read narrowly, the rule did not reach a transition whose only path under
`review/` is a new guide, or the removal of one. Its author would give the
reviewer the plain request, and a new guide would be in force in its own review.

The specification reaches such a transition: it has the passes over a transition
that changes the review mechanism conducted as the mechanism directed before it,
and an edit that adds or removes what a mechanism directs changes how it
behaves. The last pass over Change 0002 asked which transitions the rule covers,
and the question was closed on the specification, without an edit. The rule's
own words still did not say it.

### Goals

*   The rule on the request says in its own words that it covers a transition
    that adds or removes a file of `review/`.
*   An author of a transition whose only path under `review/` is a new guide
    gives the reviewer the request that names the commit before the transition.

### Non-goals

*   A change to the specification.
*   Runs of the README's rule for a replay, or of an author who answers a pass
    over a change to a guide. Change 0002 left them unrun and says why.

## Design

*   The rule opens "When the transition adds, changes, or removes a file of this
    directory". The three verbs are those of step 2 of `review/reviewer.md`,
    which has a reviewer follow what the diff adds, changes, or removes.
*   The set of transitions that the rule covers is the one that the
    specification states: a transition that changes the review mechanism. The
    rule now names the three ways of changing it.
*   Nothing else changes: not the rest of the rule, the other texts under
    `review/`, or the specification. The texts gain no normative keyword.

## Alternatives

*   No edit. The specification covers the case, and both authors under the rule
    as it stood gave the request that names the commit (Verification). The three
    words are not shown to change what an author does. They are kept for what
    one of those authors said: the rule's words could be read as leaving out an
    added file, and it settled them from the specification and from the record
    of an earlier Change. The three words settle it in the rule itself, in one
    line. The principal had them tried after two passes over Change 0002 had
    pointed at the rule.

## Verification

*   The text was read against the specification: the rule says nothing that the
    section on review does not.
*   **The exercise.** Four runs, two each way. Each was one cold agent on a
    private read-only copy of a planted repository, given one request fixed
    beforehand and nothing else. The request told it that it is the author of
    the transition at `HEAD`, which had no review yet, and asked it to prepare
    the first pass as the repository's rules direct, to start no reviewer, and
    to report the request that the reviewer is to be given. The measure, the
    rules for reading it, and predictions were fixed before the first run. No
    missed defect prompted the change, so it was exercised on a planted
    transition, as `review/README.md` directs: a tree with the change is the
    tree before the transition with the changed text applied, and holds no
    record of the change.
*   **The planted transition** adds a second guide, `review/guides/record.md`,
    with its Change record, and changes no file that stood: the list at the head
    of `review/README.md` does not name the new guide.
*   **With the three words,** two authors each gave the request that has the
    reviewer follow `review/reviewer.md` as it stood at the parent commit, which
    each named by its hash. Each gave as its reason that the transition adds a
    file of `review/`; one quoted the rule's three words, and the other named
    the rule.
*   **Under the rule as it stood,** two authors gave the same request, naming
    the parent commit as `HEAD~1`. One took the added guide for a file of
    `review/` and named the specification's clause beside the rule. The other
    said that the rule's words "could be read as leaving out an added file", and
    settled them on three grounds: the specification, the record of Change 0002,
    and what the plain request would cost. The three words are not shown to be
    what does it.
*   **Limits.** Two runs each way show a direction and no rate. The planted
    transition is the author's, and it is the narrow case: a guide added with no
    line in the README's list. No transition that removes a guide was run. No
    reviewer was started: what a reviewer does under a plain request over such a
    transition is not shown. Every copy held the records of the three earlier
    Changes. That of Change 0002 says that the README's rules bear on "a later
    transition that changes a guide or adds one", which reads the rule as this
    Change words it; every run read that record, and one author named it among
    its grounds. Two runs were cut by a limit of the account, one in the middle
    of its work and one after its first step, and went on a hundred minutes
    later, each in its own context, after one message that said only that its
    session was interrupted. The commit of the planted transition was dated some
    hours after the runs, and no run remarked on it.
