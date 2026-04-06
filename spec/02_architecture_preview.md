# 시스템 아키텍처 초안 — QuestLearn

## 추천 기술 스택

| 구분 | 기술 | 선택 근거 |
|------|------|----------|
| 프론트엔드 | Next.js 14 (App Router) | SSR로 초기 로딩 최적화, SEO, API Routes 활용 가능 |
| UI 프레임워크 | Tailwind CSS + shadcn/ui | 빠른 UI 구성, 커스터마이징 용이, 다크모드 기본 지원 |
| 상태관리 | Zustand + React Query | 클라이언트 상태(Zustand) + 서버 상태/캐싱(React Query) 분리 |
| RPG 애니메이션 | Framer Motion | 레벨업, 퀘스트 완료 애니메이션 구현 |
| 백엔드 | FastAPI (Python) | AI(Anthropic SDK) 통합 용이, async 지원, 타입 힌팅, 자동 Swagger |
| ORM | SQLAlchemy + Alembic | FastAPI 표준 스택, 마이그레이션 관리 |
| DB | PostgreSQL | 관계형 데이터 구조(퀘스트 트리, 아이템, 파티), JSONB 활용 |
| 캐시 | Redis | 세션, 랭킹(Sorted Set), AI 응답 캐싱 |
| AI | Anthropic Claude API | 가이드라인 생성, 이해도 검증 (claude-3-5-sonnet) |
| 인증 | JWT (python-jose) + OAuth2 | Refresh Token Rotation, Google OAuth |
| 파일 스토리지 | Cloudflare R2 | 캐릭터 이미지, 아이템 에셋 저장 (S3 호환) |
| 배포 | Vercel (FE) + Railway/Render (BE) | 빠른 MVP 배포, 무중단 배포 |
| CI/CD | GitHub Actions | 자동 테스트, 린트, 배포 파이프라인 |
| 모니터링 | Sentry + Uptime Robot | 에러 추적, 가용성 모니터링 |

### 트레이드오프 노트

- **FastAPI vs Next.js API Routes**: AI 통합 로직이 복잡하고 Python Anthropic SDK가 성숙하여 FastAPI 선택. 팀이 TypeScript 단일 스택을 선호하면 Next.js API Routes + AI SDK for TypeScript로 대체 가능
- **PostgreSQL vs MongoDB**: 퀘스트 트리(계층), 파티/길드(관계), 랭킹(집계)이 모두 관계형 쿼리에 적합. 단, 퀘스트 메타데이터 같은 반정형 데이터는 JSONB 활용
- **Redis 도입 시점**: MVP에서는 선택적. 랭킹 기능(Phase 2) 전까지는 PostgreSQL로만 운용 가능

---

## 시스템 구성도

```mermaid
graph TB
    subgraph Client["클라이언트 (Vercel)"]
        FE["Next.js 14<br/>App Router"]
    end

    subgraph CDN["CDN"]
        CF["Cloudflare<br/>R2 + CDN"]
    end

    subgraph Backend["백엔드 (Railway)"]
        API["FastAPI<br/>REST API"]
        WORKER["Background Worker<br/>(AI 처리)"]
    end

    subgraph DataStore["데이터 레이어"]
        PG["PostgreSQL<br/>(메인 DB)"]
        REDIS["Redis<br/>(캐시 + 랭킹)"]
    end

    subgraph External["외부 서비스"]
        CLAUDE["Anthropic<br/>Claude API"]
        GOOGLE["Google<br/>OAuth2"]
        SMTP["SMTP<br/>(이메일 알림)"]
    end

    FE -->|HTTPS REST| API
    FE -->|Asset URL| CF
    API -->|SQLAlchemy| PG
    API -->|redis-py| REDIS
    API -->|Task Queue| WORKER
    WORKER -->|SDK| CLAUDE
    API -->|OAuth2| GOOGLE
    API -->|알림| SMTP
    CF -.->|에셋 서빙| FE
```

---

## 주요 컴포넌트

### 프론트엔드 컴포넌트 트리

