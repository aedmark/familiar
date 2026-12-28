# Documentation map

Each fact has one authoritative home; other documents link to it instead of copying it.

| Document | For | Owns | Update when |
| --- | --- | --- | --- |
| [`../README.md`](../README.md) | Users | Options, moods, thresholds, prompt setup, building | Anything a user sees changes |
| [`HOW_IT_WORKS.md`](HOW_IT_WORKS.md) | Someone new to the code | The guided tour, the Blood primer, recipes for changes | A step of a visit or a recipe changes |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Developers | Invariants, boundaries, dependencies, failure modes | A rule, boundary or dependency changes |
| [`TESTING.md`](TESTING.md) | Developers | Commands, what they prove, pitfalls | A check or its limits change |
| [`SECURITY.md`](SECURITY.md) | Users and reporters | Reporting, and what is not protected | A boundary or the way to report changes |
| [`DECISIONS.md`](DECISIONS.md) | Future deciders | Reasons, alternatives, held tensions, open questions | A choice is made, reversed or answered |
| [`HANDOFF.md`](HANDOFF.md) | The next session | Current state, what is unverified, next steps | Work pauses or current state changes |
| [`../ROADMAP.md`](../ROADMAP.md) | Maintainer and agents | Planned work and its status | Plans change |
| [`../AGENTS.md`](../AGENTS.md) | Coding agents | Standing rules, preferences, protected areas, terms | A lasting rule or preference changes |

Update a document because a fact changed, not because a session ended.

## Left out on purpose

The Manifold also ships contributing, changelog, archive and local-model files. D-005 says why they are not
here and what would bring each one back.

## Style

- Lead with the reader's task or the current truth.
- Use exact commands and repository-relative paths.
- Date observations that can change, and name the environment.
- Keep secrets, personal information and other repositories' private details out of documents and tests.
