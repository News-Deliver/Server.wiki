
# 🔸 HotTopic

## 📌 개요
HotTopic 도메인은 매일 수집된 뉴스 데이터를 분석하여, 특정 날짜에 가장 많이 언급된 키워드 순위를 도출합니다.  
사용자는 이를 통해 현재 사회에서 주목받는 이슈와 트렌드를 한눈에 확인할 수 있습니다.

본 도메인은 **통계 기반 분석**, **캐시 최적화**, **비정형 텍스트 처리**를 핵심으로 합니다.

---

## 🧱 역할 및 책임 (Responsibility)
| 기능                      | 설명                                                         |
|---------------------------|--------------------------------------------------------------|
| 뉴스 키워드 집계           | 뉴스 본문에서 명사 중심의 키워드를 추출하여 빈도수 계산           |
| 일간 핫토픽 랭킹 생성       | 하루 동안 가장 많이 등장한 키워드 상위 10개를 저장 및 제공         |
| Redis 캐싱                | 동일 요청에 대해 성능 최적화를 위해 하루 단위 캐시 사용             |
| API 제공                  | `/api/hottopic` 엔드포인트를 통해 일일 핫토픽 데이터 제공          |

---


## 📂 디렉토리 구조

```
HotTopic/
├── controller/
│ ├── HotTopicAdminController.java # 관리자 전용 핫토픽 API
│ └── HotTopicController.java # 사용자용 핫토픽 조회 API
│
├── dto/
│ └── HotTopicResponseDTO.java # 응답용 DTO (rank, keyword 등 포함)
│
├── entity/
│ └── HotTopic.java # HotTopic Entity (DB 테이블 매핑)
│
├── Exception/
│ └── HotTopicException.java # 도메인 전용 예외 처리 클래스
│
├── repository/
│ └── HotTopicRepository.java # JPA Repository (조회, 정렬)
│
└── service/
└── HotTopicService.java # 비즈니스 로직 처리 (조회, 캐시 적용 등)
```

```

---

## 📈 기능 설명

### 1. 어제 날짜 기준 인기 키워드 제공
- 하루치 뉴스 데이터를 기준으로 키워드 빈도를 분석하여 상위 10개 토픽을 선정
- 캐시를 통해 응답 속도 최적화

```java
@GetMapping("/api/hottopic")
public ResponseEntity<List<HotTopicResponseDTO>> getHotTopicList()
```

