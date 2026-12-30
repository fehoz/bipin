# badan

badan checks JSON documents for diff diff problems and prints a short, stable report you can diff in CI.

badan: compact json utility for diff diff (typescript)


## Links

- [Releases](https://github.com/fehoz/bipin/releases) and [wiki](https://github.com/fehoz/bipin/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: key order is not significant, so canonical output needs an explicit sort, and duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Usage

```sh
npx badan input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Deeply nested arrays can exhaust a recursive parser's stack.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/bipin
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
badan: document 1: fix - key order is not significant, so canonical output needs an e
badan: document 2: fix - duplicate object keys are legal per RFC 8259 but most parser
badan: document 3: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
badan: document 4: fix - deeply nested arrays can exhaust a recursive parser's stack
badan: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
badan: document 6: warn - a UTF-8 byte order mark before the first brace breaks many s
badan: document 7: ok - key order is not significant, so canonical output needs an e
badan: document 8: ok - duplicate object keys are legal per RFC 8259 but most parser
badan: document 9: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
