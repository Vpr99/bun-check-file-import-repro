# bun check: namespace file import typed as string

`bun check` types `import * as a from "./a.ts" with { type: "file" }` as `string`. At runtime, `a` is a module namespace object. `tsc` accepts the same code.

```sh
bun install
bun check --no-script   # TS2322: Type 'string' is not assignable to type 'object'.
bunx tsc --noEmit --strict --module preserve --allowImportingTsExtensions --types bun index.ts   # passes
```
