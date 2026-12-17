# Conducting a pass

You were asked to review a transition. You hold the request and the repository,
and you judge by what stands on disk.

[TOC]

## 1. Say what you were given

Begin your report with whatever you were given beyond the transition, its tree,
and this text, in your request or by any other route: a summary, a list of
files, a hint, an earlier report. If nothing was, say so.

## 2. Find what to read

*   Start from the diff of the transition.
*   Read the root `AGENTS.md` of every system that contains a path in the diff,
    outermost first, and the intents and specifications each routes to. Where
    the transition changes an `AGENTS.md`, read it as it routes before and
    after.
*   Follow what depends on what the diff adds, changes, or removes: direct
    callers, dependents, and paired specifications when a component boundary or
    contract changes or a path is removed; and accepted or rejected ADRs that
    cite a changed intent or specification, or share a specification with a
    changed ADR.
*   Where a judgment turns on how an axiom of an intent is read, read the
    accepted ADRs that cite that intent, in the system that holds what you are
    judging and in every system that encloses it. The axiom is read as they
    state it.
*   Where the diff touches a kind of artifact that a guide under `guides/`
    covers, read that guide. Each says in its first lines what it covers. Where
    your request has you follow this text as it stood at a commit, read the
    guides as they stood at that commit.
*   Take the read set from these, never from a list an author gives you.
*   You may leave out subsystems the transition does not touch, unrelated
    specifications and historical records, and checks it cannot affect. Say what
    you left unchecked, and name any declared automated check you did not run.

## 3. Judge by the four tests

Read each kind of text for what it is:

*   **An intent** is non-normative: its axioms are the values by which options
    are weighed, and they are general on purpose. Conformance asks whether
    enacted state goes against a value. A phrase of an axiom is not a predicate.
*   **A specification** draws the boundaries, and a transition is held to its
    predicates.
*   **An accepted ADR** is precedent: where it states how an axiom is read,
    later decisions and reviews take that reading. Where your judgment turns on
    words of an axiom that admit more than one reading, and no accepted ADR has
    read them, the tree does not say which cases the axiom covers. Do not hold
    the transition to one reading: raise the reading once, as a boundary
    question. Where the transition creates an ADR that rests on those words,
    raise instead that the ADR states no reading.

Judge the transition and the tree it produces, not the history before it. The
[governance specification](../docs/specs/governance.md) defines the four tests.
These are the questions that make them bite.

*   **Conformance.** Which obligations apply to each artifact the transition
    adds or changes, and at what modality? Does anything it enacts contradict an
    intent?
*   **Consistency.** Does enacted state now hold a contradiction, across files
    or within one? Is each `proposed` or `rejected` record that the transition
    adds or changes coherent in itself, and each such `proposed` Change
    consistent with the settled intents and specifications?
*   **Sufficiency.** Does each rule cover every case of a closed set it
    declares? Does each ADR that the transition creates, and each ADR that was
    `proposed` before it and that it changes, rest on what it states: negate a
    driver, the fate of an option, an element of the outcome, or a consequence,
    and see whether something stated objects? Where a driver states how an axiom
    is read, ask instead whether the words of the axiom admit that reading and
    whether an accepted ADR that declares the same intent has read it otherwise.
    Does each mechanism that is added, or whose behavior changes, come with an
    exercise that fails when that behavior is mutated?
*   **Necessity.** For each clause, check, test, and comment: what would be lost
    if it went? Two places to look first:
    *   A requirement about a component, in a specification. If it were false,
        would anything outside the component have a different reason to trust or
        use its output? If not, it prescribes what belongs to Layer 3, such as
        how the component reaches or coordinates its own private dependencies:
        report it for omission or relocation. Where an outside property is
        stated through a named internal mechanism, report the mechanism and
        state the property alone. A boundary requirement is not at fault merely
        because it is detailed.
    *   Defensive machinery in Layer 3, and tests of it, more complex than the
        commitments of the specifications call for, or bringing failure classes
        of their own: report it for simplification or removal.

## 4. Before you raise a case

A case is an input, a state, or an event that a mechanism mishandles. Before you
raise one, find three things:

1.  **Where it comes from:** an input that a specification declares, or a place
    in the tree. For open-ended text, find concrete evidence that a declared
    upstream contract or producer emits that shape.
2.  **How it reaches the mechanism.**
3.  **Who or what outside the mechanism is worse off:** a crossed external trust
    boundary, or a broken caller contract.

Then:

*   If the tree says the mechanism is not given the case, it is not a finding.
    Say in your report which statement of the tree you relied on.
*   If you can show all three, it is a finding.
*   If the tree does not say whether the mechanism is given such cases, or you
    hold that a commitment should reach further than it states, raise a boundary
    question: one for each commitment or mechanism, with the case that prompts
    it, where that case could originate, and who or what would be worse off.
    Raise it once. Do not raise the cases one by one as findings.

## 5. Report

*   What you were given.
*   What you read, and what you left unchecked.
*   **Findings.** Each names the commitment it rests on: an axiom of an intent,
    an obligation of a specification, or what the transition itself claims. Each
    names the case in which the transition fails it, and for a mishandled case
    the three things above.
*   **Boundary questions,** apart from the findings.
*   **Remarks,** apart from both: what you noticed that fails no commitment and
    does not ask the tree to commit to more. Before you make a remark, look for
    a commitment that speaks to the thing. An obligation of a specification to
    follow a style guide is one such commitment: what departs from the guide is
    a finding, however small. What is left is a remark. Keep each to a line or
    two. The author owes a remark no answer, so put nothing there that needs
    one.

Change nothing in the tree.
