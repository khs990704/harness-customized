# DB 초안 — QuestLearn

## 핵심 엔티티 목록

| 엔티티 | 설명 | 주요 관계 |
|--------|------|---------|
| `users` | 사용자 계정 정보 | character, domains, submissions |
| `characters` | RPG 캐릭터 (레벨, XP, 외형) | users (1:1), equipped_items |
| `domains` | 학습 영역 (예: "React 배우기") | users, quests |
| `quests` | 개별 퀘스트 (메인/서브, 계층 구조) | domains, submissions |
| `submissions` | 퀘스트 완료 제출 및 AI 검증 결과 | quests, users |
| `items` | 아이템 도감 (Phase 2) | item_drops, inventories |
| `inventories` | 사용자 아이템 보유 목록 (Phase 2) | users, items |
| `parties` | 파티/그룹 (Phase 2) | party_members |
| `party_members` | 파티 멤버십 (Phase 2) | parties, users |
| `refresh_tokens` | Refresh Token 관리 | users |
| `level_configs` | 레벨별 XP 기준 설정 | — |

---

## ERD (Mermaid erDiagram)

```mermaid
erDiagram
    users {
        uuid id PK
        string email UK
        string username UK
        string password_hash
        string google_id
        string role
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    characters {
        uuid id PK
        uuid user_id FK
        string job_class
        string skin_id
        int level
        bigint xp
        int streak_days
        date last_activity_date
        timestamp created_at
        timestamp updated_at
    }

    domains {
        uuid id PK
        uuid user_id FK
        string title
        text description
        string current_level
        string goal
        int estimated_weeks
        string status
        int total_quests
        int completed_quests
        timestamp created_at
        timestamp updated_at
    }

    quests {
        uuid id PK
        uuid domain_id FK
        uuid parent_quest_id FK
        string title
        text description
        text ai_hint
        string type
        string status
        int order_index
        int xp_reward
        int depth
        jsonb metadata
        timestamp created_at
        timestamp updated_at
    }

    submissions {
        uuid id PK
        uuid quest_id FK
        uuid user_id FK
        text content
        boolean passed
        int score
        text ai_feedback
        int xp_gained
        timestamp created_at
    }

    items {
        uuid id PK
        string name
        string description
        string rarity
        string type
        string asset_url
        jsonb stats
        boolean is_active
        timestamp created_at
    }

    inventories {
        uuid id PK
        uuid user_id FK
        uuid item_id FK
        boolean is_equipped
        string equip_slot
        timestamp acquired_at
    }

    parties {
        uuid id PK
        uuid leader_id FK
        string name
        string description
        int max_members
        string status
        timestamp created_at
    }

    party_members {
        uuid id PK
        uuid party_id FK
        uuid user_id FK
        string role
        timestamp joined_at
    }

    refresh_tokens {
        uuid id PK
        uuid user_id FK
        string token_hash UK
        boolean is_revoked
        timestamp expires_at
        timestamp created_at
    }

    level_configs {
        int level PK
        bigint xp_required
        string title
        timestamp created_at
    }

    users ||--|| characters : "has"
    users ||--o{ domains : "creates"
    users ||--o{ submissions : "submits"
    users ||--o{ inventories : "owns"
    users ||--o{ refresh_tokens : "holds"
    users ||--o{ party_members : "joins"
    domains ||--o{ quests : "contains"
    quests ||--o{ quests : "has sub-quests"
    quests ||--o{ submissions : "receives"
    items ||--o{ inventories : "stored in"
    parties ||--o{ party_members : "has"
    parties }o--|| users : "led by"
```

---

## 테이블 초안

### `users`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK, DEFAULT gen_random_uuid() | 사용자 고유 ID |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | 이메일 (로그인) |
| `username` | VARCHAR(50) | UNIQUE, NOT NULL | 표시 이름 |
| `password_hash` | VARCHAR(255) | NULLABLE | bcrypt 해시 (소셜 로그인 시 NULL) |
| `google_id` | VARCHAR(255) | UNIQUE, NULLABLE | Google OAuth ID |
| `role` | VARCHAR(20) | DEFAULT 'user' | user / admin |
| `is_active` | BOOLEAN | DEFAULT true | 계정 활성 여부 |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | 가입일 |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | 수정일 |

