# Familiar

A read-only repository health check with a creature on the front, written in Blood (`package.blood` + `.blood` files).

- Use: `README.md`. Design, and recipes for common changes: `docs/HOW_IT_WORKS.md`. Update both when behaviour changes.
- Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
- Run `blood check`, `blood test` and `blood lint` after edits (check and test auto-sync disk).
- Familiar never changes a repository or uses the network. Ask git only reading questions, and only through the `Git` service.
- Text from a repository is untrusted: pass names through `quote` before a suggested command, and `tidy` before the terminal.
- Changing `SPECIES`, `HEADS`, `TAILS`, `TITLES` or `HATS`, or the order of picks in `hatch`, changes existing creatures. Ask first.
