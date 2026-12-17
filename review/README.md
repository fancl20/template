# Review

How a transition in this repository is reviewed, and how a review is answered.
The [governance specification](../docs/specs/governance.md) declares what a
review establishes. This directory is how one is carried out here.

*   [reviewer.md](reviewer.md) is for whoever conducts a pass.
*   [author.md](author.md) is for the author, who starts passes and answers
    them.
*   `guides/` holds what is particular to one kind of artifact, for reviewer and
    author alike. [skill.md](guides/skill.md) covers Layer 3 text that an agent
    carries out.

[TOC]

## A pass starts cold

A pass is one review of one transition by one reviewer. The reviewer holds the
repository and the request, and nothing else. A reviewer that knows what the
author knows reads what was meant, not what stands on disk.

*   Start each pass in a context that took no part in the authoring: a new
    session, or a person who was not there.
*   Give it the request below and nothing more: no summary, no reasoning, no
    list of files, no earlier report.
*   Give it a repository that holds the transition, the tree it produces, and
    the commits it descends from, and nothing more. Other refs, stashes,
    reflogs, unreachable objects, and untracked or ignored files left from the
    authoring carry its context too.
*   After any edit to the transition, the next pass is a new reviewer, started
    the same way.

## The request

> Review the transition `<range>` in the repository at `<path>`, following
> `review/reviewer.md` in it. Work alone and read-only, and read nothing
> outside `<path>`.

*   `<range>` names the transition, as in `HEAD~1..HEAD`. `<path>` is the root
    of the outermost system: the directory that holds this one.
*   The second sentence may be left out.
*   When the transition adds, changes, or removes a file of this directory, the
    passes it undergoes before landing are started, conducted, and answered as
    the directory stood before it. The author follows this file, `author.md` and
    the guides as they stood, and the request reads "following
    `review/reviewer.md` as it stood at `<commit>`".
*   In a replay that places changed text beside the tree, the request names that
    text in both sentences. Where the text is a changed `reviewer.md`, the
    request reads "following `<text>`" and names no other text to follow;
    otherwise it adds ", judging as if `<text>` had been in force". Its second
    sentence ends "outside `<path>` and `<text>`".
*   The request says nothing of what to look for or to leave alone, of what an
    earlier pass reported, or of what the principal has decided. What limits a
    review has to stand in the tree.

## A replay

A replay tests a change to what a pass is given or does, in the rules of review
or in this directory, on a transition whose defect is known. A change to how a
review is answered is outside it, since no pass acts on that: it is exercised as
the specification says of any mechanism, by a planted case or an evaluation that
fails when the claimed behavior is mutated.

*   Take the tree as it stood before the transition that carried the defect, and
    apply the change to it. Where that transition itself wrote text that the
    change alters, place the changed text beside the tree instead, name it in
    the request, and have the reviewer judge as if it had been in force.
*   Where the transition is older than this directory, put the directory into
    that tree as well, as the change leaves it.
*   Start a pass on that transition. Give the reviewer neither the record of the
    change nor any description of the defect.
*   The change holds when that pass reports the defect and a pass without the
    change does not. The record of the change names the transition replayed and
    states what each pass reported.
*   A change that no missed defect prompted is exercised the same way on a
    planted transition: one that carries the defect, or shows the habit, that
    the change is about.
