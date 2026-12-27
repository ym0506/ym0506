# RouteContract 테스트 결과

[프로필](./README.md), [저장소와 설치 방법](https://github.com/ym0506/routecontract), [English](./ROUTECONTRACT.md)

제가 만드는 Java 테스트 라이브러리입니다. 데이터를 여러 DB에 나눠 저장하는 ShardingSphere-JDBC를 쓰는 프로젝트에서, 기존 통합 테스트에 붙여 씁니다. SQL 실행 횟수나 실행된 DB가 미리 정한 기준에서 벗어나면, 조회 결과가 같아도 테스트가 실패합니다.

테스트에서 확인할 코드를 `RouteContract.capture`로 감싸면 작업 하나가 되고, 그 코드가 실행되는 동안 ShardingSphere-JDBC가 `SQLExecutionHook`으로 알려 주는 JDBC 실행이 기록됩니다. 작업마다 실행 횟수와 데이터 소스 수의 상한을 정할 수 있고, 미리 승인해 둔 기록 파일과 비교할 수도 있습니다. 파일과 비교할 때는 데이터 소스마다 정해 둔 별칭과 재작성된 SQL의 해시, 파라미터의 개수와 타입까지 봅니다. 달라진 내용은 Markdown과 JSON 리포트로 남습니다.

저장소를 포크하면 설치 없이 [GitHub Actions에서 MySQL 테스트를 실행해 볼 수 있습니다](https://github.com/ym0506/routecontract/blob/main/docs/first-project.ko.md#브라우저에서-체험하기).

## 한 번 실행되던 조회가 두 번 실행된 경우

| MySQL 테스트 사례 | 승인된 조회 | 바뀐 조회 |
| --- | --- | --- |
| 조회 결과 | `(201, 3, PAID)` | 같음 |
| JDBC 실행 / 데이터 소스 | 1회 / 1개 | 2회 / 2개 |
| 판정 | `MATCH` | `RCM201`, `RCM202`로 실패 |

이 테스트에서는 실행 횟수와 데이터 소스 수의 상한을 각각 1로 두었습니다. 바뀐 조회는 조건을 `user_id = ?`에서 `user_id BETWEEN ? AND ?`로 바꾼 것입니다. 같은 주문이 나오지만 두 DB를 모두 조회해서 실행 횟수 상한(`RCM201`)과 데이터 소스 수 상한(`RCM202`)을 둘 다 넘습니다. 일부러 바꾼 것이면 차이를 확인하고 승인 파일을 새로 만듭니다. [Maven Central에서 받은 v0.1.4로 확인한 기록](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/evidence/release-0.1.4-central.md#public-consumer-verification)

[실제 실행 기록 파일](https://github.com/ym0506/routecontract/tree/a1eb22087eaf3a49e894d12ba56516efac99343f/examples/manifests), [CI 리포트 예시](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/docs/evidence/ci-review-report-example.md)

## 다른 데이터베이스에 저장된 행

다른 분이 이슈로 올린 ShardingSphere 버그를 MySQL에서 재현한 실험입니다. 컬럼 값으로 섀도 DB를 고르는 설정에서 `INSERT ... SELECT`로 한 행을 넣자, `primary`에 들어가야 할 행이 `shadow`에 들어갔습니다. SQL이 한 번만 실행돼서 횟수는 그대로였고, 데이터 소스를 비교했을 때 차이가 나왔습니다. 두 DB를 직접 읽어 행이 들어간 곳도 확인했습니다.

[재현 코드](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/experiments/shadow-insert-select/README.md)는 RouteContract 0.1.3과 ShardingSphere-JDBC 5.5.3을 씁니다. 이 버그는 GitHub 사용자 `thswlsqls`가 [이슈 #39750](https://github.com/apache/shardingsphere/issues/39750)으로 알렸고, 같은 분의 수정 [#39751](https://github.com/apache/shardingsphere/pull/39751)이 2026년 9월에 병합됐습니다.

## 공개 프로젝트의 코드로 해 본 실험

RouteContract를 쓰고 있지 않은 공개 프로젝트 세 곳에서 코드 일부를 가져와 RouteContract 0.1.3과 가상 데이터로 돌려 봤습니다. 그중 scg-dynamic-admin은 지금은 GitHub에서 볼 수 없습니다.

| 가져온 코드 | 결과 | 알게 된 점 |
| --- | --- | --- |
| Egon-COLA의 라우팅 클래스와 규칙 | PostgreSQL 데이터베이스 두 개에 같은 행을 넣고 DB 배정을 일부러 맞바꿈. 조회 결과와 실행 횟수는 그대로이고 데이터 소스만 달라짐. | 실행 횟수만 비교해서는 이런 변경을 잡지 못합니다. |
| scg-dynamic-admin의 매퍼, 엔티티, 설정 | 원래 있던 조회 두 개가 같은 주문을 돌려주는데 하나는 1회, 하나는 8회 실행됨. | 원래 여러 번 실행되는 조회도 있어 모든 작업에 같은 기준을 쓸 수 없습니다. |
| CityPulse의 통합 테스트 | 테스트 1개에 기록하는 코드를 넣고 돌려 보니 통과함(원래 테스트는 따로 돌리지 않음). 마지막 주문 조회는 라우팅 테이블과 주문 테이블을 차례로 읽어서, 데이터 소스 1개에서 2회 실행으로 기록됨. | 원래 있던 테스트에도 붙일 수 있습니다. |

[가져온 소스와 재현 명령, 결과](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/application-evaluations.ko.md)

## 버전 0.1.4의 테스트

| 확인한 것 | 결과 | 조건과 근거 |
| --- | --- | --- |
| v0.1.4 소스로 돌린 Java, MySQL 테스트 | 64개 통과, 실패하거나 건너뛴 테스트 없음 | [릴리스 테스트 요약](https://github.com/ym0506/routecontract/releases/download/v0.1.4/test-summary.txt) |
| 같은 SQL이면 같은 기록이 나오는지 | 8개 사례를 20회씩 돌렸을 때 사례마다 20회의 기록이 모두 같음 | 정해 둔 사례 8개 말고는 확인하지 않았습니다. [릴리스 소스](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/examples/mysql/src/test/java/io/github/ym0506/routecontract/example/ObservedExecutionRegressionCorpusMySqlTest.java#L414) |
| 동시에 실행한 작업의 기록이 섞이지 않는지 | 두 작업의 기록을 동시에 켜 둔 20쌍에서 섞인 경우 없음 | 훅이 정말 같은 순간에 불리게 만들지는 않았습니다. [릴리스 소스](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/examples/mysql/src/test/java/io/github/ym0506/routecontract/example/OperationCorrelationMySqlTest.java#L190) |
| Maven Central에서 받아 설치하고 실행 | Maven과 Gradle, Java 17과 21의 네 조합에서 통과 | 승인한 기록과 같을 때 통과하는 것을 보고, 일부러 바꿔서 실패시켜 본 다음, 되돌려서 다시 통과하는지 확인했습니다. [실행 결과(JSON)](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/evidence/release-0.1.4-central/first-project-java17-java21.json) |

[v0.1.4 릴리스 워크플로](https://github.com/ym0506/routecontract/actions/runs/34681713954)와 [배포된 패키지를 설치해서 돌린 워크플로](https://github.com/ym0506/routecontract/actions/runs/34779973994)는 모두 ShardingSphere-JDBC 5.5.3, MySQL 8.4.11 환경에서 통과했습니다.

## 다른 도구와의 차이

실행 횟수나 데이터 소스가 바뀐 것은 datasource-proxy 같은 JDBC 도구를 실제 DataSource마다 붙여도 볼 수 있습니다. RouteContract는 실행 기록을 작업별로 모아서, 사람이 승인해 둔 기록과 다르면 CI를 실패시킵니다. [datasource-proxy와 비교한 결과](https://github.com/ym0506/routecontract/blob/a1eb22087eaf3a49e894d12ba56516efac99343f/docs/empirical-comparison.md)

## ShardingSphere에 병합된 수정

ShardingSphere-Proxy에서 실행 훅에 SQL 실패가 전달되지 않을 때가 있어 [PR #39764](https://github.com/apache/shardingsphere/pull/39764)로 고쳤습니다. RouteContract도 이 훅을 쓰지만, RouteContract가 지원하는 ShardingSphere-JDBC에서는 이 문제가 생기지 않습니다. [자세히](./SHARDINGSPHERE_CONTRIBUTIONS.ko.md#실행-훅에-전달되지-않던-sql-실패)

## 배포와 지원 범위

v0.1.4를 Maven Central에 올렸습니다. 의존성 좌표는 `io.github.ym0506.routecontract:routecontract-shardingsphere-5.5:0.1.4`입니다. [정식 릴리스](https://github.com/ym0506/routecontract/releases/tag/v0.1.4), [설치](https://github.com/ym0506/routecontract#install-014), [배포된 파일과 설치 확인](https://github.com/ym0506/routecontract/blob/221014cb01eaa4a1be67e2a941ea665ef24f0a4b/docs/evidence/release-0.1.4-central.md)

Java 17과 21, ShardingSphere-JDBC 5.5.3에서 동기식 `PreparedStatement`를 지원합니다. 배치 실행은 지원하지 않습니다. 훅이 알려 주는 것(실행 횟수, 데이터 소스, SQL, 파라미터 등)만 보므로 전체 라우팅 계획이나 커밋 여부, 응답 시간은 알 수 없습니다.
