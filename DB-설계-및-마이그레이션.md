# DB 설계 및 마이그레이션

## 정규화 전략

초기에는 `players` 한 테이블에 사용자 정보, 팀 소속, 역할을 모두 담았습니다. 다팀 지원과 세밀한 권한 관리가 필요해지면서 단계적으로 분리하고 있습니다.

기존 업무·리포트 기능이 `players`를 직접 참조하므로, 한 번에 교체하지 않고 호환 트리거로 신규 테이블과 동기화하면서 검증이 끝난 경로부터 순서대로 전환합니다.

---

## 마이그레이션 흐름

| 버전 | 내용 |
|------|------|
| V25 | 접근성 감사 필드 추가 |
| V27 | 공개 테이블 RLS 감사 |
| V28 | 공개 테이블 RLS 정책 적용 |
| V29 | 관리자 기반 구조 (`admin_audit_logs`, `organization_admins`) |
| V30 | 팀 삭제 시 감사 로그 FK → `ON DELETE SET NULL` |
| V31 | `profiles`, `team_memberships`, `access_requests` 도입, 호환 트리거 설치 |
| V32 | `roles`, `permissions`, `role_permissions` — 역할·권한 분리 |
| V33 | 브리핑 저장 키를 `(team_id, week_start)`로 변경, 팀 간 덮어쓰기 차단 |
| V34 | `tasks`, `quests`, `attendance`, `accessibility`에 FK 컬럼 백필, 호환 트리거 |
| V35 | 레벨업 알림 이벤트 보존 함수 추가 |
| V36 | 민감 에이전트 데이터 서버 경로 강제 |
| V38 | 서버 전용 에이전트 테이블 RLS·권한 일괄 강화 |
| V39 | `team_modules` — 팀별 모듈 선택 |
| V40 | 명예의 전당 테이블 |
| V41 | 명예의 전당 제약 조건 |
| V42 | 명예의 전당 시즌 마감 |
| V43 | `team_memberships` → `players` 역방향 동기화 트리거 |
| V44 | players 동기화 가드 바이패스 |
| V45 | 다팀 소속 수정 |
| V46 | 시즌 베타 시드 데이터 |
| V47 | 게이미피케이션 모듈 RLS |
| V48 | `team_memberships` 정렬 순서 컬럼 |
| V49 | 구성원 정렬 무결성 |
| V50 | `task_content_items` 도입 |
| V51 | 업무 콘텐츠 캘린더 이벤트 |
| V52 | 성능 인덱스·보존 정책, 프로젝트 커스텀 필드 |
| V53 | 프로젝트별 필드 설정, 비상관 서브쿼리 RLS 최적화 |
| V54 | 프로젝트 필드 순서, 공유 레이트 리밋 |
| V55 | 이력 필드 라벨, 점수 RPC 강화 (`set_task_status`, `set_quest_done`, `attendance_check`) |
| V56 | 프로젝트 설정 핀 |
| V57 | 팀 설정 핀 |
| V58 | 핀 수정일시 |
| V59 | 필드 정의 RLS viewer 차단 |
| V60 | 프로젝트 FK 삭제 동작 수정 |
| V61 | 원자적 멤버십 연산 |
| V62 | TOTP 및 멤버 자격 증명 |

각 마이그레이션에는 `audit_*` 함수 또는 `tools/verify-v*.mjs`가 대응하며, 적용 후 `issue_count`가 모두 0인지 확인합니다.

---

## 주요 테이블

| 테이블 | 설명 |
|--------|------|
| `players` | 팀원 EXP·레벨·칭호 (레거시 기준, 호환 유지) |
| `profiles` | 인증 사용자 프로필·계정 상태 |
| `team_memberships` | 사용자-팀 N:M 소속, 기본 팀·팀별 역할 |
| `access_requests` | 신규 사용자의 팀·역할 접근 승인 요청 |
| `roles` / `permissions` / `role_permissions` | 팀 역할·세부 권한 매트릭스 |
| `teams` / `organization_admins` | 팀 생명주기·조직 관리자 |
| `admin_audit_logs` | 관리자 변경 감사 로그 |
| `tasks` | 업무 목록 (`is_plan` — 이번 주 리포트 포함 여부) |
| `projects` | 프로젝트 목록 |
| `briefings` / `briefing_tasks` | 주간 브리핑·카드 편집본 |
| `quests` | 오늘의 퀘스트 |
| `attendance` | 활동 잔디 기록 |
| `agent_*` | 알림 에이전트 설정·발송 이력·연동 정보 |
| `audit_logs` | 로그인 감사 로그 |

모든 테이블에 RLS가 활성화되어 있습니다. `service_role` 키는 서버 Route Handler와 자동화 경로에서만 사용합니다.

---

## ERD

```mermaid
erDiagram
    players ||--o{ notification_reads : "player_id"
    notifications ||--o{ notification_reads : "notification_id"
    tasks ||--o{ quests : "task_id"
    briefings ||--o{ briefing_tasks : "briefing_id"
    tasks ||--o{ briefing_tasks : "task_id"
    players ||..o{ tasks : "member(이름)"
    players ||..o{ quests : "member(이름)"
    players ||..o{ attendance : "member(이름)"
    players ||..o{ agent_member_webhooks : "email"
    players ||..o{ agent_calendar_connections : "email"
    projects ||..o{ tasks : "proj(이름)"
    projects ||..o{ accessibility : "proj(이름)"

    players {
        bigint id PK
        text name
        text email
        text role
        int exp
        int level
        text_array icons
    }
    tasks {
        bigint id PK
        text member
        text proj
        text status
        text priority
        bool is_plan
        date start_date
        date end_date
    }
    team_memberships {
        uuid id PK
        uuid profile_id FK
        text team_id FK
        text role
        text status
        bool is_default
    }
    profiles {
        uuid id PK
        uuid auth_user_id FK
        text email
        text display_name
        text account_status
    }
    roles {
        uuid id PK
        text team_id FK
        text role_key
        text name
        bool is_system
    }
```

실선(`||--o{`)은 외래키 관계, 점선(`||..o{`)은 이름 문자열로 느슨하게 연결된 관계입니다. V34 정규화가 완료되면 점선 관계가 순서대로 FK로 전환됩니다.
