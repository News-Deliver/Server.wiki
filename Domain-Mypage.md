# 🟣 Mypage

## 개요

`Mypage` 도메인의 `Setting` 기능은 **사용자가 원하는 뉴스 수신 조건**을 설정하고 관리하는 기능입니다.  
사용자는 키워드, 차단 키워드, 수신 시간, 요일 등을 지정할 수 있으며, 이 설정에 따라 개인화된 뉴스 알림이 전송됩니다.

핵심 키워드는 **사용자 맞춤화**, **데이터 연관 구조 관리**, **예외 처리 및 무결성 보장**입니다.

---

## 📂디렉토리구조
```
📁 Mypage
├── controller
│   └── SettingController.java
│
├── dto
│   └── SettingDTO.java
│
├── entity
│   ├── Days.java
│   ├── Setting.java
│   ├── SettingBlockKeyword.java
│   └── SettingKeyword.java
│
├── exception
│   └── SettingException.java
│
├── repository
│   ├── DaysRepository.java
│   ├── SettingBlockKeywordRepository.java
│   ├── SettingKeywordRepository.java
│   └── SettingRepository.java
│
└── service
    └── SettingService.java
```

## 계층 및 책임 설명

| 계층         | 책임 설명                                                                 |
|--------------|---------------------------------------------------------------------------|
| controller   | 사용자의 설정 요청을 처리하고, 결과를 응답하는 역할을 수행합니다.       |
| service      | 설정 저장, 수정, 삭제 및 서브 데이터(Days, 키워드 등) 처리 로직을 담당합니다.     |
| repository   | 설정 및 관련 서브 데이터에 대한 JPA 기반 DB 접근을 수행합니다.                   |
| entity       | DB 테이블과 매핑되는 도메인 모델이며, 연관 관계 설정(설정-키워드 등)을 포함합니다. |
| dto          | 클라이언트와 데이터를 주고받기 위한 전용 데이터 구조를 정의합니다.                 |
| exception    | 설정 도메인에서 발생할 수 있는 예외 상황에 대해 커스텀 예외를 정의합니다.           |

## 기능 설명

### 1. 설정 등록

- 사용자 맞춤 키워드, 수신 요일, 수신 시간 등을 포함한 설정을 등록합니다.
- 연관된 Days / Keyword / BlockKeyword 정보도 함께 저장됩니다.

```
POST /api/setting
```