### `characters`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK | |
| `user_id` | UUID | FK → users.id, UNIQUE | 1:1 관계 |
| `job_class` | VARCHAR(50) | DEFAULT 'novice' | 직업 클래스 (Phase 2 활성화) |
| `skin_id` | VARCHAR(50) | NULLABLE | 스킨 식별자 |
| `level` | INTEGER | DEFAULT 1, CHECK(level >= 1) | 캐릭터 레벨 |
| `xp` | BIGINT | DEFAULT 0 | 누적 경험치 |
| `streak_days` | INTEGER | DEFAULT 0 | 연속 학습일 |
| `last_activity_date` | DATE | NULLABLE | 마지막 학습일 (streak 계산용) |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

### `domains`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK | |
| `user_id` | UUID | FK → users.id, NOT NULL | 소유자 |
| `title` | VARCHAR(200) | NOT NULL | 학습 영역명 (예: "React 배우기") |
| `description` | TEXT | NULLABLE | AI 생성 도메인 설명 |
| `current_level` | VARCHAR(500) | NULLABLE | 사용자 입력 현재 수준 |
| `goal` | VARCHAR(500) | NULLABLE | 사용자 입력 목표 |
| `estimated_weeks` | INTEGER | NULLABLE | 목표 기간 (주) |
| `status` | VARCHAR(20) | DEFAULT 'active' | active / completed / archived |
| `total_quests` | INTEGER | DEFAULT 0 | 총 퀘스트 수 (캐시) |
| `completed_quests` | INTEGER | DEFAULT 0 | 완료 퀘스트 수 (캐시) |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

### `quests`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK | |
| `domain_id` | UUID | FK → domains.id, NOT NULL | 소속 도메인 |
| `parent_quest_id` | UUID | FK → quests.id, NULLABLE | 부모 퀘스트 (NULL이면 메인 퀘스트) |
| `title` | VARCHAR(300) | NOT NULL | 퀘스트 제목 |
| `description` | TEXT | NOT NULL | 퀘스트 상세 설명 (AI 생성) |
| `ai_hint` | TEXT | NULLABLE | AI 학습 힌트/팁 |
| `type` | VARCHAR(20) | DEFAULT 'main' | main / sub |
| `status` | VARCHAR(20) | DEFAULT 'locked' | locked / available / in_progress / completed |
| `order_index` | INTEGER | NOT NULL | 형제 퀘스트 내 순서 |
| `xp_reward` | INTEGER | DEFAULT 100 | 완료 시 XP 보상 |
| `depth` | INTEGER | DEFAULT 0 | 트리 깊이 (0=메인, 1=서브) |
| `metadata` | JSONB | DEFAULT '{}' | 추가 정보 (태그, 예상 시간 등) |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |
| `updated_at` | TIMESTAMPTZ | DEFAULT NOW() | |

### `submissions`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK | |
| `quest_id` | UUID | FK → quests.id, NOT NULL | 대상 퀘스트 |
| `user_id` | UUID | FK → users.id, NOT NULL | 제출자 |
| `content` | TEXT | NOT NULL | 학습 내용 텍스트 (최소 50자) |
| `passed` | BOOLEAN | NOT NULL | AI 합격 여부 |
| `score` | INTEGER | CHECK(0~100) | AI 평가 점수 |
| `ai_feedback` | TEXT | NOT NULL | AI 피드백 메시지 |
| `xp_gained` | INTEGER | DEFAULT 0 | 이 제출로 획득한 XP |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | 제출 시각 |

### `items` (Phase 2)

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK | |
| `name` | VARCHAR(100) | NOT NULL | 아이템 이름 |
| `description` | TEXT | | 아이템 설명 |
| `rarity` | VARCHAR(20) | NOT NULL | common / rare / epic / legendary |
| `type` | VARCHAR(20) | NOT NULL | weapon / armor / accessory / cosmetic |
| `asset_url` | VARCHAR(500) | | R2 에셋 URL |
| `stats` | JSONB | DEFAULT '{}' | 스탯 보너스 (예: {"xp_bonus": 0.05}) |
| `is_active` | BOOLEAN | DEFAULT true | 활성 아이템 여부 |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |

