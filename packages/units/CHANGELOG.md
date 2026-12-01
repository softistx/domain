# @nxgt/units

## 0.2.2

### Patch Changes

- [#29](https://github.com/softistx/domain/pull/29) [`60d66c3`](https://github.com/softistx/domain/commit/60d66c322ea8c5e479e8c6a5529c9140fbf3f6ab) Thanks [@SteveGT96](https://github.com/SteveGT96)! - publish publicly on npmjs

## 0.2.1

### Patch Changes

- [#13](https://github.com/softistx/nxgt-domain/pull/13) [`dbc784d`](https://github.com/softistx/nxgt-domain/commit/dbc784d5c6004a1651e857905d78261991cc24fd) Thanks [@SteveGT96](https://github.com/SteveGT96)! - The package is now public on npmjs: install it with a plain `bun add @softistx/units`, with no registry mapping, `bunfig.toml` or token. A registry that proxies npmjs keeps working.

## 0.2.0

### Minor Changes

- [#8](https://github.com/softistx/nxgt-domain/pull/8) [`f8d3ed5`](https://github.com/softistx/nxgt-domain/commit/f8d3ed54325019d28a3209842ee230d9d7174d37) Thanks [@SteveGT96](https://github.com/SteveGT96)! - The package moved from `@nxgt/units` (npm) to `@softistx/units` on GitHub Packages, private. Nothing in the API changed: replace `@nxgt/units` with `@softistx/units` in your imports and `package.json`, and add the `@softistx` scope to `bunfig.toml` with a token that has `read:packages`. `@nxgt/units` gets no new version.

## 0.1.0

### Minor Changes

- [#2](https://github.com/softistx/nxgt-domain/pull/2) [`9dfcb56`](https://github.com/softistx/nxgt-domain/commit/9dfcb56f5aed4910ca02ce6ecf54abb13d04cfc8) Thanks [@SteveGT96](https://github.com/SteveGT96)! - First release: `Unit`, `Conversion` and `Quantity` types, decimal-safe `round`, `assertDecimals` and `decimalPlaces`, `convert` inside a family, `factorToBase` and `resolveQuantity` with the item's conversion table winning over the family, and `UnitsError` with a `code`.
