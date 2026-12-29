[한국어](./README.md)

I'm a third-year university student in Korea, and I want to work on backend systems at a bank or another financial company.

## Interest tax bug in Apache Fineract

Fineract is an open-source core banking system. It used `double` to calculate the tax withheld from savings interest, and the result was [sometimes off by 1 won](./FINERACT_CONTRIBUTIONS.md). For example, a 1.4% tax on 5,250 won of interest is 73.5 won, which Fineract's default rounding should turn into 74, but the code returned 73.

[PR #6731](https://github.com/apache/fineract/pull/6731) moves the calculation to `BigDecimal`. A maintainer reproduced my examples and merged it in October 2026. It is planned for version 1.17.0.

## Refund database for voice-phishing victims

When a Korean bank freezes an account used in a scam, the financial regulator posts a public notice. Two months later the account holder's claim to the money expires, and what is left goes back to the victims. A classmate and I implemented this process for our database capstone course in fall 2026, using Oracle PL/SQL and Spring Boot. I was responsible for the date calculations, the stored procedures from the freeze to the refund, and the transactions and locking.

- In one test, a freeze and a withdrawal ran at the same time on each of 3,000 synthetic accounts. With the lock removed for comparison, frozen money was withdrawn from 1,327 accounts. With the account row locked before it was read, no account lost frozen money.
- If a refund is sent and no response comes back, the system does not know whether the money arrived, so it marks the refund as `UNKNOWN`. The refund can be sent again only after a query to the simulated transfer network shows no payment, and the retry keeps the first request's number so that the victim is not paid twice.

The repository is private because it is coursework. The [capstone notes](./CAPSTONE.md) have the demo case, the test results and the problems still open.

[After the Freeze](https://github.com/ym0506/after-the-freeze) is a separate public project on the same subject. When scam money has passed through several accounts, it is hard to tell whose money is left in each one. The project splits the frozen money among the victims under each of four rules (for example, in proportion to each loss, or by order of deposit) and lets you [compare the results in the browser](https://ym0506.github.io/after-the-freeze/web/).

## Apache ShardingSphere

ShardingSphere is Java middleware that spreads data across several databases (sharding). [11 of my pull requests](./SHARDINGSPHERE_CONTRIBUTIONS.md) have been merged: 7 change code, and the rest are documentation, tests and CI. None of them is in a release yet; the latest is 5.5.3.

In `HASH_MOD` sharding, the value -1 went to different shards depending on whether it was a Java `Integer` or a `Long`. My first version of [PR #38327](https://github.com/apache/shardingsphere/pull/38327) always sent both to the same shard. The review pointed out that data already stored might not be found after an upgrade, so I made it an option that is off by default.

I am also the sole author of a paper about the same value going to different shards because of its type. I presented it as a poster in December 2026 at the undergraduate paper competition of KSC 2026, a Korean computer science conference.

[RouteContract](https://github.com/ym0506/routecontract) is my testing library for ShardingSphere-JDBC 5.5.3, published on Maven Central. You state how many SQL executions you expect and on which databases, and the test fails when the actual run is different. For example, if a change to a query or a sharding rule makes a lookup read two databases instead of one, the test fails even though the result is the same.

## Other work

- [remainder](https://github.com/ym0506/remainder) is a demo for partly refunding fees collected from a group. It splits the refund to the cent and sends each person their share through PayPal. In the sandbox, the program was killed right after refund 9 of 22 and restarted, and every refund still went out exactly once.
- [dart-figure-check](https://github.com/ym0506/dart-figure-check) asks a small local LLM to copy 240 figures from Korean annual reports, then tests whether code can catch the ones the LLM gets wrong. When the code checked only the text the LLM quoted as evidence, more than half of the answers that passed were wrong. When the row name and the period also had to match, every answer that passed was right, but those answers covered only 65 of the 240 figures.
- [freeze-first](https://github.com/ym0506/freeze-first) is an iOS app that walks scam victims in South Korea through the first hour after sending the money. It has only run in the simulator so far.

I also have one merged pull request each in OpenTelemetry and go-mysql-server. With the ones above, that makes [14](./CONTRIBUTIONS.md).

Email [atat9828@naver.com](mailto:atat9828@naver.com)
