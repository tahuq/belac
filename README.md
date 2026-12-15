# belac

Use belac when you want default binary on media types to fail loudly in CI instead of quietly in production.

Default binary checks for media types (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/belac
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx belac sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N types |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: multipart boundaries must not appear inside any part body. Example two: application/octet-stream is the safe default for unknown binary data.

## Checks

- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[FIXABLE] belac type=1 multipart boundaries must not appear inside any part body
[OK] belac type=2 application/octet-stream is the safe default for unknown bin
[OK] belac type=3 file extensions map to types differently across operating sy
[WARN] belac type=4 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- No release yet.
