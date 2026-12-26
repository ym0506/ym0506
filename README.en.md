[한국어](./README.md)

I'm a third-year university student in Korea, and I want to work on backend systems at a bank.

In October 2026 I fixed a rounding bug in Apache Fineract, an open-source core banking system. With amounts in Korean won, the tax on savings interest could come out 1 won too high or too low. For a database course in the fall 2026 semester, a classmate and I built an Oracle database and a demo app that handle the process of returning money to voice-phishing (phone scam) victims. Between February and September, 11 of my pull requests were merged into Apache ShardingSphere.

## Apache Fineract

Withholding tax on savings interest was calculated in `double`, so the result could be off by 1 won when the exact value fell on a rounding boundary. For example, 1.4% of 5,250 is 73.5. Fineract's default rounding mode, `HALF_EVEN`, rounds ties to even, so the tax should be 74, but the code returned 73. At 1.4%, the tax came out 1 won too low for 187 of the whole-number amounts from 1 to 1,000,000. In Korea, tax is rounded down to a multiple of 10 won. These numbers were calculated without that rule.

The fix does the calculation in `BigDecimal` and rounds once, at the end. The PR gives three examples of wrong results, and the maintainer who reviewed it reproduced all three and approved it. It was merged in October 2026 and, according to the Jira issue, is due to ship in release 1.17.0.

[PR #6731](https://github.com/apache/fineract/pull/6731), [FINERACT-2988](https://issues.apache.org/jira/browse/FINERACT-2988), [details](./FINERACT_CONTRIBUTIONS.md)

## Refunds for voice-phishing victims

This is the capstone project that a classmate and I built for a database course. After a Korean bank freezes an account used in a scam, the financial regulator posts a public notice. Two months later the account holder's claim to the money expires, and the money goes back to the victims. If there isn't enough to cover all their losses, it is split in proportion to those losses. The regulator sets each victim's refund. The database calculates that amount separately and doesn't pay if its figure differs from the regulator's.

An app built with Spring Boot and MyBatis calls the Oracle PL/SQL procedures that calculate these dates and amounts. The regulator's and the other banks' parts are played by demo code, and the interbank transfer network is a simulator. I was responsible for the date calculations, the PL/SQL procedures that take a case from the freeze to the refund, and the transactions and locking.

Without a lock, frozen money can leave the account if a freeze and a withdrawal arrive at the same time. In a test, 3,000 synthetic accounts each got one freeze and one withdrawal at the same time. In a version without the row lock, written only for comparison, frozen money was withdrawn from 1,327 of the accounts. When the withdrawal locked the account row before reading the balance, this never happened.

If no response comes back after a refund is sent, the result is stored as unknown. The refund can be sent again only after a query to the transfer network shows no completed payment, and it goes out under the same number as before.

Some problems are still open. If a case has two or more scam accounts, or one account is in two cases, the amounts the database calculates can be wrong. The lock handles a freeze and a withdrawal arriving together, but some other pairs of operations can still give wrong amounts or fail when they run at the same time.

The repository is private because it is coursework. Separately from the coursework, I have a public repository, [After the Freeze](https://github.com/ym0506/after-the-freeze), that looks at one question from the same refund process: when money has passed through several accounts, whose money is in each one? [This web page](https://ym0506.github.io/after-the-freeze/web/) lets you compare how four rules would split the frozen money.

## Apache ShardingSphere

ShardingSphere is Java middleware for storing data across several databases. I have 11 merged pull requests there. Seven are code changes, and the rest are CI, tests and docs. The latest release is 5.5.3, from February 2026, and none of the 11 are in it.

- On PostgreSQL, openGauss and Oracle, ShardingSphere adds the table name to the index name when it creates an index on a sharded table, and the result could be longer than the database allows. Names that are too long are now shortened. [#38449](https://github.com/apache/shardingsphere/pull/38449)
- With `HASH_MOD` sharding, a key of -1 goes to one shard if it is an `Integer` and to another if it is a `Long`. The first version of my PR always sent both to the same shard. A maintainer pointed out in review that existing data might then not be found after an upgrade, so I made it an option that is off by default. [#38327](https://github.com/apache/shardingsphere/pull/38327)
- ShardingSphere has an execution hook that is notified when a SQL statement succeeds or fails. If an app talked to ShardingSphere-Proxy over the MySQL protocol and the data was in a different type of database, some statements could fail without the hook being notified of the failure. This PR fixes that. [#39764](https://github.com/apache/shardingsphere/pull/39764)

I also wrote a paper on how the same value can go to different shards depending on its Java type. It was accepted to the undergraduate paper competition at KSC 2026, a Korean computer science conference. I'm the sole author.

[All 11 PRs](./SHARDINGSPHERE_CONTRIBUTIONS.md)

## RouteContract

If a test only checks query results, it won't notice when a query that used to run once starts running twice. [RouteContract](https://github.com/ym0506/routecontract), a Java library I'm building for ShardingSphere-JDBC 5.5.3, lets a test also check how many times the SQL ran and on which database. Version 0.1.4 is on Maven Central. [Test results](./ROUTECONTRACT.md)

## Other work

- OpenTelemetry Java Instrumentation: the values in the SQL it records can be replaced with `?`, which the project calls sanitization. The `jdbc:otel:` driver ignored the JDBC-only setting for this, so when the setting shared by all databases was off and the JDBC one was on, the values were still recorded. The fix is [#20020](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020), released in 2.32.0. [Details](./OPENTELEMETRY_CONTRIBUTIONS.md)
- [remainder](https://github.com/ym0506/remainder): a demo that sends partial PayPal refunds of different amounts to a group of people. In a sandbox test, the program was killed right after the 9th of 22 refunds and then restarted. All 22 refunds matched the plan, and none went out twice.
- [dart-figure-check](https://github.com/ym0506/dart-figure-check): an experiment to see whether automatic checks can catch the numbers a small local LLM gets wrong when copying them from the financial statements of 20 Korean companies. For each number, the model also had to give a quote from the report. The first check only required the quote to be in the report word for word and to contain the number. It passed 154 answers, some of them for the same table cell, and 86 of those 154 were wrong. When the row name and the period also had to match the table, every answer that passed was right, but those answers covered only 65 of the 240 cells the model was asked to fill.
- [freeze-first](https://github.com/ym0506/freeze-first): an iOS app for South Korea that walks you through what to do and whom to call in the first hour after sending money to a scammer. So far it has only been run in the simulator.

I also have a PR merged into go-mysql-server, which brings my total to 14 merged PRs. [Full list](./CONTRIBUTIONS.md). Email: [atat9828@naver.com](mailto:atat9828@naver.com)
