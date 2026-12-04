# advent of code

My solutions to [Advent of Code](https://adventofcode.com), sometimes in several languages for the same year.

## Layout

```
2026/
  python/
    day01/
  ts/
    day01/
```

One folder per year, one folder per language inside it, one folder per day inside that.

2026 in TypeScript is a challenge with its own rules: [2026/ts](2026/ts/README.md).

## No inputs here

Puzzle inputs and puzzle texts aren't in this repo: the author of Advent of Code
[asks](https://adventofcode.com/about) not to publish them. Inputs are fetched with
[advent-of-code-data](https://pypi.org/project/advent-of-code-data/) (`aocd`), which caches them outside the repo,
in `~/.config/aocd/`, and sends a User-Agent.

## Setup

```bash
uv sync
```

Put your session cookie (from the browser's devtools, the `session` cookie on adventofcode.com) in
`~/.config/aocd/token`, or in the `AOC_SESSION` environment variable.

## Checks

A [pre-commit](https://pre-commit.com) hook runs the three checks below before each commit. Install it once after `uv sync`:

```bash
uv run pre-commit install
```

Run them by hand on the whole repo with `uv run pre-commit run --all-files`, or one by one:

```bash
uv run ruff check
uv run ruff format --check
uv run ty check
```
