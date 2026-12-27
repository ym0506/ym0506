# Apache ShardingSphere 기여

[프로필](./README.md), [병합된 PR 전체](./CONTRIBUTIONS.ko.md), [English](./SHARDINGSPHERE_CONTRIBUTIONS.md)

ShardingSphere는 데이터를 여러 DB에 나눠 저장(샤딩)하는 Java 미들웨어입니다. 여기에 PR 11건이 병합됐습니다. 코드 수정이 7건, 문서가 2건이고 CI와 테스트가 1건씩입니다. 최신 릴리스 5.5.3(2026년 2월)에는 11건 모두 아직 없습니다.

큰 것 다섯 건만 따로 설명하고 나머지는 맨 아래 표에 모았습니다. 인덱스 이름, 윈도 집계, 실행 훅 수정은 실제 DB에 연결하지 않는 테스트로만 확인했습니다.

## 인덱스 이름 길이 제한

[PR #38449](https://github.com/apache/shardingsphere/pull/38449), 2026년 6월 병합

PostgreSQL, openGauss, Oracle에서는 한 스키마 안에서 인덱스 이름이 겹치면 안 됩니다. 그래서 ShardingSphere는 이런 DB의 샤딩된 테이블에 인덱스를 만들 때 인덱스 이름 뒤에 실제 테이블 이름을 붙입니다. 두 이름이 모두 길면 DB가 허용하는 길이를 넘기도 합니다.

처음에는 길이와 상관없이 테이블 이름 자리에 늘 짧은 해시를 붙이게 했습니다. 메인테이너는 [리뷰](https://github.com/apache/shardingsphere/pull/38449#pullrequestreview-3954236341)에서 두 가지를 지적했습니다. 인덱스 이름이 길면 그래도 제한을 넘고, 업그레이드하기 전에 만든 인덱스는 예전 이름 그대로라 `DROP INDEX`나 `ALTER INDEX`가 찾지 못한다는 것이었습니다. 그 뒤로 PostgreSQL과 openGauss는 63바이트, Oracle은 30바이트를 넘을 때만 이름을 줄이게 바꿨습니다. Oracle은 12.2부터 128바이트까지 되지만 이 코드는 버전을 보지 않고 30바이트에 맞춥니다. 테이블 이름 자리에 8자짜리 해시를 붙이고, 그래도 길면 인덱스 이름의 뒷부분을 자릅니다. 해시는 인덱스 이름과 테이블 이름으로 만들기 때문에 앞부분이 같은 긴 이름끼리도 구분됩니다.

줄인 이름에서 원래 인덱스 이름을 알아내야 할 때도 있습니다. 테이블 이름만 해시로 바뀌었으면 앞부분이 사용자가 지은 인덱스 이름 그대로입니다. 인덱스 이름의 뒷부분까지 잘렸을 때는 줄인 이름만 봐서는 원래 이름을 알 수 없습니다. 이때는 `CREATE TABLE` 문이나 기존 메타데이터에 있는 인덱스 이름을 같은 방식으로 하나씩 줄여 보고, DB에 있는 이름과 같은 것이 나오면 그것을 원래 이름으로 봅니다. 끝까지 없으면 줄인 이름을 그대로 씁니다.

SQL 재작성, 메타데이터 갱신, 데이터 파이프라인에서 모두 인덱스 이름을 쓰기 때문에 테스트까지 36개 파일을 고쳤습니다.

테스트에는 예전 방식으로 만들면 85바이트가 돼서 제한을 넘는 PostgreSQL 인덱스 이름을 넣었습니다. [테스트](https://github.com/apache/shardingsphere/blob/b41c843dfefe41038851d83db5b1e2a47ca88b39/infra/common/src/test/java/org/apache/shardingsphere/infra/metadata/database/schema/util/IndexMetaDataUtilsTest.java#L120-L125)

## `HASH_MOD` 샤딩에서 음수 키

[PR #38327](https://github.com/apache/shardingsphere/pull/38327), 2026년 3월 병합

`HASH_MOD`는 값의 `hashCode()` 절댓값을 샤드 수로 나눈 나머지로 샤드를 고릅니다. Java에서 `Integer`와 `Long`의 `hashCode()`는 32비트 범위의 양수에서는 같지만 음수에서는 다릅니다. 그래서 -1을 `Integer`로 넣으면 1번 샤드로, `Long`으로 넣으면 0번 샤드로 갑니다.

`Long`이나 `BigInteger`도 32비트 정수 범위면 `Integer`로 바꿔 계산하는 옵션을 추가했습니다(`normalize-numeric-int-range`). 처음에는 옵션 없이 늘 그렇게 계산하게 했는데, 그러면 업그레이드한 뒤 이미 저장된 데이터를 못 찾을 수 있다고 메인테이너가 [리뷰](https://github.com/apache/shardingsphere/pull/38327#pullrequestreview-3886569650)에서 알려 줬습니다. 그래서 기본값이 꺼진 옵션으로 바꿨습니다.

## 빈 테이블의 윈도 집계

[PR #38659](https://github.com/apache/shardingsphere/pull/38659), 2026년 6월 병합

PostgreSQL에서 여러 샤드에 나뉜 빈 테이블에 `max(...) over (...)`를 실행하면 결과가 없어야 하는데 NULL이 한 줄 나왔습니다. 파서가 `OVER`를 빼먹어서 그 뒤로는 일반 `max()`로 처리됐고, 일반 집계는 빈 테이블에서도 한 줄을 돌려줍니다.

파서가 `OVER`를 남겨 두게 고쳤고, 바인더도 `OVER`가 붙은 집계는 일반 집계로 보지 않게 했습니다. openGauss 파서에도 같은 코드가 있다고 메인테이너가 리뷰에서 알려 줘서 함께 고쳤습니다.

## `IN` 서브쿼리 컴파일 오류

[PR #38405](https://github.com/apache/shardingsphere/pull/38405), 2026년 6월 병합

여러 DB에 걸친 쿼리를 실행하는 SQL Federation에서, 조인 없는 `IN` 서브쿼리의 SELECT 절에 바깥 쿼리의 컬럼을 쓰면 컴파일 오류가 났습니다. 최적화 규칙이 그 컬럼까지 테이블 스캔으로 푸시다운해서 생긴 오류라, 바깥 컬럼이 하나라도 있으면 그 SELECT 절은 푸시다운하지 않게 고쳤습니다.

## 실행 훅에 전달되지 않던 SQL 실패

[PR #39764](https://github.com/apache/shardingsphere/pull/39764), [이슈 #39763](https://github.com/apache/shardingsphere/issues/39763), 2026년 9월 병합

ShardingSphere는 SQL 실행이 시작되고 끝날 때마다 `SQLExecutionHook`을 부릅니다. 그런데 앱이 ShardingSphere-Proxy에 MySQL 프로토콜로 접속하고 실제 데이터는 종류가 다른 DB에 있으면, Proxy가 일부 SQL의 오류를 미리 정해 둔 결과로 바꿔서 돌려줍니다. 이때 훅은 `start`만 호출되고 실패를 알리는 `finishFailure` 호출은 빠졌습니다. 오류를 바꾸기 전에 `finishFailure`부터 호출하도록 순서를 바꿨습니다.

제가 만드는 [RouteContract](./ROUTECONTRACT.ko.md)가 이 훅을 씁니다. `start`가 호출된 실행이면 끝날 때도 훅이 호출되는지 점검하다가 이 문제가 나왔습니다. [고친 코드의 단위 테스트](https://github.com/apache/shardingsphere/blob/b13ad32b12ceb92868445c98dcc811dadf39ecc5/infra/executor/src/test/java/org/apache/shardingsphere/infra/executor/sql/execute/engine/driver/jdbc/JDBCExecutorCallbackTest.java#L74-L102)

## 나머지 PR

| PR | 분류 | 내용 |
| --- | --- | --- |
| [#38187](https://github.com/apache/shardingsphere/pull/38187) | 코드 | PostgreSQL에서 `NOT` 안의 서브쿼리에 있는 샤딩 테이블 이름이 실제 이름으로 바뀌지 않아 쿼리가 실패하던 버그 수정 |
| [#38223](https://github.com/apache/shardingsphere/pull/38223) | 코드 | MySQL 제약 조건 메타데이터를 읽는 쿼리에 `TABLE_SCHEMA` 조건 추가. 조건이 없으면 모든 스키마를 읽어서 테이블이 많을 때 DDL 응답이 늦어질 수 있었음 |
| [#38352](https://github.com/apache/shardingsphere/pull/38352) | CI | E2E-SQL 워크플로에서 소스 체크아웃이 가끔 실패해, 뒤쪽 job 세 개는 앞 job이 올린 소스 아카이브를 받아 쓰게 함. 문서를 빼니 아카이브가 약 109MB에서 5.1MB로 줄었음(로컬 측정)([비교](https://github.com/apache/shardingsphere/pull/38352#issuecomment-4011386704)) |
| [#38685](https://github.com/apache/shardingsphere/pull/38685) | 테스트 | 삭제한 암호화 규칙을 같은 이름으로 다시 만드는 테스트 추가 |
| [#38206](https://github.com/apache/shardingsphere/pull/38206) | 문서 | DistSQL 명령 3개의 영어와 중국어 설명 추가 |
| [#39535](https://github.com/apache/shardingsphere/pull/39535) | 문서 | 다른 기여자의 카테시안 라우팅 수정이 릴리스 노트에 빠져 있어 추가 |
