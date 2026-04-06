# 개발 일정 및 마일스톤 — QuestLearn

## Phase별 목표

### Phase 0 — 환경 셋업 (1주)

**목표**: 개발 환경 구성, 프로젝트 뼈대 생성, CI/CD 파이프라인 구축

| 작업 | 담당 | 완료 기준 |
|------|------|---------|
| Next.js 14 프로젝트 초기화 (App Router, TypeScript, Tailwind, shadcn/ui) | Frontend | `npm run dev` 실행 |
| FastAPI 프로젝트 초기화 (Poetry, Alembic, SQLAlchemy) | Backend | `/health` 엔드포인트 200 |
| PostgreSQL + Redis Docker Compose 설정 | Backend | 로컬 DB 연결 확인 |
| Alembic 초기 마이그레이션 (users, characters, domains, quests, submissions) | Backend | `alembic upgrade head` 성공 |
| GitHub Actions CI (lint, test, type-check) | DevOps | PR 자동 검증 통과 |
| 환경변수 관리 구조 (.env.example, Railway secrets) | DevOps | 문서화 완료 |

---

### Phase 1 — MVP Core (4~5주)

**목표**: AI 가이드라인 생성 → 퀘스트 트리 → 제출 검증 → 레벨/XP 핵심 루프 완성

#### Week 1-2: 인증 + 도메인/퀘스트 생성

| 작업 | 담당 | 완료 기준 |
|------|------|---------|
| JWT 인증 (register, login, refresh, logout) | Backend | Postman 테스트 통과 |
| Google OAuth2 연동 | Backend | Google 로그인 → JWT 발급 |
| 회원가입/로그인 UI | Frontend | 폼 검증 + 에러 처리 |
| Anthropic SDK 래퍼 + 프롬프트 엔지니어링 (가이드라인 생성) | Backend | 5개 이상 퀘스트 생성 |
| SSE 스트리밍 엔드포인트 (`POST /domains`) | Backend | 청크 단위 전송 확인 |
| 학습 영역 생성 UI + SSE 실시간 표시 | Frontend | 타이핑 효과로 퀘스트 출력 |

#### Week 3: 퀘스트 트리 + 상세

| 작업 | 담당 | 완료 기준 |
|------|------|---------|
| 퀘스트 트리 조회 API (계층 구조) | Backend | depth 2까지 트리 반환 |
| 퀘스트 트리 UI (계층형 목록, 상태 표시) | Frontend | locked/available/completed 시각화 |
| 퀘스트 상태 전이 로직 (locked → available) | Backend | 선행 퀘스트 완료 시 자동 잠금 해제 |
| 퀘스트 상세 페이지 (힌트, 목표 표시) | Frontend | 상세 정보 표시 |

#### Week 4: 제출 검증 + 게임화

| 작업 | 담당 | 완료 기준 |
|------|------|---------|
| Anthropic SDK 래퍼 + 프롬프트 엔지니어링 (이해도 검증) | Backend | passed/score/feedback 반환 |
| 제출 API (`POST /quests/{id}/submit`) | Backend | 합격/불합격 처리 + XP 부여 |
| XP/레벨 계산 로직 (level_configs 기반) | Backend | 레벨업 이벤트 감지 |
| 퀘스트 제출 UI (텍스트 입력, 글자 수 카운터) | Frontend | 최소 글자 수 검증 |
| AI 검증 결과 표시 + 레벨업 애니메이션 (Framer Motion) | Frontend | 레벨업 시 시각적 피드백 |

#### Week 5: 대시보드 + 폴리싱

