# Wiki 사용법

이 위키는 **Notion과 GitHub을 연동**해서 운영됩니다. Notion의 Meetings 데이터베이스에서 버튼을 클릭하면 자동으로 GitHub 이슈가 생성되고, 회의록이 정리됩니다.

## 📋 회의 기록하기

### 1단계: Notion에서 Meetings 입력

Notion의 **Meetings** 데이터베이스에서 회의를 기록합니다:
- **회의명**: 회의 제목 입력
- **날짜**: 회의 날짜 선택
- **타입**: 선택 (DailyScrum / TeamMeeting / WeeklyMeeting / EmergencyMeeting)
- **스크럼마스터**: 담당자 선택
- **Repository**: 이슈를 등록할 저장소 선택 (선택사항)

### 2단계: '🔗 Wiki 동기화' 버튼 클릭

Meetings 테이블에서 회의 행을 선택한 후, **'🔗 Wiki 동기화' 버튼**을 클릭합니다.

### 3단계: 자동 처리 (약 10분 후)

다음이 자동으로 수행됩니다:

✅ **GitHub 이슈 자동 생성**
- 이슈 제목: 회의명
- 이슈 본문: 회의 날짜, 스크럼마스터, 회의 내용
- 자동 라벨:
  - **회의 타입별**: `DailyScrum` / `TeamMeeting` / `WeeklyMeeting` / `EmergencyMeeting`
  - **공통**: `Scrum` (모든 회의)

✅ **회의록(📓 회의록) 자동 업데이트**
- 모든 Scrum 라벨 이슈를 모아서 회의록 페이지를 자동 생성
- 회의 타입별로 그룹핑 (🟢 DailyScrum / 🟣 TeamMeeting / 🔵 WeeklyMeeting / 🔴 EmergencyMeeting)
- 최신 회의부터 역순 정렬

✅ **Notion 자동 업데이트**
- `GitHub Issue URL` 속성에 생성된 이슈 링크 자동 기입
- `Wiki 동기화` 체크박스 자동 해제

## ⚠️ 주의사항

### 버튼을 여러 번 클릭하면?

현재 구현상 **버튼을 다시 클릭하면 새로운 이슈가 생성됩니다** (기존 이슈가 업데이트되지 않음). 같은 회의에 대해 중복 이슈가 생기지 않도록 주의해주세요.

**해결 방법**: 버튼을 클릭한 후 약 10분 뒤 Notion을 새로고침하면 `Wiki 동기화` 체크박스가 자동으로 해제되므로, 그 이후로는 버튼이 작동하지 않습니다.

### 어떤 페이지는 자동 관리, 어떤 페이지는 수동 편집?

**자동 관리 (GitHub Actions 관리) — 수동으로 편집하면 10분마다 덮어씌워집니다:**
- 📓 **회의록** — GitHub Actions가 매 10분마다 Scrum 라벨 이슈를 조회해서 자동 갱신
- **_Sidebar.md** (좌측 네비게이션) — 페이지 목록이 자동으로 유지됨

**수동 편집 가능 (일회성 내용, 자동 동기화 없음):**
- 🏠 **Home** — 서비스 소개 및 아키텍처
- 📚 **팀 컨벤션** (Git Convention, Code Convention) — 개발 규칙
- 🛠️ **기술 문서** (MQTT, InfluxDB, RabbitMQ 등) — 기술 배경 자료

이 페이지들을 Notion에서 변경해도 **GitHub Wiki에 자동 반영되지 않습니다**. 필요시 직접 Wiki 페이지를 편집해주세요.

## 📍 관련 문서

- [📓 회의록](회의록) — 모든 회의 기록 (자동 생성)
- [🏠 Home](Home) — 서비스 소개
- [🛠️ 기술 문서](MQTT-구조) — 기술 배경 자료
