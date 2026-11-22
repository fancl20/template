# Separate intention, declaration, and imperative across two bridges at every level

*   Status: accepted
*   Date: 2026-11-22
*   Intents: [governance](../intent/governance.md)
*   Specs: [governance](../specs/governance.md)

[TOC]

## Context and problem statement

Under the [governance intent](../intent/governance.md), a repository coordinates
principals, discretionary agents, and mechanical executors across deductive
boundaries and empirical behavior, governed by canonical authority,
self-contained present state with preserved history, stratified commitment,
boundary-aligned autonomy, self-hosted governance, and scale-invariant form.

Executable code provides canonical authority for concrete mechanisms yet erases
rejected boundaries and falsified candidates, and cannot separate binding
invariants from incidental implementation details. Conversely, unstructured or
poorly stratified documentation fails in predictable ways:

*   When boundary decisions capture detail they do not decide, such as
    heuristics or parameters, routine change forces partial amendment chains
    that break self-contained present state.
*   When qualitative framing and testable contracts share flat prose, open
    trade-offs masquerade as mechanical rules or concrete practices leak upward
    into intent.
*   When concrete mechanism plans are frozen prior to execution, empirical work
    violates stratified commitment by fixing execution-dependent behavior before
    observation.
*   When all transitions share a single undifferentiated log, long-lived
    boundary rationales become buried inside high-frequency mechanism changes.

None of these failures depends on size: each holds for a part of a system as it
holds for the whole, and since a system changes scale, an answer for one has to
serve for the other. An architecture that stops at the level of the whole fails
in two further ways:

*   When every boundary inside every part of a system is declared, decided, and
    recorded at the level of the whole, the decisions that shape the whole are
    buried among those inside each part, and work on one part is routed through
    the contracts of all the others.
*   When the rules name fixed locations in one repository, governing a part in
    its own right, or a project that does not sit at a repository root, takes a
    rewritten copy of the rules, and rewritten copies drift apart.

What artifact architecture satisfies all six governance axioms across regulated
domains, the governance framework itself, and a system together with its parts?

## Decision drivers

*   **Canonical authority:** Give each value framing, boundary contract, and
    concrete mechanism one authoritative home while keeping entrypoints and
    compliance checks subordinate to it, and state the rules themselves once,
    however many parts of a system are governed in their own right.
*   **Self-contained present state and preserved history:** Keep present intent,
    contracts, and code complete and mutually consistent at every accepted
    mainline state without citing or replaying history, while preserving
    rejected options and falsified experiments separately. Keep what binds a
    part of a system readable under bounded context from the part and what
    encloses it.
*   **Stratified commitment:** Separate qualitative framing that boundaries can
    be evaluated against, deterministic contracts, and executable mechanisms
    into forms matched to each, and record each transition between them in a
    form matched to its kind: a boundary decision as precedent that later
    decisions consult, kept whole and current, and an empirical realization as
    evidence that binds nothing later.
*   **Boundary-aligned autonomy:** Gate value and boundary shifts on principal
    alignment while enabling autonomous realization under deterministic
    verification, for a system as a whole and inside each of its parts.
*   **Self-hosted governance:** Express and evolve governance itself within the
    chosen artifact architecture.
*   **Scale-invariant form:** Give a part that is governed in its own right the
    whole architecture, layers and bridges, in place, so that it is a whole in
    small and a system changes scale without changing form.
*   **Established conventions (unanchored):** Build on widely used external
    conventions for normative keywords, decision-record structure, style, and
    commit messages instead of defining local ones.

## Considered options

*   **Code and version-control history alone:** Keep all rationale in commit
    logs and inline comments, with no separate intent, contract, or transition
    artifacts.
*   **Two living layers (`Declaration` and `Imperative`) with `ADRs` and commit
    logs:** Maintain specifications and code bridged by ADRs, folding intent
    into specifications and relying on commit logs for realization history.
*   **Append-only specification stream:** Publish numbered specifications that
    amend earlier specifications through `Updates` chains.
*   **Three living state layers (`Intention`, `Declaration`, `Imperative`) with
    one unified transition log:** Separate the three state strata, recording
    both boundary decisions and empirical realizations in a single chronological
    record stream.
*   **Three living state layers (`Intention`, `Declaration`, `Imperative`)
    connected by two distinct transition bridges (`ADR` and `Change`), for the
    repository as one governed unit:** Declare parts as components in the
    specifications of the whole, and keep every decision and record at its
    level.
*   **Those layers and bridges, with a separate repository for each governed
    part:** Give each part its own repository under its own copy of the rules,
    and join the repositories as external dependencies.
