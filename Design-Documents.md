# Project: Sumdays
## Table of contents
# 1. Document Revision History
| version | date | message |
|---|---|---|
| 1.0 | 2025-10-04 | initial |
| 1.1 | 2025-10-07 | added backend/ai api |
| 1.2 | 2025-10-19 | added class diagram and frontend implementation details |
| 1.3 | 2025-10-19 | updated backend class diagram and api list |
| 1.4 | 2025-11-02 | updated testing plans and results |
| 1.5 | 2025-11-16 | updated class diagram and test results |
| 1.6 | 2025-11-30 | updated class diagram/test results/api, added Failure Report |
| 1.7 | 2025-12-07 | updated class diagram/test results/system architecture description/failure report(korean -> english) |

# 2. System Design
## 2.1 System Architecture
### 2.1.1 High-level Architecture

<img width="560" height="206" alt="Image" src="https://github.com/user-attachments/assets/2d58ee12-258d-417e-b575-e3e29ca72cb1" />

Our project consists of a frontend and a backend.
The frontend is an Android application developed in Kotlin. It uses the Retrofit library for all HTTP communication with the backend API server. This part of the application is responsible for the user interface and all user-facing logic.
The backend server is deployed on an AWS EC2 instance. It is built on Node.js using the Express framework. The server interacts with a MySQL database to store and manage project data.
For authentication, the backend uses bcrypt to securely hash and compare user passwords and generates JWTs (JSON Web Tokens) upon successful login.

The overall architecture follows a standard client-server model:

- Retrofit (Android) ↔ Express (Node.js): All user requests, such as logging in or creating a memo, are sent from the Android app to the Express server.

- Express (Node.js) ↔ MySQL: The Express server accesses the MySQL database to perform data operations, such as storing new memos or retrieving user information.

- Express (Node.js) ↔ Flask (Python): The Express server validates and forwards AI-related requests from the client to the Flask server, while the Flask server performs the actual AI processing—such as LLM calls, embeddings, and OCR—and returns the results back to Express.

- JWT: After a successful login, the Express server provides a JWT to the client, which is then used to authenticate subsequent API requests.

### 2.1.2 MVVM 

<img width="512" height="167" alt="image" src="https://github.com/user-attachments/assets/6544292c-67c2-4c95-b119-03ecad4109cd" />

Our project follows a hybrid architecture composed of MVVM on the Android client and a REST-based multi-tier backend.

- The **View layer** is the Android app, where users write diaries, create memos (text, voice), and request AI services such as merging, summarizing, and style extraction.
- The **ViewModel layer** manages UI state and business logic for each screen using LiveData and Kotlin Coroutines, ensuring lifecycle-aware data handling and a clean separation from the View.
- The **Model layer** includes both local data (e.g. Room database, UserStyle entities, memo/diary structures) and remote data sources accessed through Retrofit.

On the server side, the Express (Node.js) server acts as the Controller, exposing RESTful endpoints like /api/daily, /api/db, and /api/ai/merge. It handles validation, authentication, and communication between the Android client and the AI service.
The Flask AI Server functions as part of the Model layer, executing all AI-related logic—LLM calls, embeddings, OCR, and memo-to-diary processing—before returning results to the Express server.

All communication between components uses JSON over HTTPS, ensuring secure, modular, and scalable interaction across the entire system.

## 2.2. Class Diagrams and Data Models

### 2.2.1 Android Class Diagram
Our Android architecture is structured according to the MVVM pattern, separating UI rendering, UI logic, and data handling into independent components.

---

**1. View–ViewModel Separation**

The View is composed of XML layout files and Activities/Fragments
(e.g., ActivitySettingsDiaryStyleBinding, DailyWriteActivity, SettingsActivity).
These Views only render UI elements and forward user interactions to the ViewModel.

The ViewModels (e.g., UserStyleViewModel, CalendarViewModel, MemoViewModel) manage all UI-related business logic, data transformations, and asynchronous processing using Coroutines.
They expose observable LiveData/StateFlow values that the UI listens to, keeping the View layer passive and declarative.

---

**2. Independent Data and Business Logic**

Data and business logic are kept completely independent from UI components.

- Models / Entities such as UserStyle, Memo, Diary(Daily) define the core data structures.
- Room + DAO provide local persistence for user styles, diary drafts, settings and so on.
- Repositories (e.g., MemoRepository, AnalysisRepository) coordinate data access between the local DB and remote API.
- Utility modules (e.g., MemoMergeUtils, FileUtil) handle domain-specific logic independently of UI code.

This design allows each layer to be isolated, maintainable, and easily testable.

---

**3. The Role of Adapters**

Adapters such as StyleCardAdapter, MemoAdapter, and MemoMergeAdapter serve as an essential bridge between data models and UI components like RecyclerView.
They efficiently bind lists of UserStyle, diary entries, or memos to visual card-style components with animations, selection state, and gesture interactions.

This ensures the View layer remains declarative and free from data manipulation logic, further reinforcing MVVM principles.

---

#### login_registerationActivity

![frontend class diagram-login_registerationActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-login_registerationActivity.png)

#### calendarActivity

![frontend class diagram-calendarActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-calendarActivity.png)

#### DailyReadActivity

