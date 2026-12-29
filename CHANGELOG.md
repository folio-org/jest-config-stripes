# Change history for jest-config-stripes

## 5.0.0 IN PROGRESS

* **BREAKING** Supply Jest v30. Convert from CJS to ESM. Refs STRIPES-1042.
* `@swc/jest` is FAST. Just transform all files. Refs STRIPES-1050.
* Omit `regenerator-runtime`; `async` support is universal now. Refs STRIPES-1056.
* Parse `.ts` and `.tsx` files as TypeScript; `@swc/jest` was parsing them as ECMAScript. Refs STRIPES-1064.

## 4.0.0 IN PROGRESS

* Ship TypeScript declarations for `testing-library/*` re-exports. Refs STRIPES-1020.
* Align `collectCoverageFrom` extensions with `testMatch` to include `.ts` and `.tsx`. Refs STRIPES-1021.
* Depend on and re-export the default from `axe-core` as `axe`. Refs STRIPES-964.
* Export `runAxeTest()`. Refs STRIPES-1036.
* **BREAKING** Bump `engines.node` to `^22`. Refs STRIPES-1041.
* Update pure-ESM module list: add `keyboardjs`. Refs STRIPES-1046.

## [3.1.0](https://github.com/folio-org/eslint-config-stripes/tree/v3.1.0) (2026-04-15)
[Full Changelog](https://github.com/folio-org/eslint-config-stripes/compare/v3.1.0...v3.0.2)

* Want to reexport `@testing-library/react-hooks`? Better depend on it. Refs STRIPES-1014.
* Fix typo, allowing .ts test files to be properly recognized.

## [3.0.2](https://github.com/folio-org/eslint-config-stripes/tree/v3.0.2) (2025-02-24)
[Full Changelog](https://github.com/folio-org/eslint-config-stripes/compare/v3.0.2...v3.0.1)

* Loosen GA workflow compatibility to `^1.0.0`.

## [3.0.1](https://github.com/folio-org/eslint-config-stripes/tree/v3.0.1) (2025-02-24)
[Full Changelog](https://github.com/folio-org/eslint-config-stripes/compare/v3.0.1...v3.0.0)

* Do not attempt to publish no-existent module descriptor.

## [3.0.0](https://github.com/folio-org/eslint-config-stripes/tree/v3.0.0) (2025-02-24)
[Full Changelog](https://github.com/folio-org/eslint-config-stripes/compare/v3.0.0...v2.0.0)

* Transform `ts`, `tsx` files in addition to `js`, `jsx`.
* *BREAKING* @folio/stripes-webpack 6

## [2.0.0](https://github.com/folio-org/eslint-config-stripes/tree/v2.0.0) (2023-10-11)
[Full Changelog](https://github.com/folio-org/eslint-config-stripes/compare/v1.0.0...v2.0.0)

* BREAKING @testing-library/dom 9
* BREAKING @testing-library/react 14
* BREAKING @testing-library/user-event 14
* BREAKING jest-junit 16
* BREAKING jsdom 22

## 1.0.0 IN PROGRESS

* Provide `jest` v29, `@testing-library/*`, and related deps.
* Re-export `@testing-library/*`.
* Keep a list of pure-ESM modules which must be transpiled for jest.
