# sipeb

With a default limit of 5309 findings, sipeb is a single-purpose TypeScript program with no dependencies: point it at a path, read the short report, and use the exit status in scripts.


## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Install

```sh
npm install github:fehoz/sipeb
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sipeb input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |


## Overview

sipeb is a small TypeScript tool for ini sections on environment files: it reads input, reports what it finds, and exits with a clear status code.

sipeb: compact env utility for ini sections (typescript)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, secrets end up in .env files that get committed.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled.

## Example report

```
sipeb: variable 1: ok - duplicate keys silently override earlier ones
sipeb: variable 2: warn - secrets end up in .env files that get committed
sipeb: variable 3: warn - .env files have no single standard for quoting or escaping
sipeb: variable 4: fix - export prefixes are accepted by some loaders and not others
sipeb: variable 5: fix - variable expansion like ${VAR} is loader-specific
sipeb: variable 6: warn - multi-line values need quotes and are often mishandled
sipeb: variable 7: warn - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
