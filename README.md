# vurev

Small TypeScript command for ptr report across DNS records, written so the output can be committed and diffed.

vurev - ptr report for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ptr report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/vurev/releases) and [wiki](https://github.com/gomyx/vurev/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx vurev sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/vurev
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
vurev [note] record #1: trailing dots make a name absolute; without one it may be co
vurev [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
vurev [repair] record #3: wildcard records do not match names that exist with other ty
vurev [pass] record #4: a CNAME cannot coexist with other records at the same name
vurev [pass] record #5: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vurev only handles ptr report for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
