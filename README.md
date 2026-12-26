[English](./README.en.md)

은행 IT 백엔드 개발자를 목표로 하는 대학교 3학년입니다.

2026년 10월에 오픈소스 코어뱅킹 시스템인 Apache Fineract에서 예금 이자 세금이 가끔 1원 틀리게 나오던 버그를 고쳤습니다. 2학기에는 둘이서 보이스피싱 피해금 환급을 처리하는 Oracle DB와 시연용 앱을 수업 과제로 만들었습니다. Apache ShardingSphere에는 2월부터 9월까지 PR 11건이 병합됐습니다.

## Apache Fineract

예금 이자에서 떼는 세금을 `double`로 계산하고 있어서, 정확한 값이 반올림 경계에 걸리면 세금이 1원 적거나 많게 나올 때가 있었습니다. 예를 들어 5,250원의 1.4%는 73.5원입니다. Fineract의 기본 반올림 방식인 `HALF_EVEN`으로는 74원이 되어야 하는데 73원이 나왔습니다. 세율 1.4%로 1원부터 100만 원까지 계산하면 187개 금액에서 세금이 1원씩 적었습니다(10원 미만을 버리는 국내 규칙은 넣지 않고 계산).

`BigDecimal`로 정확히 계산하고 마지막에 한 번만 반올림하게 바꿨습니다. PR에 적어 둔 예시 세 개를 메인테이너가 재현해 보고 승인했고, 10월에 병합됐습니다. 1.17.0에 들어갈 예정입니다(Jira 기준).

