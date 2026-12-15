# belac usage

Use belac when you want default binary on media types to fail loudly in CI instead of quietly in production.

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
