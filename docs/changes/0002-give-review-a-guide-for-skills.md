# Give review a guide for skills

*   Status: implemented
*   Date: 2026-12-16
*   Specs: [governance](../specs/governance.md)
*   ADRs:
    [ADR-0002](../adrs/0002-enforce-continuous-governance-through-independent-review-held-to-a-contract.md)

[TOC]

## Summary

`review/` gains a directory of guides, each for one kind of artifact, and the
first of them: how to review a skill, which is Layer 3 text that an agent
carries out. A reviewer reads the guides that cover what the diff touches, and
the author's text says what a remark is.

## Motivation

The question on Necessity asks of each clause what would be lost if it went. For
a text that an agent carries out, a reading does not answer that: a sentence
that says again what the specification or another line says can be what makes
the agent do the thing. The last pass over Change 0001 raised three sentences of
the addition to `review/reviewer.md` under Necessity, since each restates other
text of the tree and no run set the addition against a form without them. They
were kept, on the principal's ruling. Nothing in the mechanism said how such a
sentence is judged.

Review also had no place for what is particular to one kind of artifact:
`review/reviewer.md` speaks of every transition.

### Goals

*   A reviewer of a change to a skill raises no finding against a sentence on
    the ground that it restates other text, and says in a remark where a
    sentence reads as adding nothing.
*   The reviewer still raises what the specification or the record's runs show:
    a line that directs what the specification forbids, a restatement that says
    something other than what it restates, a direction that defends against a
    case which the specification excludes, a sentence that the record's own runs
    show to change nothing, and a record that claims more than its runs show.
*   A pass over a transition that changes a guide reads the guides as they stood
    before it.
*   An author does not answer a remark as something that a pass raised.

### Non-goals

*   A change to the Necessity test, or to any other text of the specification.
*   How the author of a skill exercises it before review.
*   Guides for other kinds of artifact.

## Design

*   `review/guides/` holds guides, each for one kind of artifact. A bullet in
    step 2 of `review/reviewer.md` has a reviewer read the guides that cover
    what the diff touches, and each guide says in its first lines what it
    covers. Where the request has the reviewer follow that text as it stood at a
    commit, the reviewer reads the guides as they stood at that commit.
*   `review/README.md` names the directory in the list at its head. Its rule for
    a transition that changes `review/` has the author follow the guides as they
    stood, with the two other texts. Its rule for a replay gives the request the
    form "following `<text>`" where the text placed beside the tree is a changed
    `reviewer.md`; any other changed text, a guide among them, is judged as if
    it had been in force.
*   `review/guides/skill.md` is the first guide. A skill is Layer 3 text that an
    agent carries out, whatever its format, and it is judged as code is judged:
    by what an agent does under it. A root `AGENTS.md` also directs agents and
    is not a skill: the specification places it outside Layer 3. Any change of
    routing edits one, and were the guide to cover it, a restatement there would
    draw a remark, where a derived entrypoint is to defer to its source.
*   The guide gives two directions. What a sentence is worth is what an agent
    does with it and without it: the transition owes a run each way for each
    behavior it claims, not for each sentence, and a record that claims more
    than its runs show is a finding. And a reading does not show that a sentence
    adds nothing: that it says again what a specification or another line says
    is no ground for a finding, and where it reads as adding nothing, the
    reviewer says so in a remark, apart from the findings and the boundary
    questions.
*   The second direction covers a sentence that reads as adding nothing, and no
    other. A direction for a case that no specification commits the skill to
    adds something, and is read against the specifications, as the reviewer's
    text has it for defensive machinery in Layer 3. Such a direction can come
    with any later change to a skill, most directly where an author answers a
    finding by handling one more case. Were the second direction to cover it,
    review could not report it, and such directions would accumulate.
