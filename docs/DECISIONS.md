# Decisions

Append-only record of choices a future session might otherwise re-litigate. Newest at the bottom. To reverse one, add a
new entry that supersedes it; the old one keeps its text and only its status changes ("superseded by D-MMM").

Format:

```
## D-NNN Title  (YYYY-MM-DD, status: proposed | accepted | rejected | superseded by D-MMM)
**Context:** the question, failure or measurement this answers.
**Decision:** what we chose.
**Alternatives:** what else was considered, and why not.
**Consequences:** what it costs or constrains.
**Review trigger:** an event that should cause reconsideration.
```

D-001 to D-004 were made while building the first version and recorded at adoption, the same day.

---

## D-001 Written in Blood  (2026-12-28, status: accepted)
**Context:** The maintainer asked for something new, whimsical and useful, in Blood. It followed a look at porting
BeSpoke, which was judged too large to rest on a language this young.
**Decision:** Blood 0.0.26, using only its standard library and the `git` program.
**Consequences:** Blood is pre-alpha and promises no compatibility before 1.0, so an upgrade may need code changes.
Upgrade on purpose, in a change of its own.
**Review trigger:** An upgrade costs more than the program is worth.

## D-002 It looks, and never touches  (2026-12-28, status: accepted)
**Context:** A health check that runs on every prompt has to be harmless, and the person may not be watching.
**Decision:** Ask git only reading questions, never fetch, and print suggested commands without running them.
**Alternatives:** A `--fix` option (one wrong guess loses work); fetching first for a true "behind" count (slow, and it
changes the repository).
**Consequences:** "Behind upstream" is only as fresh as the last fetch.

## D-003 The creature comes from the first commit  (2026-12-28, status: accepted)
**Context:** Each repository needs its own creature, the same for everyone, with nothing saved anywhere.
**Decision:** The first 16 hex digits of the oldest first commit's hash seed the picks in `hatch`.
**Alternatives:** The folder name or remote address (both change); a file in the repository (breaks D-002).
**Consequences:** Changing a word list, the species, the order of picks or Blood's random number generator changes
existing creatures. A shallow clone hatches a different one until its history is fetched.

## D-004 A day's ordinary work is not a need  (2026-12-28, status: accepted)
**Context:** A tool that complains about every edit is soon ignored.
**Decision:** Uncommitted, untracked and unpushed work counts only past a size, or once the last commit is a day or two
old. The numbers are in the README's table.
**Consequences:** The thresholds are judgement, not measurement. Nobody has lived with them yet.
**Review trigger:** The maintainer finds it nagging, or finds it silent about something that mattered.

## D-005 The Manifold, root edition, trimmed  (2026-12-28, status: accepted)
**Context:** The maintainer asked for The Manifold for future work here. Its README says to delete what does not earn
its upkeep, and Familiar is under a thousand lines with one maintainer.
**Decision:** Adopt the root edition, the one BeSpoke uses, at The Manifold's commit `f906ca3`. Keep the agent rules,
roadmap, handoff, architecture, decisions, testing, documentation map and checker. `tools/check_docs.py` differs from
the original by one added file name, `docs/HOW_IT_WORKS.md`.
**Alternatives:** All thirteen documents (most would sit empty); the `vedas`, `mellon` or `totally` editions (more rules
and a second checker than a tool this size needs).
**Consequences:** These are left out until something calls for them:
- Security: when the project is public. Its trust boundaries are in ARCHITECTURE.md meanwhile.
- Contributing: when someone else contributes.
- Changelog: at the first release. Until then, git history serves.
- Archive: when the handoff's log passes ten sessions. The checker already looks for `docs/archive/`.
- Local models: if delegation is wanted here.
**Review trigger:** Any of the events above.
**Update, 2026-12-28:** The project is public (D-006), so `docs/SECURITY.md` was added. The rest still stand.

## D-006 Public, under the MIT licence  (2026-12-28, status: accepted)
**Context:** Q-001. The repository was already public, with no licence, which let people read it and not use it.
**Decision:** Public at `aedmark/familiar`, under the plain MIT text The Manifold uses.
**Consequences:** Everything pushed is published. The licence covers this source. A built program also contains parts of
Blood's standard library, so read Blood's licence and third-party notices before publishing binaries (P3-02).

## Held tensions

Two claims that are both true and do not fit together yet. Each names an owner, a review trigger, and its cost.

### T-001 A creature that never changes against a cast that grows  (2026-12-28, status: held)
**Owner:** the maintainer
**Claim A:** A repository's creature is permanent. The README promises it.
**Claim B:** New species, names and hats would be welcome.
**Why both hold:** `hatch` picks by position from fixed lists, so any addition changes most picks.
**Cost of holding both:** The cast stays as it is; only speech can grow.
**Review trigger:** The first species, name or hat somebody wants. Growing the cast before many people have met their
creatures is the cheap moment.

---

## Open questions

Questions for the maintainer. Numbers are permanent; an answered question stays, with the answer and its date.

- **Q-001** ~~Will Familiar be public?~~ Answered 2026-12-28 by the maintainer: yes, under the MIT licence, D-006.
