[한국어](./README.md)

I'm a third-year university student in Korea, and I want to work on backend systems at a bank or another financial company.

## Interest tax bug in Apache Fineract

Fineract is an open-source core banking system. It used `double` to calculate the tax withheld from savings interest, and the result was [sometimes off by 1 won](./FINERACT_CONTRIBUTIONS.md). A 1.4% tax on 5,250 won of interest is 73.5 won, which should round to 74, but the code returned 73.

[PR #6731](https://github.com/apache/fineract/pull/6731) moves the calculation to `BigDecimal`. A maintainer reproduced my examples and merged it in October 2026.

## Refund database for voice-phishing victims (database capstone)

When a Korean bank freezes an account used in a scam, the financial regulator posts a public notice. Two months later the account holder's claim to the money expires, and what is left goes back to the victims. A classmate and I built this process with Oracle PL/SQL and Spring Boot. I was responsible for the date calculations, the procedures from the freeze to the refund, and the transactions and locking.

- In one test, a freeze and a withdrawal hit each of 3,000 synthetic accounts at the same time. With the lock taken out for comparison, frozen money left 1,327 accounts. With code that locks the account row before reading it, none got out.
- If no response comes back after a refund is sent, it is stored as `UNKNOWN`. It can be sent again, with the number given to the first request, only after a query to the simulated transfer network shows no payment.

The repository is private because it is coursework. The [capstone notes](./CAPSTONE.md) have the demo case, the test results and the problems still open.

[After the Freeze](https://github.com/ym0506/after-the-freeze) is a separate public project on the same subject. It splits scam money that has passed through several accounts under four rules and lets you [compare them in the browser](https://ym0506.github.io/after-the-freeze/web/).

## Apache ShardingSphere

ShardingSphere is Java middleware that spreads data across several databases (sharding). [11 of my pull requests](./SHARDINGSPHERE_CONTRIBUTIONS.md) have been merged: 7 change code, and the rest are documentation, tests and CI. None is in the latest release, 5.5.3, yet.

One of the code changes is about `HASH_MOD` sharding, where the same -1 went to a different shard depending on whether it was a Java `Integer` or a `Long`. My first version always sent both to the same shard. The review pointed out that data already stored might not be found after an upgrade, so I made it an option that is off by default ([PR #38327](https://github.com/apache/shardingsphere/pull/38327)).

I also wrote a paper on values that go to a different shard depending on their type (sole author). It was accepted as a poster to the undergraduate paper competition at KSC 2026, a Korean computer science conference.

[RouteContract](https://github.com/ym0506/routecontract) is a testing library. You state how many times SQL should run and on which databases, and the test fails when that changes, even if the query result is the same. It works with ShardingSphere-JDBC 5.5.3 and is on Maven Central.

## Other work

- [remainder](https://github.com/ym0506/remainder) is a demo that splits a group refund to the cent and sends the shares through PayPal. In the sandbox, the program was killed right after refund 9 of 22 and restarted, and every refund still went out exactly once.
- [dart-figure-check](https://github.com/ym0506/dart-figure-check) tests whether code can catch the numbers a small local LLM gets wrong when copying them from Korean annual reports. When only the quoted text was checked, 86 of the 154 answers that passed were wrong. When the row name and the period had to match too, every answer that passed was right, but only 65 of the 240 cells were filled.
- [freeze-first](https://github.com/ym0506/freeze-first) is an iOS app that walks scam victims through the first hour after sending the money. It has only run in the simulator so far.

With one each in OpenTelemetry and go-mysql-server, I have [14 merged pull requests](./CONTRIBUTIONS.md) in total.

Email [atat9828@naver.com](mailto:atat9828@naver.com)
