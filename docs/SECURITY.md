# Security

What Familiar trusts, and how to report a problem. It is not a claim that the program has none.

## Report a problem

Report it privately [on GitHub](https://github.com/aedmark/familiar/security/advisories/new) (you need a GitHub account).
Please do not open a public issue. Say what happened, how to make it happen again, and which commit and system you used.
Only the latest `main` gets fixes.

## What matters here

Familiar reads repositories that other people may have written to, and people run it on every prompt. The rules, and
what enforces each, are in [ARCHITECTURE.md](ARCHITECTURE.md), "Invariants" and "Boundaries". These would be security
problems:

- A visit changes a repository, or runs a command it only meant to suggest.
- A suggested command does something other than what it says, because of a branch name.
- Text from a repository reaches the terminal with its control characters intact.

## What it does not protect against

- **Git's own configuration.** Git can run programs that a repository's `.git/config` names. Visiting a repository is
  as safe as running `git status` in it, so take the same care with a `.git` folder somebody sent you.
- **A young compiler.** Blood is pre-alpha, and its own security page says its ownership checker has known gaps.
