# Enforce continuous governance through independent review held to a contract

*   Status: accepted
*   Date: 2026-12-10
*   Intents: [governance](../intent/governance.md),
    [engineering](../intent/engineering.md)
*   Specs: [governance](../specs/governance.md)
*   Supersedes:
    [ADR-0001](0001-enforce-continuous-governance-through-cold-start-review.md)

[TOC]

## Context and problem statement

Under the [governance intent](../intent/governance.md), repository commitments
span qualitative value priorities, deterministic boundary predicates, and
empirical mechanisms, maintained by principals, discretionary agents under
bounded context, and mechanical executors. Under the
[engineering intent](../intent/engineering.md), checking those commitments draws
on limited effort, and a claim about how a rule behaves that reasoning cannot
settle is settled by observing it exercised.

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

A review that answers these has to be stated somewhere, and where it is stated
decides how it changes. A procedure that an agent carries out decides what is
done as code does: it is a mechanism written as text. Stated in the
specification from end to end, a review protocol adds a sixth failure mode:

*   **Mechanism written as boundary:** How a reviewer is kept free of its
    author's context, how it finds what to read, which questions make a test
    bite, and when an author stops answering cases are matters of how a review
    is carried out. They depend on who carries it out, and they are learned by
    watching reviews. Stated as boundary predicates, each such lesson needs a
    decision record and the principal, the wording of the specification follows
    what its reviewers can carry out rather than what a review establishes, and
    a system cannot tune its review without amending the rules that govern it.

What discretionary review, held to what contract and realized where, enforces
semantic governance continuously across transitions at a per-pass cost that
follows the transition's blast radius, and converges on its own, without relying
on subjective "review harder" exhortations?

## Decision drivers

*   **Self-contained present state and preserved history (`governance`):** Keep
    what stands on disk locally readable and internally consistent for a reader
    who holds no authoring history, at every mainline transition.
*   **Stratified commitment (`governance`):** Delegate closed syntactic and
    runtime checks to deterministic executors, focus discretionary review on
    semantic layer boundaries and modality rules, state the review gates
    themselves as objective predicates, and realize how a reviewer or an author
    meets them, which observing reviews settles, within those predicates. Weigh
    a decision's grounds against the value priorities as established precedents
    have read them: where the words of an axiom admit more than one reading, a
    decision states the one it rests on, and later decisions and reviews take it
    as read.
*   **Canonical authority (`governance`):** Eliminate duplicated commitments,
    schema transcriptions, derivable clauses, and historical scar prose across
    layers and derived entrypoints.
*   **Boundary-aligned autonomy (`governance`):** Catch silent value bindings,
    boundary shifts, and modality trade-offs so they escalate to the principal,
    while letting fixes within settled boundaries proceed autonomously. A demand
    that a commitment reach further than it states is such a shift, settled once
    where the commitment is stated; tuning how a review is carried out, within
    what it establishes, is realization within settled boundaries, as a change
    to code that checks compliance is.
*   **Deterministic verification, as read here (`governance`):** The
    deterministic verification that Boundary-aligned autonomy names is
    verification against the predicates in which the specification states the
    settled boundaries, whether an executor or a discretionary agent carries it
    out: who carries a mechanism out does not decide who may change it.
*   **Self-hosted governance (`governance`):** Give governance the artifact
    architecture of the domains it regulates: declare what a review establishes
    in the governance specification, realize how it is carried out in Layer 3,
    and hold a change to either like any other change of its layer.
*   **Proportionate assurance (`engineering`):** Keep the effort of each review
    pass proportional to the transition's blast radius rather than to repository
    size, keep the passes and the mechanism built in answer to them proportional
    to cases that can occur and to who would be worse off, and state what review
    leaves unchecked.
*   **Evidence matched to the claim (`engineering`):** Judge a rule by what
    independent reviewers catch under it: a rule changed after a defect slipped
    through can read well, pass review, and still miss that defect. Judge a
    procedure or a prompt as code is judged, by exercising it: text that reads
    well can still fail to produce what it is written for.

## Considered options

*   **Mechanical compliance checks and author self-check alone:** Rely on CI
    test suites, linters, and the authoring contributor or agent reviewing its
    own diff in-session.
*   **Ad-hoc peer review without a fixed falsification rubric:** Require a
    second reviewer or subagent to inspect diffs using open-ended judgment.
*   **Per-directory procedural checklists or whole-repository sweeps per
    commit:** Enumerate separate multi-point checklists per directory role or
    re-audit the entire repository corpus on every transition.
*   **Independent four-test review with an open demand for further cases, held
    in check by a cap on passes, a severity scale, or a reviewer that remembers
    earlier passes:** Let review ask for any further case a reviewer can
    produce, and limit the loop from outside.
*   **Grounded independent four-test review with its whole protocol written into
    the governance specification:** State how a pass is started, conducted, and
    answered as boundary predicates, beside what a review establishes.
*   **Independent blast-radius review across four falsification tests
    (`Conformance`, `Consistency`, `Sufficiency`, `Necessity`), grounded in
    stated commitments and iterated to closed finding disposition, declared as a
    contract and realized by a Layer 3 mechanism.**

