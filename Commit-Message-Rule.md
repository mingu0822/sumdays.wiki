# Commit message template

## 1. 기본 형식
`<type>(<scope>): <subject>`

### 예시
feat(auth): add social login with Google

fix(calendar): resolve crash on empty date selection

---

## 2. Type 규칙

| Type | 설명 |
|------|------|
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 (README, 주석 등) |
| style | 코드 포맷 수정 (공백, 세미콜론 등 / 로직 변경 없음) |
| refactor | 리팩토링 (기능 변화 없음) |
| test | 테스트 코드 추가 또는 수정 |
| chore | 빌드, 설정, 패키지 관리 등 |
| design | UI / UX / 스타일 변경 |
| perf | 성능 개선 |

---

## 3. Scope 규칙 (선택)

- 변경이 발생한 **모듈 / 기능 / 화면 단위**
- 범위가 넓으면 생략 가능

### 예시
feat: add onboarding flow

feat(tutorial): add page indicator

---
## 4. Subject 규칙

- **현재형 동사**로 시작
- **첫 글자 소문자**
- **마침표 사용 금지**
- **50자 이내**

### ✅ 좋은 예
fix(login): prevent duplicate request on button spam

### ❌ 나쁜 예
Fixed login bug.
로그인 버그 수정함

---
## 5. Body 규칙 (선택)

- 변경 이유와 상세 내용 작성
- Subject와 **한 줄 띄우기**
- 한 줄에 **72자 이내**

### 예시
feat(statistics): add infinite scroll tree background

- recycle background segments for performance

- adjust scroll speed ratio

---

## 7. 자주 쓰는 커밋 예시

feat: add diary merge API

fix(ui): correct button tint on dark mode

refactor(memo): extract merge logic to utils

design(calendar): update empty state illustration

chore: bump compileSdk to 34

---

## 8. 핵심 원칙 요약

> **이 커밋이 코드베이스에 무엇을 했는지  
> 한 문장으로 명확하게 설명할 수 있어야 한다.**
