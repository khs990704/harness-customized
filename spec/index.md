# Spec → Workspace 매핑 가이드 — QuestLearn

## 문서 관계도 (Mermaid graph)

```mermaid
graph TD
    subgraph spec["spec/ — 기획 단계"]
        PRD["01_prd.md<br/>제품 요구사항 정의서"]
        ARCH["02_architecture_preview.md<br/>아키텍처 초안"]
        API["03_api_preview.md<br/>API 초안"]
        DB["04_db_preview.md<br/>DB 초안"]
        WF["05_wireframe.md<br/>화면 설계"]
        MS["06_milestones.md<br/>마일스톤"]
    end

    subgraph workspace["_workspace/ — 구현 단계"]
        W00["00_input.md<br/>사용자 입력 통합"]
        W01["01_architecture.md<br/>확정 아키텍처"]
        W02["02_api_spec.md<br/>확정 API 명세"]
        W03["03_db_schema.md<br/>확정 DB 스키마"]
        W04["04_test_plan.md<br/>테스트 계획"]
        W05["05_deploy_guide.md<br/>배포 가이드"]
        W06["06_review_report.md<br/>리뷰 보고서"]
    end

    subgraph src["src/ — 소스 코드"]
        FE["frontend/<br/>Next.js 14"]
        BE["backend/<br/>FastAPI"]
    end

    PRD -->|FR/NFR 전달| W00
    ARCH -->|기술 스택 확정| W01
    API -->|엔드포인트 상세화| W02
    DB -->|스키마 확정| W03
    WF -->|UI 구현 참조| FE
    MS -->|스프린트 계획| W00

    W01 -->|구조 기반| FE
    W01 -->|구조 기반| BE
    W02 -->|API 계약| FE
    W02 -->|API 구현| BE
    W03 -->|모델 정의| BE
    W04 -->|테스트 작성| FE
    W04 -->|테스트 작성| BE
```

---

## 에이전트별 spec/ 활용 프로토콜

### Architect (01_architecture.md, 02_api_spec.md, 03_db_schema.md 작성)

| spec/ 파일 | 활용 방법 |
|-----------|---------|
| `01_prd.md` | FR/NFR 전체 읽기 → _workspace/01_architecture.md의 기능 요구사항 섹션 채우기 |
| `02_architecture_preview.md` | 기술 스택 검증 → 확정 스택 결정 + 트레이드오프 명시 |
| `03_api_preview.md` | 엔드포인트 목록 기반 → 요청/응답 스키마 상세화 |
| `04_db_preview.md` | ERD/테이블 기반 → 인덱스 전략 + 마이그레이션 순서 확정 |
| `06_milestones.md` | Phase 순서 참조 → MVP 범위에 맞는 설계 우선순위 결정 |

**주의**: spec/의 기술 스택은 "초안"이므로 Architect가 최종 확정 권한을 가진다. 변경 시 이유를 `_workspace/01_architecture.md`에 명시한다.

---

### Frontend Developer (src/frontend/ 구현)

| spec/ 파일 | 활용 방법 |
|-----------|---------|
| `05_wireframe.md` | 페이지 목록 → Next.js App Router 라우팅 구조 결정 |
| `05_wireframe.md` | ASCII 레이아웃 → 컴포넌트 분해 (Page → Section → Widget → Atom) |
| `05_wireframe.md` | 플로우차트 → 페이지 간 네비게이션 로직 구현 |
| `05_wireframe.md` | 상태 다이어그램 → 퀘스트 상태 UI 처리 (locked/available/completed) |
| `03_api_preview.md` | SSE 스트리밍 응답 처리, 응답 타입 정의 |
| `01_prd.md` | 수락 기준 → UI 기능 완료 기준으로 활용 |

**주의**: `_workspace/02_api_spec.md` 확정 후 API 연동 시작. spec/의 API 초안은 참조용.

---

### Backend Developer (src/backend/ 구현)

