# Refund database for voice-phishing victims

[Profile](./README.en.md), [한국어](./CAPSTONE.ko.md)

A classmate and I built the process a Korean bank goes through between freezing an account used in a voice-phishing scam and paying the money left in it back to the victims. It was our database capstone project in the fall 2026 semester. The repository is private because it is coursework.

After the freeze the financial regulator posts a public notice. The money can be paid back only after two months have passed and the account holder's claim to it has expired. The regulator sets each refund. The database works out the same amounts separately and does not pay if the two differ.

Oracle PL/SQL procedures calculate the dates and amounts, and an app built with Spring Boot and MyBatis calls them. Demo code plays the regulator and the other banks, and the interbank transfer network is a simulator. I was responsible for the date calculations, the procedures from the freeze to the refund, and the transactions and locking.

## Demo case

In this made-up case, three victims each sent 1,000,000 won to the same account. The scammer moved 1,500,000 won to an account at another bank and then took out 500,000 won in cash. The dates are made up too, and October 11, the notice date, is a Sunday.

| 2026 | Step | What happens |
|---|---|---|
| October 7 | Freeze | The 1,000,000 won left in the account is frozen and withdrawals are refused |
| October 11 | Notice | The regulator posts the notice. The two months are counted from the next day |
| December 12 | Claim expires | The account holder's claim to the money expires |
| December 15 | Refund | The money is paid out as 333,334, 333,333 and 333,333 won |

The 1,500,000 won that was moved is frozen too, but the demo does not refund that account.

## Working out the expiry date

The last day of the two months is usually found by adding two months to the day after the notice and subtracting one day. Near the end of a month this can go wrong. For a notice on July 30, counting starts on July 31. The usual method goes from July 31 to September 30 and then back one day, to September 29. But September has no 31st, so the two months end on its last day, September 30, and the claim expires the day after, October 1. If the last day falls on a weekend or a public holiday, it moves to the next working day (Civil Act, Articles 160 and 161).

The result was compared with nine cases from published court and administrative appeal decisions, and eight gave the same date. The other one, for a notice posted on November 30, differed by one day. To tell which date is right, I need more notices posted on the last day of February, June 30 or November 30. For any other day, adding two months straight to the notice date gives the same answer, but for these three it doesn't. Three of the eight decisions don't state the expiry date, so they were compared with the day the expiry was posted or announced. One of those three also gives two different notice dates. The one in its findings of fact was used, and with the other date the result would be two days off.

## A freeze and a withdrawal at the same time

If a withdrawal reads the balance without a lock and a freeze commits right after that, the withdrawal still goes by the old balance and frozen money can get out. To compare four methods, 3,000 new synthetic accounts were made for each one, and every account got one freeze and one withdrawal at the same time, eight pairs at once. No delay was added between reading the balance and taking the money out. If the withdrawal finished before the freeze, nothing went wrong, so those accounts are not counted below.

| Method | Accounts where frozen money got out | Decision |
|---|---:|---|
| Read without a lock | 1,327 | For comparison |
| Lock the account row, then read (`SELECT ... FOR UPDATE`) | 0 | Used |
| One `UPDATE` with the conditions in `WHERE` | 0 | Not used. Its median response time was slightly shorter, but it doesn't show why a withdrawal was refused |
| `FOR UPDATE` with SERIALIZABLE, up to three retries | 0 | Not used. It was slow and needed 2,630 retries for 3,000 withdrawals, each after a wait of 10 to 40 ms |

## Splitting the refund to the last won

If the money left is less than the losses, it is split in proportion to the losses. Each share is rounded down, and the won left over go one at a time to the shares that lost the largest fractions. Rounding to the nearest won can leave a total that doesn't match: in 100,000 synthetic cases it happened 18,064 times. About a quarter of the cases had enough money to pay every loss in full, so rounding could not affect them. I couldn't find out how the regulator handles amounts below 1 won.

## No response after a refund is sent

The refund is stored as `UNKNOWN` and is not sent again right away. It can be sent again, with the number given to the first request, only after a query to the transfer network shows no payment. When the simulated network gets a number it has already paid, it does not pay again. I don't know whether the real network does the same. The query does not run on its own. For now only the demo code and the tests call it.

## Problems still open

These are two of the problems listed in the repository's README.

- Some pairs of operations other than a freeze and a withdrawal can give wrong amounts or fail when they run at the same time.
- Losses are added up per case, not per account. If a case has two or more scam accounts, or one account is in two cases, the refund can be calculated wrongly. Fixing it means changing the notice and the split together, and the calculation rule has to be settled before that. I compared four rules for money that has passed through several accounts in a separate project, [After the Freeze](https://github.com/ym0506/after-the-freeze).
