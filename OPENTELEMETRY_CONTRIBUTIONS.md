# OpenTelemetry Java Instrumentation contributions

[Profile](./README.en.md), [all merged PRs](./CONTRIBUTIONS.md), [한국어](./OPENTELEMETRY_CONTRIBUTIONS.ko.md)

## A driver that ignored the JDBC sanitization setting

[PR #20020](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020), merged September 12, 2026 (UTC), released in 2.32.0

OpenTelemetry Java Instrumentation produces traces of what an application does, including the SQL it runs. Values in the SQL can contain personal data, so by default they are replaced: `SELECT 'test-value'` is recorded as `SELECT ?`. This sanitization can be configured for all databases at once or for JDBC only.

`OpenTelemetryDriver`, which handles `jdbc:otel:` connections, didn't read the JDBC-only setting. If the common setting was off and the JDBC setting was on, SQL was recorded with its values visible. The Java agent and the Spring Boot starter already honored the JDBC setting.

The driver now checks the JDBC setting first and falls back to the common one, for both declarative configuration and system properties. [Code](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/723bbec482f2b30517862da16204ef900e0eed5f/instrumentation/jdbc/library/src/main/java/io/opentelemetry/instrumentation/jdbc/OpenTelemetryDriver.java#L80-L92)

These settings used to have different names, and when the `v3_preview` flag is on, the old names should be ignored. GitHub Copilot's automated review pointed out that this flag was read from the global configuration, not from the `OpenTelemetry` instance passed to the driver. This PR fixes that too. [Review thread](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020#discussion_r3953704292)

### Tests

I added five test methods that use an H2 database and run 16 times in all with different settings. They cover the defaults, cases where the JDBC and common settings disagree, and `v3_preview` on and off. Each run checks both the value the query returned and the SQL that was recorded. One more method, run twice, covers `DbConfig`, the shared configuration code. [H2 tests](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/723bbec482f2b30517862da16204ef900e0eed5f/instrumentation/jdbc/library/src/test/java/io/opentelemetry/instrumentation/jdbc/OpenTelemetryDriverQuerySanitizationTest.java#L55-L179)

A maintainer had already described this bug in the issue for the project's [JDBC stabilization work](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/19644). Of the items in that issue, this PR covers only the driver's sanitization setting.