| 작업 | 담당 | 완료 기준 |
|------|------|---------|
| 대시보드 API (stats, today's quests, streak) | Backend | 모든 집계 데이터 반환 |
| 대시보드 UI (진척률 카드, streak, 추천 퀘스트) | Frontend | 전체 정보 표시 |
| streak 계산 로직 (일일 체크) | Backend | 연속 학습일 정확히 갱신 |
| 캐릭터 프로필 페이지 (레벨, XP, 통계) | Frontend | 기본 프로필 표시 |
| Rate Limiting 미들웨어 | Backend | AI 엔드포인트 제한 확인 |
| 에러 핸들링 (토스트 알림, 에러 페이지) | Frontend | 모든 API 에러 처리 |

**Phase 1 완료 기준**:
- 신규 사용자가 가입 → 학습 영역 생성 → 퀘스트 완료 → 레벨업 전체 플로우 동작
- 단위 테스트 커버리지 70% 이상 (Backend)
- Vercel + Railway 배포 완료

---

### Phase 2 — RPG 풀 스펙 (4~6주)

**목표**: 캐릭터 커스터마이징, 아이템 시스템, 파티/길드, 랭킹 구현

#### 캐릭터 커스터마이징 (2주)

| 작업 | 완료 기준 |
|------|---------|
| 직업 클래스 시스템 설계 (5종: 마법사, 전사, 궁수, 성직자, 도적) | 직업별 스탯/외형 정의 |
| R2 에셋 파이프라인 (캐릭터 스프라이트, 아이템 아이콘) | 에셋 업로드 + CDN 서빙 |
| 아이템 드롭 시스템 (퀘스트 완료 시 랜덤 드롭) | 등급별 드롭률 구현 |
| 인벤토리 API + UI | 보유 아이템 표시, 장착/해제 |
| 캐릭터 커스터마이징 UI | 외형 미리보기 + 저장 |

#### 파티/길드 시스템 (2주)

| 작업 | 완료 기준 |
|------|---------|
| 파티 CRUD API | 생성, 참여, 탈퇴, 해산 |
| 파티 공동 퀘스트 로직 | 파티원 기여도 합산 |
| WebSocket 기반 실시간 파티 활동 알림 | 연결 유지 + 메시지 전송 |
| 파티 목록/상세/채팅 UI | 실시간 업데이트 |

#### 랭킹 시스템 (2주)

| 작업 | 완료 기준 |
|------|---------|
| Redis Sorted Set 기반 글로벌 랭킹 | 실시간 순위 조회 |
| 도메인별 랭킹 | 특정 학습 영역 상위 학습자 |
| 주간 랭킹 초기화 Cron Job | 매주 월요일 00:00 KST 초기화 |
| 랭킹 UI (TOP 100 테이블, 내 순위 강조) | 페이지네이션 포함 |

---

### Phase 3 — 확장 기능 (미정)

| 기능 | 설명 | 선행 조건 |
|------|------|---------|
| AI 멘토 채팅 | pgvector + RAG 기반 퀘스트 컨텍스트 Q&A | Phase 2 완료 |
| 외부 플랫폼 연동 | Udemy, GitHub 활동 자동 인식 | 파트너십 논의 필요 |
| 학습 포트폴리오 | 공개 프로필 + 소셜 공유 | Phase 2 완료 |
| 프리미엄 플랜 | AI 요청 무제한, 고급 분석 | MAU 1,000+ 달성 후 |
| 모바일 PWA | 오프라인 지원, 푸시 알림 | Phase 2 완료 |

---

## 칸반 보드 초안

### Backlog (전체 작업 목록)

```
[P0] 인증 시스템 (JWT + Google OAuth)
[P0] AI 가이드라인 생성 SSE
[P0] 퀘스트 트리 조회 및 상태 관리
[P0] 퀘스트 제출 AI 검증
[P0] XP/레벨 시스템
[P0] 대시보드 UI
[P0] Streak 계산
[P1] 아이템 드롭 시스템
[P1] 캐릭터 커스터마이징
[P1] 파티 시스템
[P1] 글로벌 랭킹 (Redis)
[P1] 이메일 알림
[P2] AI 멘토 채팅
[P2] 외부 플랫폼 연동
```

### 칸반 컬럼

| Backlog | Todo | In Progress | Review | Done |
|---------|------|------------|--------|------|
| P2 기능들 | 이번 스프린트 예정 | 현재 작업 중 (WIP 제한: 2) | PR 검토 대기 | 완료 |

---

## 기술 부채 / 이후 결정 필요 항목

| # | 항목 | 현재 결정 | 재검토 시점 |
|---|------|---------|-----------|
| TB-01 | AI 모델 선택 | claude-3-5-sonnet (품질 우선) | Phase 2 — 비용 초과 시 claude-3-haiku로 일부 대체 |
| TB-02 | 퀘스트 XP 밸런싱 | 초안 공식 사용 | Phase 1 완료 후 사용자 데이터 기반 조정 |
| TB-03 | Redis 도입 시점 | Phase 2 (랭킹 시점) | 동시 접속 500+ 시 캐싱 목적으로 조기 도입 검토 |
| TB-04 | 이미지 에셋 제작 | Phase 2 전까지 placeholder | 디자이너 합류 또는 외주 발주 |
| TB-05 | 퀘스트 잠금 정책 | 이전 형제 퀘스트 완료 필요 | UX 피드백 수렴 후 완화 가능 |
| TB-06 | 무료/유료 플랜 경계 | 무료 도메인 5개 제한 (추후) | Phase 3 프리미엄 플랜 설계 시 |
| TB-07 | WebSocket vs Polling | Phase 2에서 WebSocket | 파티 기능 구현 시 최종 결정 |
| TB-08 | 다국어 지원 | 미구현 | MAU 3,000+ 달성 시 i18n 추가 |
| TB-09 | 제출 최소 글자 수 | 50자 (잠정) | Beta 테스트 결과 반영 |
| TB-10 | 합격 점수 기준 | score >= 70 (잠정) | A/B 테스트로 최적값 탐색 |
