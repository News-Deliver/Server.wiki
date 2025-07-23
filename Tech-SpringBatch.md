## 📦 Spring Batch

### ✅ 왜 이 기술을 사용했는가?

* 대용량 데이터를 **효율적으로 일괄 처리(Batch Processing)** 하기 위해 선택했습니다.
* Spring 생태계와의 높은 호환성 및 **내장된 Job 관리 기능**, **트랜잭션 처리**, **재시작 기능**, **Chunk 기반 처리 구조** 등 강력한 기능 제공.

### 🔁 다른 대안은 무엇이었는가?

* **일반 Scheduled Job** + Service 호출 방식
* **Quartz** 스케줄링 라이브러리
* 단순 Java 스케줄러 (`Timer`, `ExecutorService`) 기반 수동 배치 처리

> 그러나 이들 방식은 대규모 데이터 처리 시 **재시작 처리, 예외 복구, 상태 추적** 등에서 일관성과 신뢰도가 떨어짐.

### 📈 이 기술을 사용해서 얻은 이득/손해

| 구분    | 내용                                                     |
| ----- | ------------------------------------------------------ |
| ✅ 이득  | 안정적인 대용량 처리 (Chunk 기반), Job/Step 관리 기능, 스프링 기반 설정의 일관성 |
| ✅ 이득  | 트랜잭션 기반의 처리, Skip/Retry, Job 재시작 가능                    |
| ⚠️ 손해 | 러닝커브가 존재하며, 설정이 복잡할 수 있음                               |
| ⚠️ 손해 | 실시간 처리에는 부적합 (일괄 처리 전용)                                |

### 🔧 이 기술의 로직에 대한 설명

* Job → Step → Reader → Processor → Writer 구조로 구성
* 예시: 뉴스 데이터 수집 Job

  * `Reader`: 외부 API 또는 DB에서 뉴스 데이터 읽기
  * `Processor`: 중복 제거, 전처리 등 데이터 정제
  * `Writer`: Elasticsearch 또는 RDBMS에 일괄 저장
* Cron 또는 수동 실행을 통해 Job 시작

### 🛠 개선 사항

* 현재는 `JPA ItemWriter`를 사용하여 성능 이슈가 있음 → **Spring Batch + JDBC Template Bulk 방식**으로 개선 가능
* Job Execution 이력 시각화 도구 (Spring Batch Admin 또는 DashBoard) 도입 고려
* Job 병렬 처리(멀티스레딩) 도입으로 처리 시간 단축 가능
