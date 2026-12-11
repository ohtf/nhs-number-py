---
title: Porting and test vectors
authors: Dr Marcus Baw
---

# Porting and test vectors

Use the shared test vectors to check a new library against the Python reference. If you just need to use an existing library, start with the [JavaScript / TypeScript](javascript.md) or [Java](java.md) guide.

## The test vectors

[`tests/vectors/nhs_number_cases.json`](https://github.com/ohtf/nhs-number-py/blob/main/tests/vectors/nhs_number_cases.json)

It is UTF-8 JSON, with one section per behaviour, each a list of inputs and their expected results:

| section | pins |
| --- | --- |
| `calculate_checksum` | the Modulus 11 check digit for an identifier, including the `null` cases and the special checksum-of-10 case |
| `calculate_checksum_mod10` | the alternative Modulus 10 check digit for a CHI identifier |
| `standardise` | cleaning up string input - spaces, hyphens, surrounding whitespace, and what counts as unparseable |
| `standardise_from_int` | integer input, including zero-padding and out-of-range integers |
| `is_valid` | overall validity, including formatted input, CHI date-of-birth rejection, and the optional modulus-10 compatibility switch |
| `is_valid_for_region` | validity when a specific region is required, including the compatibility switch |
| `region_of` | which region a number falls into |
| `range_boundaries` | the exact start and end of every named range, including unallocated, reserved, synthetic, and the full numeric range |

Each case may carry a `note` explaining *why* it is what it is, which is often the most useful part - several of them encode decisions that are not obvious from the algorithm alone.

`is_valid` and `is_valid_for_region` cases may set `check_mod10`; when omitted, it is `true`. `region_of` may use `null` where a well-formed number falls outside every known range.

If your implementation passes these vectors, it agrees with the reference on the cases tested.

### ASCII digits in full-number inputs

Use ASCII `0`-`9` in all ten digit positions. Reject other decimal digits, even when they look like ASCII, rather than converting them. See the [usage examples](usage.md#standardise_format).

Python 3.0.0 could accept these lookalikes and return them unchanged. [Python #124](https://github.com/ohtf/nhs-number-py/pull/124) added three conformance cases and brought Python's full-number parsing into line with JavaScript/TypeScript, Java and the Rust parser, which already rejected them. This does not change Python's standalone checksum helpers, which can still accept non-ASCII decimal digits.

### Using them

Start from the [identifier rules](nhs-numbers.md), not from the examples alone. Keep parsing and validation deterministic and independent of live registries. Use the fixture to check the resulting behaviour.

1. **Pin a reviewed Python commit.** Copy the complete JSON file into your test resources and record the upstream commit and SHA-256 digest. For example, the [73-case fixture at `97d6500`](https://github.com/ohtf/nhs-number-py/blob/97d650089c3ba8de09c0f89a9869dc2799e748e0/tests/vectors/nhs_number_cases.json) has SHA-256 `b84900b004699d10b23afbd009fd6b88555081a132e608020b452a9b426bcf64`. Keep the file byte-for-byte unchanged and read it as UTF-8. Tests should use the local copy, not fetch a moving branch.
2. **Call your public API for each case.** Preserve JSON strings as strings, including leading zeroes, non-ASCII digits and whitespace. Keep JSON integer inputs as exact integers in the sections that use them. Map `region` and `range` names, such as `SCOTLAND` and `UNALLOCATED_1`, to your own types. Adapt return types only: for example, compare Java's empty `Optional<String>` as `""` in `standardise`, and its empty `OptionalInt` as `null` in the checksum sections. Do not trim, convert or repair inputs in the test harness.
3. **Run every section in CI.** Ignore the top-level metadata keys starting with `_`. Check that the harness recognises every other section so a new section cannot be skipped silently. If the library deliberately supports only a subset, record which sections or cases it does not cover and why. Do not report full conformance.
4. **Review updates as behaviour changes.** Diff the old and new inputs and expected results before updating the pin, then rerun the suite. If you think an expectation is wrong, raise it in the reference repository. Do not edit expected values to make a test pass.

The [Python](https://github.com/ohtf/nhs-number-py/blob/main/tests/test_vectors.py), [JavaScript](https://github.com/ohtf/nhs-number-js/blob/main/tests/conformance/vectors.test.mjs) and [Java](https://github.com/ohtf/nhs-number-java/blob/main/src/test/java/org/openhealthtechnology/nhsnumber/ConformanceTest.java) harnesses show how to cover every section. This smaller example checks just one section with Node's built-in test runner. Use the [npm install command](javascript.md#install-and-run) to try it. Save it as `vectors.test.mjs` next to your fixture, then run `node --test vectors.test.mjs`. For a new port, substitute your own public API for the import.

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { test } from 'node:test';
import { standardiseFormat } from '@ohtf/nhs-number-js';

const fixture = new URL('./nhs_number_cases.json', import.meta.url);
const vectors = JSON.parse(readFileSync(fixture, 'utf8'));
assert.ok(Array.isArray(vectors.standardise) && vectors.standardise.length > 0);

for (const [index, { input, output }] of vectors.standardise.entries()) {
  test(`standardise case ${index + 1}`, () => {
    assert.equal(standardiseFormat(input), output);
  });
}
```

## What passing the vectors means for safety

- **Format, checksum and range checks are not identity checks.** A number that passes could be unissued, synthetic or belong to someone else. A range match is not evidence of where a patient lives. Never use a passing result on its own to link records or verify a patient.
- **Keep tests away from live data and systems.** Use the shared fixture for conformance and documented synthetic identifiers for new examples. Do not copy patient identifiers into tests, bug reports, or logs. Do not use fixture values or generated numbers in queries against live registries.
- **Test what the fixture cannot cover.** Add native tests for type coercion, malformed input, and how callers handle rejection. If your port will be used in a patient workflow, passing the vectors is only one piece of evidence. The deploying organisation still needs to assess the integration and use its approved identity checks.

## What is deliberately *not* in the vectors

Knowing what has been left out matters as much as what is in:

- **Language-specific input robustness.** The Python library guarantees it never raises on odd input - `None`, a list, a float, an arbitrary object all just come back invalid. That is a Python-shaped promise; your language will have its own idea of what "unparseable input" means, so it is tested natively rather than in the shared vectors.
- **Random generation.** `generate()` returns random numbers, so there is nothing fixed to pin. What you should assert instead are the *properties*: every generated number is valid, falls inside the requested region, and - with no region given - comes from the synthetic/test range and never a live one.
- **`disguise()` output.** Deliberately excluded, and worth explaining. The fake number is derived from a seeded pseudo-random generator, so reproducing our exact outputs would mean reimplementing CPython's Mersenne Twister bit-for-bit *and* consuming it in exactly the same order. That would be pinning an implementation detail, not a behaviour. Assert the properties instead:
    - the same real number and seed always give the same fake
    - a different seed gives a different fake
    - the fake is itself a valid number
    - an NHS number's fake comes from the synthetic range, so it can never collide with a live number
    - a CHI number's fake is CHI-shaped, with digits 7-8 set to `99`, and carries a *different* date of birth - the original date is not preserved, because a date of birth is identifying in its own right
    - unparseable input, and numbers from ranges that are not supported, raise rather than returning something wrong

## Licence and attribution

You can reuse the fixture, including in commercial software, under the [MIT licence](https://github.com/ohtf/nhs-number-py/blob/main/LICENSE). Keep the copyright and permission notices with copies. A README link to the fixture pin and your test results helps users see what your port covers.

## Libraries in other languages

| Language | Library | Notes |
| --- | --- | --- |
| JavaScript / TypeScript | [ohtf/nhs-number-js](https://github.com/ohtf/nhs-number-js) | OHTF library; tests against a vendored copy of the shared fixture. |
| Java | [ohtf/nhs-number-java](https://github.com/ohtf/nhs-number-java) | OHTF prototype requiring Java 17 or later; tests against a vendored copy of the shared fixture. |
| Clojure / ClojureScript | [wardle/nhs-number](https://github.com/wardle/nhs-number) by Mark Wardle | Validation, formatting and generation of UK NHS Numbers. Eclipse Public License 2.0. |
| Rust | [joelparkerhenderson/nhs-number-using-rust](https://github.com/joelparkerhenderson/nhs-number-using-rust) by Joel Parker Henderson | Published as [nhs-number on crates.io](https://crates.io/crates/nhs-number). A [proposed opt-in OHTF API](https://github.com/joelparkerhenderson/nhs-number-using-rust/pull/2) is checked separately against the full shared fixture. |

The Clojure and Rust projects are independently maintained.

Maintaining another one? [Tell us](https://github.com/ohtf/nhs-number-py/issues) and we will list it here.

## Before you start

Two documents will save you time:

- [About NHS Numbers](nhs-numbers.md) - the number ranges, and the Modulus 11 check digit algorithm in full
- [Walkthrough](walkthrough.md) - what the Python library does, with worked examples

And two things that catch people out:

1. **CHI (Scottish) numbers are not opaque.** Their first six digits are a date of birth as `DDMMYY`, so a CHI number containing an impossible date is invalid however good its check digit is. Note also that two-digit years are ambiguous, and a `29/02/YY` case can hinge on which century you resolve to.
2. **A checksum of 10 means the number is invalid.** There is no single digit that can match it, so those identifiers can never form a valid number. It is an easy branch to get subtly wrong, and it is covered in the vectors.
