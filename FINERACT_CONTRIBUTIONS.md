# Apache Fineract contributions

[Profile](./README.en.md), [all merged PRs](./CONTRIBUTIONS.md), [한국어](./FINERACT_CONTRIBUTIONS.ko.md)

## A rounding bug that made the tax on savings interest off by one in the last digit

[PR #6731](https://github.com/apache/fineract/pull/6731), [FINERACT-2988](https://issues.apache.org/jira/browse/FINERACT-2988), merged October 26, 2026

Apache Fineract is an open-source core banking system for loans, savings and accounting. Withholding tax on savings interest is calculated by `splitTax` and `splitTaxData` in `TaxUtils`. The first dates from 2016 and the second from 2022, and both multiplied the amount by the rate in `double`, divided by 100, and then rounded. Tax on loan charges goes through `splitTax` too.

A `double` can't hold a decimal like 1.4 exactly. When the exact result lands on a rounding boundary, the calculated value can end up slightly below or above it. For example, a result that should be 73.5 comes out as 73.49999999999999 and one that should be 16.5 comes out as 16.500000000000004, and both then round the wrong way. HALF_EVEN in the table rounds a tie to the even digit, so 73.5 should become 74 and 16.5 should become 16.

| Amount × rate | Exact | Rounding | Correct tax | Before |
|---|---|---|---|---|
| 4.10 × 15% | 0.615 | HALF_EVEN, 2 decimals | 0.62 | **0.61** |
| 5,250 × 1.4% | 73.5 | HALF_EVEN, 0 decimals | 74 | **73** |
| 5,500 × 1.4% | 77 | DOWN, 0 decimals | 77 | **76** |
| 1,500 × 1.1% | 16.5 | HALF_EVEN, 0 decimals | 16 | **17** |

The first three rows are the examples in the PR. The last row shows the error going the other way. With HALF_EVEN and whole-number amounts from 1 to 1,000,000, the old code returned a tax that was 1 too low for 187 amounts at 1.4%, and 1 too high for 298 amounts at 1.1%. At 10%, 14% and 16%, every result was correct. The existing tests used amounts like 1,000 at 16%, so they didn't catch the bug.

In Korea, tax is rounded down to a multiple of 10 won (Article 47 of the law on managing national funds, 국고금 관리법). The numbers above were calculated without that rule.

The fix calculates `amount × rate / 100` exactly in `BigDecimal` and rounds once to the requested scale. [Code](https://github.com/apache/fineract/blob/6bc857bf5318c52e1aadcfb05471d0b4f4b8464e/fineract-tax/src/main/java/org/apache/fineract/portfolio/tax/service/TaxUtils.java#L39-L76)

### Tests and review

I added six tests. Five of them fail on the old code. The other one checks the value and the number of decimals for 16% of 1,000.00, which was already right. [Tests](https://github.com/apache/fineract/blob/6bc857bf5318c52e1aadcfb05471d0b4f4b8464e/fineract-tax/src/test/java/org/apache/fineract/portfolio/tax/service/TaxUtilsTest.java)

The maintainer who reviewed the PR reproduced the three examples and compared old and new results for amounts from 0.01 to 2,000.00 at rates from 0.5% to 30% in steps of 0.5%. In that range, results changed only where the exact tax fell on a rounding boundary. [Review](https://github.com/apache/fineract/pull/6731#pullrequestreview-5651881306)

The fix isn't in a release yet. The Jira issue lists 1.17.0 as the version it will ship in.

### A flaky test

An unrelated end-to-end test failed in the first CI run of this PR. It was a Working Capital loan scenario. The same scenario had passed on the commit my PR was based on, and had failed on a commit before that. I reported it as [FINERACT-2989](https://issues.apache.org/jira/browse/FINERACT-2989) and linked all three CI runs. Another contributor reproduced the failure, confirmed that the test sometimes checked for an event before it had arrived, and fixed it in November.
