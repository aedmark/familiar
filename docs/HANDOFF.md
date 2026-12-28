# Session Handoff

Read this first when resuming work. Rewrite the top half whenever current state changes materially. The session log
below it is append-only. "Current state" stays under 100 lines; what does not fit belongs in the log.

Rules: [AGENTS.md](../AGENTS.md). Plan: [ROADMAP.md](../ROADMAP.md). Rules of the code:
[ARCHITECTURE.md](ARCHITECTURE.md). Reasons: [DECISIONS.md](DECISIONS.md). Tests: [TESTING.md](TESTING.md).

---

## Current state

_Last updated: 2026-12-28, session 2, on `main` after `a939eb5`: private vulnerability reporting is on, and
`docs/SECURITY.md` points to it. Run `git status` to see whether that is committed yet._

**Session owner:** none.

**Where things stand:** Version 0.1.0 works and is in daily reach: linked into the maintainer's `~/.local/bin` and shown
in their fish prompt. It is public at `aedmark/familiar`, under the MIT licence. The biggest gap is time. Nobody has lived with its thresholds or its jokes for longer than a day.

**Verified** (2026-12-28, Linux x86-64, Blood 0.0.26)

| Check | Result |
| --- | --- |
| `blood check`, `blood lint` | Clean |
| `blood test` | 14/14 |
| `blood test -k "shell word" --seeds 0:1000` | Pass (session 1; `quote` has not changed since) |
| `python3 tools/check_docs.py` | 0 errors, 0 warnings |
| By hand, session 1 | Egg, detached HEAD, conflict, hostile branch name, subfolder, bare and missing folders, shallow clone; `.git` unchanged after a visit |

**Not verified**
- macOS, Windows, Linux on ARM, or any Blood other than 0.0.26.
- Very large repositories. The largest timed has about 700 commits and took 0.14 seconds.
- The README's build steps on a machine that has never had Blood.

**Gotchas**
- `blood` is in `~/.local/blood` on the maintainer's machine and was not on `PATH` as of this session.
- Adding to a creature list changes existing creatures (T-001). Adding speech does not.

## Next steps

The roadmap's items are proposals; the maintainer has not ranked them. Suggested order:

1. P1-01, pin a few creatures. It is small, and it guards the promise that is hardest to repair once broken.
2. P2-01, notice a branch that was never pushed.
3. P1-02, a repeatable check against the real git.

## Open questions for the maintainer

None.

## Session log

Newest first. Past ten entries, move the oldest to `docs/archive/`.

Template:

```
### Session N: YYYY-MM-DD: short title
**Contributor:** · **Goal:** · **Done:** roadmap IDs
**Changed:** · **Decisions:**
**Verified:** · **Not verified:**
**Problems / corrections:**
**Next session should start with:**
```

### Session 2: 2026-12-28: adopt The Manifold
**Contributor:** Claude Code (Opus 5.6), with the maintainer
**Goal:** Give future work here the same footing as BeSpoke.
**Changed:** Added the roadmap, handoff, architecture, decisions, testing, documentation map and checker; rewrote
`AGENTS.md`. Error text now passes through `tidy` (`refusal` in `git.blood`), with a test.
**Decisions:** D-005; D-001 to D-004 and T-001 recorded from session 1. Then D-006, answering Q-001: public, MIT,
with `LICENSE` and `docs/SECURITY.md` added.
**Verified:** The table above.
**Problems / corrections:** The tour of the code said names could not control the terminal. A missing folder's name could,
through the error message. Writing the rule down as an invariant is what prompted the check.
**Next session should start with:** the maintainer's view of the roadmap, then P1-01.

### Session 1: 2026-12-28: build and document Familiar
**Contributor:** Claude Code (Opus 5.6), with the maintainer
**Goal:** Something new, whimsical and useful, in Blood.
**Changed:** The program, its tests, the README and `docs/HOW_IT_WORKS.md` (`7726794`, `1409684`).
**Decisions:** D-001 to D-004, recorded in session 2.
**Verified:** 13 tests. With quoting or sorting broken on purpose, the matching test failed.
**Problems / corrections:** The TODO count covered only the current subfolder; it now covers the repository.
