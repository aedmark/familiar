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

Under the whimsy is a repository health check. Each complaint has three parts: what the creature says, the plain fact, and a command that helps.

Familiar only looks. It never changes a repository, never fetches, and never runs the commands it suggests.

- [Using it](#using-it)
- [Reading a visit](#reading-a-visit)
- [What it notices](#what-it-notices)
- [In your prompt](#in-your-prompt)
- [Building and installing](#building-and-installing)
- [When something looks wrong](#when-something-looks-wrong)
- [How it works, and how to change it](docs/HOW_IT_WORKS.md)

## Using it

| Command | What it does |
| --- | --- |
| `familiar` | Visits the repository you are in, from any folder inside it |
| `familiar ../other` | Visits another repository |
| `familiar --tiny` | Prints one short line, such as `(O~O) 2` |
| `familiar --plain` | Prints one need per line with no creature, for scripts |
| `familiar --check` | Also exits 1 when anything needs tending |
| `familiar --help` | Lists the options |

`--check` combines with the others. If you pass both `--plain` and `--tiny`, `--plain` wins.

**Exit codes:** 0 for a visit, 1 for `--check` with something to tend, 2 for an error, such as a folder that is not a repository.

**`--plain` columns**, separated by tabs: weight, count, fact, command. A tidy repository prints nothing.

To see which of your repositories want attention, run this in the folder that holds them (bash or zsh):

```sh
for r in */; do test -e "$r/.git" && printf '%-26s%s\n' "$r" "$(familiar --tiny "$r")"; done
```

## Reading a visit

**The creature** comes from the repository's first commit, so it never changes, and everyone with a full clone meets the same one. **Its words** change once a day. **Its mood** comes from the weights of everything it noticed, added up:

| Face | Mood | Total weight |
| --- | --- | --- |
| `(^w^)` | content | 0 |
| `(-_-)` | asleep | 0, and no commit for 30 days |
| `(o.o)` | peckish | 1 or 2 |
| `(O~O)` | fretful | 3 to 5 |
| `(@#@)` | feral | 6 or more |
| `(  )` | an egg | The repository has no commits yet |

The number after a face is how many different things need tending, not their weight.

## What it notices

| Need | When it speaks up | Weight | Suggests |
| --- | --- | --- | --- |
| Files in conflict | Any | 3 | `git status` |
| Detached HEAD | Always | 2 | `git switch -c keep-this` |
| No remote | Always | 2 | `git remote add origin URL` |
| Uncommitted changes | 10 files, or any after 2 days | 1, or 2 from 30 files | `git add -p` |
| Untracked paths | 5 paths, or any after 2 days | 1 | `git status -u` |
| Commits not pushed | 3 commits, or any after 1 day | 1, or 2 from 20 commits | `git push` |
| Behind upstream | Any | 1, or 2 from 20 commits | `git pull --ff-only` |
| Stashes | Any | 1 | `git stash list` |
| Merged branches | Any | 1 | `git branch -d ...` |
| TODO, FIXME or HACK | 20 lines | 1 | `git grep ...` |

"After 2 days" counts from the last commit. This is how an ordinary day's work goes unremarked while forgotten work does not.

Some limits worth knowing:

- **Behind upstream** is as of your last `git fetch`, since Familiar never uses the network.
- **Commits not pushed** needs a branch with an upstream. A new branch you have never pushed is not noticed.
- **Merged branches** means merged into the commit you are on. It leaves out the current branch, branches checked out in another worktree, and `main`, `master`, `trunk`, `dev`, `develop`, `development`, `staging` and `production`. The suggested command names four at most.
- **Untracked paths** counts a new folder as one path, as `git status` does.
- **TODO lines** are counted in tracked files, across the whole repository.

## In your prompt

`familiar --tiny` prints nothing to standard output outside a repository, so it suits a prompt.

**fish**, in `~/.config/fish/functions/fish_right_prompt.fish`:

```fish
function fish_right_prompt
    command -q familiar; or return
    familiar --tiny 2>/dev/null
end
```

**zsh**, in `~/.zshrc`:

```sh
setopt prompt_subst
RPROMPT='$(familiar --tiny 2>/dev/null)'
```

**bash**, at the end of `~/.bashrc`:

```sh
PS1='$(familiar --tiny 2>/dev/null) '"$PS1"
```

It runs each time a prompt is drawn. In a repository of about 700 commits that took 0.14 seconds; a much larger one takes longer.

## Building and installing

Familiar is written in [Blood](https://github.com/anomalyco/blood), a young language that compiles to a native program. You need Blood 0.0.26, Clang 16 or newer, and git. Blood is pre-alpha, so a later version may need changes here.

If the shell cannot find `blood`, add its folder to your `PATH` first. For a copy in `~/.local/blood`, that is `fish_add_path ~/.local/blood` in fish, or `export PATH="$HOME/.local/blood:$PATH"` in bash and zsh.

```sh
git clone https://github.com/aedmark/familiar && cd familiar
blood test
blood build -o ./familiar
ln -s "$PWD/familiar" ~/.local/bin/familiar
```

The link needs making only once: after a change, `blood build -o ./familiar` updates the command everywhere. The program is not kept in git, so a fresh clone needs a build. Familiar has only been run on Linux x86-64.

## When something looks wrong

| You see | Why |
| --- | --- |
| `nothing to haunt here (...)` | The folder is not a git repository, or is a bare one. Git's own reason is in the brackets. |
| A different creature from a colleague's | One of you has a shallow clone, whose history starts at a later commit. `git fetch --unshallow` brings back the real one. |
| No colour | Colour is only for terminals. Pipes, prompts, `TERM=dumb` and `NO_COLOR` all turn it off. |
| `familiar: command not found` | The link in `~/.local/bin` is missing, or this folder has moved. Rebuild, and link it again. |

## Working on it

[How it works](docs/HOW_IT_WORKS.md) is the place to start. Planned work is in the [roadmap](ROADMAP.md), the reasons behind the design are in [decisions](docs/DECISIONS.md), and the [handoff](docs/HANDOFF.md) says where things stand today. The [documentation map](docs/README.md) lists the rest.

The repository keeps its own memory with [The Manifold](https://github.com/aedmark/the-manifold), so a person or a coding agent can pick it up cold.

Found a security problem? See [security](docs/SECURITY.md).

## Licence

MIT. See [`LICENSE`](LICENSE).