*   **Those layers and bridges, with a central tree of documents that mirrors
    the parts:** Keep every document in one place, arranged by part, apart from
    the code of the parts.
*   **Those layers and bridges, with nested living state and records at the
    top:** Let a part hold its own `Intention` and `Declaration` in place, and
    keep every `ADR` and `Change` in the outermost unit.
*   **Three living state layers (`Intention`, `Declaration`, `Imperative`)
    connected by two distinct transition bridges (`ADR` and `Change`), in place
    at every level of a system.**

## Decision outcome

Chosen option: **Three living state layers connected by two distinct transition
bridges, in place at every level of a system**, realized as follows:

1.  **The unit is a system:** The rules govern a system, a directory with
    everything under it, and are stated once, relative to the root of whichever
    system they are applied to, and documents link to one another by relative
    path, so that no link inside a system depends on where its root is. The
    repository holds an outermost system, and the rules live there.
2.  **Three living state layers, separated into distinct artifacts, edited in
    place, and free of historical bridge citations:**
    *   **Intention** holds strictly upstream, non-normative framing that
        boundaries can be evaluated against.
    *   **Declaration** holds rule-deterministic specifications stating only
        what boundary decisions fix: of a component, what something outside it
        relies on and which shared state or external authorities it may read or
        mutate, not how it works inside. Specifications are grounded in explicit
        `Intention` domains and verified by compliance checks that defer to the
        specification as canonical authority.
    *   **Imperative** holds executable source, build, and verification code —
        the sole canonical representation of concrete mechanisms.
3.  **Two immutable transition bridges matched to distinct lifecycles:**
    *   **ADR (`Intention -> Declaration`)** records discretionary boundary
        precedents, each holding only what its decision turns on and naming the
        `Intention` domains it applies and the `Declaration` specifications it
        binds. Novel boundary choices and explicit `Declaration` escalation
        gates pause for principal alignment, and accepted and declined decisions
        both remain discoverable per specification. Changing an existing
        decision supersedes the earlier ADR in full, and removing one retires
        it.
    *   **Change (`Declaration -> Imperative`)** records what was built or tried
        and the verification or falsifying evidence for it. `Change` records
        co-evolve with empirical work, do not wrap pure `Intention` or
        `Declaration` updates, and do not establish architectural precedent.
4.  **External and derived artifacts outside governed state:** External
    conventions adopted for normative keywords, record structure, style, and
    commit messages, and derived human/agent entrypoints, sit outside the three
    governed state layers and define no independent rules.
5.  **Self-hosted governance:** Governance framing (`Intention`) and contracts
    (`Declaration`) inhabit the same layers and bridges as regulated domains.
6.  **A part may be a system:** A part of a system's `Imperative` layer may be
    governed in place as a nested system with its own layers, bridges, and
    entrypoints, once the `Declaration` of the system around it declares what
    the part is for, where it is, and the contract it meets. The `Intention` and
    `Declaration` of every enclosing system bind a nested system, which may add
    to them and narrow them and may not contradict them. Documents outside a
    nested system do not reference its documents or its records, and two parts
    meet only through what the system around both declares.
7.  **Lowest home:** Each intent, each specification clause, and each record
    lives in the innermost system that contains everything it concerns: a
    `Change` where its realization is contained, an `ADR` where the
    specification it binds lives. No record binds or supersedes across systems,
    so a decision that moves is retired or superseded where it leaves and
    decided anew where it arrives.

### Positive consequences

*   Mechanism and parameter tuning touch only `Imperative` code and a `Change`
    record, while `Declaration` updates land with their `ADR` precedent alone;
    neither they nor pure `Intention` updates carry a redundant `Change`
    wrapper.
*   Living `Intention`, `Declaration`, and `Imperative` artifacts stand complete
    at `HEAD` without citing or replaying `ADRs` or `Changes`.
*   Separating `ADRs` from non-precedential `Changes` bounds qualitative gates
    through accepted and declined precedents per specification and keeps the
    boundary rationale still in force apart from realization history.
*   An `ADR` that holds only what its decision turns on is superseded when the
    reasoning moves, not when a detail it never decided changes.
*   How a component works inside, where it runs, and how it enforces its
    boundaries change without a `Declaration` edit or an `ADR` in the system
    that declares it; a design for the inside that is written down before the
    code exists is a proposed `Change`.
*   The rules are one text that applies at any directory as it stands, so
    neither a governed part nor a project placed below a repository root needs a
    rewritten copy.
*   What the system around a part declares about it serves the part as its given
    purpose and constraint, while the inside of the part is decided, recorded,
    and read inside it; the decisions that shape the whole are not interleaved
    with those inside each part, and work on a part reads the chain from the
    outermost system down to it rather than the breadth of the repository.
