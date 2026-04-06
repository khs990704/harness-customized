# Fullstack Web App Harness

아이디어 구체화부터 사전 기획, 설계, 프론트엔드, 백엔드, 테스트, 배포까지 이어지는 `.claude` 기반 웹앱 개발 하네스입니다.

현재 이 저장소는 실제 앱 소스코드보다, Claude Code가 작업을 진행할 수 있도록 에이전트와 스킬을 구성한 템플릿에 가깝습니다.

## 핵심 흐름

```text
idea.md
  → /idea_miner
  → idea_inquiry.md
  → /spec_check
  → spec/
  → /fullstack-webapp
  → _workspace/ + src/
```

- `idea_miner`: 짧은 아이디어를 질문 기반으로 구체화
- `spec_check`: 구현 전 PRD, 아키텍처 초안, API/DB 초안, 와이어프레임 등 생성
- `fullstack-webapp`: 메인 구현 파이프라인

입력이 충분히 구체적이면 `/fullstack-webapp`만 바로 호출해도 됩니다.

## 주요 구성

- `.claude/agents/architect.md`
  아이디어 구조화와 시스템 설계를 담당합니다.
- `.claude/agents/frontend-dev.md`
  Next.js/React 프론트엔드를 담당합니다.
- `.claude/agents/backend-dev.md`
  API, DB, 인증, 비즈니스 로직을 담당합니다.
- `.claude/agents/qa-engineer.md`
  테스트 전략과 리뷰를 담당합니다.
- `.claude/agents/devops-engineer.md`
  배포, CI/CD, 인프라 구성을 담당합니다.

## 주요 산출물

- `idea.md`
  초기 아이디어 메모
- `idea_inquiry.md`
  질문/답변 기반 아이디어 구체화 문서
- `spec/`
  사전 기획 문서 모음
- `_workspace/`
  구현용 확정 설계 문서 모음
- `src/`
  실제 애플리케이션 코드

## 현재 예시 상태

- `idea.md`와 `idea_inquiry.md`가 존재합니다.
- `spec/` 폴더에 PRD, 아키텍처 초안, API 초안, DB 초안, 와이어프레임, 마일스톤 문서가 생성되어 있습니다.
- 이후 `/fullstack-webapp` 호출 시 `architect`가 `spec/`를 먼저 검토하고, 충분할 때만 `_workspace/`와 구현 단계로 진행하도록 설정되어 있습니다.
