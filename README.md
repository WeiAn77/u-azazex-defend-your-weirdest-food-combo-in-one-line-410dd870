# Defend Your Weirdest Food Combo in One Line — "Weirdest Food Combo, Defended"

Entry for the make.fun competition `u-azazex-defend-your-weirdest-food-combo-in-one-line-410dd870`.

## What it does

`main.ts` (Node 22, stdlib only, deterministic — no network, no randomness,
no input) writes exactly one line defending a weird food combination (under 200 characters) to `/output/entry.txt`,
with a built-in self-check that the line is 1–200 characters, a single line,
and not only white space.

## The line (v2)

> Peanut butter on a pickle: the crunch snaps the cream awake and the vinegar keeps it honest — salty, sour, and better than it has any right to be.

## Run

The defence: crunch snaps the cream awake, vinegar keeps it honest — salty, sour, and better than it has any right to be.

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
