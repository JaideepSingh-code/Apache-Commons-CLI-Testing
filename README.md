# Apache Commons CLI — Mutation Testing & Automated Test Generation

Mutation testing and automated test generation for the [Apache Commons CLI](https://commons.apache.org/proper/commons-cli) library using PIT, EvoSuite, and JUnit 5.

## Overview

This project applies advanced software testing techniques to Apache Commons CLI — a widely-used Java library for command-line argument parsing. The focus is on evaluating test suite quality through mutation testing and augmenting coverage with EvoSuite-generated tests.

## Tech Stack

- **Language:** Java
- **Build:** Maven
- **Testing:** JUnit 5, PIT Mutation Testing, EvoSuite
- **CI/CD:** GitHub Actions (CodeQL, Maven, Dependency Review, Scorecards)
- **Quality:** JaCoCo (coverage), SpotBugs (static analysis), Checkstyle

## Testing Approach

**Mutation Testing (PIT)** — Injects faults (mutants) into source code and verifies that existing tests detect them. Measures test suite effectiveness beyond simple line coverage.

**Automated Test Generation (EvoSuite)** — Generates test cases targeting branch coverage, exception handling, and edge cases. EvoSuite seeds and best-test outputs are stored for reproducibility.

## Project Structure

```
Apache-Commons-CLI-Testing/
├── src/
│   ├── main/java/org/apache/commons/cli/
│   │   ├── CommandLine.java             # Parsed command line result
│   │   ├── CommandLineParser.java       # Parser interface
│   │   ├── DefaultParser.java           # Default CLI parser
│   │   ├── Option.java                  # Single CLI option
│   │   ├── Options.java                 # Option collection
│   │   ├── OptionGroup.java             # Mutually exclusive options
│   │   ├── HelpFormatter.java           # Usage/help text formatter
│   │   ├── TypeHandler.java             # Type conversion
│   │   ├── PatternOptionBuilder.java    # Pattern-based option creation
│   │   ├── BasicParser.java             # Legacy parser
│   │   ├── GnuParser.java              # GNU-style parser
│   │   ├── PosixParser.java             # POSIX-style parser
│   │   ├── OptionBuilder.java           # Fluent option builder
│   │   ├── OptionValidator.java         # Option validation
│   │   ├── Converter.java              # Value converters
│   │   ├── *Exception.java              # Custom exceptions
│   │   └── help/                        # Help formatting subsystem
│   │       ├── AbstractHelpFormatter.java
│   │       ├── HelpFormatter.java
│   │       ├── OptionFormatter.java
│   │       ├── TextHelpAppendable.java
│   │       ├── FilterHelpAppendable.java
│   │       ├── TableDefinition.java
│   │       ├── TextStyle.java
│   │       └── Util.java
│   ├── test/java/org/apache/commons/cli/  # Manual JUnit tests
│   └── test/resources/                    # Test resources
├── .evosuite/
│   ├── best-tests/org/apache/commons/cli/ # EvoSuite-generated tests
│   │   ├── *_ESTest.java                  # Generated test classes
│   │   └── *_ESTest_scaffolding.java      # Test scaffolding
│   └── evosuite-seeds/                    # Reproducibility seeds
│       └── org.apache.commons.cli.*.seed  # Per-class seed files
├── .github/
│   └── workflows/
│       ├── maven.yml                      # Build & test CI
│       ├── codeql-analysis.yml            # Security analysis
│       ├── dependency-review.yml          # Dependency audit
│       └── scorecards-analysis.yml        # OpenSSF scorecard
├── src/conf/
│   ├── checkstyle.xml                     # Code style rules
│   ├── checkstyle-suppressions.xml
│   └── spotbugs-exclude-filter.xml        # SpotBugs exclusions
├── pom.xml                                # Maven build config
└── README.md
```

## Building

Building requires a Java JDK and [Apache Maven](https://maven.apache.org/).

```bash
# Run all tests and checks
mvn

# Run mutation testing
mvn org.pitest:pitest-maven:mutationCoverage

# View coverage report
mvn clean site -Dcommons.jacoco.haltOnFailure=false -Pjacoco
```

## License

This code is licensed under the [Apache License v2](https://www.apache.org/licenses/LICENSE-2.0).

See the `NOTICE.txt` file for required notices and attributions.