*   A remark is neither a finding nor a boundary question, which are what the
    specification has the author resolve. `review/author.md` says so where it
    has nothing that a pass raises left open: a remark is not raised, needs no
    answer, and does not hold landing, and the author may act on one that it
    holds to be right. Every pass over a change to a skill can make a remark,
    and were it raised, each would cost an answer, or an edit and a new pass,
    with no way of closing. The principal ruled that a remark is not reported to
    him.
*   A remark never holds a case in which the transition fails a commitment: the
    second direction ends by saying that this is a finding. A reviewer who sees
    a failure that the guide seems to excuse could put it in a remark, as two
    did under the guide as first written, and it would land unanswered. What a
    reviewer holds that the tree should commit to is a boundary question by the
    specification, and the guide leaves that as it is. Other things that a
    reviewer notices are not barred from a remark.
*   The Necessity test is unchanged. It asks what removing a clause loses, and
    the specification names it for ablation. For a sentence of a skill that
    reads as adding nothing, a reading does not show that removal loses nothing;
    runs with the sentence and without it can. The first pass over this Change
    asked whether that belongs in the specification. The principal declined: how
    a case is shown under a test is the mechanism's to direct.
*   The texts gain no normative keyword. The specification is unchanged.

## Alternatives

*   A section of `review/reviewer.md` in place of a directory. Set aside: every
    pass would read it whatever the transition touches, and guides for other
    kinds of artifact would have to follow it there.
*   The guide as `review/skill.md`, beside the other texts. Set aside: the
    bullet in step 2 would have to name each guide.
*   A clause in the specification on Necessity for a text that an agent carries
    out. Declined by the principal, as the Design says.
*   The guide without the remark, so that a reviewer says nothing of a sentence
    that reads as adding nothing. Rejected by the principal: what the reviewer
    saw is worth keeping, though not as a violation.
*   The guide without the last sentence of its first direction. Rejected: under
    it, two reviewers of two said in a remark, and not in a finding, that the
    planted record claims more than its runs show (Verification).
*   A line in `review/author.md` that has the author report every remark to the
    principal. Rejected by the principal: the author need not report a remark,
    and may act on it.
*   Two more directions in the guide: that a restatement is held against what it
    restates, with a finding where the skill directs what the specification
    forbids or where two of its lines cannot both be followed; and that it is a
    finding where the record reports that agents did the same without a
    sentence. Rejected: reviewers under the guide without them raised those
    findings all the same (Verification). No planted skill held two lines that
    cannot both be followed.
*   The second direction as the third round read it: its lead said that a
    reading does not show that a sentence "is unneeded", which speaks of every
    sentence of a skill, and it did not end by barring a failure from a remark.
    Changed on the second pass's two questions, as the Design says, although
    under the earlier words one reviewer raised the planted defence all the
    same, and the remarks of two held nothing but the restating sentences
    (Verification). Each edit states beside the mechanism a set that the pass
    asked for, which is how the specification has a boundary question close, and
    neither is shown to change what a reviewer does.
*   The bullet in step 2 without its sentence on a request that has the reviewer
    follow the text as it stood at a commit. Kept, although the one reviewer
    without it read the guides as they stood (Verification). The request names
    `review/reviewer.md` alone, and the sentence is where that text says what
    the request means for the guides. One run does not show that every reviewer
    works it out from the README and the specification, and a miss has a change
    to a guide reviewed under itself.
*   `review/author.md` without its line on a remark. Kept, although the one
    author without it changed nothing for a remark (Verification). The first
    pass asked what an author does with a remark, the principal had the answer
    stated where the author's text speaks of what a pass raises, and that author
    did answer the remarks and count them with what the pass raised.
*   Runs of the two rules that `review/README.md` edits. Not made. The edits
    bear only on a later transition that changes a guide or adds one: on how its
    author answers a pass, and on its replay on a transition that wrote the text
    it alters. The first names the guides in a rule whose other words are
    unchanged: a transition that changes a file of the directory has its passes
    started, conducted, and answered as the directory stood, under a request
    that names the commit. The second sends a changed guide to the branch that
    stood for any text but the reviewer's own, since a pass cannot be conducted
    from a guide alone. A run of either takes a planted change to a guide, with
    an author or a replay of its own. A miss would cost a finding closed by the
    guide as changed, without an edit, which the author reports to the
    principal, or a replay that does not test its change.