| spec/ 파일 | 활용 방법 |
|-----------|---------|
| `04_db_preview.md` | 테이블 정의 → SQLAlchemy 모델 코드 생성 |
| `04_db_preview.md` | 인덱스 전략 → Alembic 마이그레이션 작성 |
| `03_api_preview.md` | 엔드포인트 목록 → FastAPI 라우터 뼈대 생성 |
| `02_architecture_preview.md` | 모듈 구조 → 디렉토리 구조 및 의존성 설계 |
| `06_milestones.md` | Phase 1 작업 목록 → 구현 우선순위 |

**주의**: `_workspace/03_db_schema.md` 확정 전까지 DB 모델 변경 가능. 확정 후에는 마이그레이션으로만 변경.

---

### QA Engineer (src/ 테스트 작성)

| spec/ 파일 | 활용 방법 |
|-----------|---------|
| `01_prd.md` | 수락 기준 → E2E 테스트 시나리오 도출 |
| `01_prd.md` | 사용자 여정 → Happy Path 테스트 케이스 작성 |
| `03_api_preview.md` | 에러 코드 → 에러 시나리오 테스트 케이스 |
| `05_wireframe.md` | 상태 다이어그램 → 경계값/예외 케이스 도출 |

**주의**: `_workspace/04_test_plan.md` 기반으로 테스트 작성. spec/은 요구사항 이해용.

---

### DevOps Engineer (인프라/CI-CD)

| spec/ 파일 | 활용 방법 |
|-----------|---------|
| `02_architecture_preview.md` | 시스템 구성도 → 인프라 리소스 목록 작성 |
| `06_milestones.md` | Phase 0 환경 셋업 → GitHub Actions, Railway 설정 |
| `01_prd.md` | NFR (가용성 99.5%, 동시 1,000명) → 인프라 스펙 결정 |

---

## spec/ → _workspace/ 승격 규칙

| 조건 | 행동 |
|------|------|
| spec/의 기술 스택이 _workspace/에서 변경될 때 | 변경 이유를 `_workspace/01_architecture.md` 상단 "변경 이력" 섹션에 기록 |
| spec/의 API 엔드포인트가 _workspace/에서 추가/삭제될 때 | `_workspace/02_api_spec.md`에 "spec/ 대비 변경사항" 섹션 추가 |
| spec/의 DB 테이블이 _workspace/에서 변경될 때 | Alembic 마이그레이션 파일에 변경 이유 주석 기록 |
| spec/의 마일스톤 범위가 줄어들 때 | `_workspace/00_input.md`에 "MVP 범위 조정" 명시 + 제외 이유 |

### 승격 체크리스트

구현 팀이 `_workspace/` 작성 시작 전 확인해야 할 항목:

- [ ] `spec/01_prd.md` 전체 읽기 완료
- [ ] P0 기능 목록 확인 및 구현 범위 동의
- [ ] `spec/02_architecture_preview.md` 기술 스택 검토 — 이견 있으면 팀 논의
- [ ] `spec/04_db_preview.md` ERD 검토 — 누락 엔티티/관계 없는지 확인
- [ ] `spec/06_milestones.md` Phase 1 작업 목록 검토 — 추가 작업 없는지 확인
- [ ] 모든 이견 해소 후 `_workspace/00_input.md` 작성 시작

---

## 문서 버전 관리

| 문서 | 현재 버전 | 최종 수정일 | 상태 |
|------|---------|-----------|------|
| `spec/01_prd.md` | v1.0 | 2026-04-06 | 확정 |
| `spec/02_architecture_preview.md` | v1.0 | 2026-04-06 | 초안 |
| `spec/03_api_preview.md` | v1.0 | 2026-04-06 | 초안 |
| `spec/04_db_preview.md` | v1.0 | 2026-04-06 | 초안 |
| `spec/05_wireframe.md` | v1.0 | 2026-04-06 | 초안 |
| `spec/06_milestones.md` | v1.0 | 2026-04-06 | 확정 |

**상태 정의**:
- **초안**: 구현 시 변경 가능, 팀 검토 필요
- **확정**: 변경 시 팀 전체 동의 필요, 변경 이력 기록 필수
- **폐기**: 더 이상 유효하지 않음, _workspace/ 문서로 대체됨
