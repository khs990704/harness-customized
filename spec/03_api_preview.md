# API 초안 — QuestLearn

## 기본 정보

- **Base URL**: `https://api.questlearn.io/api/v1`
- **인증 방식**: Bearer Token (JWT Access Token, 15분 만료)
- **응답 형식**: `application/json`
- **AI 스트리밍**: Server-Sent Events (SSE) — `text/event-stream`
- **API 버전 관리**: URL Path Versioning (`/v1/`, `/v2/`)

---

## 핵심 엔드포인트 목록

### 인증 (Auth)

| Method | Path | 설명 | 인증 필요 |
|--------|------|------|----------|
| POST | `/auth/register` | 이메일 회원가입 | No |
| POST | `/auth/login` | 이메일 로그인 | No |
| POST | `/auth/refresh` | Access Token 갱신 | No (Refresh Token) |
| POST | `/auth/logout` | 로그아웃 (Refresh Token 폐기) | Yes |
| GET | `/auth/google` | Google OAuth2 리다이렉트 | No |
| GET | `/auth/google/callback` | Google OAuth2 콜백 | No |

### 사용자 (Users)

| Method | Path | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/users/me` | 내 프로필 조회 | Yes |
| PATCH | `/users/me` | 내 프로필 수정 | Yes |
| GET | `/users/me/character` | 내 캐릭터 정보 조회 | Yes |
| PATCH | `/users/me/character` | 캐릭터 커스터마이징 (Phase 2) | Yes |
| GET | `/users/me/stats` | XP, 레벨, streak, 완료 퀘스트 수 | Yes |
| GET | `/users/{userId}/profile` | 공개 프로필 조회 | No |

### 학습 도메인 (Domains)

| Method | Path | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/domains` | 내 학습 도메인 목록 | Yes |
| POST | `/domains` | 새 도메인 생성 + AI 가이드라인 생성 (SSE) | Yes |
| GET | `/domains/{domainId}` | 도메인 상세 + 퀘스트 트리 | Yes |
| PATCH | `/domains/{domainId}` | 도메인 정보 수정 | Yes |
| DELETE | `/domains/{domainId}` | 도메인 삭제 | Yes |
| POST | `/domains/{domainId}/regenerate` | AI 가이드라인 재생성 (SSE) | Yes |

### 퀘스트 (Quests)

| Method | Path | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/domains/{domainId}/quests` | 도메인의 퀘스트 트리 조회 | Yes |
| GET | `/quests/{questId}` | 퀘스트 상세 조회 | Yes |
| PATCH | `/quests/{questId}` | 퀘스트 수정 (제목, 설명) | Yes |
| DELETE | `/quests/{questId}` | 퀘스트 삭제 | Yes |
| POST | `/quests/{questId}/submit` | 학습 내용 제출 → AI 검증 | Yes |
| GET | `/quests/{questId}/submissions` | 제출 이력 조회 | Yes |
| POST | `/quests` | 커스텀 퀘스트 추가 | Yes |

### 게임화 (Gamification)

| Method | Path | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/gamification/ranking` | 글로벌 랭킹 TOP 100 (Phase 2) | No |
| GET | `/gamification/ranking/weekly` | 주간 랭킹 (Phase 2) | No |
| GET | `/gamification/ranking/domain/{domainId}` | 도메인별 랭킹 (Phase 2) | No |
| GET | `/gamification/items` | 아이템 도감 (Phase 2) | Yes |
| GET | `/users/me/inventory` | 내 인벤토리 (Phase 2) | Yes |
| POST | `/users/me/inventory/{itemId}/equip` | 아이템 장착 (Phase 2) | Yes |

### 파티 (Party) — Phase 2

| Method | Path | 설명 | 인증 필요 |
|--------|------|------|----------|
| GET | `/parties` | 파티 목록/검색 | Yes |
| POST | `/parties` | 파티 생성 | Yes |
| GET | `/parties/{partyId}` | 파티 상세 | Yes |
| POST | `/parties/{partyId}/join` | 파티 참여 | Yes |
| DELETE | `/parties/{partyId}/leave` | 파티 탈퇴 | Yes |

---

## 주요 요청/응답 예시

### POST `/auth/register`

**요청**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "username": "questmaster"
}
```

**응답 (201)**:
```json
{
  "user": {
    "id": "usr_01HX...",
    "email": "user@example.com",
    "username": "questmaster",
    "created_at": "2026-04-06T12:00:00Z"
  },
  "access_token": "eyJhbGc...",
  "refresh_token": "rt_01HX...",
  "token_type": "bearer"
}
```

---

### POST `/domains` — AI 가이드라인 생성 (SSE 스트리밍)

**요청**:
```json
{
  "title": "React 프론트엔드 개발",
  "current_level": "HTML/CSS는 알지만 JavaScript 기초 수준",
  "goal": "React로 포트폴리오 프로젝트 만들기",
  "estimated_weeks": 8
}
```

**SSE 응답 스트림** (`text/event-stream`):
```
event: chunk
data: {"type": "quest_generating", "progress": 10}

event: chunk
data: {"type": "quest", "quest": {"title": "JavaScript 핵심 개념", "description": "...", "order": 1}}

event: chunk
data: {"type": "quest", "quest": {"title": "React 기초", "description": "...", "order": 2}}