![frontend class diagram-DailyReadActivity](https://github.com/user-attachments/assets/6da73d39-d419-4fec-b310-2f8e8404f2cc)

#### DailySumActivity

![frontend class diagram-DailySumActivity](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/frontend_diagram-DailySumActivity.png)

#### DailyWriteActivity

![frontend class diagram-DailyWriteActivity](https://github.com/user-attachments/assets/241ed407-62cd-473e-8e5b-abb49396103a)

#### StatisticsActivity

<img width="550" height="450" alt="image" src="https://github.com/user-attachments/assets/602038c2-cbf1-49da-be77-7302e4d3c870" />

#### SettingsActivity

<img width="666" height="989" alt="Blank diagram (3)" src="https://github.com/user-attachments/assets/c237bb20-3ac7-457f-bfc5-bccfa9b3d9c0" />

### 2.2.2 Backend Class Diagram
![backend class diagram](https://raw.githubusercontent.com/snuhcs-course/swpp-2025-project-team-15/main/docs/images/backend_diagram.png)

### 2.2.3 DB Model
<img width="826" height="617" alt="Image" src="https://github.com/user-attachments/assets/6be6e5ce-194d-4699-95c7-b5aa7eae0329" />

## 2.3. Implementation Details

### 2.3.1 Backend
# 🧩 Implementation Details — Backend (Node.js + Express)

## **1. AuthController**
> Handles user authentication (login & signup).

- **`login(req, res)`**  
  Validates email and password, queries the `users` table, compares hashed password using **bcrypt**, and returns a **JWT** token with user info.  

- **`signup(req, res)`**  
  Checks for duplicate email, hashes the password, inserts a new user into the `users` table, and returns a success response.

- **`changePassword(req, res)`**  
  Changes the user's password. Validates the current password, hashes the new password, and updates the user record in the database. 

- **`changeNickname(req, res)`**  
  Updates the user's nickname.
Ensures nickname uniqueness and applies the update for the authenticated user.  

---

## **2. DailyController**
> Manages CRUD operations for daily diary entries.

- **`getDailyEntry(req, res)`**  
  Retrieves diary data, memos, photos, and AI comments for a given date.  
  Supports `include` and `exclude` filters for selective fields.  

- **`createDailyEntry(req, res)`**  
  Inserts a new record into the `daily_entries` table if it doesn’t already exist for the date.  

- **`updateDailyEntry(req, res)`**  
  Updates fields (`icon_name`, `diary`, `ai_comment`) for an existing diary entry.  

- **`deleteDailyEntry(req, res)`**  
  Deletes a diary entry and its linked memos and photos from all tables.  

---

## **3. MemosController**
> Handles memo creation, editing, deletion, and reordering.

- **`createMemo(req, res)`**  
  Inserts a new memo linked to a `daily_entry` via foreign key.  

- **`updateMemo(req, res)`**  
  Updates memo fields such as content, time, or order.  

- **`deleteMemo(req, res)`**  
  Deletes a memo from the `memos` table by `inner_id`.  

- **`reorderMemos(req, res)`**  
  Reorders memos by updating the `order` field based on the client’s order map.  

---

## **4. PhotosController**
> Manages photo creation, deletion, and reordering for diary entries.

- **`createPhoto(req, res)`**  
  Inserts a base64-encoded photo into the `photos` table linked to a diary entry.  

- **`deletePhoto(req, res)`**  
  Deletes a photo record from the `photos` table using `inner_id`.  

- **`reorderPhotos(req, res)`**  
  Updates photo order numbers for consistent display.  

---

## **5. SyncController**
> Handles two-way synchronization between the mobile client and server, including upserting edited data, deleting removed items, and sending server-side records back to the client.

- **`syncData(req, res)`**  
  Receives locally edited and deleted data from the client and synchronizes it to t he server.
Includes an upsert mechanism for memo, daily_entry, week_summary, and user_style tables, as well as deletion handling.
Automatically creates a user record if the userId does not exisT.  

- **`fetchServerData(req, res)`**  
  Fetches all server-side data related to the authenticated user, including memo, daily_entry, week_summary, and user_style, and returns them to the client.


---

## **6. DB Connection (db/db.js)**
> Handles MySQL connection pooling and query execution.

- **`mysql.createPool()`**  
  Creates a shared connection pool for efficient DB access.  

- **`pool.query(sql, params)`**  
  Executes parameterized queries to prevent SQL injection.  

- **`connection.release()`**  
  Ensures DB connections are properly returned to the pool after each query.  

---

## **🧠 Notes**
- Each controller is mapped to routes via the main router (e.g., `/api/auth`, `/api/db/daily`, `/api/db/memos`, `/api/db/photos`).  
- All responses follow **JSON** format for consistent client communication.  
- Environment variables (`.env`) store sensitive data such as DB credentials and JWT secrets.  
- This structure ensures modular, maintainable, and scalable backend design.  


### 2.3.2 API Endpoints — DB & AI Service
## 💾 DB: Daily Entry

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Get a Daily Entry | Retrieve all entry data (diary, memos, photos, ai_comment, icon_name, etc.) for a specific date | `/api/daily/{date}` | GET |
| Get Specific Fields | Retrieve only selected fields (e.g., diary, memos, photos) | `/api/daily/{date}?include=f1,f2` | GET |
| Get Excluding Fields | Retrieve entry data excluding specific fields | `/api/daily/{date}?exclude=f1,f2` | GET |
| Create a Daily Entry | Create a new daily entry (initialize basic structure) | `/api/daily` | POST |
| Update a Daily Entry | Update fields of an entry (icon_name, diary, ai_comment, etc.) | `/api/daily/{date}` | PATCH |
| Delete a Daily Entry | Delete an entry and all related data for a specific date | `/api/daily/{date}` | DELETE |

<details>
<summary>📄 GET /api/daily/{date}</summary>

```json
{
  "date": "2025-10-14",
  "icon_name": "happy",
  "diary": "It was a peaceful day.",
  "ai_comment": "You did great today!",
  "memos": [
    { "inner_id": 1, "order": 2, "content": "Morning walk", "memo_time": "08:30" },
    { "inner_id": 2, "order": 1, "content": "Had coffee", "memo_time": "10:00" }
  ],
  "photos": [
    { "inner_id": 1, "order": 1, "base64Image": "data:image..." },
    { "inner_id": 2, "order": 2, "base64Image": "data:image..." }
  ]
}
```
- Returns all fields (icon_name, diary, ai_comment, memos, photos)  
- If a field is empty:  
  - 1:1 fields (`icon_name`, `diary`, `ai_comment`) → `""`  
  - 1:N fields (`photos`, `memos`) → `[]`
</details>


<details>
<summary>📄 PATCH /api/daily/{date}</summary>

```json
{
  "icon_name": "happy",
  "diary": null,
  "ai_comment": ""
}
```
- 모든 필드는 optional  
- 삭제하고 싶은 필드는 `""` 로 전달  
- 기존 데이터 유지하려면 필드 생략  
</details>

<details>
<summary>📄 POST /api/daily</summary>

```json
{
  "date": "2023-10-20"
}
```
</details>

---

## 📝 DB: Memo (Nested under Daily Entry)

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Add Memo | Add a memo and register it in the DB | `/api/daily/{date}/memos` | POST |
| Modify Memo | Update an existing memo | `/api/daily/{date}/memos/{inner_id}` | PATCH |
| Delete Memo | Delete an existing memo | `/api/daily/{date}/memos/{inner_id}` | DELETE |
| Change Memo Order | Change the display order of memos | `/api/daily/{date}/memos/order` | PATCH |

<details>
<summary>📄 POST /api/daily/{date}/memos</summary>

```json
{
  "content": "Had dinner",
  "time": "23:11",
  "inner_id": 3,
  "order": 3
}
```
</details>

<details>
<summary>📄 PATCH /api/daily/{date}/memos/{inner_id}</summary>

```json
{
  "content": "Skipped dinner",
  "time": "23:10",
  "order": 3
}
```
- `inner_id`: immutable  
- `order`: must be consecutive starting from 1, no duplicates  
- All parameters optional  
</details>

<details>
<summary>📄 PATCH /api/daily/{date}/memos/order</summary>

```json
{
  "1": 2,
  "2": 1,
  "3": 3
}
```
- Key: `inner_id` (string)  
- Value: new `order` value  
</details>

---

## 📸 DB: Photo (Nested under Daily Entry)

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Upload Photo | Upload a user photo and register it in the DB | `/api/daily/{date}/photos` | POST |
| Delete Photo | Delete a registered photo | `/api/daily/{date}/photos/{inner_id}` | DELETE |
| Change Photo Order | Change the display order of photos | `/api/daily/{date}/photos/order` | PATCH |

<details>
<summary>📄 POST /api/daily/{date}/photos</summary>

```json
{
  "base64Image": "data:image...",
  "inner_id": 3,
  "order": 3
}
```
</details>

<details>
<summary>📄 PATCH /api/daily/{date}/photos/order</summary>

```json
{
  "1": 2,
  "2": 1,
  "3": 3
}
```
- Key: `inner_id` (string)  
- Value: updated `order` value  
</details>

---


## 📝 DB: Sync

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Push Local Changes → Server | Sends deleted & edited items from the client to the server | `/api/daily/{date}/memos` | POST |
| Fetch Server Data → Local | Retrieves server-side data for full local reconstruction | `/api/daily/{date}/memos/{inner_id}` | GET |

<details>
<summary>📄 POST /api/db/Sync</summary>

```json
{
  "deleted": {
    "memo": [1, 5, 8],
    "dailyEntry": ["2025-01-03"],
    "userStyle": ["modern"],
    "weekSummary": ["2025-01-01"]
  },
  "edited": {
    "memo": [
      {
        "room_id": "2025-01-05",
        "content": "New memo",
        "timestamp": "14:22",
        "date": "2025-01-05",
        "memo_order": 2,
        "type": "text"
      }
    ],
    "dailyEntry": [
      {
        "date": "2025-01-05",
        "diary": "Great day!",
        "keywords": ["happy", "progress"],
        "aiComment": "Nice job!",
        "emotionScore": 0.82,
        "emotionIcon": "😊",
        "themeIcon": "sun",
        "photoUrls": ["photo1.png", "photo2.png"]
      }
    ],
    "weekSummary": [
      {
        "startDate": "2025-01-01",
        "endDate": "2025-01-07",
        "diaryCount": 5,
        "emotionAnalysis": {},
        "highlights": [],
        "insights": {},
        "summary": {}
      }
    ],
    "userStyle": [
      {
        "styleId": "minimal",
        "styleName": "Minimalist",
        "styleVector": [0.1, 0.9],
        "styleExamples": [],
        "stylePrompt": {},
        "sampleDiary": "Calm and empty."
      }
    ]
  }
}
```
</details>

<details>

<summary>📄 GET /api/db/Sync</summary>

```json
{
  "memo": [
    {
      "id": 32,
      "user_id": 1,
      "room_id": "2025-01-05",
      "content": "New memo",
      "timestamp": "14:22",
      "date": "2022025-01-05",
      "memo_order": 2,
      "type": "text"
    }
  ],
  "dailyEntry": [
    {
      "id": 11,
      "user_id": 1,
      "date": "2025-01-05",
      "diary": "Great day!",
      "keywords": "[\"happy\", \"progress\"]",
      "aiComment": "Nice job!",
      "emotionScore": 0.82,
      "emotionIcon": "😊",
      "themeIcon": "sun",
      "photoUrls": "[\"photo1.png\", \"photo2.png\"]"
    }
  ],
  "weekSummary": [
    {
      "startDate": "2025-01-01",
      "endDate": "2025-01-07",
      "emotionAnalysis": "{}",
      "highlights": "[]",
      "insights": "{}",
      "summary": "{}"
    }
  ],
  "userStyle": [
    {
      "styleId": "minimal",
      "styleName": "Minimalist",
      "styleVector": "[0.1, 0.9]",
      "styleExamples": "[]",
      "stylePrompt": "{}",
      "sampleDiary": "Calm and empty."
    }
  ]
}

```
</details>

---

## 🤖 AI Features

| Function | Description | Endpoint | Method |
|-----------|-------------|-----------|---------|
| Merge two memos | - | `/api/ai/merge` | POST |
| Summarize a single diary | Analyze a diary: summary, emotion score, emoji, feedback | `/api/ai/analyze` | POST |
| Summarize week | - | `/api/ai/summarize-week` | POST |
| Summarize month | - | `/api/ai/summarize-month` | POST |
| image->text; diary | Convert diary image to text (must extract date) | `/api/ai/ocr/diary` | POST |
| image->text; memo | Convert memo image to text | `/api/ai/ocr/memo` | POST |
| speech->text | Convert voice memo to text | `/api/ai/stt/memo` | POST |
| extract style | Extract diary writing style from image/DB diaries | `/api/ai/extract-style` | POST |

<details>
<summary>📄 POST /api/ai/merge</summary>

- Request
1. merge to memo

```json
{
    "memos": [
        {"id": 1, "content": "아침으로 빵을 먹었다.", "order": 1},
        {"id": 3, "content": "저녁을 가족과 먹었다.", "order": 2},
        {"id": 2, "content": "점심은 친구와 맛있게 먹었다.", "order": 3}
    ],
    "end_flag": false,
    "advanced_flag": false,
    "temperature": 0.3,
    "style_examples": [
        "배가 푹신해서 밟아주는 거다냥",
        "질척거리지 말고 저리 가서 돈이나 벌어와라냥",
        "밥그릇 꼴이 이게 뭐냥? 집사는 눈치가 없는 거냥, 배가 안 고픈 거냥?",
        "딱히 널 기다린 건 아니다냥"
    ],
    "style_prompt": {
        "character_concept": "도도하고 새침한 고양이 캐릭터로, 귀여움과 하대의 경계를 넘나드는 개성 있는 말투를 가진 존재.",
        "emotional_tone": "유머러스하면서도 약간의 경계심을 드러내는, 귀여운 동시에 도도한 느낌.",
        "formality": "비격식적이고 친근한 표현을 사용하며, 구어체가 주를 이룸.",
        "lexical_choice": "일상적인 언어를 사용하나, 고양이와 관련된 단어들이 빈번하게 등장함.",
        "pacing": "빠르게 진행되며, 마치 대화하듯이 리드미컬하게 이어짐.",
        "punctuation_style": "간결하고 명확하며, 느낌표와 물음표를 적절히 사용하여 감정을 표현함.",
        "sentence_endings": [
            "냥",
            "거냥",
            "다냥"
        ],
        "sentence_length": "짧고 간결한 문장으로, 감정을 직접적으로 전달함.",
        "sentence_structure": "주어-서술어 형태가 기본이며, 질문형 문장이 자주 사용됨.",
        "special_syntax": "특별한 문법 구조는 없으나, 고양이의 감정을 드러내기 위해 의성어를 자주 사용함.",
        "speech_quirks": "'냥'이라는 의성어를 반복적으로 사용하여 고양이의 특성을 강조함.",
        "tone": "유머러스하고 경쾌하며, 약간의 조롱 섞인 어투."
    },
    "style_vector": 길이 768의 float list
}
```
2. merge to diary

```json
{
    "memos": [
        {"id": 1, "content": "아침으로 빵을 먹었다.", "order": 1},
        {"id": 3, "content": "저녁을 가족과 먹었다.", "order": 2},
        {"id": 2, "content": "점심은 친구와 맛있게 먹었다.", "order": 3}
    ],
    "end_flag": true,
    "advanced_flag": false,
    "temperature": 0.3,
    "style_examples": [
        "배가 푹신해서 밟아주는 거다냥",
        "질척거리지 말고 저리 가서 돈이나 벌어와라냥",
        "밥그릇 꼴이 이게 뭐냥? 집사는 눈치가 없는 거냥, 배가 안 고픈 거냥?",
        "딱히 널 기다린 건 아니다냥"
    ],
    "style_prompt": {
        "character_concept": "도도하고 새침한 고양이 캐릭터로, 귀여움과 하대의 경계를 넘나드는 개성 있는 말투를 가진 존재.",
        "emotional_tone": "유머러스하면서도 약간의 경계심을 드러내는, 귀여운 동시에 도도한 느낌.",
        "formality": "비격식적이고 친근한 표현을 사용하며, 구어체가 주를 이룸.",
        "lexical_choice": "일상적인 언어를 사용하나, 고양이와 관련된 단어들이 빈번하게 등장함.",
        "pacing": "빠르게 진행되며, 마치 대화하듯이 리드미컬하게 이어짐.",
        "punctuation_style": "간결하고 명확하며, 느낌표와 물음표를 적절히 사용하여 감정을 표현함.",
        "sentence_endings": [
            "냥",
            "거냥",
            "다냥"
        ],
        "sentence_length": "짧고 간결한 문장으로, 감정을 직접적으로 전달함.",
        "sentence_structure": "주어-서술어 형태가 기본이며, 질문형 문장이 자주 사용됨.",
        "special_syntax": "특별한 문법 구조는 없으나, 고양이의 감정을 드러내기 위해 의성어를 자주 사용함.",
        "speech_quirks": "'냥'이라는 의성어를 반복적으로 사용하여 고양이의 특성을 강조함.",
        "tone": "유머러스하고 경쾌하며, 약간의 조롱 섞인 어투."
    },
    "style_vector": 길이 768의 float list
}

3. advanced_flag는 더 강력한 스타일 적용에 사용됨.

```

- Response
1. merge to memo

```stream response
아침에 빵 먹었지롱~ 가볍게 시작하는게 제일인 것 같아! 저녁은 가족이랑 같이  먹었는데, 별거 없었어. 그저 평범한 하루였지. 점심은 친구랑 맛있게 먹었어! 웃 음 도 터지고, 그런 소소한 순간들이 더 좋아진다니까. 오늘은 특별히 별다른 일  없었지만, 그냥 조용히 흘러가는 하루가 나쁘지 않아! 아, 근데 왜 이렇게 시간이 빨리 가는지 모르겠어. 자고 싶어!!
```

2. merge to diary

```json
{
    "success": true,
    "result": {
        "ai_comment": "일상의 소소한 행복을 느끼며 가족과 친구와의 시간을 즐겼다.",
        "analysis": {
            "emotion_score": 0.6,
            "keywords": [
                "아침 빵",
                "가족과 저녁",
                "친구와 점심",
                "일상 기록"
            ]
        },
        "diary": "오늘의 하루를 기록한다. 아침으로 빵을 먹었다. 저녁은 가족과 함께 보냈다. 점심은 친구와 맛있게 먹었다.",
        "entry_date": null,
        "icon": "📖",
        "user_id": null
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/analyze</summary>

- Request  

```json
{
    "diary":"오늘은 산책하면서 생각이 많았던 하루였다."
}
```

- Responce  

```json
{
    "success": true,
    "result": {
        "ai_comment": "산책 속에서 생각이 많았지만 차분한 자아성찰로 마무리된 하루였습니다.",
        "analysis": {
            "emotion_score": 0,
            "keywords": [
                "산책",
                "생각",
                "사유",
                "자아성찰"
            ]
        },
        "diary": "오늘은 산책하면서 생각이 많았던 하루였다.",
        "entry_date": null,
        "icon": "🤔",
        "user_id": null
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/summarize-week</summary>

- Request  

```json
{
    "diaries": [
        {
        "date": "2025-10-13",
        "diary": "오늘부터 본격적으로 시험 공부를 시작했다. 오랜만에 책을 오래 보니 집중이 잘 안 된다. 그래도 계획표를 세워두니 마음이 조금 안정됐다.",
        "emoji": "📚",
        "emotion_score": 0.2
        },
        {
        "date": "2025-10-14",
        "diary": "도서관에서 하루 종일 공부했다. 커피를 두 잔이나 마셨지만 졸음을 참기 힘들었다. 그래도 목표했던 양을 끝내서 뿌듯했다.",
        "emoji": "☕",
        "emotion_score": 0.5
        },
        {
        "date": "2025-10-15",
        "diary": "어제 외운 내용이 기억이 잘 나지 않아 속상했다. 나만 뒤처지는 것 같아 불안했다. 그래도 포기하지 않고 조금씩 다시 정리했다.",
        "emoji": "😣",
        "emotion_score": -0.4
        },
        {
        "date": "2025-10-16",
        "diary": "스터디 친구들과 문제를 풀었다. 서로 모르는 부분을 설명해주며 공부하니 재미있었다. 덕분에 자신감이 조금 생겼다.",
        "emoji": "🧠",
        "emotion_score": 0.6
        },
        {
        "date": "2025-10-17",
        "diary": "오늘은 집중이 잘 안 돼서 괜히 SNS만 봤다. 하루가 헛되게 지나간 것 같아 자책했다. 내일부터는 정말 정신 차려야겠다.",
        "emoji": "😔",
        "emotion_score": -0.5
        },
        {
        "date": "2025-10-18",
        "diary": "시험이 코앞이라 긴장감이 높아졌다. 그래도 지금까지 공부한 걸 복습하면서 조금 안심이 됐다. 친구들과 응원 메시지를 주고받았다.",
        "emoji": "✏️",
        "emotion_score": 0.3
        },
        {
        "date": "2025-10-19",
        "diary": "오늘은 드디어 시험이 끝났다! 손에 쥔 펜이 가볍게 느껴졌다. 결과는 모르지만 최선을 다했으니 만족스럽다. 시험이 끝난 해방감이 너무 좋다.",
        "emoji": "🎉",
        "emotion_score": 0.9
        }
    ]
}
```

- Responce  

```json
{
    "success": true,
    "result": {
        "emotion_analysis": {
            "distribution": {
                "positive": 4,
                "neutral": 1,
                "negative": 2
            },
            "dominant_emoji": "🎉",
            "emotion_score": 0.23,
            "trend": "decreasing"
        },
        "highlights": [
            {
                "date": "2025-10-19",
                "summary": "시험이 끝나고 성취감과 해방감을 맛보며 자신감을 느꼈다."
            },
            {
                "date": "2025-10-16",
                "summary": "스터디 친구들과의 협력으로 자신감이 높아지고 즐거운 학습 경험을 했다."
            },
            {
                "date": "2025-10-14",
                "summary": "목표를 완수하여 성취감이 있었으며, 하루 종일 공부를 몰입했다."
            }
        ],
        "insights": {
            "advice": "앞으로는 감정을 인정하고 관리하는 것이 중요하며, 작은 성공들도 자신감으로 연결시켜보세요.",
            "emotion_cycle":"초기 긴장  포기하는 순간  해방감과 성취감으로 전환"
        },
        "summary": {
            "emerging_topics": [
                "공부",
                "긴장",
                "자책",
                "성취감",
                "친구"
            ],
            "overview": "이번 주는 시험 준비 동안의 긴장과 집중, 때로는 좌절과 자책이 교차하며 감정의 기복이 컸습니다. 그러나 마지막 날 시험이 끝나면서 큰 해방감과 성취감을 경험했고, 자신감도 조금 회복되었습니다.",
            "title": "시험 준비와 해방감의 일주일"
        }
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/summarize-month</summary>

- Request  

```json
{
    "user_id": 1234,
    "period": {
        "range_type": "month",
        "start_date": "2025-10-01",
        "end_date": "2025-10-31"
        }
}
```

- Responce  

```
{
    "success": true,
    "result": {
        "insights": {
            "advice": "지금의 어려움이 성장의 밑거름임을 기억하며, 작은 성취를 고무 삼아 지속적으로 자신을 격려하세요. 균형 잡힌 생활이 감정을 안정시키는 핵심임을 명심하고, 미래에 대한 희망을 갖고 앞으로 나아가세요.",
            "emotion_cycle":"불안과 혼란 \n회복과 안정 \n자신감과 성취 \n성숙과 평화 \n희망과 미래를 향한 다짐"
        },
        "summary": {
            "dominant_emoji": "🌟",
            "emerging_topics": [
                "불안",
                "회복",
                "성취감",
                "균형",
                "자기성장"
            ],
            "emotion_score": 0,
            "emotion_statistics": {
                "positive": 0,
                "neutral": 0,
                "negative": 0
            },
            "overview": "월초에는 불안과 혼란으로 시작했으나, 점차 루틴을 통해 안정감을 찾으며 자신감을 회복하는 모습이 흔적입니다. 중간의 성취와 안정적인 리듬이 더해져, 마지막에는 희망적이고 긍정적인 마무리로 마무리되었습니다. 전체적으로 감정은 시작의 어려움을 딛고 성장과 평온으로 향하는 흐름을 보여줍니다.",
            "title": "10월의 성장과 회복"
        },
        "weeks": [
            {
                "average_emotion": -0.5,
                "dominant_emoji": "😔",
                "keywords": [
                    "스트레스",
                    "혼란",
                    "불안",
                    "피로",
                    "실수"
                ],
                "overview": "새로운 프로젝트와 일정이 겹치며 정신없는 한 주였다. 실수도 많았고 자신감이 떨어졌다. 해야 할 일은 많은데 집중이 되지 않아 스스로를 자책했다.",
                "title": "불안한 시작, 혼란스러운 마음",
                "week_range": "2025-10-01~2025-10-07"
            },
            {
                "average_emotion": 0.1,
                "dominant_emoji": "🙂",
                "keywords": [
                    "루틴",
                    "회복",
                    "균형",
                    "대화",
                    "휴식"
                ],
                "overview": "하루하루 계획을 세우고 루틴을 만들며 조금씩 안정감을 되찾았다. 동료와의 대화 속에서 위로를 받았고, 짧은 산책이나 음악 감상이 도움이 되었다.",
                "title": "균형을 찾아가는 시도",
                "week_range": "2025-10-08~2025-10-14"
            },
            {
                "average_emotion": 0.6,
                "dominant_emoji": "😄",
                "keywords": [
                    "성취감",
                    "자신감",
                    "성장",
                    "격려",
                    "진전"
                ],
                "overview": "프로젝트의 중간 발표를 성공적으로 마치며 자신감을 얻었다. 주변의 격려 덕분에 성취감이 커졌다. 남은 과제들에 대한 의욕이 생겼다.",
                "title": "자신감을 되찾다",
                "week_range": "2025-10-15~2025-10-21"
            },
            {
                "average_emotion": 0.4,
                "dominant_emoji": "😊",
                "keywords": [
                    "안정",
                    "여유",
                    "균형",
                    "성숙",
                    "마음의 평화"
                ],
                "overview": "일과 휴식의 균형이 잘 잡히면서 감정이 안정되었다. 스스로의 한계를 인정하고, 완벽하지 않아도 괜찮다는 생각을 하게 되었다. 마음의 여유가 생겼다.",
                "title": "안정된 리듬 속의 성숙",
                "week_range": "2025-10-22~2025-10-28"
            },
            {
                "average_emotion": 0.8,
                "dominant_emoji": "🌟",
                "keywords": [
                    "다짐",
                    "희망",
                    "자기성장",
                    "긍정",
                    "미래"
                ],
                "overview": "한 달을 돌아보며 많이 성장했음을 느꼈다. 여전히 부족한 점은 있지만, 스스로를 믿고 나아가기로 다짐했다. 조용하지만 긍정적인 마무리였다.",
                "title": "새로운 다짐, 다음을 향해",
                "week_range": "2025-10-29~2025-10-31"
            }
        ]
    }
}
```

</details>

<details>
<summary>📄 POST /api/ai/ocr/diary</summary>

- Request

```json
multipart/form-data
    - image: multiple files
```

- Response

```json
{
    "success": true,
    "result": [
        {
            "date": "XXXX-06-00",
            "refined_text": "오늘은 일기 쓸게 아무리 생각해도 없다. 여러 가지 사건도 있었지만 쓸 게 없었다. 일기를 오랫동안 안 써서 엄마에게 맹매를 맞았다. 눈물도 나오고 콧물도 나왔다. 일기는 세상에 왜 있을까? 일기가 없으면 안 될까? 일기를 꼭 써야 되나??"
        },
        {
            "date": "XXXX-10-17",
            "refined_text": "G하현 일기\nMON, 10:\n점심을 먹으러 나갔다가 벚나무 길을 걸었다. 까맣게 익어떨어진 버찌가 지나가는 사람들의 발밑에서 톡 터져 바닥을 물들이고 있었다. 초등학교 시절, 가족들과 함께 가까운 산을 오르던 일요일 아침이 떠올랐다. 일요일에 꼭 봐야 하는 텔레비전 프로그램을 포기하고 산에 따라갔던 이유는 올라가는 길에 하나씩 따먹던 버찌와 정상의 절에서 파는 단팥 수수부꾸미였다. 오가와 친가 모두 서울이라서 명절에 조차 시골에 갈 일이 없었던 나에게 나무 열매를 따먹는 일은 엄청나게 재미있고 신기한 놀이였다. 동그란 버찌를 발견하면 일단 입에 넣고 보던 그때와 다르게 이제는 손바닥 위에 올려놓고 그 까만 열매를 가만히 바라만 본다. 매연 가득한 차도의 공기를 떠올리며, 정말 먹어도 되는 걸까 의심하며. 그래도 여전히 나는 벚꽃보다 버찌가 반갑다. 바라보기만 해도 혀끝이 달다."
        },
        {
            "date": "XXXX-XX-XX",
            "refined_text": "나 너를 사랑하는지. 나는 모른다\n단 한 번 너의 얼굴 보기만 해도\n단 한번 너의 눈을 보기만 해도\n마음의 괴로움 모두 사라지니\n어떻게 이런 일이 내게 일어났는지는\n하느님만 아시리!\n나 너를 사랑하는지, 나는 모른다"
        }
    ]
}
```

</details>

<details>
<summary>📄 POST /api/ai/ocr/memo</summary>

- Request

```json
multipart/form-data
    - image: file
    - type: extract | describe
```

- Response

```json
{
    "success": true,
    "type": "describe",
    "result": "The image features a cheerful animated character with short brown hair, wearing a red shirt with a blue number \"1\" on it and black shorts. The character is holding a butterfly net and is posed as if ready to catch something, with a playful expression on their face."
}
```

</details>

<details>
<summary>📄 POST /api/ai/stt/memo</summary>

- Request

```
{
    "content_type": "multipart/form-data",
    "form_fields": {
      "audio": {
        "type": "file",
        "format": ".wav",
        "required": true,
        "description": "Audio file containing user's voice memo."
      }
    }
  }
```

- Response

```json
{
    "success": true,
    "transcribed_text": "테스트 음성입니다."
}
```


</details>

<details>
<summary>📄 POST /api/ai/extract-style</summary>

- Request

```
Content-Type: multipart/form-data

diaries(text): ["일기텍스트1", "일기텍스트2", "일기텍스트3"]
images(file): (업로드한 일기 사진 여러 개)
```

- Response

1. 합쳐서 5개 이상이라면 

```json
{
    "success": true,
    "style_vector": [길이 768의 float list],
    "style_examples": [
        "일어나서 물을 한 잔 마셨다",
        "조용히 하루가 지나갔다",
        "일기를 쓰고 자야겠다고 생각했다",
        "창문을 여니 바깥 공기가 들어왔다"
    ],
    "style_prompt": {
        "character_concept": "일상적인 삶을 살아가는 평범한 사람. 감정의 기복이 적고, 단순하고 소소한 일상에서 만족을 찾는 성격.",
        "emotional_tone": "감정의 기복이 적고, 담담하고 소소한 일상에 대한 묘사가 주를 이루며, 약간의 우울함이 느껴짐.",
        "formality": "비격식적인 대화체.",
        "lexical_choice": "일상적인 단어 사용, 전문 용어는 등장하지 않음.",
        "pacing": "느긋하고 여유로운 흐름.",
        "punctuation_style": "기본적인 문장 부호 사용, 과도한 구두점이나 특수기호는 없음.",
        "sentence_endings": [
            "~다",
            "~었다",
            "~겠다"
        ],
        "sentence_length": "짧고 간결한 문장으로 구성되어 있음.",
        "sentence_structure": "주어-서술어 구조가 주를 이루며, 간결한 서술이 많음.",
        "special_syntax": "특별한 문법적 특성은 없음.",
        "speech_quirks": "특별한 말투의 버릇은 없으나, 일상적인 표현이 자주 사용됨.",
        "tone": "담담하고 중립적인 어조."
    }
}
```

2. 5개 미만이라면

```json
{
    "success": false,
    "error": "Request failed with status code 400"
}
```

</details>

---

## ⚙️ Common Rules

| Rule | Description |
|------|--------------|
| Empty field handling | 1:1 → `""`, 1:N → `[]` |
| Delete request (PATCH) | Use `""` to delete a field |
| Order update | JSON keys must be strings (`"1"`, `"2"`, etc.) |
| `inner_id` | Unique and immutable |
| All fields optional | PATCH supports partial updates |

### 2.3.3 Frontend
# 🧩 Implementation Details — Frontend (Kotlin)

## **1. SessionManager**
> Handles user authentication (login & signup). Manage encryption keys directly using AndroidKeyStore and encrypt/decrypt data with Cipher API.

- **`saveSession(userId, token)`**  
  save user information and authentication token in encrypted form, if login is successful. 

- **`getToken()`**  
  get decrypted authentication token

- **`clearSession()`**  
  logout and clear all information

## **2. DailyWriteActivity**

> the activity that user can write memo of the day

- **`addTextMemoToList(context, memoType)`**  
    save text memo to viewModel.

- **` showEditMemoDialog(memo) `**  
    show memo edit dialog when the memo is clicked.

## **3. DailySumActivity**

> the activity that user can merge memoes manually or automatically.

- **`showAllMergedSheet() `**  
    the method that shows all memoes to the screen

- **` showLoading() `**  
    When all merging is done, show loading animation until the loading is done.

## **4. MemoMergeAdapter**

> the class that manages memoes while user is merging memoes in DailySumActivity.

- **`mergeByIndex(fromIndex, toIndex, mergedIds) `**  
    If the MemoList indexes and ids are given to merge as arguments, two memos are merged into one.

- **` mergeTextByIds(mergedIds, endFlag, onPartial)  `**  
    Combine the memo texts corresponding to the given memo IDs using OpenAI. Return the combined sentence.

## **5. CalendarActivity**

> the activity that user can see calendar that summarizes month.

- **`observeMonthlyData(position)`**  
    subscribe monthly data from room database

- **` setCustomCalendar() `**  
    show current month, and enable the user to scroll the calendar.

## **6. DailyReadActivity**

> the activity that user can see the diary and ai comment.

- **`updateUI()`**  
    update UI as current state. called when the elements are changed.

- **` toggleEditMode(isEditing) `**  
    If user selected to edit the diary manually, it changes the activity to edit mode. when it's done, it finishes edit mode.

- **` showReanalysisDialog(updatedContent) `**  
    If edit mode is finished, ask to user if he or she wants to get new ai comment from the modified diary.

---

# 3. Testing
## 3.1 Development Testing
### Testing Rule: 

- **who** : Each developer performs testing **on the parts they developed.**
- **when** : Each developer performs testing **for every pull request.**

The frontend handles the user interface, while the backend manages the core application logic.
### 3.1.1 Frontend Testing
- Setup the Testing Environment:

  - Add gradle dependencies as below for unit test.
```
testImplementation("org.mockito:mockito-inline:5.2.0")              
testImplementation("org.jetbrains.kotlin:kotlin-reflect")            
testImplementation("junit:junit:4.13.2")                             
testImplementation("androidx.test.ext:junit:1.1.5")                  
testImplementation("org.robolectric:robolectric:4.12.2")             
testImplementation("androidx.test:core:1.5.0")                       
testImplementation("io.mockk:mockk:1.13.12")                         
testImplementation("io.mockk:mockk-agent:1.13.11")                   
testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.7.3")
testImplementation("com.google.code.gson:gson:2.9.0")                
testImplementation(libs.junit)                                 
testImplementation("org.jetbrains.kotlin:kotlin-test:2.0.21")
```
  - Add gradle dependencies as below for debug/test utility.
```
debugImplementation(libs.androidx.compose.ui.tooling)
debugImplementation(libs.androidx.compose.ui.test.manifest)
```
Our project adopts the MVVM (Model–View–ViewModel) architecture.

| Component | Framework | Coverage Goal |
|------------|------------|----------------|
| Repository | JUnit + MockK | >80% |
| ViewModel | JUnit 4 | >80% |
| View | Robolectric + JaCoCo | >80% |

- Testing Result
<img width="442" height="511" alt="image" src="https://github.com/user-attachments/assets/198e8c9b-66a5-45ec-acb5-2745f38cd1f8" />

### 3.1.2 Backend Testing
- Node.js Express Server
    - Testing Environment Setup: ```npm install``` / ```npx jest --coverage```
    - Goal: > 90%

    - Testing Result

```
--------------------------------|---------|----------|---------|---------|--------------------------
File                            | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s        
--------------------------------|---------|----------|---------|---------|--------------------------
All files                       |   92.47 |    83.14 |   85.45 |   93.45 |                          
 sumdays-backend                |    87.5 |      100 |       0 |    87.5 |                          
  app.js                        |    87.5 |      100 |       0 |    87.5 | 10                       
 sumdays-backend/controllers    |   90.83 |     82.9 |   85.71 |   91.71 |                          
  authController.js             |     100 |      100 |     100 |     100 |                          
  dailyController.js            |   76.92 |       70 |   55.55 |   78.94 | ...8-149,156-157,171,189 
  memosController.js            |   90.76 |    94.44 |     100 |   90.76 | 35,57-58,79,100,127      
  photosController.js           |   94.33 |    92.85 |     100 |      94 | 50,76,103                
  syncController.js             |   93.24 |    66.66 |    90.9 |   95.58 | 151-154                  
 sumdays-backend/controllers/ai |   92.71 |     83.6 |   89.47 |   94.36 |                          
  analyzeController.js          |   86.66 |    81.25 |   77.77 |   85.36 | 33,50-51,141,213-265     
  extractController.js          |     100 |       70 |     100 |     100 | 17,40-43                 
  mergeController.js            |     100 |    94.73 |     100 |     100 | 72                       
  ocrController.js              |   89.18 |    83.33 |     100 |   94.28 | 85-86                    
  sttController.js              |   94.44 |       75 |     100 |     100 | 27                       
 sumdays-backend/db             |     100 |      100 |     100 |     100 |                          
  db.js                         |     100 |      100 |     100 |     100 |                          
 sumdays-backend/routes         |     100 |      100 |     100 |     100 |                          
  ai.js                         |     100 |      100 |     100 |     100 |                          
  auth.js                       |     100 |      100 |     100 |     100 |                          
  index.js                      |     100 |      100 |     100 |     100 |                          
 sumdays-backend/routes/db      |     100 |      100 |     100 |     100 |                          
  daily.js                      |     100 |      100 |     100 |     100 |                          
  memos.js                      |     100 |      100 |     100 |     100 |                          
  photos.js                     |     100 |      100 |     100 |     100 |                          
  sync.js                       |     100 |      100 |     100 |     100 |                          
--------------------------------|---------|----------|---------|---------|--------------------------
Test Suites: 11 passed, 11 total
Tests:       77 passed, 77 total
Snapshots:   0 total
Time:        8.986 s
```

- Flask Server
    - Testing Environment Setup: ```pip install pytest pytest-cov coverage``` / ```pytest --cov=services --cov-report=term-missing``` 
    - Goal: > 90%

    - Testing Result

```
========================================= tests coverage ========================================== 
________________________ coverage: platform win32, python 3.10.18-final-0 _________________________ 

Name                                           Stmts   Miss  Cover   Missing
----------------------------------------------------------------------------
ai\services\analysis\diary_service.py             22      0   100%
ai\services\analysis\routes.py                    26      0   100%
ai\services\analysis\summary_service.py           38      0   100%
ai\services\extract\extract_service.py            41      1    98%   35
ai\services\extract\extract_style_profile.py      28      1    96%   29
ai\services\extract\routes.py                     26      0   100%
ai\services\image\image_service.py                55      2    96%   46, 98
ai\services\image\routes.py                       27      4    85%   26-27, 43-44
ai\services\merge\merge_service.py                86      6    93%   41, 46, 158, 166, 179, 184     
ai\services\merge\routes.py                       41     14    66%   41, 46-74
ai\services\stt\routes.py                         14      1    93%   15
ai\services\stt\stt_service.py                    21      0   100%
----------------------------------------------------------------------------
TOTAL                                            425     29    93%
======================================= 32 passed in 58.11s ======================================= 

```
## 3.2 Acceptance Testing
# ✅ User Acceptance Testing Plan

| No. | User Story | Expected Behavior | Acceptance Criteria |
|:---:|-------------|------------------|---------------------|
| **1** | The user can create a new memo by entering content and pressing the **“Submit”** button. | When the user inputs text and taps the “Submit” button, a new memo is successfully created and displayed in the memo list. | A new memo item appears in the list immediately after submission. |
| **2** | The user can view the written memos again in **“Read Mode.”** | When the user navigates to Read Mode, previously saved memos are displayed correctly with accurate content. | All saved memos are visible in Read Mode without missing data. |
| **3** | The user can **merge memos by dragging** them together. | When one memo is dragged onto another, both are combined into a single merged memo. | A merged memo replaces the two selected memos and contains combined content. |
| **4** | As a user, I want to open the **Statistics screen** from the main page so that I can view my activity statistics. |The app navigates to **StatisticsActivity**, and the user’s statistical data loads and displays correctly. | Tapping the “View Statistics” button successfully opens the Statistics screen. Statistical data is correctly displayed in the RecyclerView or chart area. Background image tiling and scroll animations function smoothly without distortion. |
| **5** | The user can create a memo through **voice input** by pressing the **microphone button.** | When the user speaks after pressing the microphone button, the speech is converted into text and saved as a memo. | The memo text matches the spoken input accurately. |

---
---

# Failure Report — Summary of Merge Pipeline Technical Experiments

This report summarizes the problems and limitations of the methods that were ultimately rejected (including those partially adopted) among the various technical approaches attempted to enhance the completeness of the Merge Pipeline, as well as the differences from the pipeline that was actually built. In conclusion, while we experimented with various approaches of higher technical complexity, we determined that the prompt-based simple/direct generation method (memo unit, #4) was the most efficient in terms of performance, cost, and development difficulty.

---

## Criteria for Judgment

- Speed
- Degree of tone/style reproduction(application)
- Faithful reflection of original memos
- Naturalness of paragraphs/sentences
- Naturalness of the overall flow

---

## 1. Original Method: Inputting all memos at once to generate the diary

### Pros
- Streaming is uninterrupted
- Implementation is simple

### Problems
- High rate of **hallucination** 
- Ignores specific memo contents and arbitrarily creates paragraphs  
- When end_flag = false (intermediate generation), a **phenomenon occurs where a summary paragraph for the day is forced in** → Very awkward

---

## 2. Local LLM + Logits Steering

### Technical Difficulty
- Highest (Loading models, customizing tokenizers, applying steering vectors, etc.)

### Reason for Attempt
- Expectation of **high-level style reproduction** through **token-level control** based on cosine similarity with style vectors.

### Actual Results & Problems
- **Style requires global context judgment at the sentence/paragraph level**, but logits steering is only advantageous for token-level control.
- **Speed is very slow**
- Infinite repetition (collapse) problem of specific words
- Little performance improvement compared to implementation effort

### Conclusion
→ **Inefficient**, unusable for actual service → **Abandoned**

---

## 3. (Cumulative generation by memo unit) Candidate Generation → Rerank → Final Selection & Accumulation

### Goal
- Generate multiple candidates for each memo  
- Select the candidate closest to the style vector using Sentence-BERT embedding

### Pros
- **Highest consistency in style**  
- Almost no memo omissions or hallucinations  
- Solves most problems of the existing full-prompt (#1) method

### Problems
- **Speed reduction + Cost increase** proportional to the number of candidates  
- **Streaming is impossible**  
- High server load makes it difficult to apply to live services

### Conclusion
→ Technically meaningful but **conflicted with service efficiency (time / the joy of merging) → Ultimately rejected**  
→ However, **made selectable on the labs page of the setting**  

---

## 4. (Cumulative generation by memo unit) One-time generation without comparing candidates

### Method
- Generate diary sentences immediately for each memo  
- Internally structured in GPT to generate by memo unit, calling it only once
- Apply style prompt  

### Pros
- **Faster** than the candidate method  
- **Streaming is possible**  
- **Better accuracy and consistency** than full-prompt (#1)  
- Low development difficulty / Easy to maintain  
- Cost reduction

### Cons
- Slight difference in completeness compared to the rerank method  

### Conclusion
→ **Balanced in performance, cost, speed, and maintainability**  
→ **Final adopted method**

---

## 5. Additional Improvements: Temperature Control + Improved Style Extraction and Application Method

### 1. Temperature Control 
- Added temperature control to broaden user choices  
- Maintained the existing system for style application intensity

### 2. Improved Style Extraction and Application Method
#### Method
- To analyze style with a small amount of input and generate similar results, the following three elements are extracted during style analysis:
1. **style_vector**: Average of all inputs obtained through sentence embedding
2. **style_example**: A representative example of the extracted style compared with the style vector
3. **style_prompt**: Created for GPT to generate while reflecting the style

#### Existing Method
- The existing style_prompt focused on analyzing the style, so the results were unsatisfactory when generating the diary using it.

```json

{
  "tone": "글 전반의 말투/분위기",
  "formality": "격식체 / 반말 / 구어체 / 문어체 / 혼합",
  "sentence_length": "짧음 / 중간 / 김",
  "sentence_structure": "단문 위주 / 중문+접속사 위주 / 묘사 강조형 / 여운 남김 / 파편적 서술 등",
  "sentence_endings": ["대표적인 문장 어미/종결 표현"],
  "lexical_choice": "어휘 선택 경향",
  "common_phrases": ["특정 빈도로 반복되는 표현들"],
  "emotional_tone": "감정 표현 강도 + 방향",
  "irony_or_sarcasm": "반어/해학/냉소 사용 여부",
  "slang_or_dialect": "비속어 / 인터넷체 / 방언 사용 여부",
  "pacing": "문장 리듬 (빠름 / 보통 / 느림)"
}
```

#### Improved Method
- The newly improved method is applicable from **literary styles** to **styles with strong character traits**, and the style_prompt structure was created with a focus on **style reproduction**.

```json
    # 0. 컨셉 정의
    character_concept   : str        = Field(description="작성자를 정의하는 페르소나 별명 (예: 등산 동호회 아재, 시니컬한 고등학생, 애교 많은 냥냥이)")
    # 1. 기본 언어 구조
    tone                : str        = Field(description="글의 전반적 분위기 (예: 담백함, 과장됨, 회의적, 몽환적)")
    formality           : str        = Field(description="격식/비격식 수준 (예: 완전 반말, '해요'체, 인터넷 통신체)")
    sentence_length     : str        = Field(description="평균 문장 길이 (예: 호흡이 짧고 간결함, 만연체)")
    sentence_structure  : str        = Field(description="문장 구성 특징 (예: 주어 생략 빈번, 명사형 종결, 의식의 흐름대로 나열)")
    pacing              : str        = Field(description="글의 리듬감 (예: 급박함, 느긋함, 뚝뚝 끊김)")
    # 2. 캐릭터 시그니처 (Skin & Costume)
    sentence_endings    : List[str]  = Field(description="자주 쓰이는 종결 어미 리스트 (예: ~함, ~다능, ~냐옹)")
    speech_quirks       : str        = Field(description="말투의 뚜렷한 버릇 (예: 말끝 흐리기, 불필요한 추임새, 사투리)")
    punctuation_style   : str        = Field(description="문장 부호 및 시각적 특징 (예: 띄어쓰기 대신 마침표(...) 남발, 물결표(~~), 느낌표 다수)")
    special_syntax      : str        = Field(description="특수 문법/밈 (예: 괄호()로 속마음 표시, 초성(ㅋㅋ) 사용, 3인칭 화법)")
    # 3. 어휘 (Vocabulary)
    lexical_choice      : str        = Field(description="어휘 선택 수준 (예: 전문 용어, 인터넷 은어, 아재 개그, 감성적 고유어)")
    emotional_tone      : str        = Field(description="감정 표현 방식 (예: 직접적 표출, 비꼬기(Sarcasm), 무미건조)")
```

#### Style Reproduction Result Comparison
1. Existing Method
- Even with short examples, there are parts where the style is not properly reproduced. common_phrases are repeated unnaturally.

```
아침에 늦잠 자서 배고픔을 못 참았냥. 밥 못 먹고 넘 아쉬웠다냥.

점심엔 라면 먹었는데, 진짜 맛있었다냥. 배부르고 행복했어요.

저녁에는 삼겹살 구워 먹었다냥. 오늘 하루 완전 즐거웠다냥.
```

2. Improved Method

```
오늘 아침은 귀찮아서 늦잠 잤다냥, 밥을 굶은 게 좀 아쉽다냥.  

점심에는 라면 한 그릇 뚝딱! 맛있게 먹었고, 배부른 기분이 좋았다냥.  

저녁에는 삼겹살 구워 먹었는데, 냄새도 좋고 즐거운 하루였다냥.
```
---

# Final Conclusion

We sufficiently experimented with high-difficulty approaches such as logits steering and rerank-based selection. However, the method that met **all actual service requirements (speed, cost, stability, streaming)** was ultimately: **The memo-unit direct generation method.**

In other words,

> *We attempted various trials to increase technical difficulty, but ultimately, the prompt-based direct generation method was the most practical and of superior quality.*

---

## Comparison of Merge Results

---

### **1. Existing full-prompt (3.20s, Streaming O)**

```
자고 싶어! 오늘 좀 피곤했어 잉! 아침은 굶었다니, 배고프긴 했지롱~ 하지만 뭐, 자주 안 먹는 거니까 익숙해져야 할까봐. 학교 가려고 했는데 결국 수업 시간엔 코딩만 했지 뭐야. 슬슬 강의 들어야 하는데 막상 가면 나만 피해갈 곳이 있는 기분? 그냥 딴짓이나 하게 되네. 집으로 돌아가는 길에 전기 통닭 구이 트럭 봤어. 솔직히 냄새가 엄청 강해서 '이거 먹고 싶다!' 했지. 하마터면 살 뻔했잖아! 휴, 또 먹고 싶어지는 냄새라니. 집에 와서 파스타 시켜 먹었어. 그래도 좀 긴장했지만 꽤 맛있었잉! 아직 할 일이 많은데 벌써 11시라니, 밤새야 될지도 모르겠다. 좀 걱정돼도 별수 없지 뭐. 그냥 맘 편히 자야지 하며 또 배고픔을 달래는 중. 머리가 좀 멍하니까 오늘 하루는 뭐 별 의미도 없고 그냥 그런 날이었구나 싶네. 오늘도 다 끝났어. 내일은 뭘 더 참아야 할까? 싶은 생각이 들기도 하고. 어차피 별 기대도 안 되니까, 그냥 이렇게 흘러가는 대로 살아야지. 아무것도 기대하지 않기, 그게 제일 편한 것 같아. 오늘도 이겼네, 뭔가 쓸쓸하지만 어쩔 수 없지. 내일은 또 어떤 일이 기다리고 있을까? 모르겠어, 그냥 자고 싶어!
```
---

### **2. Candidates 3 → rerank (11.71s, Streaming Impossible)**

```
오늘 아침에는 밥을 안 먹었어. 원래도 자주 거른 편인데 오늘은 특히 배가 고프더라지롱~ 아무것도 하기 싫어서 그런가? 배고픈데 그냥 넘어갔지, 뭐. 이게 다 뭐하는 짓인지 모르겠네 잉!
오늘은 학교에서 수업 들으려고 했는데 결국엔 코딩만 하게 됐네. 수업 들어야 하는 건 알면서도 자꾸 내 할 일만 하게 되니까, 좀 답답하다잉~ 언제쯤 정신 차릴까?
길을 걷다가 전기 통닭 구이 트럭을 봤어. 와, 냄새가 그냥 미쳤다잉! 정말 먹고 싶게 만드는 향기였어. 하마터면 살 뻔했네, 냄새에 홀려서 말이야. 휴, 냄새만으로도 하루가 다 가는 것 같아서 웃기더라. 다음에는 꼭 사 먹어야지, 이 냄새에 이기지 못하겠어~
집에 돌아오자마자 파스타를 주문해서 먹었지롱~ 근데 할 일이 이렇게 많은데 벌써 밤 11시라니, 정말 시간 가는 줄 몰라 잉! 오늘 밤은 밤새야 할지도 모르겠어, 완전 피곤하네. 몸이 말을 안 들으니까 그냥 멍하니 있어버림. 이러다 다 망하는 거 아니겠지?
```

---

### **3. Memo-unit direct-output (4.88s, Streaming Possible)**

```
아침에 밥을 굶었어. 원래도 자주 안 먹는 편인데 오늘은 유독 배고파서 좀 이상했지롱~ 아무것도 안 먹었더니 더 허기지고 귀찮아졌어. 왜 이렇게 배고프지? 이러다 진짜 굶어 죽을지도 모르겠네, 잉!
학교에 가서 수업을 들으려고 했는데 결국 수업시간에는 코딩만 하고 말았어. 슬슬 수업도 들어야 하는데 막상  가면 내 할 것만 하게 되지 뭐~ 그냥 내가 하고 싶은 것만 하게 되는 게 습관인가 봐. 나중에 후회할지도 모르겠네, 잉!
집에 가는 길에 전기 통닭 구이 트럭을 봤어. 냄새가 정말 강렬해서 정신이 나갈 것 같았지롱~ 완전 먹고 싶어서 참았는데 하마터면 살 뻔했어. 휴, 배고픔이 이렇게 유혹을 이길 수 없게 만든다니까. 그 냄새 때문에 집에 빨리 가야겠다는 생각이 들었어. 그냥 지나치기 너무 아쉬워서 좀 더 가까이 가보고 싶었지만 참았지. 역시 배고픔은 나를 이렇게 몰아붙이네, 잉!
집에 와서 파스타를 시켜 먹었어. 아직 할 일이 많은데 벌써 11시라니, 시간 진짜 빠르다잉~ 오늘 밤새야 할지도 모르겠네, 아무것도  하기 싫지롱~ 나중에 후회할까 봐 걱정인데, 그냥 배불리 먹고 누워버릴까 싶다. 피곤도 몰려오고, 뭐 어쩌겠어, 오늘은 그냥 이렇게 넘기려고~ 밤이 깊어질수록 점점 더 귀찮아지고 있지롱~ 완전 지쳐서 그냥 잤으면 좋겠네, 잉!
```

