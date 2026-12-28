# How Familiar works

A visit is a straight line: ask git some questions, decide what matters, hatch the creature, draw the page.

```text
git ──> Facts ──> needs ──> mood ──┐
          │                        ├──> page
          └─ first commit ─> beast ┘
```

| File | Its job |
| --- | --- |
| `git.blood` | Asks git the questions and reads the answers into `Facts` |
| `tend.blood` | Turns `Facts` into a list of `Need`s, and the needs into a `Mood` |
| `beast.blood` | Hatches the creature, draws it, and holds everything it says |
| `main.blood` | Reads the options, runs the visit and prints the result |
| `familiar_tests.blood` | The tests |
| `package.blood` | The package name, and what the program is allowed to touch |

Only `git.blood` runs another program. `tend.blood` and `beast.blood` are pure: the same input always gives the same output, which makes them easy to test.

## Following a visit

**1. Ask git** (`gather`). It runs up to seven commands: `rev-parse`, `status`, `remote`, `log` twice, `grep` and `for-each-ref`. The first two must succeed. If a later one fails, its fact stays at zero and the visit goes on. A repository with no commits stops after three, because it is an egg.

**2. Decide what matters** (`needs_of`). Each check is one `if`. A need has a kind, a count, a weight (called `heft`), a fact and a command. The list is sorted heaviest first.

**3. Choose a mood** (`mood_of`). It adds up the weights.

**4. Hatch the creature** (`hatch`). The first 16 digits of the first commit's hash seed a random number generator, which picks the species, both halves of the name, the title and the hat, in that order. The same seed always makes the same picks, so nothing has to be saved anywhere.

**5. Find the words** (`grumble`). The seed is mixed with the day number, so each line holds still for a day (in UTC) and may change the next.

**6. Draw the page** (`portrait`, `tiny` or `plain`).

## Staying harmless

- **It only looks.** Every git command it runs is a reading one, and each gets `--no-optional-locks`, which stops `git status` from refreshing git's index as a side effect.
- **It cannot hang for long.** Each git command is stopped after 20 seconds.
- **Suggested commands are safe to paste.** A branch name may legally contain `$`, `;` or quotes, so `quote` turns each name into a single shell word.
- **Names cannot control your terminal.** `tidy` replaces control characters in folder and branch names with `?`. A merged branch with such a name is left out of the list.
- **Its permissions are declared.** `package.blood` limits the program to running processes, the clock, environment variables and standard input and output. Reading files and using the network are not on the list.

## Enough Blood to read the code

| You see | It means |
| --- | --- |
| `fn f(x: T) -> U` | A function from `T` to `U`. The last expression is the result, so there is often no `return`. |
| `needs { Git }` | This function uses the `Git` service, and its caller has to supply one |
| `fails { Refused }` | This function can fail with `Refused` |
| `f()?` | Call `f`, and pass any failure up to my caller |
| `f() ?? 0` | Call `f`, and use 0 if it fails |
| `provide { Git.At(dir) } { ... }` | Inside these braces, `Git` means the real git in `dir` |
| `"$name has ${n + 1}"` | Text with values filled in. `$$` is a plain dollar sign. |
| `match x { .Cat => ... }` | Choose by case. The compiler insists that every case is covered. |

`needs` is what makes the tests simple. `gather` asks for a `Git` without caring which one. The program supplies `Git.At`, which runs git; the tests supply `Git.Canned`, which returns fixed text. `blood guide` prints Blood's own manual.

## Changing it

After any change:

```sh
blood check
blood test
blood lint
blood build -o ./familiar
```

**Teach it a new line.** Add a string to one of the lists in `grumble` or `idle_words` in `beast.blood`. `$n` stands for the count.

**Change when it speaks up.** Edit the numbers in `needs_of` in `tend.blood`, and the table in the README.

**Make it notice something new.**

1. Add a field to `Facts` in `git.blood`, and fill it in `gather`.
2. Add a name to `Kind` in `tend.blood`.
3. Add an `if` to `needs_of`.
4. Give it lines in `grumble`. The compiler refuses to build until you do.
5. If `gather` asks git a new question, teach `Git.Canned` its answer in the tests.

**Add a species.** Add it to `Species` and `SPECIES`, then to `species_name` and `draw`. Keep each row of the drawing under 17 characters; a test checks this.

One thing to know first: adding a species, name, title or hat changes how the picks fall, so **most existing creatures will hatch as somebody else**. Adding lines of speech is safe. It can change what a creature says today, never who it is.

## The tests

`blood test` runs all 13. Some check one example. Others are property tests: they invent inputs and check a rule that must always hold, such as "a quoted branch name is exactly one shell word". Each tries 8 sets of inputs by default. To try a thousand:

```sh
blood test -k "shell word" --seeds 0:1000
```

The tests never run the real git, so after changing `gather`, also run `./familiar` in a real repository.