```
app/
├── (auth)/
│   ├── login/           — 로그인 페이지
│   └── register/        — 회원가입 + 온보딩
├── dashboard/           — 메인 대시보드 (오늘의 퀘스트, 진척률)
├── domains/
│   ├── new/             — 새 학습 영역 생성 (AI 가이드라인 생성)
│   └── [domainId]/
│       ├── page.tsx     — 퀘스트 트리 뷰
│       └── quest/[questId]/
│           └── page.tsx — 퀘스트 상세 + 완료 제출
├── character/           — 캐릭터 프로필 (Phase 2: 커스터마이징)
├── ranking/             — 글로벌/도메인 랭킹 (Phase 2)
├── party/               — 파티/길드 (Phase 2)
└── settings/            — 계정 설정, 알림 설정
```

### 백엔드 모듈 구조

```
app/
├── auth/                — JWT, OAuth2, Refresh Token 관리
├── users/               — 사용자 프로필, 캐릭터 데이터
├── domains/             — 학습 영역 CRUD, AI 가이드라인 생성
├── quests/              — 퀘스트 트리, 상태 관리, AI 검증
├── gamification/        — XP, 레벨, 아이템, 랭킹 계산
├── party/               — 파티/길드 (Phase 2)
├── notifications/       — 알림 발송 (Phase 2)
├── ai/                  — Anthropic SDK 래퍼, 프롬프트 관리
└── core/                — DB 세션, 설정, 미들웨어, 의존성
```

---

## 데이터 흐름

### 흐름 1: AI 가이드라인 생성

```mermaid
sequenceDiagram
    participant U as 사용자
    participant FE as Next.js
    participant API as FastAPI
    participant AI as Claude API
    participant DB as PostgreSQL

    U->>FE: 학습 영역 + 수준 + 목표 입력
    FE->>API: POST /api/v1/domains (SSE 스트리밍)
    API->>AI: 프롬프트 전송 (stream=True)
    AI-->>API: 청크 스트리밍 응답
    API-->>FE: SSE 이벤트 스트림
    FE-->>U: 실시간 퀘스트 생성 표시
    API->>DB: Domain + Quest 저장 (스트리밍 완료 후)
    API-->>FE: 완료 이벤트 + domainId
    FE->>FE: 퀘스트 트리 페이지로 이동
```

### 흐름 2: 퀘스트 완료 검증

```mermaid
sequenceDiagram
    participant U as 사용자
    participant FE as Next.js
    participant API as FastAPI
    participant AI as Claude API
    participant DB as PostgreSQL

    U->>FE: 학습 내용 텍스트 제출
    FE->>API: POST /api/v1/quests/{id}/submit
    API->>DB: 퀘스트 목표 조회
    API->>AI: 이해도 검증 프롬프트
    AI-->>API: {passed: bool, feedback: str, score: int}
    alt 합격 (score >= 70)
        API->>DB: quest.status = COMPLETED
        API->>DB: user.xp += quest.xp_reward
        API->>DB: 레벨업 체크 및 갱신
        API-->>FE: {passed: true, xp_gained, level_up}
        FE-->>U: 완료 애니메이션 + XP 획득 표시
    else 불합격
        API->>DB: submission 기록 (재시도 허용)
        API-->>FE: {passed: false, feedback}
        FE-->>U: 피드백 표시 + 재시도 안내
    end
```

---

## 확장 고려사항

| 단계 | 확장 내용 | 기술적 준비 |
|------|----------|-----------|
| Phase 2 | 캐릭터 커스터마이징, 아이템 시스템 | character_assets 테이블, R2 에셋 파이프라인 |
| Phase 2 | 파티/길드 | party 테이블, WebSocket (실시간 파티 활동) |
| Phase 2 | 글로벌 랭킹 | Redis Sorted Set, 주간 랭킹 Cron Job |
| Phase 3 | AI 멘토 채팅 | RAG (pgvector), 퀘스트 임베딩 벡터 저장 |
| Phase 3 | 외부 플랫폼 연동 | OAuth2 연동 모듈, Webhook 수신 |
| Scale-up | 트래픽 급증 | FastAPI 수평 확장 (컨테이너), DB Read Replica |
| Scale-up | AI 비용 최적화 | 응답 캐싱 (Redis), 모델 다운그레이드 옵션 |
