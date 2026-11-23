# Engineering intent

Engineering shapes how repository artifacts — code, records, and the rules that
govern them — are built, checked, and changed with limited effort.

[TOC]

## Domain model

*   **Limited effort:** Building, checking, and changing artifacts consume time,
    compute, and attention, and each is limited.
*   **Stakes of a change:** A change to an artifact differs from another in how
    much it touches and in what a defect in it would cost once accepted, and
    some defects escape every check applied before acceptance.
*   **Claims and evidence:** A claim about an artifact — that a parameter is
    right, that code behaves as intended, or that a rule catches what it is
    meant to catch — is supported by reasoning from stated constraints or by
    observing the artifact when it is exercised.

## Reasoning axioms

*   **Proportionate assurance:** Effort spent checking a change follows what the
    change touches and puts at risk, and what is left unchecked is stated.
*   **Evidence matched to the claim:** A claim that reasoning from stated
    constraints can settle is settled by reasoning; any other claim about how an
    artifact behaves is settled by observing it exercised.
