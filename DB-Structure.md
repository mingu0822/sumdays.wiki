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
회원가입시 col 추가

#### **`friendship`**
사용자 간의 친구 관계 및 상태를 관리합니다.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INT | PK, AUTO_INCREMENT | 관계 고유 ID |
| `requester_id` | INT | FK, NOT NULL | 친구 요청을 보낸 유저 |
| `receiver_id` | INT | FK, NOT NULL | 친구 요청을 받은 유저 |
| `status` | ENUM | PENDING, ACCEPTED, BLOCKED | 관계 상태 (대기, 승인, 차단) |
| **Unique Key** | `unique_relationship` | (requester_id, receiver_id) | 중복 요청 방지 |
| **Index** | `idx_receiver_lookup` | (receiver_id, requester_id) | 친구창 조회 성능 최적화 |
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
| **Unique Key** | `unique_user_date` | (user_id, date) | 유저당 하루 한 개의 일기 |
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
| **Unique Key** | `unique_user_week` | (user_id, startDate) | 유저/주차별 고유 리포트 |
---
## 3. Endpoint 상세 정리

# 🔐 Sumdays API Wiki (Auth & Profile)

**Base URL:** `http://your-server-ip:3000/api/auth`  
**Description:** 유저 인증 및 프로필 관리를 위한 API 명세입니다. 모든 응답은 `success`와 `message`를 포함하는 JSON 형식입니다.

---

## 1. 🔓 Public Endpoints (인증 불필요)

### 🟢 회원가입 (POST `/signup`)
* **설명:** 신규 유저를 등록하고 `users`, `user_info` 테이블을 초기화합니다.
* **Body:**
    ```json
    {
      "email": "user@example.com",
      "password": "your_password",
      "nickname": "닉네임"
    }
    ```
* **Success (201):** `{ "success": true, "message": "회원가입 성공!" }`
* **Error (409):** `{ "success": false, "message": "이미 사용 중인 이메일입니다." }`

### 🔵 로그인 (POST `/login`)
* **설명:** 이메일/비밀번호 확인 후 JWT 토큰을 발급합니다.
* **Body:**
    ```json
    {
      "email": "user@example.com",
      "password": "your_password"
    }
    ```
* **Success (200):**
    ```json
    {
      "success": true,
      "token": "JWT_ACCESS_TOKEN",
      "userId": 1,
      "nickname": "민규"
    }
    ```

---

## 2. 🔒 Private Endpoints (Authorization Header 필수)
> **Header:** `Authorization: Bearer {JWT_TOKEN}`

### 🟡 내 정보 조회 (GET `/me`)
* **설명:** 현재 유저의 프로필 정보를 조회합니다.
* **Query Params:**
    * `includeProfileImage` (boolean): `true`일 경우 사진을 Base64 문자열로 응답에 포함합니다.
* **Success (200):**
    ```json
    {
      "success": true,
      "user": {
        "id": 1,
        "email": "user@example.com",
        "nickname": "민규",
        "createAt": "2026-04-18...",
        "profileImageBase64": "data:image/jpeg;base64,..."
      }
    }
    ```

### 🟠 비밀번호 변경 (PUT `/password`)
* **설명:** 현재 비밀번호 확인 후 새 비밀번호로 업데이트합니다.
* **Body:**
    ```json
    {
      "currentPassword": "old_password",
      "newPassword": "new_password"
    }
    ```

### 🟠 닉네임 변경 (PUT `/nickname`)
* **설명:** 중복 확인 후 유저 닉네임을 수정합니다.
* **Body:** `{ "newNickname": "새로운닉네임" }`
* **Success (200):** `{ "success": true, "newNickname": "새로운닉네임" }`

### 🔴 프로필 사진 업로드 (POST `/profile-image`)
* **설명:** 서버에 이미지 파일을 저장하고 경로를 업데이트합니다.
* **Request:** `Multipart/form-data`
    * `profileImage`: 이미지 파일 (File)
* **Success (200):** `{ "success": true, "profileImageUrl": "/profile/파일명.jpg" }`

---

## 📝 비고 (Notes)
- **에러 처리:** 모든 서버 에러는 `500` 상태코드와 함께 `{ "success": false, "message": "서버 내부 오류" }`를 반환합니다.
- **사진 데이터:** `profileImageBase64`는 안드로이드 로컬 저장을 위해 최초 1회 혹은 변경 시에만 `includeProfileImage=true` 옵션으로 호출하는 것을 권장합니다.