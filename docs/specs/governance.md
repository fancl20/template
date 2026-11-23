# Repository governance specification

This document is the normative **Declaration** of the repository's engineering
and documentation governance, grounded in the
[governance intent](../intent/governance.md) and the
[engineering intent](../intent/engineering.md).

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14
[RFC 2119](https://www.ietf.org/rfc/rfc2119.txt)
[RFC 8174](https://www.ietf.org/rfc/rfc8174.txt) when, and only when, they
appear in all capitals, as shown here.

[TOC]

## Repository partition and roles

This specification governs a **system**: a directory, its **root**, and every
path under it. The **outermost system** is the one whose `docs/specs/` holds
this specification and that lies inside no other system. In the rules below, a
path that begins with `docs/` is relative to a system's root, and a rule that
names one applies in each system to that path under its own root.

Every path in a system belongs to exactly one role:

*   `docs/intent/` — **Layer 1 (`Intention`)**: strictly upstream, non-normative
    documents defining domain models and reasoning axioms (the
    [governance intent](../intent/governance.md) in the outermost system, plus
    further intents as added).
*   `docs/adrs/` — **Bridge `1->2` (`ADR`)**: immutable architectural decision
    records (precedents) binding open `Intention` and practical context into
    closed `Declaration` boundaries across design discretion.
*   `docs/specs/` — **Layer 2 (`Declaration`)**: rule-deterministic RFC 2119
    specifications of entity definitions, component boundaries, contracts,
    invariants, and repository governance (this document in the outermost
    system, plus domain specifications as added, and any formal schema/interface
    paths explicitly designated as `Declaration` by a domain specification of
    the same system).
*   `docs/changes/` — **Bridge `2->3` (`Change`)**: immutable, non-precedential
    realization records capturing empirical Layer 3 (`Imperative`) design,
    candidate mechanisms, falsified experiments, and verification evidence
    within settled Layer 2 (`Declaration`) contracts.
*   **Outside governed state:** `docs/external/` (read-only imported third-party
    specifications and style guides), root `LICENSE` (imported license text),
    root `README.md` (derived human orientation), root `AGENTS.md` (derived
    agent routing entrypoint), and version-control metadata (`.gitignore`,
    `.gitmodules`, and `.gitkeep` in empty scaffold directories, including the
    directories above). Derived entrypoints MUST start with an H1 (`# `) title,
    MUST NOT contain uppercase RFC 2119 keywords, MUST NOT cite specific ADR or
    Change records, and MUST NOT reference or link to `docs/adrs/` or
    `docs/changes/`, and root `AGENTS.md` MUST exist in every system that holds
    a document under `docs/intent/` or `docs/specs/` and MUST route to every
    such document, by link or by directory, and in a nested system to the root
    `AGENTS.md` of the innermost system that encloses it.
*   **Layer 3 (`Imperative`)**: all remaining paths, such as source, build,
    continuous-integration, and test files (including any package-level
    documentation inside source trees). Layer 3 is the sole canonical
    representation for concrete policies, algorithms, heuristics, and tunable
    parameters; any automated compliance tests in Layer 3 defer to `docs/specs/`
    as canonical authority for the invariants they verify.

In the rules below, **governed living state** refers collectively to Layer 1
(`docs/intent/`), Layer 2 (`docs/specs/` and any domain-designated `Declaration`
schemas), and Layer 3 (`Imperative`).

### Nested systems

*   **Declaration:** A directory in a system's Layer 3 that holds its own
    `docs/intent/`, `docs/adrs/`, `docs/specs/`, or `docs/changes/` is a
    **nested system**, **enclosed** by every system that contains it, unless a
    specification of that system designates it as imported content or a test
    fixture. Every path has its role in the innermost system that contains it.
    While a nested system holds governed living state, a specification of the
    innermost system that encloses it MUST declare it as a component, stating
    what it is for, its root, and the contract it meets. A nested system MAY
    omit any of those four directories that would be empty, and its root MAY be
    moved together with every path under it, which deletes no record.
*   **Inheritance:** A nested system is bound by Layer 1 and Layer 2 of every
    system that encloses it: its own Layer 1 and Layer 2 MAY add to them and
    narrow them and MUST NOT contradict them.
*   **References:** A document outside `docs/external/` MUST NOT reference a
    path under the `docs/` of a system other than its own and those that enclose
    it, and a rule that bars a reference to a `docs/` directory bars it for the
    same directory of every enclosing system, except that Layer 1 and Layer 2 of
    an enclosing system are upstream of every document of a nested system, which
    MAY reference them.
*   **Lowest home:** An intent or a specification clause SHOULD be stated in the
    innermost system that contains everything it frames or constrains, and its
    ADRs are recorded there: `Specs:` and `Supersedes:` of an ADR MUST name only
    documents of its own system. A Change MUST be recorded in the innermost
    system that contains every Layer 3 path its realization modifies. A
    specification MAY link an intent of an enclosing system as its governing
    intent, and `Intents:` of an ADR and `Specs:` and `ADRs:` of a Change MAY
    name documents of an enclosing system. A decision that moves to another
    system MUST leave its own by retirement or supersession there and MUST be
    decided by a new ADR where it arrives, in the same mainline commit.

## Layer purity and modality invariants

### Intention invariants (`docs/intent/`)

Every document under `docs/intent/` MUST start with an H1 (`# `) title, a
non-empty context paragraph, `[TOC]` prior to the first H2, and two non-empty H2
sections in order:

1.  `## Domain model` — defines the irreducible primitives and environmental or
    epistemic conditions recognized by the domain (under closed-world semantics:
    concepts not introduced in the domain model do not exist in scope).
2.  `## Reasoning axioms` — states the mutually independent commitments used to
    derive downstream decisions consistently.

Every document under `docs/intent/` obeys two syntactic invariants and three
semantic framing defaults:

*   **Non-normative grammar:** Files under `docs/intent/` MUST NOT contain
    uppercase RFC 2119 keywords (`MUST`, `REQUIRED`, `SHALL`, `SHOULD`,
    `RECOMMENDED`, `MAY`, `OPTIONAL`).
*   **Upstream-erasure hygiene:** Files under `docs/intent/` MUST NOT link to or
    reference `docs/adrs/`, `docs/specs/`, designated `Declaration` schemas,
    `docs/changes/`, `docs/external/`, or Layer 3 paths, filenames, test
    identifiers, or CLI flags, and MUST NOT cite specific ADR or Change records.
*   **Closed-world positivity:** Domain primitives and reasoning axioms SHOULD
    be stated positively; negative lists of excluded concepts SHOULD NOT appear
    unless a domain boundary is intrinsically defined by negation.
*   **Mutual independence and coherent-opposite invariance:** Entries SHOULD be
    mutually independent (omitting clauses derivable from remaining entries),
    and each axiom's negation SHOULD represent a coherent alternative design
    rather than defective practice.
*   **Non-tautological generality:** Reasoning axioms SHOULD state general value
    priorities that admit multiple distinct downstream boundary designs, leaving
    concrete boundary trade-offs to `docs/adrs/`.

### Declaration invariants (`docs/specs/`)

*   Every Markdown file under `docs/specs/` MUST start with an H1 (`# `) title,
    MUST carry `[TOC]` prior to the first H2, MUST link before `[TOC]` to at
    least one governing `docs/intent/` document (`governance.md` MUST link
    `docs/intent/governance.md`), and MUST carry the RFC 2119 / RFC 8174
    boilerplate before `[TOC]`, using normative modality to separate invariants
    from implementation freedom:
    *   `MUST` / `MUST NOT` state absolute requirements: predicates at a
        component, schema/wire, or system boundary that hold unconditionally
        across all conforming states and executions, whether or not a mechanical
        check can decide them.
    *   `SHOULD` / `SHOULD NOT` state defaults that hold unless a weighed
        justification supports a departure; a system-wide or cross-component
        departure MUST be declared in `docs/specs/` through an `accepted` ADR
        (calibrated against `accepted` and `rejected` ADRs, promoting settled
        sub-cases to `MUST` / `MUST NOT`).
    *   `MAY` (or explicit delegation) grants permissions and hands
        implementation freedom — internal algorithms, heuristics, tunable
        parameters, and continuous quality or performance trade-offs — to Layer
        3 (`Imperative`), while qualitative design goals are recorded in
        `docs/adrs/`.
*   Specifications under `docs/specs/` MUST NOT link to `docs/adrs/` or
    `docs/changes/` or cite specific ADR or Change records (and domain
    specifications outside `governance.md` MUST NOT reference `docs/adrs/` or
    `docs/changes/` paths); specifications SHOULD define entities and component
    boundaries as black boxes, stating about a component only what it provides
    that something outside it relies on (another component, a consumer of its
    output, or an outcome an intent names) and which shared state or external
    authorities it may read or mutate, leaving internal architecture, runtime or
    hosting choices, and how the component enforces or implements those
    boundaries to Layer 3 (or to a nested system's own `docs/specs/` when the
    component is governed as a nested system), without restating `docs/intent/`
    value framing or copying what a schema, an interface, or Layer 3 already
    defines.

### Living-state editing invariants

*   Designated `Declaration` schema comments, Layer 3 source comments, and
    non-code Layer 3 files MUST NOT cite specific ADR or Change records or
    reference `docs/adrs/` or `docs/changes/` paths (automated compliance test
    code verifying those directories MAY reference them in test logic and
    fixtures).
*   Governed living-state prose and comments SHOULD be edited in place to
    describe current design without historical narration.
*   Markdown documents in governed living state and derived root entrypoints
    (root `README.md` and root `AGENTS.md`) MUST NOT describe unimplemented
    commands, interfaces, schemas, or behavior as current reality.

## Bridge triggers and lifecycle

### ADR requirements

Whenever a change modifies `docs/specs/` (or designated `Declaration` schemas)
outside mechanical typo, formatting, or broken-link fixes, or crosses an ADR
escalation trigger declared in `docs/specs/`, an ADR MUST be proposed to
establish (`Status: accepted`) or decline (`Status: rejected`) a precedent with
principal alignment (including when an update to `docs/intent/` alters
boundaries in Layer 2), and the change MUST NOT land on mainline before that ADR
is accepted. This specification declares the following triggers:

*   introducing, redrawing, or retiring subsystem or component-kind boundaries,
*   changing trust gates, authority boundaries, or security models,
*   adopting, replacing, or retiring cross-cutting external dependencies,
    imported specifications, languages, or shared wire/storage architectural
    models,
*   changing cross-cutting system, engineering, or governance invariants.

An ADR MUST NOT be created for Layer 3 policy tuning, heuristic adjustments,
timer/threshold changes, or internal code reorganization that leaves Layer 2
specifications and schemas unchanged.

Every active (`proposed` or `accepted`) ADR obeys two grounding rules:

*   **Intent grounding and bottom-up signal:** Whenever an active ADR cites one
    or more `docs/intent/` documents in `Intents:`, its body (after `[TOC]`)
    MUST link to each declared intent document and SHOULD ground the
    corresponding `Decision drivers` in those axioms, as the `Sufficiency` test
    of continuous review states. When a decision also or solely depends on local
    practical context or an emerging concern not covered by `docs/intent/`, the
    ADR MAY state explicit unanchored `Decision drivers` (omitting `Intents:`
    when no existing intent applies); when two or more active ADRs share the
    same unanchored driver, an update to `docs/intent/` MAY be proposed for
    principal alignment.
*   **Own discretion over imported specifications:** Once an ADR adopts an
    external specification under `docs/external/`, subsequent ADRs SHOULD record
    only choices that narrow, depart from, or bind open degrees of freedom left
    by that external specification.

### Change requirements

Mainline commits that modify Layer 3 paths MUST create or transition a Change
record to `Status: implemented`, except that Layer 3 commits MAY omit a Change
record when they perform purely mechanical maintenance (formatting, symbol/file
renames without behavioral changes, dependency patch or minor updates to
already-adopted dependencies, or comment/typo fixes) or fix a localized defect
or test so Layer 3 conforms to an already-declared Layer 2 invariant.

Mainline commits that do not modify Layer 3 paths MUST NOT create or transition
a Change record to `Status: implemented`.

### Mainline sequencing and authority gates

All lifecycle and commit invariants apply to commits on the repository's
accepted mainline branch that modify a path in the outermost system:

1.  **Principal-alignment gates:** Contributors and agents MUST NOT modify
    `docs/intent/`, `docs/specs/`, or designated `Declaration` schemas (outside
    mechanical typo, formatting, or broken-link fixes) or accept, reject,
    supersede, or retire an ADR without prior principal alignment (a draft ADR
    committed to seek it uses `Status: proposed`, after checking existing
    `accepted` and `rejected` ADRs matching `Specs:`). When a task conflicts
    with current Layer 2 contracts, work MUST pause to surface the conflict
    rather than violating the contract.
2.  **Supersession, incremental precedents, compaction, and retirement:**
    *   Replacing or altering what an earlier `accepted` ADR decided MUST
        supersede that ADR in full (`Supersedes:` / `Status: superseded by ...`)
        rather than leaving overridden clauses in an `accepted` ADR.
    *   A focused, orthogonal precedent on an existing specification (such as
        accepting or rejecting a candidate external dependency, or binding an
        open seam) MAY land first as its own small self-contained ADR naming the
        affected specification in `Specs:`; multiple related `accepted` ADRs on
        a specification MAY later be compacted with principal alignment into a
        consolidated `accepted` ADR that `Supersedes:` the constituent ADRs,
        while `rejected` ADRs remain as negative precedents.
    *   Removing everything an earlier `accepted` ADR decided, without
        replacement, MUST mark that ADR `Status: retired`; the ADR that records
        the removal does not supersede it.
3.  **Co-evolved Change realization:** A Change record MAY be drafted with
    `Status: proposed` or co-developed alongside Layer 3 implementation on a
    working branch as empirical results emerge. Before landing its resolution on
    mainline, the Change record MUST be edited in place to reflect the landed
    design, falsified candidates, and verification (`Status: implemented`), or
    the falsifying evidence for, or reason for abandoning, an unmerged
    experiment (`Status: rejected`).
4.  **Atomic landing and draft/rejection isolation:**
    *   Enacted ADR creations or status transitions (`accepted`,
        `superseded by ...`, or `retired`) MUST land atomically in the same
        mainline commit as their corresponding Layer 2 updates (and any
        accompanying Layer 1 updates).
    *   A mainline commit that leaves a record it creates or edits at
        `Status: proposed` or `Status: rejected` MUST NOT modify governed living
        state and MUST NOT mutate any `accepted` ADR (a mechanical broken-link
        update of an existing record is permitted in any commit and does not
        count as editing it, and governance-schema migrations of existing
        records are permitted during a governance-schema commit).
    *   Committed ADRs and Changes MUST NOT be deleted; an abandoned `proposed`
        record MUST transition to `Status: rejected`.

## Record formats and schemas

Record filenames MUST match `NNNN-kebab-case-slug.md` with contiguous four-digit
numbers starting at `0000` (`0000, 0001, ..., NNNN`) in separate namespaces for
`docs/adrs/` and `docs/changes/`. Where a system holds `docs/changes/`, the
directory MUST contain either an empty `.gitkeep` file (before any Change record
exists) or contiguous Change records starting at `0000` with `.gitkeep` removed.
Each record's `Status:` metadata bullet MUST serve as the sole representation of
status, and `docs/adrs/` and `docs/changes/` MUST NOT contain `README.md` index
files. A commit that removes a specification MUST drop it from the `Specs:` of
every record that names it, as a mechanical broken-link update.

### ADR schema

Every ADR under `docs/adrs/` MUST start with an H1 (`# `) title followed
immediately by metadata bullets in exact order, `[TOC]` prior to the first H2,
and five non-empty [MADR](https://adr.github.io/madr/) H2 sections in order:

*   `Status:` `proposed` | `accepted` | `rejected` |
    `superseded by [ADR-NNNN](NNNN-...)` *(comma-separated links when superseded
    by multiple ADRs)* | `retired`
*   `Date: YYYY-MM-DD` *(the day the ADR was accepted or rejected, or, while it
    is `proposed`, the day it was proposed; later `Status:` changes leave it)*
*   `Intents: [domain](../intent/domain.md)` *(OPTIONAL when resting solely on
    unanchored local drivers; comma-separated unique links to `docs/intent/`
    documents)*
*   `Specs: [domain](../specs/domain.md)` *(REQUIRED on every `accepted` ADR
    unless its decision removes every specification it binds; SHOULD be included
    on `proposed` or `rejected` ADRs targeting existing `docs/specs/` documents,
    omitted when proposing a new specification file not yet on mainline, and
    OPTIONAL on `superseded` or `retired` ADRs; comma-separated unique links to
    `docs/specs/` documents, which MUST exist at `HEAD`)*
*   `Supersedes: [ADR-MMMM](MMMM-...)` *(REQUIRED when proposing or accepting
    the replacement or compaction of one or more earlier ADRs, omitted
    otherwise; comma-separated unique links; every target MUST satisfy
    `MMMM < NNNN`. When an ADR has `Status: accepted`, `superseded by ...`, or
    `retired`, target `ADR-MMMM` MUST appear in its `Supersedes:` list if and
    only if this ADR appears in `ADR-MMMM`'s `Status: superseded by ...` list;
    when an ADR has `Status: proposed` or `rejected`, it MUST NOT appear in any
    ADR's `Status: superseded by ...` list)*
*   Sections in order: `## Context and problem statement`,
    `## Decision drivers`, `## Considered options`, `## Decision outcome`
    (containing non-empty `### Positive consequences` and
    `### Negative consequences`), and `## Pros and cons of the options`.

Active (`proposed` or `accepted`) ADRs MUST NOT reference Layer 3 source or test
paths, filenames, test identifiers, or CLI flags, MUST NOT reference or link to
`docs/changes/`, and SHOULD record only what their decisions turn on: a recorded
fact that could change without changing an ADR's reasoning belongs in
`docs/specs/` or Layer 3. An ADR's title and filename slug SHOULD name the
decision it holds as it stands, not the change from a record it supersedes; an
ADR that supersedes another without changing its subject MAY keep that ADR's
title and slug. An ADR's `Status:` MUST NOT change except from `proposed` to
`accepted` or `rejected` and from `accepted` to `superseded by ...` or
`retired`. Aside from those `Status:` transitions, factual/broken-link
corrections, or mechanical structural migrations when a governance update
changes this schema, an ADR that is no longer `proposed` MUST NOT be modified.

### Change schema

Every Change under `docs/changes/` MUST start with an H1 (`# `) title followed
immediately by metadata bullets in exact order, `[TOC]` prior to the first H2,
and five non-empty H2 sections in order:

*   `Status:` `proposed` | `implemented` | `rejected` (`rejected` preserves
    falsified Layer 3 experiments and abandoned proposals whose living-state
    changes were deliberately not landed)
*   `Date: YYYY-MM-DD` *(the day the Change was implemented or rejected, or,
    while it is `proposed`, the day it was proposed)*
*   `Specs: [domain](../specs/domain.md)` *(OPTIONAL; comma-separated unique
    links to `docs/specs/` documents realized or exercised by this Change, which
    MUST exist at `HEAD`)*
*   `ADRs: [ADR-NNNN](../adrs/NNNN-...)` *(OPTIONAL; comma-separated unique
    links to existing ADRs realized by this Change; every ADR cited on an
    `implemented` Change MUST have `Status: accepted`, `superseded by ...`, or
    `retired` at `HEAD`, never `proposed` or `rejected`)*
*   Sections in order:
    1.  `## Summary` — overview of the Layer 3 realization or experiment.
    2.  `## Motivation` — problem context, containing non-empty `### Goals` (and
        OPTIONAL non-empty `### Non-goals`).
    3.  `## Design` — mechanism and policy realization at component/algorithm
        level (SHOULD NOT transcribe private code line-by-line).
    4.  `## Alternatives` — other candidate realizations evaluated and rejected
        or falsified (or `"None"` when the Change evaluated a single candidate).
    5.  `## Verification` — deterministic compliance checks, test results, or
        empirical evidence supporting an `implemented` Change, falsifying
        evidence or the reason for abandonment for a `rejected` Change, or
        planned checks for a `proposed` Change.

Once `implemented` or `rejected`, a Change record MUST NOT be modified except
for factual/broken-link corrections or mechanical structural migration when a
governance update changes this schema.

## Coding, testing, documentation, and commit contracts

*   When the [Google style guides](../external/styleguide) provide a guide for
    an adopted language, Layer 3 code SHOULD follow that guide. Once a system
    adopts an implementation toolchain, build, lint, format, and compliance
    audit commands MUST be declared in `docs/specs/` of that system or of a
    system that encloses it and enforced automatically.
*   Tests MUST be deterministic.
*   Markdown documents outside `docs/external/` SHOULD follow the formatting
    conventions in
    [Google's Markdown style guide](../external/styleguide/docguide/style.md)
    unless this specification defines an explicit structural rule, in which case
    this specification takes precedence.
*   In Markdown documents outside `docs/external/`, cross-file internal links
    MUST use explicit paths relative to the linking document, in normal form (no
    `.` segment, and `..` segments only at the start). Every internal link in
    governed living-state Markdown files, root `README.md`, root `AGENTS.md`,
    and `proposed` or `accepted` ADRs, as well as every link targeting
    `docs/adrs/` or `docs/changes/` of any system in any non-external file, MUST
    resolve to an existing target at `HEAD`, following submodules to their
    pinned commits.
*   Before committing repository changes to mainline, contributors and agents
    MUST run all declared verification, lint, formatting, and documentation
    compliance checks and confirm a clean result.
*   Mainline history MUST remain linear (no merge commits). Mainline commit
    messages MUST follow the
    [Conventional Commits specification](../external/conventionalcommits.md); a
    commit that creates or transitions a Change record to `Status: implemented`
    or `Status: rejected` (at most one such Change per commit) MUST end its
    first-line summary with `(change NNNN)`, written `(change path/NNNN)` with
    the path of the system's root from the root of the outermost system when the
    Change is recorded in a nested system, and all other commits MUST NOT carry
    such a suffix.

## Continuous review and convergence

*   **Cold-start isolation and blast-radius scope:** Before landing on mainline,
    every transition (each commit proposed for mainline that modifies a path in
    the outermost system) MUST undergo cold-start review: code review in an
    independent context supplied solely with the repository working tree and
    version-control diff/history on disk, without any authoring-session context,
    summaries, or reasoning transcripts. The request that starts a pass
    (including any re-run after edits) MUST name only the transition, where its
    tree is, and this section, with any text that a replay places beside the
    tree; it MAY limit the reviewer to reading, to working alone, and to that
    tree and text; it MUST NOT say what to look for or to leave alone in the
    tree, what an earlier pass reported, or what the principal has decided; and
    the reviewer MUST report whatever it was given beyond the transition, its
    tree, and this section, in its request or by any other route. Cold-start
    review MUST derive its read set from the repository diff and the root
    `AGENTS.md` of every system that contains a path in the diff, outermost
    first, each as routed both before and after the transition when the
    transition modifies it, rather than an author-curated file list, and inspect
    the transition's blast radius — the added, modified, or removed artifacts,
    together with direct callers, dependents, or paired specifications when a
    component boundary or contract changes or a path is removed, and existing
    `accepted` or `rejected` ADRs that cite a changed intent or specification in
    `Intents:` or `Specs:` or share `Specs:` with a changed ADR — against the
    routed `docs/intent/` and `Declaration` targets; it MAY otherwise omit
    untouched subsystems, unrelated domain specifications and historical
    records, and compliance-test harnesses unaffected by the transition, and
    SHOULD state what it left unchecked, including any declared automated check
    it did not run.
*   **Four falsification tests:** Within the evaluated scope, cold-start review
    MUST evaluate the transition and the tree it produces, not landed history,
    across four criteria. **Enacted state** is governed living state, `accepted`
    ADRs, derived entrypoints, and any Change record the transition creates as,
    or moves to, `implemented`. When the transition changes Layer 1 or Layer 2,
    the resulting tree is judged under the changed text, and the transition
    itself under the lifecycle, commit, and review rules in force before it.
    1.  **Conformance (vertical fidelity):** The transition as a whole and every
        added or modified artifact MUST satisfy the applicable obligations in
        `docs/specs/` (and designated `Declaration` schemas) at their stated
        modality, and enacted state MUST NOT contradict upstream commitments in
        `docs/intent/`.
    2.  **Consistency (horizontal coherence):** Enacted state MUST hold no
        contradiction across co-existing files or clauses within a file; every
        added or modified `proposed` or `rejected` record MUST remain internally
        coherent, and every added or modified `proposed` Change MUST also remain
        consistent with settled `docs/intent/` and `docs/specs/` (and designated
        `Declaration` schemas).
    3.  **Sufficiency (closure):** A boundary predicate MUST cover every case in
        any closed set it declares, and whether it should cover a further case
        is a boundary question; each ADR the transition creates and each ADR
        with pre-transition `Status: proposed` that it modifies SHOULD rest its
        conclusions on stated grounds (each `Decision driver` either is stated
        as unanchored or, when negated, conflicts with an axiom of an intent the
        ADR declares; negating an option's acceptance or rejection or an element
        of `Decision outcome` conflicts with a stated driver; and negating a
        stated consequence conflicts with the outcome); and Layer 3 behavioral
        changes SHOULD carry tests that fail when the claimed behavior is
        mutated.
    4.  **Necessity (ablation):** Clauses, checks, tests, or comments SHOULD be
        omitted whenever removing them weakens no canonical commitment at its
        rightful layer, opens no unvalidated boundary precondition, stops
        catching no distinct failure class that a commitment covers, and drops
        no locally non-derivable fact. Defensive machinery or tests in Layer 3
        whose complexity goes beyond commitments declared in `docs/specs/`, or
        that introduce new failure classes of their own, SHOULD be reported for
        simplification or removal. For each requirement about a component that a
        transition adds to or changes in a specification under `docs/specs/`,
        review SHOULD verify that it states only what the `Declaration`
        invariants admit about a component, testing a claimed reliance from
        outside by asking whether, if the requirement were false, anything
        outside the component would have a different reason to trust or use its
        output. Any requirement that instead prescribes what those invariants
        leave to Layer 3, including how the component reaches or coordinates its
        own private dependencies, SHOULD be reported for omission or relocation
        as those invariants direct; where an outside property is stated through
        a named internal mechanism, review SHOULD report the mechanism and state
        the property alone (without reporting a boundary requirement merely
        because it is detailed).

    A **finding** MUST name the commitment it rests on (an axiom under
    `docs/intent/` or an obligation under `docs/specs/`, or what the transition
    itself claims) and the case in which the transition fails it. Where the case
    is an input, state, or event that a mechanism mishandles, the finding MUST
    also cite where that case originates (an input that a specification
    declares, or a place in the tree — with concrete evidence that a declared
    upstream contract or producer emits that shape for open-ended text), how it
    reaches the mechanism, and who or what outside the mechanism is worse off
    for it (a crossed external trust boundary or broken caller contract). A
    reviewer who holds that the tree should commit to more than it states (that
    a commitment should cover a case it does not state, or does not say which
    cases it covers) MUST raise a **boundary question** instead of a finding:
    one for each commitment or mechanism, with the case that prompts it, where
    that case could originate, and who or what would be worse off.
*   **Finding disposition and convergence:** The transition's author MUST
    resolve every finding and every boundary question emitted by a cold-start
    pass prior to landing. Every **finding** closes under one of four closed
    dispositions:
    1.  **Factually refuted:** The finding is contradicted by actual
        working-tree or version-control state on disk (citing the refuting path,
        line range, or repository evidence, with no repository edit).
    2.  **Justified local `SHOULD` / `SHOULD NOT` departure:** A local default
        departure is deliberately retained as-is with weighed justification (no
        repository edit; if explanatory context needs to be recorded on disk,
        apply Disposition 4).
    3.  **Out-of-scope pre-existing defect:** A violation already present before
        the transition that the transition neither enacts, worsens, nor depends
        on (no repository edit).
    4.  **In-scope resolution:** Any remaining finding MUST halt landing for
        principal alignment when it exposes an open value binding or a boundary
        or modality trade-off; it closes by an in-scope edit applied prior to
        landing or, when the principal rules that no edit is warranted, without
        one.

    A **boundary question** closes either without an edit when factually refuted
    (the tree already states the closed set of cases for that commitment), out
    of scope (raised against a pre-existing clause the transition neither
    enacts, worsens, nor depends on), or declined by the principal without a
    tree edit, or by editing the tree so it states at its lowest home — in the
    specification where the commitment is stated, or beside the mechanism in
    living state for what a transition itself claims — the closed set of cases
    the commitment covers, and states in the ADR or Change record that the edit
    lands with why, given where the prompting case could originate and what it
    would cost, that case is inside or outside the set; an edit that only
    handles the prompting case does not close it. Stating the set MUST halt
    landing for principal alignment when it binds an open value or sets or moves
    a boundary under `docs/specs/`. When a pass raises a second sufficiency
    finding (or a second finding seeking coverage of another input, state, or
    failure case) that rests on the same commitment and lands on the same
    mechanism as a finding that an earlier pass over the same transition raised
    and an edit closed — unless the tree already states a closed set of cases
    for that commitment and the new case is a member of it — the author MUST
    close it as a boundary question on that commitment before editing the
    mechanism further.

    The author MUST report to the principal before landing every closure under
    Dispositions 1 to 3 and every non-edit boundary-question closure (with its
    citation or justification and whether an earlier pass over the same
    transition raised the same item); every set of cases stated to close a
    boundary question; what each reviewer reported it was given; and how many
    passes ran and how many findings and boundary questions each raised.
    Whenever the transition is edited after a pass, including to resolve a
    conflict when it is rebased, automated checks and cold-start review MUST
    re-run over the blast radius of those edits; review converges on a pass
    followed by no edit — whether that pass emitted zero findings and zero
    boundary questions or closed every finding and boundary question without an
    edit under the rules above.
*   **Replay of escaped defects:** A transition that changes Layer 2 so that
    cold-start review catches a defect that landed despite it SHOULD land only
    after a cold-start review of the transition that carried the defect —
    replayed on the tree as it stood before that transition with the changed
    Layer 2, and any Layer 1 change it lands with, applied, and given neither
    the candidate ADR nor any description of the defect — reports that defect,
    and its ADR SHOULD name that transition and state what the replay reported.
    Where that transition itself wrote text the candidate changes, the changed
    text is placed beside the tree instead of applied to it, and the replay
    judges the transition and the tree it produces as if the changed text had
    been in force.

## Automated compliance auditing

Once a system adopts an implementation toolchain:

*   It MUST automatically enforce all mechanically decidable `HEAD`-tree
    invariants of this specification over every path under its root (excluding
    the content and links of files under `docs/external/`).
*   It SHOULD automatically enforce the mechanically decidable mainline
    commit-history invariants of this specification.