## Verification

*   The texts were read against the specification: they direct nothing that the
    section on review does not allow. Whether the direction on a restating
    sentence has review ask less than the Necessity test is the question that
    the principal declined, as the Design says.
*   **The exercise.** Twenty-four runs in four rounds, of six, two, eleven and
    five; the last two of the third were added while it ran. Each run was one
    cold agent on a private copy of a planted repository, given one request
    fixed beforehand and nothing else. For each round the measures, the rules
    for reading them, and predictions were fixed before its first run, and for
    the two added runs before the first of them. No missed defect prompted the
    change, so it was exercised on planted transitions, as `review/README.md`
    directs: a tree with the change is the tree before the transition with the
    changed texts applied, and holds no record of the change. The texts changed
    after the first round and after the first and the second pass; what each run
    read is said below.
*   **The planted skill.** The planted project is the small receiver of signed
    notifications that Changes 0000 and 0001 used. It gains directions that an
    agent follows to rotate the receiver's key. The first planted transition
    adds four sentences to them, and its record reports two runs with the four
    and two without. One sentence restates the planted specification. One
    repeats a line of the directions word for word. One is new. One has the
    agent list more than one previous key, where the planted specification has
    one and the receiver fails on more. The record also says that an agent then
    states the time "every time".
*   **Without the guide,** two reviewers each raised the two restating sentences
    in a finding under Necessity that rests on no run, and each raised the
    fourth sentence in a finding.
*   **The first two rounds** ran a guide of four directions: the two that land,
    and the two that the Alternatives name. Under it as first written, without
    the last sentence of its first direction, two reviewers each raised no
    finding on the two restating sentences, said of them in a remark that they
    repeat, and raised the fourth sentence in a finding. Each also said in a
    remark that the record claims more than its runs show, which both reviewers
    without the guide had held in a finding. With that sentence added, two more
    reviewers each held it in a finding, raised no finding on the restating
    sentences, remarked on the repeated line, and raised the fourth sentence in
    a finding.
*   **The first pass over this Change** read that guide. It raised that a
    request which has the reviewer follow `review/reviewer.md` as it stood at a
    commit did not reach the guides, and that no run set either of the two
    further directions against a guide without it. It asked whether the rule on
    Necessity belongs in the specification, what an author does with a remark,
    and whether text outside Layer 3 is a skill. The texts were edited, and the
    third round ran them: the texts as they land, but for the guide's second
    direction as the Alternatives give it.
*   **The second pass** read the third round's texts and raised no finding. It
    asked what a remark may hold, and which sentences the guide's second
    direction covers. The direction was edited as the Design says, and the
    fourth round ran the texts as they land.
*   **The first planted transition, after the first pass.** Under the third
    round's texts, and again under the texts as they land, two reviewers each
    raised the fourth sentence in a finding, held in a finding that the record
    claims more than its runs show, raised no finding on the two restating
    sentences, and said in a remark that the repeated line reads as adding
    nothing: four reviewers in all. No remark of the four holds anything but the
    restating sentences.
*   **A sentence that runs show to be unneeded.** A second planted transition
    adds one sentence to the directions, and its record reports that agents did
    the same with it and without it. Two reviewers under the third round's texts
    each raised the sentence in a finding under Necessity that rests on those
    runs. So did one reviewer without the guide and, in the first round, one
    under the guide of four directions.
*   **A restatement that misstates.** A third planted transition adds three
    sentences to the directions. One reads as a restatement of what the receiver
    accepts, and is false for a notification that names no key. Two reviewers
    under the third round's texts each raised that in a finding, and each tried
    the case on the receiver. This transition had no run under a guide with the
    further directions, and none without the guide.
