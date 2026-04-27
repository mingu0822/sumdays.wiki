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
**Description:** 유저 계정 관리 및 프로필 관련 API 명세입니다. (항목을 클릭하면 상세 정보가 열립니다.)

---

## 🔓 [Group] 계정 생성 및 인증 (인증 불필요)

<details>
<summary><b>1. 회원가입 & 로그인 (Signup / Login)</b></summary>

### 🟢 회원가입 (POST `/signup`)
* **설명:** 신규 유저를 등록하고 `user_info` 테이블을 초기화합니다.
* **Body:**
    ```json
    { "email": "...", "password": "...", "nickname": "..." }
    ```
* **Success (201):** `{ "success": true, "message": "회원가입 성공!" }`

---

### 🔵 로그인 (POST `/login`)
* **설명:** 이메일/비밀번호 확인 후 JWT 토큰을 발급합니다.
* **Body:**
    ```json
    { "email": "...", "password": "..." }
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
</details>

---

## 🔒 [Group] 내 정보 관리 (인증 필요)
> **Header:** `Authorization: Bearer {JWT_TOKEN}`

<details>
<summary><b>1. 프로필 정보 조회 (Get Profile)</b></summary>

### 🟡 내 정보 조회 (GET `/me`)
* **설명:** 현재 유저의 프로필 정보를 조회합니다.
* **Query Params:**
    * `includeProfileImage` (boolean): `true`일 경우 사진을 Base64 문자열로 포함합니다.
* **Success (200):**
    ```json
    {
      "success": true,
      "user": {
        "id": 1,
        "email": "...",
        "nickname": "...",
        "createAt": "...",
        "profileImageBase64": "data:image/jpeg;base64,..."
      }
    }
    ```
</details>

<details>
<summary><b>2. 유저 정보 수정 (Update Info)</b></summary>

### 🟠 비밀번호 변경 (PUT `/password`)
* **설명:** 현재 비밀번호 확인 후 새 비밀번호로 업데이트합니다.
* **Body:** `{ "currentPassword": "...", "newPassword": "..." }`

### 🟠 닉네임 변경 (PUT `/nickname`)
* **설명:** 닉네임 중복 확인 후 유저 닉네임을 수정합니다.
* **Body:** `{ "newNickname": "..." }`
* **Success (200):** `{ "success": true, "newNickname": "..." }`
</details>

<details>
<summary><b>3. 프로필 사진 관리 (Image Management)</b></summary>

### 🔴 사진 업로드 (POST `/profile-image`)
* **설명:** 서버에 이미지 파일을 저장하고 경로를 업데이트합니다.
* **Request:** `Multipart/form-data`
    * `profileImage`: 이미지 파일 (File)
* **Success (200):** `{ "success": true, "profileImageUrl": "..." }`
</details>

---

## 📝 비고 (Notes)
- **효율성:** `profileImageBase64`는 데이터 용량이 크므로, 앱 내 로직에 따라 필요한 시점(첫 로그인 등)에만 `includeProfileImage=true`를 사용하세요.
- **확장 예정:** 계정 탈퇴(`withdraw`), 닉네임 중복 체크(`check-nickname`) 추가 예정.


# 🤝 Friend API

<details>

## 📩 1. 친구 요청 관리

<details>
<summary><b>1-1. 친구 요청 보내기 (POST `/api/friend/request`)</b></summary>

### 📥 Request

| Field | Type | Description |
|------|------|-------------|
| receiverEmail | string | 친구 요청 대상 이메일 |

---

### ✅ Success

| Status | Code | Message | Data |
|--------|------|--------|------|
| 201 | REQUEST_SENT | 친구 요청 완료 | null |
| 200 | AUTO_ACCEPTED | 상대방의 요청이 있어 즉시 친구가 되었습니다 | null |

---

### ❌ Error

| Status | Code | Message | Data |
|--------|------|--------|------|
| 404 | USER_NOT_FOUND | 존재하지 않는 사용자입니다 | null |
| 400 | SELF_REQUEST | 자기 자신에게 요청할 수 없습니다 | null |
| 409 | ALREADY_FRIEND | 이미 친구 상태입니다 | null |
| 409 | REQUEST_ALREADY_SENT | 상대방의 수락을 기다리는 중입니다 | null |
| 409 | ALREADY_REJECTED | 이미 거절된 요청입니다 | null |
</details>
---

<details>
<summary><b>1-2. 보낸 친구 요청 취소 (DELETE `/api/friend/request/cancel`)</b></summary>

### 📥 Request

| Field | Type | Description |
|------|------|-------------|
| receiverId | number | 요청 취소 대상 유저 ID |

---

### ✅ Success

| Status | Code | Message | Data |
|--------|------|--------|------|
| 200 | REQUEST_CANCELLED | 요청 취소 완료 | null |

---

### ❌ Error

| Status | Code | Message | Data |
|--------|------|--------|------|
| 404 | REQUEST_NOT_FOUND | 취소할 요청이 없습니다 | null |
| 500 | INTERNAL_SERVER_ERROR | Database delete failed | null |


</details>
---

## ⚖️ 2. 친구 요청 처리

<details>
<summary><b>2-1. 친구 요청 처리 (PATCH `/api/friend/requests`)</b></summary>

### 📥 Request

| Field | Type | Description |
|------|------|-------------|
| requesterId | number | 친구 요청을 보낸 유저 ID |
| action | string | `ACCEPT` 또는 `REJECT` |

---

### ✅ Success

| Status | Code | Message | Data |
|--------|------|--------|------|
| 200 | REQUEST_ACCEPTED | 친구 수락 완료 | friendInfo |
| 200 | REQUEST_REJECTED | 친구 요청 거절 완료 | null |

---

### ❌ Error

| Status | Code | Message | Data |
|--------|------|--------|------|
| 403 | INVALID_REQUEST | 유효하지 않은 요청입니다 | null |
| 409 | ALREADY_PROCESSED | 이미 처리된 요청입니다 | null |
| 400 | INVALID_ACTION | 올바르지 않은 요청 처리 방식입니다 | null |
| 500 | INTERNAL_SERVER_ERROR | Database update failed | null |

</details>
---

## 📋 3. 목록 조회

<details>
<summary><b>3-1. 친구 요청 목록 조회 (GET `/api/friend/requests`)</b></summary>

### 📥 Request

| Field | Type | Description |
|------|------|-------------|
| - | - | - |

---

### ✅ Success

| Status | Code | Message | Data |
|--------|------|--------|------|
| 200 | REQUEST_LIST_FETCHED | 요청 목록 조회 성공 | `{ received: [], sent: []}` |

📦 Data Structure

| Field | Type | Description |
|------|------|-------------|
| id | number | 유저 ID |
| nickname | string | 유저 닉네임 |
| profile_image_url | string \ null | 프로필 이미지 URL |

---

### ❌ Error

| Status | Code | Message | Data |
|--------|------|--------|------|
| 500 | INTERNAL_SERVER_ERROR | 대기 중인 요청 조회 실패 | null |


</details>

---

<details>
<summary><b>3-2. 친구 목록 조회 (GET `/api/friend/friends`)</b></summary>

### ✅ Success

| Status | Code | Message | Data |
|--------|------|--------|------|
| 200 | FRIEND_LIST_FETCHED | 친구 목록 조회 성공 | `FriendDetail[]` |

#### FriendDetail

| Field | Type | Description |
|------|------|-------------|
| id | number | 친구 유저 ID |
| nickname | string | 친구 닉네임 |
| profileImageUrl | string \| null | 프로필 이미지 URL |
| createdAt | string | 가입일, `YYYY-MM-DD` 형식 |
| countDiaries | number | 작성한 일기 수 |
| streak | number | 유효한 연속 작성일 수 |
| countWeeklySummaries | number | 생성된 주간 요약 수 |
| lastDiaryUpdateDate | string \| null | 마지막 일기 작성일 |
---

### ❌ Error

| Status | Code | Message | Data |
|--------|------|--------|------|
| 500 | INTERNAL_SERVER_ERROR | 친구 목록 조회 실패 | null |

---

</details>

---

<details>
<summary><b>4. 친구 삭제 (DELETE `/api/friend/friends/:friendId`)</b></summary>

### 📥 Request

| Field | Type | Description |
|------|------|-------------|
| friendId | number | 삭제할 친구 유저 ID (body x, param o) |

---

### ✅ Success

| Status | Code | Message | Data |
|--------|------|--------|------|
| 200 | FRIEND_DELETED | 친구 삭제 완료 | null |

---

### ❌ Error

| Status | Code | Message | Data |
|--------|------|--------|------|
| 404 | FRIEND_NOT_FOUND | 삭제할 친구 관계가 없습니다 | null |
| 500 | INTERNAL_SERVER_ERROR | Database delete failed | null |

</details>
</details>