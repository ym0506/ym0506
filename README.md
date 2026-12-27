[English](./README.en.md)

금융 IT 백엔드 개발자를 목표로 하는 대학교 3학년입니다.

## Apache Fineract 이자 세금 버그

Fineract는 오픈소스 코어뱅킹 시스템입니다. 예금 이자에서 떼는 세금을 `double`로 계산해서 [1원 틀릴 때가 있었습니다](./FINERACT_CONTRIBUTIONS.ko.md). 이자 5,250원에 세율 1.4%를 곱하면 73.5원이라 74원으로 반올림해야 하는데 73원이 나왔습니다.

[PR #6731](https://github.com/apache/fineract/pull/6731)에서 `BigDecimal` 계산으로 바꿨습니다. 메인테이너가 예시를 재현해 본 뒤 2026년 10월에 병합했습니다.

## 보이스피싱 피해금 환급 DB (데이터베이스 캡스톤)

은행이 보이스피싱에 쓰인 계좌를 지급정지하면 금융감독원이 공고하고, 2개월이 지나 계좌 명의인의 권리가 소멸하면 남은 돈을 피해자에게 돌려줍니다. 이 과정을 둘이서 Oracle PL/SQL과 Spring Boot로 구현했습니다. 저는 날짜 계산, 지급정지부터 환급까지의 프로시저, 트랜잭션과 락을 맡았습니다.

- 가상 계좌 3,000개에 지급정지와 출금을 1건씩 동시에 보낸 실험에서, 비교용으로 락을 뺀 코드로는 1,327개 계좌에서 묶은 돈이 빠져나갔습니다. 계좌 행을 잠그고 읽는 코드로는 그런 계좌가 하나도 없었습니다.
- 환급금을 보냈는데 응답이 없으면 `UNKNOWN`으로 저장합니다. 이체망 시뮬레이터에 조회해서 지급 기록이 없을 때만, 처음 보낼 때 붙인 번호 그대로 다시 보낼 수 있습니다.

저장소는 과목 평가용이라 비공개입니다. 시연 사건과 실험 결과, 아직 고치지 못한 문제는 [캡스톤 설명](./CAPSTONE.ko.md)에 적었습니다.

[After the Freeze](https://github.com/ym0506/after-the-freeze)에서는 여러 계좌를 거친 피해금을 네 가지 규칙으로 나눠 봤습니다. 캡스톤과 따로 만들어 공개한 저장소이고, 결과를 [브라우저에서 비교](https://ym0506.github.io/after-the-freeze/web/)할 수 있습니다.

## Apache ShardingSphere

데이터를 여러 DB에 나눠 저장(샤딩)하는 Java 미들웨어입니다. [PR 11건](./SHARDINGSPHERE_CONTRIBUTIONS.ko.md)이 병합됐습니다. 코드 수정이 7건이고 나머지는 문서, 테스트, CI입니다. 최신 릴리스 5.5.3에는 아직 들어가지 않았습니다.

그중 [PR #38327](https://github.com/apache/shardingsphere/pull/38327)은 `HASH_MOD` 샤딩에서 같은 -1이 Java 타입(`Integer`, `Long`)에 따라 다른 샤드로 가던 문제를 다뤘습니다. 처음에는 항상 같은 샤드로 가게 고쳤는데, 업그레이드한 뒤 이미 저장된 데이터를 못 찾을 수 있다는 리뷰를 받고 기본으로는 꺼져 있는 옵션으로 바꿨습니다.

같은 값이 타입에 따라 다른 샤드로 가는 문제를 논문으로도 썼습니다(단독 저자). 한국정보과학회 KSC 2026 학부생 논문경진대회에 포스터 발표 논문으로 채택됐습니다.

[RouteContract](https://github.com/ym0506/routecontract)는 SQL을 몇 번, 어느 DB에서 실행해야 하는지 기준을 정해 두는 테스트용 라이브러리입니다. 기준에서 벗어나면 조회 결과가 같아도 테스트가 실패합니다. ShardingSphere-JDBC 5.5.3용이고 Maven Central에 올렸습니다.

## 다른 작업

- [remainder](https://github.com/ym0506/remainder)는 단체 환불 금액을 1센트까지 나눠 PayPal로 보내는 데모입니다. 샌드박스에서 22건 중 9번째 환불 직후에 프로그램을 강제로 껐다가 다시 켰을 때도 모두 한 번씩만 나갔습니다.
- [dart-figure-check](https://github.com/ym0506/dart-figure-check)에서는 작은 로컬 LLM이 사업보고서에서 잘못 옮긴 숫자를 코드로 걸러 낼 수 있는지 실험했습니다. 모델이 댄 근거 문장만 확인했을 때는 통과한 154개 중 86개가 틀렸습니다. 표의 행 이름과 기간까지 맞춰 보니 통과한 답은 모두 맞았지만, 채워야 할 240칸 중 65칸만 채워졌습니다.
- [freeze-first](https://github.com/ym0506/freeze-first)는 보이스피싱으로 송금한 직후 한 시간 동안 할 일을 순서대로 보여 주는 iOS 앱입니다. 아직 시뮬레이터에서만 실행했습니다.

OpenTelemetry와 go-mysql-server에도 PR이 1건씩 병합됐습니다. 위의 것까지 모두 [14건](./CONTRIBUTIONS.ko.md)입니다.

메일 [atat9828@naver.com](mailto:atat9828@naver.com)
