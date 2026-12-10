---
title: Implementing an NHS Numbers package in other languages
authors: Dr Marcus Baw
---

# Implementing an NHS Numbers package in other languages

**Please do.** NHS number handling should not be reimplemented badly, in a hurry, inside every project that needs it - and it certainly should not be reimplemented from a half-remembered description of the check-digit algorithm. If you are writing an NHS number library for Rust, Go, C#, TypeScript, Java, R, or anything else, you are welcome to build on this work.

To make that easier we publish a **language-agnostic test vector file** that captures how this library behaves.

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

Read the JSON in whatever your language's test framework prefers, and drive a table test from it. There is a worked example in [`tests/test_vectors.py`](https://github.com/ohtf/nhs-number-py/blob/main/tests/test_vectors.py) - it is the same file being used to check the Python implementation, so the vectors cannot quietly rot.

The `region` and `range` values are names (`"SCOTLAND"`, `"UNALLOCATED_1"`), so map them onto whatever you call those concepts.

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

This project is **MIT licensed**, and that covers the test vectors as much as the code. In practice:

- **You may use the vectors freely**, including in a commercial product, and including in a library that competes with this one. You do not need to ask.
- **Attribution is appreciated but not required.** If you found this useful, a line in your README saying your implementation is checked against the vectors from [ohtf/nhs-number-py](https://github.com/ohtf/nhs-number-py) is genuinely helpful to us - it is how other people find the project, and how we find out our work was worth doing. But it is a courtesy, not a condition. Build the thing.
- **We would love to know.** Open an issue or a discussion to tell us your implementation exists and we will add it to the list below. If you find a case where our vectors are wrong, or a case we should have covered, that is one of the most valuable contributions you can make - please raise it.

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
- [Walkthrough](walkthrough.md) - what the library actually does, with real worked examples

And two things that catch people out:

1. **CHI (Scottish) numbers are not opaque.** Their first six digits are a date of birth as `DDMMYY`, so a CHI number containing an impossible date is invalid however good its check digit is. Note also that two-digit years are ambiguous, and a `29/02/YY` case can hinge on which century you resolve to.
2. **A checksum of 10 means the number is invalid.** There is no single digit that can match it, so those identifiers can never form a valid number. It is an easy branch to get subtly wrong, and it is covered in the vectors.