### `refresh_tokens`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `id` | UUID | PK | |
| `user_id` | UUID | FK → users.id, NOT NULL | |
| `token_hash` | VARCHAR(255) | UNIQUE, NOT NULL | SHA-256 해시 저장 |
| `is_revoked` | BOOLEAN | DEFAULT false | 폐기 여부 |
| `expires_at` | TIMESTAMPTZ | NOT NULL | 만료 시각 |
| `created_at` | TIMESTAMPTZ | DEFAULT NOW() | |

### `level_configs`

| 컬럼 | 타입 | 제약조건 | 설명 |
|------|------|---------|------|
| `level` | INTEGER | PK | 레벨 번호 (1~100) |
| `xp_required` | BIGINT | NOT NULL | 해당 레벨 도달에 필요한 누적 XP |
| `title` | VARCHAR(100) | NOT NULL | 레벨 칭호 (예: "견습 마법사") |

**XP 공식 (초안)**: `xp_required(n) = 100 * n^1.5` (레벨 1→2: 100 XP, 레벨 10→11: 3,162 XP)

---

## 관계 설명

| 관계 | 카디널리티 | 설명 |
|------|-----------|------|
| users — characters | 1:1 | 사용자당 하나의 RPG 캐릭터 |
| users — domains | 1:N | 사용자는 여러 학습 영역 보유 |
| domains — quests | 1:N | 도메인은 여러 퀘스트 포함 |
| quests — quests | 1:N (자기참조) | 메인 퀘스트 → 서브 퀘스트 계층 구조 |
| quests — submissions | 1:N | 퀘스트당 여러 번 제출 가능 (재시도) |
| users — submissions | 1:N | 사용자의 제출 이력 |
| users — inventories | 1:N | 사용자 아이템 보유 |
| parties — party_members | 1:N | 파티 멤버십 관리 |

---

## 인덱스 전략 초안

| 테이블 | 인덱스명 | 컬럼 | 타입 | 용도 |
|--------|---------|------|------|------|
| `users` | `idx_users_email` | `email` | UNIQUE | 로그인 조회 |
| `users` | `idx_users_google_id` | `google_id` | UNIQUE | OAuth 조회 |
| `domains` | `idx_domains_user_id` | `user_id` | B-Tree | 사용자 도메인 목록 |
| `domains` | `idx_domains_status` | `(user_id, status)` | B-Tree | 활성 도메인 필터 |
| `quests` | `idx_quests_domain_id` | `domain_id` | B-Tree | 도메인의 퀘스트 목록 |
| `quests` | `idx_quests_parent_id` | `parent_quest_id` | B-Tree | 서브 퀘스트 조회 |
| `quests` | `idx_quests_status` | `(domain_id, status)` | B-Tree | 가용 퀘스트 필터 |
| `submissions` | `idx_submissions_quest_id` | `quest_id` | B-Tree | 퀘스트별 제출 이력 |
| `submissions` | `idx_submissions_user_id` | `user_id` | B-Tree | 사용자 제출 이력 |
| `submissions` | `idx_submissions_user_passed` | `(user_id, passed)` | B-Tree | 합격 이력 조회 |
| `characters` | `idx_characters_user_id` | `user_id` | UNIQUE | 사용자 캐릭터 조회 |
| `characters` | `idx_characters_xp` | `xp DESC` | B-Tree | 글로벌 랭킹 (Phase 2) |
| `refresh_tokens` | `idx_refresh_tokens_hash` | `token_hash` | UNIQUE | 토큰 검증 |
| `refresh_tokens` | `idx_refresh_tokens_user` | `(user_id, is_revoked)` | B-Tree | 활성 토큰 조회 |
| `inventories` | `idx_inventories_user_id` | `user_id` | B-Tree | 사용자 인벤토리 |

### PostgreSQL 특화 전략

- **JSONB 인덱스**: `quests.metadata`의 태그 검색이 필요하면 GIN 인덱스 추가
  ```sql
  CREATE INDEX idx_quests_metadata ON quests USING GIN (metadata);
  ```
- **파티셔닝**: `submissions` 테이블은 데이터 증가 시 `created_at` 기준 월별 파티셔닝 고려
- **Connection Pooling**: SQLAlchemy + PgBouncer (pool_size=10, max_overflow=20)
- **Read Replica**: Phase 2에서 랭킹/통계 쿼리는 Read Replica로 분리