event: complete
data: {"domain_id": "dom_01HX...", "total_quests": 5}
```

---

### POST `/quests/{questId}/submit` — 학습 내용 AI 검증

**요청**:
```json
{
  "content": "오늘 클로저와 프로토타입 체인을 공부했습니다. 클로저는 외부 함수의 변수에 접근할 수 있는 내부 함수를 의미하며, 이를 통해 데이터 은닉이 가능합니다. 예시로..."
}
```

**응답 (200) — 합격**:
```json
{
  "passed": true,
  "score": 85,
  "feedback": "클로저의 핵심 개념(렉시컬 스코프, 데이터 은닉)을 잘 이해하셨습니다. 특히 실제 예시를 들어 설명한 점이 좋습니다.",
  "xp_gained": 150,
  "level_up": {
    "occurred": true,
    "previous_level": 4,
    "new_level": 5,
    "title": "견습 마법사"
  },
  "item_drop": null
}
```

**응답 (200) — 불합격**:
```json
{
  "passed": false,
  "score": 45,
  "feedback": "클로저의 정의는 맞지만, 실제 활용 예시(카운터, 모듈 패턴 등)가 부족합니다. 클로저가 실용적으로 어떻게 사용되는지 더 공부해보세요.",
  "xp_gained": 0,
  "level_up": null,
  "item_drop": null
}
```

---

### GET `/users/me/stats`

**응답 (200)**:
```json
{
  "user_id": "usr_01HX...",
  "username": "questmaster",
  "level": 5,
  "level_title": "견습 마법사",
  "xp": {
    "current": 1250,
    "next_level_required": 2000,
    "total_earned": 3750
  },
  "streak": {
    "current_days": 7,
    "longest_days": 14,
    "last_activity_at": "2026-04-06T09:30:00Z"
  },
  "quests": {
    "completed": 23,
    "in_progress": 5,
    "total": 42
  },
  "domains": {
    "active": 3
  },
  "ranking": {
    "global_rank": 142,
    "percentile": 91.5
  }
}
```

---

## 인증 방식

### JWT 토큰 전략

```
Access Token:
  - 만료: 15분
  - 페이로드: { user_id, email, role }
  - 전송: Authorization: Bearer <token>

Refresh Token:
  - 만료: 7일
  - 저장: DB (token_hash) + HttpOnly Cookie
  - Rotation: 갱신 시 이전 토큰 폐기
  - 탈취 감지: 이미 사용된 Refresh Token 사용 시 전체 세션 폐기
```

### Google OAuth2 플로우

```
1. GET /auth/google → Google 동의 화면 리다이렉트
2. Google → GET /auth/google/callback?code=...
3. 서버: code → Google Token 교환 → 사용자 정보 조회
4. 신규: 자동 회원가입 + QuestLearn JWT 발급
5. 기존: 로그인 + QuestLearn JWT 발급
6. 프론트엔드로 리다이렉트 (쿼리 파라미터에 token 포함 또는 Cookie)
```

### Rate Limiting 규칙

| 엔드포인트 | 제한 | 윈도우 |
|-----------|------|--------|
| `/auth/login` | 5회 | 분당 (IP 기준) |
| `/domains` (POST) | 3회 | 시간당 (사용자 기준) |
| `/quests/*/submit` | 5회 | 분당 (사용자 기준) |
| 일반 API | 100회 | 분당 (사용자 기준) |

---

## 에러 코드 규약

### 공통 응답 구조

```json
{
  "error": {
    "code": "QUEST_NOT_FOUND",
    "message": "요청한 퀘스트를 찾을 수 없습니다.",
    "detail": null
  }
}
```

### HTTP 상태 코드

| 코드 | 의미 | 사용 예시 |
|------|------|---------|
| 200 | 성공 | GET, PATCH 성공 |
| 201 | 생성 성공 | POST (리소스 생성) |
| 204 | 내용 없음 | DELETE 성공 |
| 400 | 잘못된 요청 | 유효성 검사 실패 |
| 401 | 인증 실패 | 토큰 없음/만료 |
| 403 | 권한 없음 | 타인 리소스 접근 |
| 404 | 리소스 없음 | 존재하지 않는 ID |
| 422 | 처리 불가 | 비즈니스 규칙 위반 |
| 429 | 요청 초과 | Rate Limit 초과 |
| 500 | 서버 오류 | 예상치 못한 오류 |
| 503 | 서비스 불가 | AI API 다운 |

### 도메인 에러 코드

| 코드 | 상황 |
|------|------|
| `AUTH_INVALID_CREDENTIALS` | 이메일/비밀번호 불일치 |
| `AUTH_TOKEN_EXPIRED` | Access Token 만료 |
| `AUTH_REFRESH_TOKEN_REUSED` | Refresh Token 재사용 감지 (탈취 의심) |
| `DOMAIN_LIMIT_EXCEEDED` | 학습 도메인 최대 개수 초과 (무료: 5개) |
| `QUEST_ALREADY_COMPLETED` | 이미 완료된 퀘스트에 재제출 |
| `QUEST_LOCKED` | 선행 퀘스트 미완료로 잠금 상태 |
| `AI_SERVICE_UNAVAILABLE` | Anthropic API 일시 오류 |
| `AI_RATE_LIMIT` | AI 요청 한도 초과 |
| `SUBMISSION_CONTENT_TOO_SHORT` | 제출 텍스트 최소 길이 미달 (50자) |
