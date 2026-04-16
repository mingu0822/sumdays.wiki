# Sumdays DB Schema

Sumdays의 사용자, 일기, 주간 요약, 소셜 기능을 위한 데이터베이스 구조를 정리한다.

## 핵심 도메인
- Users
- User Metadata
- Friendship
- Daily Entry
- Memo
- Weekly Summary
- User Style

## Entity Relationships

- `users` : 모든 사용자 기본 정보
- `user_info` : 사용자별 통계성 정보
- `friendship` : 사용자 간 친구 요청/수락/차단 관계
- `daily_entry` : 사용자 일기
- `memo` : 사용자 메모
- `week_summary` : 주간 요약 결과
- `user_style` : 사용자 글쓰기 스타일 정보

