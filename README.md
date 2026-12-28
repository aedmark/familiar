# Familiar

A small creature that lives in your git repository and tells you what needs tending.

```text
     .-.
    (O O)        Murworth, collector of lost socks
    | ~ |        a minor ghost, haunting bespoke for 53 days
    '~~~'        mood: fretful

  "Nothing is committed. Least of all you."
    142 files changed and not committed
    $ git add -p
```

Each repository hatches its own creature from its first commit, so everyone who has a full clone meets the same one. Its mood follows the state of the repository, and every grumble comes with the plain fact behind it and a command that helps. A repository with no commits is an egg.

Familiar only looks. It asks git questions and never changes a repository, fetches, or uses the network.

## Use

```sh
familiar              # visit the repository you are in
familiar ../other     # visit another one
familiar --tiny       # (O~O) 2, for a shell prompt
familiar --plain      # tab-separated: weight, count, fact, fix
familiar --check      # exit 1 when anything needs tending
```

Exit codes: 0 for a visit, 1 for `--check` with something to tend, 2 for an error. `NO_COLOR` is respected.

## What it notices

| Need | When | Weight |
| --- | --- | --- |
| Conflicts | any | 3 |
| Detached HEAD | always | 2 |
| No remote | always | 2 |
| Uncommitted changes | 10 files, or any after 2 days without a commit | 1, or 2 from 30 files |
| Untracked paths | 5, or any after 2 days without a commit | 1 |
| Unpushed commits | 3, or any after 1 day without a commit | 1, or 2 from 20 |
| Behind upstream | any, as of your last fetch | 1, or 2 from 20 |
| Stashes | any | 1 |
| Merged branches | any that are not a trunk or checked out elsewhere | 1 |
| TODO, FIXME, HACK | 20 lines | 1 |

The weights add up to a mood: content at 0, peckish from 1, fretful from 3, feral from 6. A tidy repository left alone for 30 days falls asleep.

## Build

Familiar is written in [Blood](https://github.com/anomalyco/blood) 0.0.26, which is pre-alpha, so a later compiler may need changes here.

```sh
blood test
blood build -o ./familiar
```

`git.blood` asks git the questions, `tend.blood` decides what matters, `beast.blood` holds the creatures and their lines, and `main.blood` draws the page. To add a line, add a string to a list in `grumble`.
