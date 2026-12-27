# OpenTelemetry Java Instrumentation 기여

[프로필](./README.md), [병합된 PR 전체](./CONTRIBUTIONS.ko.md), [English](./OPENTELEMETRY_CONTRIBUTIONS.md)

## `OpenTelemetryDriver`가 JDBC 마스킹 설정을 읽지 않던 버그

[PR #20020](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020), 2026년 9월 13일(한국 시간) 병합, 2.32.0부터 포함

Java 애플리케이션에 오픈소스인 OpenTelemetry Java Instrumentation을 붙이면 애플리케이션의 동작이 트레이스로 남습니다. 실행한 SQL도 여기에 기록되는데, SQL에 적힌 값에는 개인정보가 섞일 수 있어서 기본으로 `SELECT ?`처럼 값을 가립니다. 마스킹 설정은 모든 DB에 쓰는 공통 설정과 JDBC에만 쓰는 설정이 따로 있습니다.

그런데 `jdbc:otel:` 주소로 연결할 때 쓰는 `OpenTelemetryDriver`는 JDBC 전용 설정을 읽지 않았습니다. 공통 설정은 끄고 JDBC만 켜 두면 SQL이 `SELECT 'test-value'`처럼 값이 보이는 채로 기록됐습니다. 같은 설정이라도 Java 에이전트나 Spring Boot 스타터에서는 제대로 적용됐습니다.

드라이버도 JDBC 전용 설정을 먼저 보고, 없으면 공통 설정을 보게 고쳤습니다. 선언형 설정이든 시스템 속성이든 순서는 같습니다. [고친 코드](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/723bbec482f2b30517862da16204ef900e0eed5f/instrumentation/jdbc/library/src/main/java/io/opentelemetry/instrumentation/jdbc/OpenTelemetryDriver.java#L80-L92)

GitHub Copilot의 자동 리뷰가 짚은 문제도 하나 같이 고쳤습니다. 이 설정들은 예전에 다른 이름이었고, `v3_preview`라는 옵션을 켜면 예전 이름으로 적은 설정은 무시해야 합니다. 그런데 옵션이 켜져 있는지를 전역 설정에서 읽고 있어서, 드라이버에 넘긴 `OpenTelemetry` 인스턴스에서 읽도록 바꿨습니다. [리뷰 대화](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20020#discussion_r3953704292)

### 테스트

H2 데이터베이스를 쓰는 테스트 메서드 5개를 추가했고, 설정을 바꿔 가며 모두 16번 실행됩니다. 기본값일 때, JDBC 설정과 공통 설정이 서로 다를 때, `v3_preview`를 켰을 때와 껐을 때를 각각 돌려 쿼리가 돌려준 값과 기록된 SQL을 확인합니다. 공통 설정 코드인 `DbConfig`를 확인하는 테스트 메서드도 1개 추가했고, 이 메서드는 2번 실행됩니다. [H2 테스트](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/723bbec482f2b30517862da16204ef900e0eed5f/instrumentation/jdbc/library/src/test/java/io/opentelemetry/instrumentation/jdbc/OpenTelemetryDriverQuerySanitizationTest.java#L55-L179)

메인테이너가 먼저 [JDBC 안정화 작업](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/19644) 이슈에 적어 둔 버그이고, 이 PR에서는 그 이슈의 항목 중 드라이버의 마스킹 설정만 고쳤습니다.
