# Testing

How to run every check, what each one proves, and what it cannot. Results live in [HANDOFF.md](HANDOFF.md), "Verified".

If the shell cannot find `blood`, add its folder to `PATH` (README, "Building and installing").

| Check | Proves | Does not prove |
| --- | --- | --- |
| `blood check` | Types, ownership, failures handled, every case covered, permissions respected | That it does the right thing |
| `blood test` | Parsing, thresholds, moods, quoting and output, on canned answers | That the real git says what the canned one says |
| `blood lint` | The code avoids Blood's known bad habits | Correctness |
| `python3 tools/check_docs.py` | The documents agree with each other: links, IDs, the repository map | That they agree with the code |
| `./familiar` in a real repository | The real git is understood | Anything about repositories in other states |

**Before every commit:** the first four. **After changing `gather` or a git command:** all five.

## Property tests

Some tests invent inputs and check a rule that must always hold. They try 8 sets by default. For a critical rule, try
more:

```sh
blood test -k "shell word" --seeds 0:1000
```

## Adding a check

- Tests go in `familiar_tests.blood`. Start from `tidy_repo()` and change one thing.
- A new git question needs an answer in `Git.Canned`, which refuses commands it does not know.
- Before trusting a new test, break the code it covers and watch it fail. Do that in a copy outside this folder.

## Change-to-check matrix

| Changed | Minimum | Also |
| --- | --- | --- |
| Documents only | `python3 tools/check_docs.py` | Run any command you wrote down |
| Speech | The fast four | Read it aloud |
| Thresholds or moods | The fast four | Update the README's tables |
| `quote`, `tidy`, `refusal`, `read_merged` | The fast four, with 1,000 seeds for `quote` | A real repository with a hostile branch name |
| `gather` | All five | Check that `.git` is unchanged after a visit |
| Creature lists or `hatch` | Ask first (T-001) | Compare a few known repositories before and after |

## Known pitfalls

- **`blood test` skips tests whose result cannot have changed.** `cached=` in its summary counts them. They still count
  as passed.
- **`blood test -k` with no match exits 2.** It is a mistyped name, not a failing test.
- **The installed command is the built one.** `~/.local/bin/familiar` links to `./familiar`, so a change does nothing
  until `blood build -o ./familiar`.
- **Colour never appears through a pipe.** To see it from a script, use `script -qc familiar /dev/null`.
