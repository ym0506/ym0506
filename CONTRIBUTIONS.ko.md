# 오픈소스에 병합된 PR

[프로필](./README.md), [English](./CONTRIBUTIONS.md)

2026년 12월 27일까지 외부 오픈소스 네 곳에 PR 14건이 병합됐습니다. 코드 수정이 10건, 문서가 2건이고 CI와 테스트가 1건씩입니다. 그중 11건이 들어간 ShardingSphere는 데이터를 여러 DB에 나눠 저장(샤딩)하는 Java 미들웨어입니다.

| 2026년 | 프로젝트 | PR | 내용 |
| --- | --- | --- | --- |
| 10월 | Fineract | [#6731](https://github.com/apache/fineract/pull/6731) | 예금 이자 세금이 반올림 경계에 걸리면 1원 틀릴 때가 있던 문제. 대출 수수료 세금도 같은 함수를 써서 함께 바뀜. [자세히](./FINERACT_CONTRIBUTIONS.ko.md) |
| 9월 | ShardingSphere | [#39764](https://github.com/apache/shardingsphere/pull/39764) | ShardingSphere-Proxy가 일부 SQL의 실패를 실행 훅(`SQLExecutionHook`)에 알리지 않던 문제 |
| 9월 | OpenTelemetry Java Instrumentation | [#20020](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020) | `jdbc:otel:` 드라이버가 JDBC 전용 마스킹 설정을 읽지 않던 문제. [자세히](./OPENTELEMETRY_CONTRIBUTIONS.ko.md) |
| 8월 | ShardingSphere | [#39535](https://github.com/apache/shardingsphere/pull/39535) | 문서. 다른 기여자의 수정이 릴리스 노트에 빠져 있어 추가 |
| 6월 | ShardingSphere | [#38659](https://github.com/apache/shardingsphere/pull/38659) | 빈 샤딩 테이블에 윈도 집계를 하면 0행이 아니라 NULL 1행이 나오던 문제(PostgreSQL, openGauss) |
| 6월 | ShardingSphere | [#38449](https://github.com/apache/shardingsphere/pull/38449) | 인덱스 이름이 DB의 길이 제한을 넘던 문제(PostgreSQL, openGauss, Oracle) |
| 6월 | ShardingSphere | [#38405](https://github.com/apache/shardingsphere/pull/38405) | 조인 없는 `IN` 서브쿼리가 SELECT 목록에서 바깥 쿼리의 컬럼을 쓰면 컴파일되지 않던 문제(SQL Federation) |
| 5월 | ShardingSphere | [#38685](https://github.com/apache/shardingsphere/pull/38685) | 테스트. 삭제한 암호화 규칙을 같은 이름으로 다시 만드는 경우 |
| 3월 | ShardingSphere | [#38352](https://github.com/apache/shardingsphere/pull/38352) | CI. E2E-SQL 워크플로에서 소스 체크아웃이 가끔 실패하던 문제 |
| 3월 | ShardingSphere | [#38327](https://github.com/apache/shardingsphere/pull/38327) | `HASH_MOD` 샤딩에서 같은 음수가 `Integer`일 때와 `Long`일 때 다른 샤드로 가는 문제. 같은 샤드로 보내는 옵션 추가(기본값 꺼짐) |
| 2월 | ShardingSphere | [#38223](https://github.com/apache/shardingsphere/pull/38223) | MySQL 제약 조건 메타데이터를 모든 스키마에서 읽던 문제. 테이블이 많으면 DDL 응답이 늦어질 수 있었음 |
| 2월 | ShardingSphere | [#38206](https://github.com/apache/shardingsphere/pull/38206) | 문서. DistSQL 명령 3개의 설명(영어, 중국어) |
| 2월 | ShardingSphere | [#38187](https://github.com/apache/shardingsphere/pull/38187) | `NOT` 안의 서브쿼리에서 샤딩 테이블 이름이 실제 이름으로 바뀌지 않아 쿼리가 실패하던 문제(PostgreSQL) |
| 2월 | go-mysql-server | [#3442](https://github.com/dolthub/go-mysql-server/pull/3442) | 숫자형 시스템 변수 타입 4개가 숫자 타입으로 인식되지 않던 문제 |

고친 코드는 OpenTelemetry Java Instrumentation 2.32.0, go-mysql-server 0.21.0부터 들어 있습니다. Fineract는 1.17.0에 들어갈 예정이고, ShardingSphere의 11건은 최신 릴리스 5.5.3(2026년 2월)에 아직 없습니다.

ShardingSphere PR 중 다섯 건은 [원인과 수정 방법](./SHARDINGSPHERE_CONTRIBUTIONS.ko.md)을 따로 적었습니다. 제 개인 프로젝트인 [RouteContract](./ROUTECONTRACT.ko.md)의 PR은 뺐습니다.

실습 코드를 모아 둔 [imZhiYa/dev-lab](https://github.com/imZhiYa/dev-lab/pull/3)에도 README의 실행 명령을 고친 PR이 하나 병합됐지만 14건에서는 뺐습니다.
