# Merged open-source pull requests

[Profile](./README.en.md), [한국어](./CONTRIBUTIONS.ko.md)

I have 14 merged pull requests in four open-source projects that aren't my own. Ten are code changes. The other four are a CI fix, a set of tests and two documentation changes. I last checked this list on December 27, 2026.

| 2026 | Project | PR | Problem fixed or change made |
| --- | --- | --- | --- |
| Oct | Fineract | [#6731](https://github.com/apache/fineract/pull/6731) | Withholding tax on savings interest could be off by 1 won at rounding boundaries. Tax on loan charges is calculated by the same function, so this fix changed those results too. [Details](./FINERACT_CONTRIBUTIONS.md) |
| Sep | ShardingSphere | [#39764](https://github.com/apache/shardingsphere/pull/39764) | When ShardingSphere-Proxy replaced the error from a failed SQL statement with a fallback result, the execution hook was not notified of the failure. This happened when an app used the MySQL protocol and the data was in a different type of database |
| Sep | OpenTelemetry Java Instrumentation | [#20020](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020) | The `jdbc:otel:` driver ignored the JDBC-only setting for SQL sanitization. [Details](./OPENTELEMETRY_CONTRIBUTIONS.md) |
| Aug | ShardingSphere | [#39535](https://github.com/apache/shardingsphere/pull/39535) | Docs. Added a missing release note for another contributor's fix |
| Jun | ShardingSphere | [#38659](https://github.com/apache/shardingsphere/pull/38659) | A window aggregate on an empty sharded table returned one NULL row instead of no rows (PostgreSQL, openGauss) |
| Jun | ShardingSphere | [#38449](https://github.com/apache/shardingsphere/pull/38449) | Index names could go over the database's length limit (PostgreSQL, openGauss, Oracle) |
| Jun | ShardingSphere | [#38405](https://github.com/apache/shardingsphere/pull/38405) | `IN` subqueries without a join failed to compile when they selected a column of the outer query (SQL Federation) |
| May | ShardingSphere | [#38685](https://github.com/apache/shardingsphere/pull/38685) | Tests for dropping an encrypt rule and creating it again under the same name |
| Mar | ShardingSphere | [#38352](https://github.com/apache/shardingsphere/pull/38352) | CI. Source checkout in the E2E-SQL workflow failed intermittently |
| Mar | ShardingSphere | [#38327](https://github.com/apache/shardingsphere/pull/38327) | With `HASH_MOD` sharding, the same negative number goes to different shards depending on whether it is an `Integer` or a `Long`. Added an option, off by default, that sends both to the same shard |
| Feb | ShardingSphere | [#38223](https://github.com/apache/shardingsphere/pull/38223) | MySQL constraint metadata was read from every schema, which could slow down DDL when there were many tables |
| Feb | ShardingSphere | [#38206](https://github.com/apache/shardingsphere/pull/38206) | Docs for three DistSQL commands, in English and Chinese |
| Feb | ShardingSphere | [#38187](https://github.com/apache/shardingsphere/pull/38187) | Queries failed because sharded table names in a subquery under `NOT` were not rewritten (PostgreSQL) |
| Feb | go-mysql-server | [#3442](https://github.com/dolthub/go-mysql-server/pull/3442) | Four numeric types for system variables were not recognized as numeric |

The OpenTelemetry Java Instrumentation fix is in 2.32.0 and later, and the go-mysql-server fix is in 0.21.0 and later. The Fineract fix is planned for 1.17.0. None of the ShardingSphere changes are in that project's latest release, 5.5.3, from February 2026.

[A separate page](./SHARDINGSPHERE_CONTRIBUTIONS.md) explains the problem and the fix in five of the ShardingSphere PRs. [RouteContract](./ROUTECONTRACT.md) is a personal project, so PRs in its own repository are not counted.

One more merged PR fixed a command in the README of [imZhiYa/dev-lab](https://github.com/imZhiYa/dev-lab/pull/3). That repository holds practice code, so I left the PR out of the count.
