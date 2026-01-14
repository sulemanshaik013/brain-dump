# JSON processing

Jackson serialisation/deserialisation edge cases, security risks and masking sensitive fields in logs.

## Guides and tutorials

- [Handling non-compliant JSON with Jackson](https://cowtowncoder.medium.com/handling-non-compliant-json-with-jackson-ad0047097392) - Jackson maintainer's notes on lenient parsing features.
- [Java JSON deserialization problems with ObjectMapper (Snyk)](https://snyk.io/blog/java-json-deserialization-problems-jackson-objectmapper/) - insecure defaults, polymorphic typing risks, CVE background.

## Troubleshooting and discussions

- [jackson-databind #3522](https://github.com/FasterXML/jackson-databind/issues/3522)
- [jackson-databind #2598](https://github.com/FasterXML/jackson-databind/issues/2598)
- [jackson-databind #3493](https://github.com/FasterXML/jackson-databind/issues/3493)

## Source code and examples

- [json-masker - Utf8Util](https://github.com/Breus/json-masker/blob/master/src/main/java/dev/blaauwendraad/masker/json/util/Utf8Util.java) - JSON-aware masking helper for log redaction.
