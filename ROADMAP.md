# Roadmap

Item IDs are permanent: `P<phase>-<nn>`. Never renumber; append new items at the end of their phase.
`[ ]` open · `[~]` in progress (who holds it, since when, and what is left) · `[x]` done · `[-]` dropped (say why,
and the decision). An item held `[~]` by someone else is theirs until they or the maintainer release it.

A finished item says what was done, the decision if any, the evidence (the test, or the measurement), and the date.
A new item says where it came from and the date. Keep an item's history in it: "tried X, measured Y, then did Z" is how
the next session avoids trying X again. Bugs are items too.

These first items are the agent's proposals from adoption (2026-12-28). The maintainer has not ranked or agreed them.

## Phase 1: Hold what works

Goal: a change that breaks a promise in the README fails a check.

- [ ] P1-01 Pin a few seeds to the creatures they hatch today, so an edit or a Blood upgrade that reshuffles them fails
  a test. Done when changing the order of one word list fails it. (Origin: D-003 has no check, 2026-12-28)
- [ ] P1-02 A repeatable check against the real git: an egg, a tidy repository, a conflict, a detached HEAD, a branch
  name that tries to run a command, and `.git` unchanged after a visit. The first session did all of these except the
  tidy one by hand, and kept no script. (Origin: the unit tests use canned answers only, 2026-12-28)

## Phase 2: Notice more

Goal: fewer ways to lose work without hearing about it.

- [ ] P2-01 Notice a branch that was never pushed. Today unpushed commits count only when the branch has an upstream, so
  new work on a new branch goes unmentioned. Done when such a branch raises a need in a repository that has a remote.
  (Origin: found while documenting the limits, 2026-12-28)

## Phase 3: Share it

Goal: a stranger can find it, build it, and trust it. The maintainer chose public and MIT on 2026-12-28 (D-006).

- [ ] P3-01 Make it ready for other people. Done: the licence (2026-12-28). Left: a run on macOS, and a build someone
  else has followed from the README. (Origin: agent, 2026-12-28)
- [ ] P3-02 Downloadable builds, so people need not install Blood. Read Blood's licence and third-party notices first,
  and ship what they ask for. (Origin: agent, 2026-12-28)
