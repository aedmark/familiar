# Architecture

The rules that hold Familiar together, and what enforces each one. For a walk through the code, read
[HOW_IT_WORKS.md](HOW_IT_WORKS.md) first. Why things are this way lives in [DECISIONS.md](DECISIONS.md).

## The shape, in one paragraph

`main.blood` reads the options and supplies the real git. `gather` in `git.blood` asks it up to seven questions and
fills a `Facts`. `needs_of` and `mood_of` in `tend.blood` turn that into needs and a mood, `hatch` in `beast.blood`
makes the creature from the first commit's hash, and `main.blood` prints the page. Nothing is written to disk.

## Invariants

A rule that nothing enforces says so.

- **Familiar never changes a repository.** `gather` asks only reading questions, each with `--no-optional-locks`, which
  stops `git status` refreshing the index. Enforced by: in part. `Git.Canned` refuses a git command it does not know,
  but checks only the first word, so it would let `git remote add` through. Checked by hand against a real `.git`
  (P1-02 makes that repeatable). (D-002)
- **It never runs the commands it suggests.** Enforced by: nothing beyond review. (D-002)
- **Only `git.blood` runs another program, and deciding and drawing are pure.** Enforced by: the compiler. A function in
  `tend.blood` or `beast.blood` would have to declare `needs` to touch the outside world, and none does.
- **The program's reach is limited.** `package.blood` permits processes, the clock, environment variables and standard
  input and output; files and the network are not permitted. Enforced by: the compiler.
- **A suggested command is safe to paste.** `quote` makes a branch name exactly one shell word. Enforced by: the property
  test "a quoted branch name is exactly one shell word".
- **Repository text cannot control the terminal.** `tidy` replaces control characters in the folder name, the branch name
  and git's error text; `read_merged` leaves out branches whose names contain them. Enforced by: tests of `tidy`,
  `is_clean` and `refusal`. Nothing checks that a new piece of text passes through them.
- **The same commit always hatches the same creature.** Enforced by: a test that two hatchings in one build agree.
  Nothing yet catches a change between builds (P1-01). (D-003)
- **A drawing fits its column.** Enforced by: "every creature in every mood fits its column".

## Boundaries

| Boundary | Comes in as | Checked by | Rule |
| --- | --- | --- | --- |
| Git's answers | Text on standard output | `read_status`, `sum_counts`, `read_merged` | A line that does not parse counts as nothing |
| Branch and folder names | Text chosen by anyone who can push | `quote`, `tidy`, `is_clean` | Never raw in a command or on the terminal |
| Git's error text | Standard error | `refusal` | First line only, tidied |
| The folder argument | A path from the user | Passed as the working directory | Never part of a command line |

Git itself is trusted, along with the configuration it reads. A repository's own git configuration can name programs
that git runs (a file system monitor, for example), so visiting a repository is as safe as running `git status` in it.

## Dependencies

| Dependency | Version | For | Why |
| --- | --- | --- | --- |
| Blood | 0.0.26 | Everything | D-001 |
| Clang | 16 or newer | Linking, required by Blood | Comes with that choice |
| git | Any with `status --porcelain=v2`; run with the maintainer's only | Every fact | It already knows the answers |
| Python | 3 | `tools/check_docs.py` only | The Manifold's checker |

## State and caches

| What | Where | Committed? |
| --- | --- | --- |
| The built program | `familiar`, linked from `~/.local/bin` on the maintainer's machine | No |
| Blood's caches | `~/.cache/blood`, and `.blood/` if present | No |

A visit leaves nothing behind.

## Failure modes

| Failure | What the user sees | Exit |
| --- | --- | --- |
| Not a repository, a bare one, or no git installed | `nothing to haunt here`, with the reason | 2 |
| `rev-parse` or `status` runs past 20 seconds | The same message, with a timeout as the reason | 2 |
| A later question fails or times out | Nothing: that fact reads as zero | 0 |
| Unknown option | A usage message | 2 |

The third row can hide a need. It is accepted: a grumble missed is cheaper than a prompt that breaks.
