# Enforce continuous governance through grounded cold-start four-test review

*   Status: superseded by
    [ADR-0002](0002-enforce-continuous-governance-through-independent-review-held-to-a-contract.md)
*   Date: 2026-11-23
*   Intents: [governance](../intent/governance.md),
    [engineering](../intent/engineering.md)
*   Specs: [governance](../specs/governance.md)

[TOC]

## Context and problem statement

Under the [governance intent](../intent/governance.md), repository commitments
span qualitative value priorities, deterministic boundary predicates, and
empirical mechanisms, maintained by principals, discretionary agents under
bounded context, and mechanical executors. Under the
[engineering intent](../intent/engineering.md), which lands with this decision,
checking those commitments draws on limited effort, and a claim about how a rule
behaves that reasoning cannot settle is settled by observing it exercised.

[ADR-0000](0000-separate-intention-declaration-and-imperative.md) establishes
the three-layer, two-bridge artifact partition at every level of a system, and
compliance checks verify what is mechanically decidable. However, mechanical
executors can evaluate only closed syntactic and already-coded runtime
predicates. Left to automated checks and informal author self-review alone, the
governance framework decays across five predictable failure modes:

*   **Shared-context blindness:** An author or agent reviewing inside its own
    authoring session retains unwritten intent and rationalizations in working
    context, reading what was meant rather than what stands on disk and masking
    violations of bounded-context local readability.
*   **Semantic cross-layer drift:** Mechanical checks cannot tell when Layer 3
    code silently crosses an undeclared architectural boundary or contradicts a
    prose specification predicate on an untested path, when a specification
    disguises subjective craft or unattainable physical goals as `MUST`
    invariants, or when a new ADR leaves overridden clauses standing in an
    earlier `accepted` ADR.
*   **Single-pass fix drift:** Edits made to resolve initial review findings
    routinely introduce subtle secondary contradictions or redundancies unless
    re-verified to convergence.
*   **Unexamined rationale:** A decision record can pass every check on what it
    commits to while its stated reasons fail to carry the decision — a driver
    restates the outcome under an axiom's name, an option is rejected for a
    reason that reaches only part of it, or a claimed consequence does not
    follow. Required sections show that reasoning was written down, not that it
    holds.
*   **Unbounded demands:** A reviewer can always produce one more case. Where
    nothing states what a mechanism is given and who relies on its result, each
    reviewer measures it against whatever it can imagine, each finding is
    answered with more mechanism, and each fix feeds the next pass. Such a
    review ends when the claim is bounded, not when the mechanism grows
    stronger.

What discretionary review process and evaluation rubric enforce semantic
governance continuously across transitions at a per-pass cost that follows the
transition's blast radius, and converge on their own, without relying on
subjective "review harder" exhortations?

## Decision drivers

*   **Self-contained present state and preserved history (`governance`):** Keep
    what stands on disk locally readable and internally consistent for a reader
    who holds no authoring history, at every mainline transition.
*   **Stratified commitment (`governance`):** Delegate closed syntactic and
    runtime checks to deterministic executors, focus discretionary review on
    semantic layer boundaries and modality rules, and state the review gates
    themselves as objective predicates.
*   **Canonical authority (`governance`):** Eliminate duplicated commitments,
    schema transcriptions, derivable clauses, and historical scar prose across
    layers and derived entrypoints.
*   **Boundary-aligned autonomy (`governance`):** Catch silent value bindings,
    boundary shifts, and modality trade-offs so they escalate to the principal,
    while letting fixes within settled boundaries proceed autonomously. A demand
    that a commitment reach further than it states is such a shift, settled once
    where the commitment is stated.
*   **Self-hosted governance (`governance`):** Express the review protocol
    within the governance specification and hold governance changes to it like
    any other change.
*   **Proportionate assurance (`engineering`):** Keep the effort of each review
    pass proportional to the transition's blast radius rather than to repository
    size, keep the passes and the mechanism built in answer to them proportional
    to cases that can occur and to who would be worse off, and state what review
    leaves unchecked.
