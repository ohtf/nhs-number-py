# JavaScript / TypeScript

Use [`@ohtf/nhs-number-js`](https://www.npmjs.com/package/@ohtf/nhs-number-js) to standardise, validate and classify NHS-family identifiers. The library has no runtime dependencies. It does not generate or disguise numbers.

## Install and run

The examples use npm version `0.1.0` of the library. On Node.js, use Node 22.13 or later.

```sh
npm install @ohtf/nhs-number-js@0.1.0
```

Save this as `example.mjs` and run `node example.mjs`. The input is synthetic.

```js
import { isValid, regionOf, standardiseFormat } from '@ohtf/nhs-number-js';

const input = '987-654-3210';
console.log(standardiseFormat(input));                  // 9876543210
console.log(regionOf(input));                           // SYNTHETIC
console.log(isValid(input, { forRegion: 'SYNTHETIC' })); // true
```

The same imports work in TypeScript and in browser projects that use a bundler. TypeScript declarations are included; there is no separate `@types` package to install.

```ts
import { isValid, type ValidationOptions } from '@ohtf/nhs-number-js';

const options: ValidationOptions = { forRegion: 'SYNTHETIC' };
console.log(isValid('987-654-3210', options)); // true
```

## API at a glance

| Export | Result |
| --- | --- |
| `standardiseFormat(input)` | Ten ASCII digits without separators, or `''` for unparseable input. Does not check the checksum. |
| `isValid(input, options?)` | `boolean`. Use `forRegion` to require a range match, or `checkMod10: false` to require Modulus 11 for Scottish CHI. The default also accepts Modulus 10 for CHI and always checks the CHI calendar date. |
| `regionOf(input)` | A region name or `null`. This checks the numeric range, not the checksum or CHI date. |
| `calculateChecksum(identifier)` / `calculateChecksumMod10(identifier)` | Check digit for exactly nine ASCII digits, or `null` for malformed input. A Modulus 11 result of `10` cannot be used as a check digit. |
| `RANGES` | Inclusive numeric range boundaries. |

Prefer strings to preserve leading zeroes. Full numbers accept compact digits or `3-3-4` groups separated by single spaces or hyphens. Separators must match, and non-ASCII digits are rejected rather than converted.

**A validation pass does not establish issuance or patient identity.** See the [library's safety notes](https://github.com/ohtf/nhs-number-js/blob/main/SAFETY.md) before considering live use. The [validation contract](https://github.com/ohtf/nhs-number-js/blob/main/spec/standard.md) documents the input rules and API differences. The [porting guide](other-languages.md) explains the shared fixture.
