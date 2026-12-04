# kufuv

kufuv validates XML documents for id unique and reports problems in a stable, sortable format.

Id unique checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about id unique
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kufuv/releases) and [wiki](https://github.com/tahuq/kufuv/wiki)

## The problem

What goes wrong in practice: external entities can read local files if the parser resolves them (XXE); and separately, CDATA sections and escaped text are equivalent after parsing.

## Quick start

```sh
npx kufuv sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- An XML declaration's encoding must match the actual bytes.
- Whitespace between elements may or may not be significant.

## Setup

```sh
npm install github:tahuq/kufuv
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

External entities can read local files if the parser resolves them (XXE). CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace. An XML declaration's encoding must match the actual bytes. Whitespace between elements may or may not be significant.

## Example run

```
[WARN] kufuv element=1 external entities can read local files if the parser resolve
[WARN] kufuv element=2 CDATA sections and escaped text are equivalent after parsing
[OK] kufuv element=3 attribute order is not significant, so canonical form needs 
[FIXABLE] kufuv element=4 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] kufuv element=5 an XML declaration's encoding must match the actual bytes
[WARN] kufuv element=6 whitespace between elements may or may not be significant
[WARN] kufuv element=7 external entities can read local files if the parser resolve
[FIXABLE] kufuv element=8 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] kufuv element=9 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
