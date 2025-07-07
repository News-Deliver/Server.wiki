# 🛠 팀 컨벤션 & 데이터베이스 설계 문서

---

<details>
<summary><h2>📦 ERD 주요 테이블 구성</h2></summary>

- `User`: 카카오 유저 정보  
- `Auth`: OAuth2 인증 정보  
- `Setting`: 유저가 설정한 알림 시간/요일/키워드  
- `SettingKeyword`: 키워드 수신 설정 (관심 키워드)  
- `SettingBlockKeyword`: 키워드 제외 설정 (블랙리스트)  
- `News`: 기사 정보 (제목, 요약, URL)  
- `NewsSummary`: OpenAI로 요약된 기사 내용  
- `HotTopic`: 일자별 핫토픽 키워드 순위  
- `History`: 어떤 기사/설정이 언제 전송됐는지 로그  
- `SentNews`: 실제 전송된 기사 저장용 (백업용)  

> 외래키 및 기본키는 각 테이블 정의와 함께 명확하게 설정되어 있음.
</details>

---

<details>
<summary><h2>📘 팀 컨벤션 룰</h2></summary>

<br>

> 모든 원칙은 우리의 성장과 공동의 목표 달성을 위해 존재합니다.  
> 룰이 어렵거나 불편하면 팀과 함께 논의합니다.
</details>

---

<details>
<summary><h2>🤝 팀 운영 규칙</h2></summary>

### ✅ 스크럼
- 매일 GitHub Wiki에 스크럼 기록 (업무 공유 및 이슈 확인)

### ✅ 코드리뷰
- 1차: `07.11` / 2차: `07.18`  
- 각 파트(백엔드/프론트엔드) 별 진행

### ✅ 회의 시간
| 시간 | 내용 |
|------|------|
| TBD  | 회의 시간은 별도 공지 후 진행됩니다. |
</details>

---

<details>
<summary><h2>🌱 Spring Boot 컨벤션</h2</summary>

### 📌 네이밍 규칙
- 클래스: `UserService`, `NewsController`
- 메서드: `getUserSettings()`, `sendMessage()`
- 변수: `deliveryTime`, `userKeywords`

> ✅ 모두 camelCase 사용 (메서드, 변수), PascalCase는 클래스명

### 📘 API 문서화
- `SpringDoc OpenAPI` 기반 자동화된 Swagger 문서 사용
</details>

---

<details>
<summary><h2>🛠 Database 컨벤션</h2></summary>

### 테이블/컬럼명: PascalCase
- **테이블**: `User`, `UserSettings`, `News`, `UserNewsHistory`
- **컬럼**: `UserId`, `DeliveryTime`, `CreatedAt`, `IsActive`

### 기본 컬럼
- `Id`: Primary Key  
- `created_at`: 생성일  
- `updated_at`: 수정일  
- `IsActive`: 활성 상태 여부
</details>

---

<details>
<summary><h2>🐙 Git 커밋 컨벤션 (Gitmoji)</h2></summary>

<br>

| 아이콘 | 타이틀 | 설명 | 메시지 |
| --- | --- | --- | --- |
| ✨ | [기능 추가] | 새 기능 | Introduce new features. |
| 💡 | [주석 추가] | 주석 추가/수정 | Add or update comments in source code. |
| 🔥 | [코드 제거] | 코드/파일 삭제 | Remove code or files. |
| 🔀 | [브랜치 병합] | 브랜치 합병 | Merge branches. |
| ♻️ | [리팩토링] | 코드 리팩토링 | Refactor code. |
| 🎨 | [구조 개선] | 코드의 구조/형태 개선 | Improve structure / format of the code. |
| ⚡️ | [성능 향상] | 성능 개선 | Improve performance. |
| 🐛 | [버그 수정] | 버그 수정 | Fix a bug. |
| 🚑 | [긴급 수정] | 긴급 수정 | Critical hotfix. |
| 📝 | [문서화] | 문서 추가/수정 | Add or update documentation. |
| 💄 | [UI 업데이트] | UI/스타일 파일 추가/수정 | Add or update the UI and style files. |
| 🎉 | [프로젝트 시작] | 프로젝트 시작 | Begin a project. |
| ✅ | [테스트] | 테스트 추가/수정 | Add or update tests. |
| 🔒 | [보안 수정] | 보안 이슈 수정 | Fix security issues. |
| 🔖 | [릴리즈 태그] | 릴리즈/버전 태그 | Release / Version tags. |
| 💚 | [CI 수정] | CI 빌드 수정 | Fix CI Build. |
| 📌 | [의존성 고정] | 특정 버전 의존성 고정 | Pin dependencies to specific versions. |
| 👷 | [CI 구성] | CI 빌드 시스템 추가/수정 | Add or update CI build system. |
| 📈 | [분석 추가] | 분석, 추적 코드 추가/수정 | Add or update analytics or track code. |
| ➕ | [의존성 추가] | 의존성 추가 | Add a dependency. |
| ➖ | [의존성 제거] | 의존성 제거 | Remove a dependency. |
| 🔧 | [구성 변경] | 구성 파일 추가/삭제 | Add or update configuration files. |
| 🔨 | [스크립트 작업] | 개발 스크립트 추가/수정 | Add or update development scripts. |
| 🌐 | [국제화] | 국제화/현지화 | Internationalization and localization. |
| 💩 | [코드 개선 필요] | 똥싼 코드 | Write bad code that needs to be improved. |
| ⏪ | [롤백] | 변경 내용 되돌리기 | Revert changes. |
| 📦 | [패키지 작업] | 컴파일된 파일 추가/수정 | Add or update compiled files or packages. |
| 👽 | [API 수정] | 외부 API 변화로 인한 수정 | Update code due to external API changes. |
| 🚚 | [리소스 이동] | 리소스 이동, 이름 변경 | Move or rename resources. |
| 📄 | [라이센스] | 라이센스 추가/수정 | Add or update license. |
| 🗃 | [DB 변경] | 데이터베이스 관련 수정 | Perform database related changes. |
| 🔊 | [로그 업데이트] | 로그 추가/수정 | Add or update logs. |
| 🙈 | [.gitignore] | .gitignore 추가/수정 | Add or update a .gitignore file. |

</details>

---

## <details><summary>🌿 브랜치 전략</summary>

| 브랜치명 | 설명 |
|----------|------|
| `master` | 프로덕션 배포 브랜치 |
| `develop` | 통합 개발 브랜치 |
| `feature/xxx` | 개별 기능 개발 브랜치 (예: `feature/kakao-login`) |
</details>
