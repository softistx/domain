# nxgt-domain

Domain building blocks, published as `@softistx/*`: pure, typed, no I/O.

Public on npmjs; a registry that proxies npmjs keeps working.

| Package                             | What it is                                                                             |
| ----------------------------------- | -------------------------------------------------------------------------------------- |
| [`@softistx/units`](packages/units) | units of measure: families, item conversions, decimal-safe rounding, frozen quantities |

Bun workspace, versioned with changesets. See [AGENTS.md](AGENTS.md).

```bash
bun install
bun run check && bun run build && bun run typecheck && bun run test && bun run verify:artifacts
```