[PR #6731](https://github.com/apache/fineract/pull/6731), [FINERACT-2988](https://issues.apache.org/jira/browse/FINERACT-2988), [자세히](./FINERACT_CONTRIBUTIONS.ko.md)

## 보이스피싱 피해금 환급 절차

데이터베이스 수업의 캡스톤 과제입니다. 은행이 계좌를 지급정지하면 금융감독원이 공고하고, 2개월이 지나 계좌 명의인의 권리가 소멸하면 피해자에게 돈을 돌려줍니다. 남은 돈이 피해금보다 적으면 피해금 비율로 나눕니다. 환급 금액은 금융감독원이 정하지만 DB에서도 따로 계산해 두고, 두 금액이 다르면 지급하지 않습니다.

기간과 금액은 Oracle PL/SQL 프로시저에서 계산하고, Spring Boot와 MyBatis로 만든 앱은 그 프로시저를 호출합니다. 다른 은행과 금융감독원이 할 일은 시연 코드로, 은행 간 이체망은 시뮬레이터로 대신했습니다. 저는 날짜 계산, 지급정지부터 환급까지의 프로시저, 트랜잭션과 락을 맡았습니다.

락 없이 잔액을 읽으면, 지급정지와 출금이 동시에 들어왔을 때 묶은 돈이 빠져나갈 수 있습니다. 가상 계좌 3,000개에 두 요청을 동시에 넣어 봤습니다. 비교하려고 락을 뺀 코드에서는 1,327개 계좌에서 묶은 돈이 빠져나갔는데, 계좌 행에 락을 걸고 잔액을 읽게 하니 그런 일이 한 번도 없었습니다.

환급금을 보냈는데 응답이 없으면 결과를 모르는 상태로 저장합니다. 이체망에 조회해서 지급된 기록이 없을 때만 다시 보낼 수 있고, 번호는 처음과 같은 것을 씁니다.

사기에 쓰인 계좌가 둘 이상이거나 한 계좌에 사건이 둘이면 금액을 틀리게 계산할 수 있는데 아직 고치지 못했습니다. 지급정지와 출금이 겹칠 때 말고 다른 조합으로 업무 둘이 겹치면 금액이 틀리거나 처리가 실패하는 경우도 남아 있습니다.

저장소는 과목 평가용이라 비공개입니다. 과제와 별개로 만든 공개 저장소 [After the Freeze](https://github.com/ym0506/after-the-freeze)에서는 피해금이 여러 계좌를 거쳤을 때 누구 몫으로 볼지를 다뤘습니다. 돈을 나누는 규칙 네 가지의 결과를 [브라우저에서 비교](https://ym0506.github.io/after-the-freeze/web/)해 볼 수 있습니다.

## Apache ShardingSphere

ShardingSphere는 데이터를 여러 DB에 나눠 저장할 때 쓰는 Java 미들웨어입니다. 병합된 PR 11건 중 7건은 코드 수정이고 나머지는 CI, 테스트, 문서입니다. 최신 릴리스 5.5.3(2026년 2월)에는 아직 없습니다.

- PostgreSQL, openGauss, Oracle에서는 샤딩된 테이블에 인덱스를 만들면 인덱스 이름 뒤에 테이블 이름이 붙어서 DB의 길이 제한을 넘을 때가 있었습니다. 제한을 넘는 이름은 줄이게 했습니다. [#38449](https://github.com/apache/shardingsphere/pull/38449)
- `HASH_MOD`로 샤딩하면 같은 -1도 `Integer`인지 `Long`인지에 따라 다른 샤드로 갑니다. 처음에는 늘 같은 샤드로 가게 고쳤는데, 그러면 업그레이드한 뒤 이미 저장된 데이터를 못 찾을 수 있다고 메인테이너가 리뷰에서 알려 줬습니다. 그래서 기본값이 꺼진 옵션으로 바꿨습니다. [#38327](https://github.com/apache/shardingsphere/pull/38327)
- ShardingSphere에는 SQL이 성공했는지 실패했는지를 넘겨받는 실행 훅이 있습니다. 앱이 MySQL 프로토콜로 ShardingSphere-Proxy에 접속하는데 실제 데이터는 MySQL이 아닌 DB에 있으면, 일부 SQL은 실패해도 그 사실이 이 훅에 전달되지 않았습니다. 훅에도 알리게 고쳤습니다. [#39764](https://github.com/apache/shardingsphere/pull/39764)

같은 값이 Java 타입에 따라 다른 샤드로 가는 문제를 논문으로도 썼습니다(단독 저자). 한국정보과학회 KSC2026 학부생 논문경진대회에 채택됐습니다.

[PR 11건 전체](./SHARDINGSPHERE_CONTRIBUTIONS.ko.md)

## RouteContract

테스트에서 SQL 실행 횟수와 실행된 DB도 확인할 수 있게 Java 라이브러리 [RouteContract](https://github.com/ym0506/routecontract)를 만들고 있습니다. 조회 결과만 보면 SQL이 한 번 더 실행돼도 테스트가 그대로 통과하기 때문입니다. ShardingSphere-JDBC 5.5.3을 지원하고 Maven Central에 0.1.4까지 배포했습니다. [테스트 결과](./ROUTECONTRACT.ko.md)

## 다른 작업

- OpenTelemetry Java Instrumentation: SQL에 적힌 값을 실행 기록에서 가리는 설정은 공통 설정과 JDBC 전용 설정이 따로 있습니다. 공통은 끄고 JDBC만 켜면 값이 가려져야 하는데, `jdbc:otel:` 드라이버에서는 그대로 남던 버그를 고쳤습니다. 2.32.0부터 들어 있습니다. [#20020](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020), [자세히](./OPENTELEMETRY_CONTRIBUTIONS.ko.md)
- [remainder](https://github.com/ym0506/remainder): 여러 사람에게 서로 다른 금액을 PayPal로 부분 환불하는 데모입니다. 샌드박스에서 22건 중 9번째 환불 직후에 프로그램을 강제로 껐다가 다시 실행해 봤는데, 22건 모두 계획한 금액대로 한 번씩만 나갔습니다.
- [dart-figure-check](https://github.com/ym0506/dart-figure-check): 작은 로컬 LLM에게 회사 20곳의 DART 재무제표에서 숫자 240칸을 옮겨 적게 하고, 틀린 답을 자동으로 걸러 낼 수 있는지 본 실험입니다. 모델이 근거로 댄 인용문이 보고서에 그대로 있고 그 안에 답한 숫자도 있으면 통과시켰더니, 통과한 답 154개(한 칸에 여러 번 답한 것 포함) 중 86개가 틀렸습니다. 행 이름과 기간까지 표와 맞춰 보면 통과한 답은 다 맞았지만, 240칸 중 65칸밖에 못 채웠습니다.
- [freeze-first](https://github.com/ym0506/freeze-first): 사기범에게 송금한 직후 한 시간 동안 할 일과 전화할 곳을 순서대로 보여 주는 iOS 앱입니다. 아직 시뮬레이터에서만 실행했습니다.

go-mysql-server에도 1건을 보내서 병합된 PR은 모두 14건입니다. 전체 목록은 [여기](./CONTRIBUTIONS.ko.md)에 있습니다. 메일은 [atat9828@naver.com](mailto:atat9828@naver.com)입니다.
