# Database Schema Documentation
이 문서는 **sumdays** 프로젝트의 데이터베이스 구조와 각 테이블의 역할 및 관계를 정의합니다.
## 1. 개요 (Overview)
- `users` : 유저 기본 정보 / row - 유저 1명
- `user_info` : 유저 활동 정보 / row - 유저 1명
- `friendship` : 유저 간 친구 관계 (진행중 / 요청중 / 거절) / row - (유저, 유저)
- `daily_entry` : 일기 / row - 일기 1개
- `memo` : 사용자 메모 / row - 메모 1개
- `week_summary` : 주간 요약 결과 / row - 1주차 통계
- `user_style` : 사용자 글쓰기 스타일 정보 / 스타일 1개
---
## 2. 테이블 상세 정의 (Table Details)
### 사용자 관리 (User Management)
#### **`users`**
시스템의 핵심 계정 정보입니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INT | PK, AUTO_INCREMENT | 서버 사용자 ID |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | 로그인용 이메일 |
| `password_hash` | VARCHAR(255) | NOT NULL | 암호화된 비밀번호 |
| `nickname` | VARCHAR(50) | UNIQUE, NOT NULL | 앱 내 표시될 이름 |
| `profile_image_url`| VARCHAR(500) | NULL | 프로필 이미지 서버 저장 경로 |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 계정 생성 일시 |
#### **`user_info`**
사용자의 활동 통계 및 연속 달성 기록(Streak)을 관리하는 보조 테이블입니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | INT | PK, FK | `users(id)` 참조 |
| `count_diaries` | INT | NOT NULL, DEFAULT 0 | 작성한 총 일기 개수 |
| `last_diary_update_date`| VARCHAR(50) | NULL | 마지막 일기 작성 날짜 |
| `count_weekly_summaries`| INT | NOT NULL, DEFAULT 0 | 생성된 주간 리포트 개수 |
| `streak` | INT | NOT NULL, DEFAULT 0 | 연속 작성 기록 (불 아이콘) |
#### **`friendship`**
사용자 간의 친구 관계 및 상태를 관리합니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INT | PK, AUTO_INCREMENT | 관계 고유 ID |
| `requester_id` | INT | FK, NOT NULL | 친구 요청을 보낸 유저 |
| `receiver_id` | INT | FK, NOT NULL | 친구 요청을 받은 유저 |
| `status` | ENUM | PENDING, ACCEPTED, BLOCKED | 관계 상태 (대기, 승인, 차단) |
| **Unique Key** | `unique_relationship` | (requester_id, receiver_id) | 중복
요청 방지 |
| **Index** | `idx_receiver_lookup` | (receiver_id, requester_id) | 수신함 조회 성능 최적화 |
---
### 콘텐츠 관리 (Content Management)
#### **`daily_entry`**
사용자가 작성한 일기와 AI 분석 결과가 저장되는 핵심 테이블입니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INT | PK, AUTO_INCREMENT | 일기 고유 ID |
| `user_id` | INT | FK, NOT NULL | 작성자 ID |
| `date` | VARCHAR(50) | NOT NULL | 작성 날짜 (YYYY-MM-DD) |
| `diary` | TEXT | - | 일기 본문 내용 |
| `keywords` | TEXT | - | AI 추출 키워드 |
| `aiComment` | TEXT | - | AI의 피드백 코멘트 |
| `emotionScore` | FLOAT | - | 감정 분석 점수 |
| `photoUrls` | TEXT | - | 첨부된 이미지 경로들 |
| **Unique Key** | `unique_user_date` | (user_id, date) | 유저당 하루 한 개의 일
기 |
#### **`memo`**
특정 룸(Room) 기반의 타임라인 메모 데이터입니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | INT | FK, NOT NULL | 작성자 ID |
| `room_id` | INT | NOT NULL | 메모가 속한 방 번호 |
| `content` | TEXT | - | 메모 내용 |
| `memo_order` | INT | - | 노출 순서 정렬용 |
| **Unique Key** | `unique_user_room` | (user_id, room_id) | 유저/룸별 고유 식별
|
---
### AI 분석 및 통계 (AI & Statistics)
#### **`user_style`**
사용자별 커스텀 AI 문체(Style) 설정값입니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | INT | FK, NOT NULL | 사용자 ID |
| `styleId` | INT | NOT NULL | 스타일 고유 번호 |
| `styleName` | VARCHAR(255) | NOT NULL | 스타일 이름 |
| `styleVector` | JSON | - | AI 임베딩 벡터 데이터 |
| `stylePrompt` | JSON | - | AI 생성용 프롬프트 구성 요소 |
| **Unique Key** | `unique_user_style` | (user_id, styleId) | 유저당 스타일 중복
방지 |
#### **`week_summary`**
한 주간의 데이터를 집계한 AI 리포트입니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | INT | FK, NOT NULL | 사용자 ID |
| `startDate` | VARCHAR(50) | NOT NULL | 주의 시작 날짜 |
| `endDate` | VARCHAR(50) | - | 주의 종료 날짜 |
| `emotionAnalysis`| JSON | - | 주간 감정 변화 통계 데이터 |
| `insights` | JSON | - | AI가 분석한 한 주간의 통찰 |
| `summary` | JSON | - | 전체 요약 내용 |
| **Unique Key** | `unique_user_week` | (user_id, startDate) | 유저/주차별 고유
리포트 |
---
## 3. SQL 제약 사항 (Constraints)
* **CASCADE DELETE**: `users` 테이블의 레코드가 삭제될 경우, 연관된 모든 하위 데이터가 자
동 삭제됩니다.
* **JSON 데이터**: 복잡한 통계 및 벡터 데이터는 `JSON` 타입을 활용하여 구조적 유연성을 확보
했습니다.