*   A record that concerns several parts stays above them, so no transition that
    crosses parts is forced into the history of one.
*   A part has the form of a whole, so a system can be divided, or taken into a
    larger one, without converting its documents or its records to another
    scheme.
*   A repository without a nested system reads its rules as one governed unit:
    nesting is declared, never required, and a part becomes a system only by a
    decision of the system around it.

### Negative consequences

*   Contributors and agents must classify work across layers upfront and pause
    whenever novel boundary reasoning or a `Declaration` escalation trigger
    requires principal alignment.
*   An `ADR` does not show the rule it shaped: the specification holds the
    current shape, and an earlier one is found only in version-control history.
*   A dependency that one component adopts for its own use passes no principal
    gate: it shows in `Change` records and in the code.
*   Telling what is relied on from outside from the mechanism that provides it
    is a weighed judgment that no mechanical check decides.
*   Structure can be reorganized and records cannot: a nested system keeps its
    records for good, so it can be moved as a whole and not dissolved in place,
    and one that has lost its living state remains as the home of its records.
*   Where a `Change` is recorded follows what its commit touched, so the records
    of a part are not the full history of what changed it; version control holds
    that history.
*   A decision that moves between systems is decided anew, and its rationale is
    restated rather than carried by supersession.
*   Which system a rule belongs to, and whether the `Declaration` of a part
    contradicts what encloses it, are weighed judgments that no mechanical check
    decides.
*   Every level adds its documents to what work inside it has to read, and a
    boundary declared inside a part becomes a decision for the principal where
    undeclared structure was free.

## Pros and cons of the options

### Code and version-control history alone

*   Good, because concrete behavior has zero prose duplication.
*   Bad, because rejected boundaries and unmerged falsified experiments are
    lost, and invariants cannot be distinguished from incidental code details.

### Two living layers with ADRs and commit logs

*   Good, because ADRs and specifications capture boundary contracts with fewer
    record types.
*   Bad, because folding `Intention` into specifications mixes open trade-off
    axioms with normative rules, and commit logs omit unmerged falsified
    experiments.

### Append-only specification stream

*   Good, because RFC 2119 modality separates invariants from implementation
    freedom.
*   Bad, because `Updates` patch chains require historical replay to reconstruct
    present state.

### Three state layers with one unified transition log

*   Good, because one transition schema is simpler to learn and to check.
*   Bad, because one schema and lifecycle cannot fit both a precedent, which the
    principal rules on and which stays in force until superseded as a whole or
    retired, and a realization, which lands autonomously and binds nothing
    later; mixing them also obscures which boundary rationales remain active.

### Three state layers with ADR and Change bridges for one governed unit

*   Good, because each living layer and each transition bridge matches one
    epistemic role and lifecycle, and every role has one place.
*   Bad, because the insides of parts are declared and recorded beside the
    boundaries of the whole, reading grows with the repository, and the rules
    cannot be applied anywhere else without a rewritten copy.

### Those layers and bridges with a separate repository for each part

*   Good, because the rules apply to each repository as they stand, and the
    records of each part move with it.
*   Bad, because every repository carries its own copy of the rules, what the
    whole values and declares does not bind its parts, and a transition that
    crosses parts cannot land as one consistent state.

### Those layers and bridges with a central tree of documents

*   Good, because a part of any shape can have documents of its own, and
    reorganizing code leaves the documents where they are.
*   Bad, because the arrangement of the documents states the structure a second
    time beside the code, and a governed part is arranged differently from a
    governed repository, so the rules have to be stated for both and neither can
    become the other as it stands.

### Those layers and bridges with nested living state and records at the top

*   Good, because records keep one sequence and one place however the parts are
    reorganized, and no record needs a rule for its level.
*   Bad, because the decisions inside every part share one sequence with those
    that shape the whole, which buries each among the others, and a part is then
    not a whole in small: it cannot be lifted out of a system, or taken into
    one, with its records.

### Three state layers with ADR and Change bridges at every level

*   Good, because each living layer and each transition bridge matches one
    epistemic role and lifecycle.
*   Good, because self-hosted governance grounds bootstrap and future workflow
    evolution inside the framework itself.
*   Good, because one statement of the rules governs the whole and every part,
    and a part has the form of a whole, so the architecture survives a change of
    scale.
*   Good, because the system around a part is at once its upstream and the only
    thing outside it that its inside answers to, and one rule finds the home of
    each commitment and record.
*   Bad, because maintaining discipline across three layers and two bridges
    requires review and automated compliance checks.
*   Bad, because records tied to a place cannot follow a reorganization, and
    placement and consistency across levels are judgments that no mechanical
    check decides.