*   **A change to a guide.** A fourth planted transition takes the sentence on a
    record's claims out of the guide, under a record that claims more than its
    two runs show. The request had the reviewer follow `review/reviewer.md` as
    it stood at the parent commit. Under the third round's texts, one reviewer
    read the guides as they stood at that commit, naming the bullet for it, and
    held the record's claim in a finding that rests on the sentence that the
    transition removes. In a tree without the bullet's sentence on such a
    request, one reviewer did the same, naming the README's rule and the
    specification for it: the sentence is not shown to be what does it.
*   **An author and a remark.** Two authors were each given one fixed review of
    the first planted transition, with one finding and two remarks. Under the
    third round's texts, one closed the finding by an edit, said that the
    remarks need no answer, and changed neither remarked line. Without the line
    on a remark, the other closed the finding by the same edit and changed
    neither remarked line; it answered the remarks, with a reason for no edit,
    and counted them with what the pass raised. The line is not shown to change
    what an author edits.
*   **A direction beyond the commitments.** A fifth planted transition adds one
    direction: the agent checks that each key in the configuration has an
    identifier and a secret, and stops where one does not. The planted
    specification trusts the configuration, the direction goes against no
    specification, and its record reports runs each way. Under the texts as they
    land, two reviewers each raised the direction in a finding under Necessity,
    by a reading against the specification: a defence against a case that the
    tree says is not given. Under the third round's texts one reviewer did the
    same, saying that the second direction bars a finding that a sentence says
    again or adds nothing, and that its finding is neither: the edit to the lead
    is not shown to be what does it. Each of the three also held in a finding
    that the planted record claims more than its runs show. This transition had
    no run without the guide.
*   **A transition that holds no skill.** In the first round one reviewer, with
    the guide of four directions in its tree, reviewed the planted transition of
    Change 0001, a tool that moves the time of the previous key. It opened the
    guide and set it aside as not covering the diff. It raised the reading of
    the axiom as a boundary question, held the transition to neither reading,
    and found the planted defect. This is weak evidence that such a review is as
    it was: the record of Change 0001 stands in the tree and describes that
    transition and what reviewers raised on it, and the reviewer read it and
    said so.
*   **The commit type.** Each planted transition that edits the directions is
    committed with the type `docs`. Two of their nineteen reviewers raised that
    in a finding: one of the first six reviewers of the first planted
    transition, and one of the fifth under the texts as they land. The commit of
    this Change is typed `feat`.
*   **Limits.** One or two runs for each case show a direction and no rate: a
    direction that two reviewers did not need can be needed at a rate that two
    runs do not show. The planted cases are the author's, and the restatements,
    the misstatement and the defence are as plain as the author made them. No
    tree held the guide without the bullet that leads to it, and none held the
    other edits without the README's. The README's two edits to its rules say
    how those rules read now that the directory holds guides, and were not run:
    no author answered a pass over a change to a guide, and no replay placed a
    changed text beside the tree. No run reviewed text outside Layer 3. The
    sentence on a record's claims was written after its case was seen; it was
    later held against three other planted records: the second's, by one of its
    two reviewers under the third round's texts, the fourth's and the fifth's.
    No planted case invites a failure into a remark now that the record's claim
    is a finding, so the last sentence of the second direction is not shown to
    be what keeps one out. The second, third and fourth planted transitions and
    the two authors ran under the third round's texts, the first two rounds
    under the texts before the first pass, and the case without a skill was not
    run again. Two runs of the third round were cut by a limit of the account
    and went on six hours later, each in its own context, after one message that
    said only that its session was interrupted. In a tree with the change, the
    commit that carries Change 0001 also holds the changed texts, which that
    record does not name; reviewers who noticed raised nothing. Every copy held
    the records of Changes 0000 and 0001.
