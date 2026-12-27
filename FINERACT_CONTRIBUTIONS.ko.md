# Apache Fineract 기여

[프로필](./README.md), [병합된 PR 전체](./CONTRIBUTIONS.ko.md), [English](./FINERACT_CONTRIBUTIONS.md)

## 예금 이자 세금이 1원 틀리던 버그

[PR #6731](https://github.com/apache/fineract/pull/6731), [FINERACT-2988](https://issues.apache.org/jira/browse/FINERACT-2988), 2026년 10월 26일 병합

Apache Fineract는 대출, 예금, 회계를 다루는 오픈소스 코어뱅킹 시스템입니다. 예금 이자에서 떼는 세금은 `TaxUtils`의 `splitTax`와 `splitTaxData`가 계산합니다. `splitTax`는 2016년, `splitTaxData`는 2022년에 들어온 코드인데, 둘 다 금액과 세율을 `double`로 곱하고 100으로 나눈 다음 반올림하고 있었습니다. 대출 수수료에 붙는 세금도 `splitTax`를 씁니다.

`double`은 1.4 같은 소수를 정확히 담지 못합니다. 그래서 딱 경계에 걸려야 할 73.5가 73.49999999999999로, 16.5가 16.500000000000004로 나와 반대쪽으로 반올림되기도 합니다. 아래 표의 HALF_EVEN은 딱 중간일 때 짝수 쪽으로 맞추는 방식이라, 73.5는 74가 되고 16.5는 16이 되어야 합니다.

| 금액 × 세율 | 정확한 값 | 반올림 방식 | 맞는 세금 | 고치기 전 |
|---|---|---|---|---|
| 4.10 × 15% | 0.615 | HALF_EVEN, 소수 2자리 | 0.62 | **0.61** |
| 5,250 × 1.4% | 73.5 | HALF_EVEN, 소수 0자리 | 74 | **73** |
| 5,500 × 1.4% | 77 | DOWN, 소수 0자리 | 77 | **76** |
| 1,500 × 1.1% | 16.5 | HALF_EVEN, 소수 0자리 | 16 | **17** |

처음 세 줄은 PR에 적은 예시입니다. 마지막 줄처럼 맞는 세금보다 1 많게 나올 때도 있었습니다. 1부터 1,000,000까지 정수 금액을 HALF_EVEN으로 모두 계산해 보면 1.4%에서는 187개 금액이 1씩 적게 나왔습니다. 1.1%에서는 반대로 298개가 1씩 많았습니다. 10%, 14%, 16%로는 틀린 금액이 없습니다. 원래 있던 테스트는 1,000의 16% 같은 금액만 확인해서 이 버그가 드러나지 않았습니다.

위 숫자는 세금의 10원 미만을 버리는 국내 규칙(국고금 관리법 제47조)을 넣지 않고 계산한 값입니다.

`금액 × 세율 / 100`을 `BigDecimal`로 정확히 계산하고, 지정한 자릿수로 한 번만 반올림하게 바꿨습니다. [고친 코드](https://github.com/apache/fineract/blob/6bc857bf5318c52e1aadcfb05471d0b4f4b8464e/fineract-tax/src/main/java/org/apache/fineract/portfolio/tax/service/TaxUtils.java#L39-L76)

### 테스트와 리뷰

테스트 6개를 추가했습니다. 고치기 전 코드에서는 그중 5개가 실패합니다. 나머지 1개에는 1,000.00의 16%처럼 원래도 맞게 나오던 금액을 넣고 값과 소수 자릿수가 맞는지 확인했습니다. [테스트](https://github.com/apache/fineract/blob/6bc857bf5318c52e1aadcfb05471d0b4f4b8464e/fineract-tax/src/test/java/org/apache/fineract/portfolio/tax/service/TaxUtilsTest.java)

메인테이너는 PR에 적은 예시 세 개를 재현해 봤습니다. 금액은 0.01부터 2,000.00까지, 세율은 0.5%부터 30%까지 0.5%씩 바꿔 가며 고치기 전과 후의 결과도 비교했습니다. 정확한 세금이 반올림 경계에 걸릴 때만 결과가 달랐습니다. [승인 리뷰](https://github.com/apache/fineract/pull/6731#pullrequestreview-5651881306)

아직 릴리스에는 들어 있지 않습니다. Jira 이슈에는 1.17.0에 들어가는 것으로 적혀 있습니다.

### 가끔 실패하는 테스트

이 PR의 첫 CI에서 상관없는 E2E 테스트 하나가 실패했습니다. 운전자금 대출 시나리오였는데, 이 PR의 기준 커밋에서는 통과했고 그보다 앞선 커밋에서는 실패한 기록이 있었습니다. 실행 기록 세 개를 붙여 [FINERACT-2989](https://issues.apache.org/jira/browse/FINERACT-2989)로 보고했습니다. 다른 기여자가 재현해 보니 이벤트가 도착하기 전에 테스트가 먼저 확인할 때가 있었습니다. 그 기여자가 11월에 고쳤습니다.
