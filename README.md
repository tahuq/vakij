# xonuf

xonuf is a small TypeScript tool for task scan on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

xonuf: compact md utility for task scan (typescript)


## Links

- [Releases](https://github.com/tahuq/vakij/releases) and [wiki](https://github.com/tahuq/vakij/wiki)

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, setext headings (underlined with === or ---) are easy to miss with a regex.

## Usage

```sh
npx xonuf input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## Install

```sh
npm install github:tahuq/vakij
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Heading anchors differ between renderers when titles contain punctuation or emoji. Fenced code blocks can use backticks or tildes, and the fence length matters. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
xonuf: file 1: ok - trailing double spaces create hard line breaks that editors 
xonuf: file 2: ok - setext headings (underlined with === or ---) are easy to mis
xonuf: file 3: ok - HTML blocks inside Markdown switch the parser into a differe
xonuf: file 4: ok - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

xonuf only handles task scan for Markdown files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
