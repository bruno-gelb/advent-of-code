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

```bash
uv run ruff check
uv run ruff format --check
uv run ty check
```