*   **Evidence matched to the claim (`engineering`):** Judge a rule by what
    independent reviewers catch under it: a rule changed after a defect slipped
    through can read well, pass review, and still miss that defect.

## Considered options

*   **Mechanical compliance checks and author self-check alone:** Rely on CI
    test suites, linters, and the authoring contributor or agent reviewing its
    own diff in-session.
*   **Ad-hoc peer review without a fixed falsification rubric:** Require a
    second reviewer or subagent to inspect diffs using open-ended judgment.
*   **Per-directory procedural checklists or whole-repository sweeps per
    commit:** Enumerate separate multi-point checklists per directory role or
    re-audit the entire repository corpus on every transition.
*   **Cold-start four-test review with an open demand for further cases, held in
    check by a cap on passes, a severity scale, or a reviewer that remembers
    earlier passes:** Let review ask for any further case a reviewer can
    produce, and limit the loop from outside.
*   **Context-isolated ("cold-start") blast-radius review across four
    falsification tests (`Conformance`, `Consistency`, `Sufficiency`,
    `Necessity`), grounded in stated commitments and iterated to closed finding
    disposition.**

## Decision outcome

Chosen option: **Context-isolated cold-start blast-radius review across four
falsification tests, grounded in stated commitments and iterated to closed
finding disposition**, realized as follows:

1.  **Cold-start isolation and blast-radius scope:** Every commit proposed for
    mainline that modifies a path in the outermost system is reviewed before
    landing by a reviewer that holds only what is on disk and reports whatever
    else reached it, is started by a request that names the transition, where
    its tree is, and the review rules and says nothing of what to examine, takes
    its scope from the diff and the routing entrypoints of every system that
    contains what the diff touches rather than from the author, and states what
    it left unchecked; each system's entrypoint routes to every `Intention` and
    `Declaration` document of that system, and a nested system's also to the
    entrypoint of the system around it.
2.  **Four falsification tests:** Every repository role is held to the same four
    tests: `Conformance` to `Declaration` and `Intention`, `Consistency` of what
    stands on disk, `Sufficiency` of declared cases, grounds, and tests, and
    `Necessity` of everything present, including whether what a specification
    says of a component is relied on from outside it and whether what code
    builds in defence goes beyond what is committed.
3.  **Review against the contract:** Review tests a mechanism against its
    contract: what it is given, what it promises, and who relies on the promise.
    A case it cannot be given is not a counterexample. A reviewer who thinks the
    contract is too narrow says so once, as a question, and the question is
    settled by writing the contract down, not by handling the case.
4.  **Closed finding disposition and convergence:** Every finding closes under
    one of a closed set of dispositions: the author settles what lies within
    settled boundaries and reports each closure made without an edit, and value
    bindings and boundary or modality trade-offs go to the principal. Review
    repeats after every edit, over what the edit touches, until a pass needs
    none. A kind of finding that returns after an edit closed it is settled as a
    question about the contract before the mechanism is edited again, and the
    author reports how many passes ran and what each raised.
5.  **Replay of escaped defects:** A rule changed because a defect escaped
    review is tested against that defect, by a reviewer not told of it, before
    it lands.

### Positive consequences

*   Cold-start isolation operationalizes bounded-context readability: a reviewer
    holding only what is on disk cannot supply an assumption that lives only in
    the author's head, so the gap it leaves is open to a conformance,
    consistency, or sufficiency finding rather than being filled in silently.
*   Deriving scope from the diff, with the routing entrypoints of the systems it
    touches reaching every `Intention` and `Declaration` document that binds
    them, keeps each pass proportional to the transition's blast radius,
    following depth rather than the breadth of the repository, without an
    author-selected file list.
*   Review does not wait on the automated checks: each gates landing on its own,
    so a reviewer limited to reading still follows the blast radius and states
    which checks it did not run.
*   A commit that modifies no path in the outermost system, as in a repository
    that holds more than that system, owes no review: the rules govern a system,
    and such a commit changes nothing they govern.
*   Four tests shared by every repository role replace per-directory checklists,
    with a named test for over-specification (`Necessity`) and for silent
    boundary, ground, or test omissions (`Sufficiency`), and re-reviewing after
    every edit until a pass is followed by none means no fix lands unreviewed.
