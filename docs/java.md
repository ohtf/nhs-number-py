# Java

Use [`ohtf/nhs-number-java`](https://github.com/ohtf/nhs-number-java) to standardise, validate and classify NHS-family identifiers on Java 17 or later. It is a prototype with no runtime dependencies. It does not generate or disguise numbers.

## Install locally

The library is not published to Maven Central. With Maven 3.9 and JDK 17 or later, build and install the `0.1.0-SNAPSHOT` into your local Maven repository:

```sh
git clone https://github.com/ohtf/nhs-number-java.git
cd nhs-number-java
mvn install
```

Add the dependency to your application's `pom.xml`:

```xml
<dependency>
  <groupId>org.openhealthtechnology</groupId>
  <artifactId>nhs-number-java</artifactId>
  <version>0.1.0-SNAPSHOT</version>
</dependency>
```

If your application does not use Maven, run `mvn package` in the library checkout and add `target/nhs-number-java-0.1.0-SNAPSHOT.jar` to your classpath.

## Validate a number

Save this as `Example.java`. The input is synthetic.

```java
import org.openhealthtechnology.nhsnumber.NhsNumber;
import org.openhealthtechnology.nhsnumber.Region;
import org.openhealthtechnology.nhsnumber.ValidationOptions;

class Example {
    public static void main(String[] args) {
        String input = "987-654-3210";
        var options = new ValidationOptions(Region.SYNTHETIC, true);

        System.out.println(NhsNumber.standardiseFormat(input).orElseThrow()); // 9876543210
        System.out.println(NhsNumber.regionOf(input).orElseThrow());          // SYNTHETIC
        System.out.println(NhsNumber.isValid(input, options));                // true
    }
}
```

To run the example directly from the library checkout after building the JAR:

```sh
java -cp target/nhs-number-java-0.1.0-SNAPSHOT.jar Example.java
```

## API at a glance

| Method or type | Result |
| --- | --- |
| `NhsNumber.standardiseFormat(input)` | `Optional<String>`. Ten ASCII digits without separators, or empty for malformed input. Does not check the checksum. |
| `NhsNumber.isValid(input)` | `boolean`. Checks format and Modulus 11. For Scottish CHI, also checks the encoded date and accepts Modulus 10 as an alternative. |
| `NhsNumber.isValid(input, options)` | `boolean`. Use `new ValidationOptions(region, checkMod10)` to require a range match or disable the alternative CHI checksum. Use `null` for the region if no match is required. |
| `NhsNumber.regionOf(input)` | `Optional<Region>`. Classifies by numeric range, without checking checksum or CHI date. |
| `NhsNumber.calculateChecksum(identifier)` / `NhsNumber.calculateChecksumMod10(identifier)` | `OptionalInt`. Takes exactly nine ASCII digits. Empty means malformed input; a Modulus 11 result of `10` cannot be used as a check digit. |
| `NumberRange` | Named inclusive numeric ranges. |

Prefer `String` to preserve leading zeroes. For full numbers, the API also accepts `long` and left-pads in-range non-negative values to ten digits. Non-ASCII digits in strings are rejected, not converted.

**A validation pass does not establish issuance or patient identity.** See the [library's safety notes](https://github.com/ohtf/nhs-number-java/blob/main/SAFETY.md) before considering live use. The [validation contract](https://github.com/ohtf/nhs-number-java/blob/main/spec/standard.md) documents the input rules and API differences. The [porting guide](other-languages.md) explains the shared fixture.
