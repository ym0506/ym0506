# Apache ShardingSphere contributions

[Profile](./README.en.md), [all merged PRs](./CONTRIBUTIONS.md), [한국어](./SHARDINGSPHERE_CONTRIBUTIONS.ko.md)

ShardingSphere is Java middleware that spreads data across several databases (sharding). I have 11 merged pull requests in it. Seven are code changes. The other four are a CI fix, a set of tests and two documentation changes. The latest release is 5.5.3, from February 2026, and none of the 11 are in it.

The five bigger ones are explained below, and the others are in the table at the end. Of the five, the fixes for index names, window aggregates and the execution hook have only been tested without a real database.

## Index names over the length limit

[PR #38449](https://github.com/apache/shardingsphere/pull/38449), merged June 2026

On PostgreSQL, openGauss and Oracle, index names must be unique within a schema. So when ShardingSphere creates an index on a sharded table there, it appends the physical table's name to the index name. If both are long, the result can be longer than the database allows.

The first version of my PR always replaced the table name with a short hash, whatever the length. A maintainer pointed out in [review](https://github.com/apache/shardingsphere/pull/38449#pullrequestreview-3954236341) that a long index name could still go over the limit, and that `DROP INDEX` and `ALTER INDEX` would no longer find indexes created before the upgrade. Names are now shortened only when they go over 63 bytes on PostgreSQL and openGauss, or 30 bytes on Oracle. Oracle has allowed 128 bytes since 12.2, but this code always uses 30 and doesn't check the version. An 8-character hash takes the place of the table name. If the result is still too long, the original index name in front of the hash is cut short. The hash is made from the index name and the table name, so two long names that start the same way can still be told apart.

ShardingSphere also has to get from a shortened name back to the original one. If only the table name was replaced by a hash, the original index name is still there at the start. If the index name was cut short too, the shortened name alone isn't enough to tell what the original was. In that case ShardingSphere takes the index names in the `CREATE TABLE` statement or in existing metadata, shortens each one the same way, and uses the one whose shortened form matches. If nothing matches, it keeps the shortened name.

SQL rewriting, metadata refresh and the data pipeline all use the index name, so the change touched 36 files, including tests.

The linked test uses a PostgreSQL index name that would have been 85 bytes long before this change. [Test](https://github.com/apache/shardingsphere/blob/b41c843dfefe41038851d83db5b1e2a47ca88b39/infra/common/src/test/java/org/apache/shardingsphere/infra/metadata/database/schema/util/IndexMetaDataUtilsTest.java#L120-L125)

## Negative keys in `HASH_MOD` sharding

[PR #38327](https://github.com/apache/shardingsphere/pull/38327), merged March 2026

`HASH_MOD` takes the absolute value of a key's `hashCode()`, divides it by the number of shards and uses the remainder to pick the shard. In Java, `Integer` and `Long` have the same `hashCode()` for positive 32-bit numbers but not for negative ones. So a key of -1 goes to shard 1 as an `Integer` and to shard 0 as a `Long`.

I added an option, `normalize-numeric-int-range`, that converts `Long` and `BigInteger` values in the 32-bit range to `Integer` before hashing. The first version of my PR always did this. A maintainer pointed out in [review](https://github.com/apache/shardingsphere/pull/38327#pullrequestreview-3886569650) that existing data might then not be found after an upgrade, so I made it an option that is off by default.

## Window aggregates on empty tables

[PR #38659](https://github.com/apache/shardingsphere/pull/38659), merged June 2026

On PostgreSQL, running `max(...) over (...)` on an empty table split across several shards returned one NULL row instead of nothing. The parser dropped `OVER`, so the later steps treated the call as a plain `max()`. A plain aggregate returns one row even for an empty table.

The parser now keeps `OVER`, and the binder no longer treats an aggregate with `OVER` as a plain one. A maintainer pointed out in review that the openGauss parser had the same code, so I fixed it there too.

## Compile errors in `IN` subqueries

[PR #38405](https://github.com/apache/shardingsphere/pull/38405), merged June 2026

SQL Federation is the part of ShardingSphere that runs queries across several databases. There, an `IN` subquery without a join failed to compile if its SELECT list used a column of the outer query. The cause was an optimizer rule that pushed such lists down into the table scan. The rule now skips any SELECT list that contains an outer column.

## SQL failures the execution hook missed

[PR #39764](https://github.com/apache/shardingsphere/pull/39764), [issue #39763](https://github.com/apache/shardingsphere/issues/39763), merged September 2026

ShardingSphere calls `SQLExecutionHook` when a SQL execution starts and when it ends. If an app talks to ShardingSphere-Proxy over the MySQL protocol and the data is in a different type of database, the proxy replaces the errors from some SQL statements with a fallback result. When that happened, the hook's `start` method was called but `finishFailure` never was. `finishFailure` is now called before the error is replaced.

My library [RouteContract](./ROUTECONTRACT.md) uses this hook, and the problem came up during a check that every start call gets a matching finish call. [Unit test for the fix](https://github.com/apache/shardingsphere/blob/b13ad32b12ceb92868445c98dcc811dadf39ecc5/infra/executor/src/test/java/org/apache/shardingsphere/infra/executor/sql/execute/engine/driver/jdbc/JDBCExecutorCallbackTest.java#L74-L102)

## The other PRs

| PR | Kind | What it does |
| --- | --- | --- |
| [#38187](https://github.com/apache/shardingsphere/pull/38187) | Code | Fixes queries that failed on PostgreSQL because sharded table names in a subquery under `NOT` were not rewritten |
| [#38223](https://github.com/apache/shardingsphere/pull/38223) | Code | Adds a `TABLE_SCHEMA` condition to the MySQL query that reads constraint metadata. Without it, every schema was read, which could slow down DDL when there were many tables |
| [#38352](https://github.com/apache/shardingsphere/pull/38352) | CI | Source checkout in the E2E-SQL workflow failed intermittently, so three later jobs now get the source from an archive uploaded by an earlier job. Leaving the docs out of that archive cut it from about 109 MB to 5.1 MB in a local comparison ([numbers](https://github.com/apache/shardingsphere/pull/38352#issuecomment-4011386704)) |
| [#38685](https://github.com/apache/shardingsphere/pull/38685) | Tests | Covers dropping an encrypt rule and creating it again under the same name |
| [#38206](https://github.com/apache/shardingsphere/pull/38206) | Docs | Describes three DistSQL commands in English and Chinese |
| [#39535](https://github.com/apache/shardingsphere/pull/39535) | Docs | Adds a missing release note for another contributor's Cartesian routing fix |