*   Asking what outside a component relies on a requirement gives `Necessity` a
    reference point the specification cannot supply: a requirement already
    written reads as a commitment.
*   A contract that is written down answers a line of findings for every later
    reviewer: the answer stands in the tree, and a case outside it closes by
    citing it.
*   A request that says nothing of what to examine can neither steer a reviewer
    toward cases nor shield a decision from it: what limits review has to stand
    in the tree.
*   Because the reviewer reports whatever else reached it, by whatever route,
    authoring context that no request shows comes to light: what launches a
    reviewer can hand it such context, and only the reviewer can tell.
*   Reporting closures made without an edit puts a second reader on the author's
    refutations, and replaying an escaped defect tests a changed rule against
    the case that prompted it.
*   Because every such commit is reviewed, a reviewer checks any claim that an
    edit is mechanical, whether that a specification edit needs no ADR or that a
    Layer 3 commit needs no Change record.

### Negative consequences

*   Running independent cold-start review passes across multi-round fixes still
    adds review latency and compute/human cost compared to single-pass author
    checks, and nothing caps the number of passes: a commitment that stays
    unsettled reaches the principal as a question, earlier and more often than a
    silent loop would.
*   Inductive per-commit scoping does not surface latent drift outside the
    transition's blast radius, and what the author closes without an edit
    reaches the principal only in the closure report.
*   Testing a record's grounds is weighed judgment: it exposes some conclusions
    that lack stated support, different reviewers expose different ones, and it
    cannot establish that the stated grounds are true or that the options were
    genuinely weighed.
*   A reviewer can report a property together with its mechanism; the author's
    closure decides.
*   A reviewer that cannot show where a case originates asks instead of filing,
    so a real defect can surface one pass later; and whether a finding returns
    on the same commitment and the same mechanism is the author's judgment,
    which no mechanical check decides.
*   What the author reports to the principal, what the principal rules without
    an edit, and whether a replay ran leave no trace in the repository beyond
    what an ADR states, so they rest on the author and the principal, and a
    later review can raise the same finding again; that is the accepted price of
    keeping review bookkeeping out of the preserved record.
*   A review judges what it can see when it runs: a transition rebased without
    conflict onto a mainline that has moved lands on a base it was not reviewed
    against, and two transitions that each passed can disagree once both have
    landed.

## Pros and cons of the options

### Mechanical checks and author self-check alone

*   Good, because zero extra review pass or context setup is required.
*   Bad, because shared authoring context masks unstated assumptions, silent
    boundary crossings, and untested specification contradictions.

### Ad-hoc peer review without a fixed rubric

*   Good, because a fresh reader avoids the author's session bias.
*   Bad, because unfocused review gravitates toward surface prose nits while
    missing modality misclassifications, cross-file contradictions, and missing
    boundary escalations.

### Per-directory checklists or whole-repository sweeps per commit

*   Good, because concrete folder checklists name common errors and full sweeps
    compare every file pair directly.
*   Bad, because directory-specific lists restate shared commitments once per
    directory and drift apart, and whole-repository sweeps scale with total
    repository size rather than transition blast radius.

### Open demand for further cases under a pass cap, severity scale, or memory

*   Good, because a cap bounds the rounds mechanically, and a reviewer that
    remembers does not repeat what was declined.
*   Bad, because the claim stays unbounded: mechanism still accumulates up to
    the cap, a severity without stated stakes is the reviewer's guess, and a
    reviewer that remembers gives up the independence that cold start exists
    for.

### Grounded cold-start blast-radius four-test review iterated to convergence

*   Good, because context isolation, reviewer-routed blast-radius scoping,
    findings grounded in stated commitments, closed dispositions, and four tests
    (`Conformance`, `Consistency`, `Sufficiency`, `Necessity`) cover every
    repository role with each pass proportional to the transition's blast
    radius, and a line of findings ends when its contract is written down.
*   Bad, because convergence across non-trivial transitions takes several
    passes, and grounding a finding and braking a recurrence rest on the
    reviewer's and the author's discipline.
