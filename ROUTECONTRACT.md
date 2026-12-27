# RouteContract test results

[Profile](./README.en.md), [repository and install guide](https://github.com/ym0506/routecontract), [한국어](./ROUTECONTRACT.ko.md)

RouteContract is a Java test library that I'm building. It is added to the existing integration tests of a project that uses ShardingSphere-JDBC, which spreads data across several databases. It checks how many SQL executions a query causes and which databases they run on. If either doesn't match what the test allows, the test fails, even if the query still returns the same result.

In a test, you wrap the code under test in `RouteContract.capture`, and that code counts as one operation. While that code runs, RouteContract records the JDBC executions that ShardingSphere-JDBC reports through its `SQLExecutionHook`. You can set limits on executions and data sources for each operation, and you can also compare an operation with a manifest file approved earlier. That comparison includes the alias given to each data source, a hash of the rewritten SQL, and the number and types of its parameters. Differences are written to Markdown and JSON reports.

If you fork the repository, you can [run the MySQL test on GitHub Actions](https://github.com/ym0506/routecontract/blob/main/docs/first-project.md#try-in-your-browser) without installing anything.

## A query that started running twice

| MySQL test case | Approved query | Changed query |
| --- | --- | --- |
| Query result | `(201, 3, PAID)` | Same |
| JDBC executions / data sources | 1 / 1 | 2 / 2 |
| Verdict | `MATCH` | Fails with `RCM201`, `RCM202` |

This test allows one execution and one data source. In the changed query, `user_id = ?` became `user_id BETWEEN ? AND ?`. It returns the same order but reads both databases, so it goes over the limit on executions (`RCM201`) and the limit on data sources (`RCM202`). A test that only checks the result would pass for the changed query too. If the change was intended, someone reviews the difference and approves a new manifest. [v0.1.4 test using the package from Maven Central](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/evidence/release-0.1.4-central.md#public-consumer-verification)

[Manifest files](https://github.com/ym0506/routecontract/tree/a1eb22087eaf3a49e894d12ba56516efac99343f/examples/manifests), [example CI report](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/docs/evidence/ci-review-report-example.md)

## A row that went to the wrong database

This experiment reproduces, on MySQL, a ShardingSphere bug that someone else had reported. With shadow routing based on a column value, one row inserted with `INSERT ... SELECT` ended up in `shadow` when it should have gone to `primary`. There was only one execution, so the count didn't show the problem. Comparing the data source did, and reading both databases confirmed where the row had gone.

The [reproduction](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/experiments/shadow-insert-select/README.md) uses RouteContract 0.1.3 and ShardingSphere-JDBC 5.5.3. GitHub user `thswlsqls` reported the bug in [issue #39750](https://github.com/apache/shardingsphere/issues/39750), and their fix, [#39751](https://github.com/apache/shardingsphere/pull/39751), was merged in September 2026.

## Experiments with code from public projects

I took some code from three projects that were public at the time and ran it on synthetic data with RouteContract 0.1.3. None of the three has adopted RouteContract, and one of them, scg-dynamic-admin, is no longer available on GitHub.

| Code used | Result | What it showed |
| --- | --- | --- |
| Egon-COLA routing classes and rules | I put the same row in two PostgreSQL databases and deliberately swapped the databases in the routing configuration. The result and the execution count stayed the same and only the data source changed. | The execution count alone would miss this, so the test also has to compare which data source was used. |
| scg-dynamic-admin mapper, entity and configuration | Two existing queries fetch the same order record, one with a single execution and the other with eight. | A higher count isn't necessarily wrong, so the limit has to be set per operation. |
| CityPulse integration test | I added recording code to one existing test, and the test passes. I didn't run the original version separately. The test's last order lookup reads CityPulse's own routing table and then the order table, and the recording shows two executions on one data source. | RouteContract can be added to an existing test. |

[Source revisions, commands and results](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/application-evaluations.md).

## Tests for version 0.1.4

| Check | Result | Notes |
| --- | --- | --- |
| v0.1.4 Java and MySQL tests, run from source | 64 passed, no failures or skips | [Release test summary](https://github.com/ym0506/routecontract/releases/download/v0.1.4/test-summary.txt) |
| Repeated runs of the same SQL give the same record | 8 cases, 20 runs each. In every case, all 20 runs gave the same record | Only these 8 cases were checked. [Release source](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/examples/mysql/src/test/java/io/github/ym0506/routecontract/example/ObservedExecutionRegressionCorpusMySqlTest.java#L414) |
| Records of concurrent operations stay separate | 20 pairs of operations, with the two in each pair recorded at the same time. Nothing was recorded under the wrong operation | The test does not force the hook calls themselves to overlap in time. [Release source](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/examples/mysql/src/test/java/io/github/ym0506/routecontract/example/OperationCorrelationMySqlTest.java#L190) |
| Installing v0.1.4 from Maven Central | Passed with Maven and Gradle on Java 17 and 21, four combinations | Checked in order: a match, a failure after a deliberate change, and a match again after the change was undone. [Results (JSON)](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/evidence/release-0.1.4-central/first-project-java17-java21.json) |

The GitHub Actions runs for [the v0.1.4 release](https://github.com/ym0506/routecontract/actions/runs/34681713954) and [the published package](https://github.com/ym0506/routecontract/actions/runs/34779973994) passed on ShardingSphere-JDBC 5.5.3 and MySQL 8.4.11.

## How it differs from other tools

A JDBC tool such as datasource-proxy can see a change in executions or data sources too, if it wraps every physical DataSource. In addition, RouteContract groups executions by operation, compares them with an approved manifest, and decides whether CI passes or fails. [Comparison with datasource-proxy](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/docs/empirical-comparison.md)

## A fix merged into ShardingSphere

In ShardingSphere-Proxy, the execution hook that RouteContract uses sometimes wasn't notified when a SQL statement failed. My [PR #39764](https://github.com/apache/shardingsphere/pull/39764), now merged, fixes that. The problem doesn't happen in ShardingSphere-JDBC, which is what RouteContract supports. [Details](./SHARDINGSPHERE_CONTRIBUTIONS.md#sql-failures-the-execution-hook-missed)

## Release and supported scope

v0.1.4 is on Maven Central: `io.github.ym0506.routecontract:routecontract-shardingsphere-5.5:0.1.4`. [Stable release](https://github.com/ym0506/routecontract/releases/tag/v0.1.4), [install](https://github.com/ym0506/routecontract#install-014), [published files and install check](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/evidence/release-0.1.4-central.md)

It supports synchronous `PreparedStatement` calls on Java 17 and 21 with ShardingSphere-JDBC 5.5.3. Batches are not supported. It only sees what the hook reports, such as the number of executions, their data sources, the SQL and its parameters. It can't show the full route plan, whether a transaction committed, or how long anything took.