## Decision outcome

Chosen option: **Independent blast-radius review across four falsification
tests, grounded in stated commitments and iterated to closed finding
disposition, declared as a contract and realized by a Layer 3 mechanism**,
realized as follows:

1.  **Independence and blast-radius scope:** Every commit proposed for mainline
    that modifies a path in the outermost system is reviewed before landing by a
    review that rests on what the repository holds and draws on nothing its
    author holds outside it, takes what it examines from the transition and the
    tree rather than from the author, covers what the transition changes and
    what depends on it, and states what it left unchecked; each system's
    entrypoint routes to every `Intention` and `Declaration` document of that
    system, and a nested system's also to the entrypoint of the system around
    it. For a review, what the repository holds is the transition, the tree it
    produces, and the commits it descends from. What else a working copy
    retains, such as the earlier drafts in one that was amended after a pass, is
    its author's context: a reviewer that can compare drafts sees what an
    earlier pass caused. Keeping it from a reviewer costs the author a clean
    copy for each pass.
2.  **Four falsification tests:** Every repository role is held to the same four
    tests: `Conformance` to `Declaration` and `Intention`, `Consistency` of what
    stands on disk, `Sufficiency` of declared cases, grounds, and exercises, and
    `Necessity` of everything present, including whether what a specification
    says of a component is relied on from outside it and whether what code
    builds in defence goes beyond what is committed. An axiom whose words admit
    more than one reading is read as the accepted decision records that declare
    its intent state it, and a record may state such a reading among its
    drivers. The reading applies in the system of the record that states it and
    in the systems nested there, which the intent binds as that system reads it,
    and in no other: a decision in a system around it, or in another part of
    that system, may not cite the record, and a review there is not routed to
    it.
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
    author reports whatever a pass drew on beyond the repository, how many
    passes ran, and what each raised.
5.  **Replay of escaped defects:** A rule or a mechanism of review changed
    because a defect escaped review is tested against that defect, by a reviewer
    not told of it, before it lands. The replay is conducted under the change
    also where the transition that carried the defect itself wrote the text now
    changed, as when a fix to the review mechanism replays a transition that
    changed it: the changed text is then placed beside the tree, and a replay
    places no other text there. What may accompany the repository in a pass is
    part of what independence promises, so the specification states it; how a
    replay is built within that stays with the mechanism, which changes without
    the principal.
6.  **Contract and mechanism:** The governance specification declares what a
    review establishes, as items 1 to 5 state it. How a pass is started and kept
    free of its author's context, how it finds what to read, the questions it
    asks under each test, how a case is shown, how an author sorts and answers
    what a pass raises, and how a replay is built are a Layer 3 mechanism, which
    the specification declares as one component of the outermost system: a
    transition is reviewed once, as a commit of the whole, whatever systems it
    touches. The mechanism changes as Layer 3 changes: within the contract,
    without the principal, and with its passes started, conducted, and answered
    as it directed before the change, so that no change sets the terms of its
    own review.
7.  **Mechanisms and their evidence:** Code, scripts, prompts, and procedures in
    Layer 3 are mechanisms: text that is carried out, whether a mechanical
    executor runs it as written or a discretionary agent acts on what it reads.
    What such an agent does follows the words it reads, so an edit that adds,
    removes, or rewords what a mechanism directs it to do changes how the
    mechanism behaves. A transition that adds a mechanism or changes how one
    behaves carries an exercise that fails when the claimed behavior is mutated:
    a test for what a mechanical executor runs, and a replay, a planted case, or
    an evaluation, with its outcome on record, for what a discretionary agent
    carries out.
8.  **Applied to this decision:** The split was exercised before it was
    accepted, as item 7 asks of a mechanism. Planted transitions were replayed
    under the specification as it stood and under the contract with its
    mechanism, by agents told nothing of what was planted, with the measures and
    the rule for reading them fixed before each set of runs. Where the planted
    specification stated who is trusted, the reviewers under each raised every
    planted defect, and none raised a finding that defends against a case that
    model excludes. Where it did not, a reviewer under each raised such cases as
    boundary questions and demanded no defence, and the one under the mechanism
    asked who is trusted. Of authors answering one fixed review of such cases,
    both under the mechanism put to the principal that the specification state
    who is trusted; neither of two under the prior text did, and neither of two
    under the mechanism without its direction that a contract can be stated
    instead of a case handled. One of the last two offered to state what one
    term of the specification covers; the line between that and stating who is
    trusted was drawn by the author of the exercise, and drawn more loosely that
    group scores one of two. No author added mechanism for such a case. The runs
    are few: they show a direction and no rate, and they do not cover what was
    written into the mechanism after them.

### Positive consequences

*   Independence operationalizes bounded-context readability: a review that
    rests only on what is on disk cannot supply an assumption that lives only in
    the author's head, so the gap it leaves is open to a conformance,
    consistency, or sufficiency finding rather than being filled in silently.
