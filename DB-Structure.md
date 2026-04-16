<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 Sumdays Database Schema</h1><h2>1. Overview</h2><p>Sumdays는 사용자의 일기 기록, 감정 분석, 주간 요약, 그리고 친구 기반 소셜 기능을 제공하는 애플리케이션이다.<br>이 문서는 해당 기능들을 지원하는 데이터베이스 구조를 정의한다.</p><hr><h2>2. Core Domains</h2><ul><li><p><strong>Users</strong>: 사용자 계정 및 프로필</p></li><li><p><strong>User Info</strong>: 사용자 통계 (일기 수, streak 등)</p></li><li><p><strong>Friendship</strong>: 친구 요청 및 관계 상태</p></li><li><p><strong>Daily Entry</strong>: 일기 데이터</p></li><li><p><strong>Memo</strong>: 메모 기능</p></li><li><p><strong>Weekly Summary</strong>: 주간 요약</p></li><li><p><strong>User Style</strong>: 사용자 글쓰기 스타일</p></li></ul><hr><h2>3. Entity Relationships</h2><pre><code class="language-mermaid">erDiagram
    users ||--|| user_info : has
    users ||--o{ daily_entry : writes
    users ||--o{ memo : owns
    users ||--o{ week_summary : has
    users ||--o{ user_style : has
    users ||--o{ friendship : sends
    users ||--o{ friendship : receives
</code></pre><hr><h2>4. Tables</h2><hr><h3>🔹 users</h3><h4>Purpose</h4><p>사용자의 기본 계정 및 프로필 정보를 저장한다.</p><h4>Columns</h4>
Column | Type | Constraints | Description
-- | -- | -- | --
id | INT | PK, AUTO_INCREMENT | 사용자 ID
email | VARCHAR(255) | UNIQUE, NOT NULL | 이메일
password_hash | VARCHAR(255) | NOT NULL | 비밀번호 해시
nickname | VARCHAR(50) | UNIQUE, NOT NULL | 닉네임
profile_image_url | VARCHAR(500) | NULL | 프로필 이미지
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성 시각
updated_at | TIMESTAMP | ON UPDATE | 수정 시각

<h4>Constraints</h4><ul><li><p>UNIQUE(user_id, startDate)</p></li></ul><h4>Notes</h4><ul><li><p>JSON 구조 문서화 필요</p></li><li><p>날짜 타입 개선 가능</p></li></ul><hr><h2>5. Design Notes</h2><ul><li><p>날짜 필드가 VARCHAR → 향후 DATE 전환 고려</p></li><li><p>user_info는 캐시 테이블</p></li><li><p>friendship은 방향성 구조</p></li><li><p>memo는 단일 레코드 구조 (확장 제한 있음)</p></li></ul><hr><h2>6. Future Extensions</h2><ul><li><p>friendship: REJECTED, MUTE 등 추가</p></li><li><p>daily_entry: 이미지 테이블 분리</p></li><li><p>memo: 다중 메모 구조 확장</p></li><li><p>social feed 기능 추가 가능</p></li><li><p>week_summary JSON 구조 정규화 가능</p></li></ul><hr><h2>7. Summary</h2><p>이 DB는 다음 원칙으로 설계됨:</p><ul><li><p>데이터 정합성 유지 (FK + UNIQUE)</p></li><li><p>확장 가능성 고려 (ENUM, JSON)</p></li><li><p>성능 고려 (캐시 테이블 user_info)</p></li><li><p>소셜 기능 확장 대비 (friendship 구조)</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>