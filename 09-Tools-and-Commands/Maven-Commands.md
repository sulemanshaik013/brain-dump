# Maven commands

Documentation: [Maven](../04-DevOps-and-Infrastructure/Maven.md).

## Generating a Maven project from an archetype

Purpose: creates a quickstart project without the interactive wizard.

```bash
mvn archetype:generate \
  -DgroupId=com.dummy.service \
  -DartifactId=dummy-service \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```

Notes:

- `interactiveMode=false` requires every archetype parameter to be supplied; a missing one fails instead of prompting.
- `-DarchetypeVersion=<version>` pins the archetype version, which keeps the generated project reproducible.

## Showing the effective settings

Purpose: shows the settings Maven actually uses after merging global, user and project configuration.

```bash
mvn help:effective-settings
```

Notes:

- The output is useful when a mirror, proxy or credential works in one shell and not another.
- `mvn help:effective-pom` answers the equivalent question for the POM.
