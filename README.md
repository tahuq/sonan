# sonan

Lint-style xpath score checks for XML documents, implemented in TypeScript with zero dependencies.

Xpath score checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about xpath score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/sonan/releases) and [wiki](https://github.com/tahuq/sonan/wiki)

## Quick start

```sh
npx sonan sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: namespace prefixes are arbitrary; only the URI identifies the namespace; and separately, external entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:tahuq/sonan
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.
- An XML declaration's encoding must match the actual bytes.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing.

## Example run

```
[FIXABLE] sonan element=1 namespace prefixes are arbitrary; only the URI identifies th
[WARN] sonan element=2 external entities can read local files if the parser resolve
[FIXABLE] sonan element=3 whitespace between elements may or may not be significant
[WARN] sonan element=4 attribute order is not significant, so canonical form needs 
[WARN] sonan element=5 an XML declaration's encoding must match the actual bytes
[FIXABLE] sonan element=6 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] sonan element=7 namespace prefixes are arbitrary; only the URI identifies th
[OK] sonan element=8 external entities can read local files if the parser resolve
[OK] sonan element=9 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
