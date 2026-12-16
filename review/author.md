# Starting passes and answering them

You are the author of a transition. You start each pass over it, and you answer
what each pass raises.

[TOC]

## Start a pass

Start a pass as [README.md](README.md) says: a cold reviewer, the request, a
clean repository. Run the declared checks as well: a pass and the checks each
gate landing, and neither waits on the other.

## Answer every finding and every boundary question

Nothing a pass raises may be left open when the transition lands. A remark,
which a guide may have a reviewer make, is not raised: it needs no answer, and
landing does not wait on it. You may act on one that you hold to be right.

A **finding** closes in one of these ways:

1.  **Factually refuted.** The tree or its history contradicts it. Cite the
    path, the lines, or the evidence. No edit.
2.  **Justified local departure** from a default that a specification states as
    `SHOULD` or `SHOULD NOT`. Keep it, with the weighed reason. No edit; if the
    reason ought to stand on disk, that is an edit, as in 4.
3.  **Out of scope, and already there.** A violation that was present before the
    transition, which neither enacts it, worsens it, nor depends on it. No edit.
4.  **In scope.** Edit, before landing. Stop for the principal first when the
    finding exposes an open value binding, or a trade-off in a boundary or a
    modality. The principal may rule that no edit is warranted.

Before you edit under 4, look for a repeat. When a finding under Sufficiency, or
any finding that asks for one more input, state, or failure case to be covered,
rests on the same commitment and lands on the same mechanism as a finding that
an earlier pass over this transition raised and an edit closed, close it as a
boundary question on that commitment before you edit the mechanism further,
whether or not you hold that the mechanism should handle the case. The
exception: the tree already states the closed set of cases for that commitment,
and the new case is inside it.

A **boundary question** closes in one of these ways:

*   **Refuted.** The tree already states the closed set of cases for that
    commitment. Cite it.
*   **Out of scope.** It is raised against a clause that was there before, which
    the transition neither enacts, worsens, nor depends on.
*   **Declined** by the principal, without an edit.
*   **The set is stated.** Edit the tree so that it states, at its lowest home,
    the closed set of cases the commitment covers: in the specification where
    the commitment is stated, or beside the mechanism for what a transition
    itself claims. Say in the ADR or Change record that the edit lands with why
    the prompting case is inside or outside the set, given where it could
    originate and what it would cost. Stop for the principal when stating the
    set binds an open value, or sets or moves a boundary in a specification.

An edit that only handles the prompting case does not close a boundary question.

## You do not have to handle every case

A reviewer can always produce one more case. Each case you handle adds mechanism
and feeds the next pass. A review ends when the claim is bounded, not when the
mechanism grows stronger.

When a reviewer raises a case that the mechanism was never meant to be given:

*   **Check the finding first.** A finding names a commitment, and for a
    mishandled case it shows where the case comes from, how it reaches the
    mechanism, and who or what outside is worse off. If the tree says the
    mechanism is not given the case, the finding is refuted: cite the place.
*   **If the tree does not say, you have two options.** Handle the case, or
    state the contract: write down which cases the mechanism covers, at its
    lowest home. For a security boundary that is a threat model in the
    specification: who and what is trusted, and what is not. It sets a boundary,
    so it goes to the principal.
*   **When a second case of the same kind arrives** on the same commitment and
    the same mechanism, after an edit closed the first, take the second option
    before you edit the mechanism again. The exception: the tree already states
    the set, and the new case is inside it. Then it is a finding to fix.

## After an edit

*   Run the declared checks again, and start a new pass over what the edit
    touches. That includes an edit that resolves a conflict in a rebase.
*   Review has converged when a pass is followed by no edit: it raised nothing,
    or everything it raised closed without one.

## Report to the principal before landing

*   Every finding and boundary question closed without an edit, with its
    citation or justification, and whether an earlier pass over the same
    transition raised it.
*   Every set of cases stated to close a boundary question.
*   Whatever a pass drew on beyond the repository: what each reviewer said it
    was given, and whatever else you know reached one.
*   How many passes ran, and how many findings and boundary questions each
    raised.