*   Taking scope from the transition and the tree, with the routing entrypoints
    of the systems it touches reaching every `Intention` and `Declaration`
    document that binds them, keeps each pass proportional to the transition's
    blast radius, following depth rather than the breadth of the repository,
    without an author-selected file list.
*   Review does not wait on the automated checks: each gates landing on its own,
    so a reviewer limited to reading still follows the blast radius and states
    which checks it did not run.
*   A commit that modifies no path in the outermost system, as in a repository
    that holds more than that system, owes no review: the rules govern a system,
    and such a commit changes nothing they govern.
*   Four tests shared by every repository role replace per-directory checklists,
    with a named test for over-specification (`Necessity`) and for silent
    boundary, ground, or exercise omissions (`Sufficiency`), and re-reviewing
    after every edit until a pass is followed by none means no fix lands
    unreviewed.
*   Asking what outside a component relies on a requirement gives `Necessity` a
    reference point the specification cannot supply: a requirement already
    written reads as a commitment.
*   A contract that is written down answers a line of findings for every later
    reviewer: the answer stands in the tree, and a case outside it closes by
    citing it.
*   A review that takes what it examines from the transition and the tree can be
    neither steered toward cases nor kept from a decision by its author: what
    limits review has to stand in the tree.
*   Because the author reports whatever a pass drew on beyond the repository, a
    lapse of independence reaches the principal rather than being absorbed.
*   Reporting closures made without an edit puts a second reader on the author's
    refutations, and replaying an escaped defect tests a changed rule against
    the case that prompted it.
*   Because every such commit is reviewed, a reviewer checks any claim that an
    edit is mechanical, whether that a specification edit needs no ADR or that a
    Layer 3 commit needs no Change record.
*   The specification states review as what holds of it for any reviewer, and
    how a given kind of reviewer is brought to that no longer shapes the wording
    of the rules.
*   A lesson about how reviewers or authors behave lands as a change to the
    mechanism, with the exercise that shows it, and needs neither a decision
    record nor the principal.
*   The outermost system tunes its mechanism to its domain, such as the cases
    its security model excludes, without amending the rules that govern it, and
    an author answering a review finds there that a contract can be stated
    instead of a case handled.
*   A procedure or a prompt changed without an exercise is open to the finding
    that code changed without a test is open to, and the replay of an escaped
    defect is one case of that rule.
*   A reading of the intent that a decision states stands where the next
    decision and the next review look for it, among the accepted records that
    declare that intent, and the intent itself stays general.

### Negative consequences

*   Running independent review passes across multi-round fixes still adds review
    latency and compute/human cost compared to single-pass author checks, and
    nothing caps the number of passes: a commitment that stays unsettled reaches
    the principal as a question, earlier and more often than a silent loop
    would.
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
    what an ADR, a Change record, or a commit message states, so they rest on
    the author and the principal, and a later review can raise the same finding
    again; that is the accepted price of keeping review bookkeeping out of the
    preserved record.
*   A review judges what it can see when it runs: a transition rebased without
    conflict onto a mainline that has moved lands on a base it was not reviewed
    against, and two transitions that each passed can disagree once both have
    landed.
*   The mechanism guards every other change and itself changes without the
    principal: a change that weakens it is held only by the contract, by review
    as the mechanism directed before the change, and by its exercise.
*   Contract and mechanism are two texts, and the mechanism can come to ask less
    or more than the contract requires; only the review of a change to either
    catches that.
*   What the mechanism says binds no one: a reviewer may leave a direction
    unread, and only the contract can be held against a review.
*   Independence stated as a property cannot be read off the result of a pass:
    it rests on how the pass was started, which the mechanism directs and the
    author reports.
*   An exercise of what agents carry out costs effort and varies from run to
    run: one run shows little, and several are expensive.
*   Whether a sentence states what a review establishes or how it is carried out
    is a judgment on which an author and a reviewer can differ.
*   A stated reading binds later decisions until the decision that set it is
    superseded, and whether the words of an axiom admit a reading is itself a
    judgment. A decision or a pass that rests on an axiom has the accepted
    records that declare its intent to look through.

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
    reviewer that remembers gives up the independence that review rests on.

### Grounded independent review with its whole protocol in the specification

*   Good, because every step of a review binds as a rule, and one document holds
    all of it.
*   Bad, because how a review is carried out is settled by watching reviews and
    differs with who carries it out: stated as boundary, each lesson needs a
    decision record and the principal, the rules follow their reviewers, and a
    system cannot tune its review without amending its governance.

### Grounded independent four-test review declared as a contract and realized in Layer 3

*   Good, because independence, blast-radius scoping, findings grounded in
    stated commitments, closed dispositions, and four tests (`Conformance`,
    `Consistency`, `Sufficiency`, `Necessity`) cover every repository role with
    each pass proportional to the transition's blast radius, a line of findings
    ends when its contract is written down, and what is learned about carrying
    out a review changes at the pace it is learned.
*   Bad, because convergence across non-trivial transitions takes several
    passes, grounding a finding and braking a recurrence rest on the reviewer's
    and the author's discipline, and the mechanism that carries that discipline
    changes without the principal.
