---
sync_version: 1
translated_from_hash: 05729511676bb912d482fb416ace0611b61aba1a03038ed10605085cb647b41e
lang: ko
lang_reason: source-material
---

# co-hr

> **언어**: [English](README.md) · **한국어**
> **상태**: ⚠️ Beta — v0.1.0
> HR/노무 Multi AI Team - 대상 관할권의 노동법령 컴플라이언스(docs/countries/ 국가 프로필 참조) + HRM/HRD + 조직 설계 + 변화 관리 컨설팅

## 개요

HR/노무 Multi AI Team - 대상 관할권의 노동법령 컴플라이언스(docs/countries/ 국가 프로필 참조) + HRM/HRD + 조직 설계 + 변화 관리 컨설팅. 전체 아키텍처와 표준은 docs/context.md를 참고하세요.

## 새 소식 (2026-11)

- **템플릿 동기화 v0.31.0** (2026-11-27) — 워크스페이스 템플릿 라인에서 34개 파일 전달.
- **템플릿 동기화 v0.30.0** (2026-11-18) — 285개 파일 전달(이달 최대 전달 웨이브).
- **템플릿 동기화 v0.27.0** (2026-11-01) — 27개 파일 전달.
- **README 현재 역량 기준 갱신** (2026-11-29) — 비어 있던 12개 HR 도메인 스킬 설명 채움, 4단계 참여 방법론과 한국 공공데이터 스킬 문서화.

## 빠른 시작

이것은 워크스페이스 템플릿의 beta 변형입니다. `templates/common`에서 상속하며 변형별 맞춤 설정을 포함합니다.

### Claude Code 사용자:

자세한 지침은 `CLAUDE.md`를 참고하세요.

### Gemini CLI 사용자:

자세한 지침은 `GEMINI.md`를 참고하세요.

## 팀 미션

**미션:** HR/노무 Multi AI Team - 대상 관할권의 노동법령 컴플라이언스(docs/countries/ 국가 프로필 참조) + HRM/HRD + 조직 설계 + 변화 관리 컨설팅

**참여 방법론:** 4단계 라이프사이클 — Phase 0 인테이크 → Phase 1 조사 및 진단 → Phase 2 설계 → Phase 3 검증 및 전달.

## AI 팀 소개

당신의 파트너는 각기 고유한 역할을 가진 전문 에이전트들입니다. **프로젝트 매니저(PM)**가 유일한 진입점이며 나머지 팀을 조율합니다.

| 에이전트 | 역할 | 티어 | 모델 |
|---------|------|------|------|
| **PM** | Project Manager — workflow orchestration, dispatch, quality gates | medium | inherit |
| **career-succession-consultant** | 커리어 패스 설계, 9박스 인재 리뷰, 승계 후보군, 리더십 파이프라인(HRD) | medium | inherit |
| **change-management-partner** | 조직 개편/HR 시스템 도입 변화 관리 — 이해관계자 정렬, 저항 분석, 준비도 진단 | medium | inherit |
| **compensation-benefits-analyst** | 급여 구조, 인센티브 스킴, 복리후생 프로그램, 보상 벤치마킹 | medium | inherit |
| **data-analyst** | 인력 통계, 이직/전환율, 인건비 분석, HR 대시보드 | medium | inherit |
| **labor-compliance-analyst** | 활성 국가 프로필의 법령 체계 기준 노동법령 컴플라이언스 검토 | medium | inherit |
| **labor-relations-specialist** | 노동관계 당국 절차 대응(부당해고/부당노동행위) | medium | inherit |
| **learning-development-specialist** | 교육 시스템, 역량 모델, 커리큘럼 설계 및 운영(HRD) | medium | inherit |
| **org-design-consultant** | 조직 구조, 직무 체계, 인력 계획, 구조조정 설계 | medium | inherit |
| **performance-management-consultant** | 평가 시스템, KPI/OKR 프레임워크, 피드백·캘리브레이션 프로세스 | medium | inherit |
| **safety-health-officer** | 산업안전보건(OSH) 법령 컴플라이언스 검토 | medium | inherit |
| **talent-acquisition-specialist** | 채용 전략, 소싱 채널, 선발 프로세스, 인재 파이프라인 | medium | inherit |
| **i18n-specialist** | 로케일 구성, 로케일별 포매팅, 텍스트 레이아웃 가이던스 담당 | medium | inherit |

`agents/`에 추가로 전달된 정의: `automation-engineer`, `contract-gate-engineer`, `design-system-lead`, `public-data-analyst`(한국 공공데이터 게이트웨이 스킬 운영 — 키 설정, 엔드포인트 동작, 출처 인용).

## 역량 — 스킬 인벤토리

54개의 등록된 스킬(`skills/SKILLS.md`); 그중 12개가 co-hr 도메인 스킬, 6개는 한국 공공데이터 게이트웨이 스킬, 나머지는 공통 워크스페이스 스킬입니다.

### HR 컨설팅 도메인

| 스킬 | 하는 일 |
|------|---------|
| `labor-compliance-audit` | 활성 국가 프로필의 법령 체계별 컴플라이언스 감사 체크리스트 생성, 격차 심각도 순위 |
| `career-path-succession-planning` | 커리어 패스 아키텍처, 9박스 인재 리뷰, 승계 후보군, 이직 리스크 표식 |
| `compensation-benchmarking` | 직무 평가, 시장 벤치마킹, 급여 체계·인센티브·복리후생 설계, 급여 형평성 점검 |
| `competency-modeling` | 행동 앵커 기반 역량 정의, 숙련도 레벨링, 평가 설계 |
| `consulting-report-writing` | 맥킨지/BCG 스타일 고객 산출물 — 모든 고객 대상 리포트의 품질 기준선 |
| `hr-metrics-analysis` | 재현 가능한 HR 지표 정의, 인과 드라이버 가설, 대시보드 명세, 벤치마킹 가드레일 |
| `learning-curriculum-design` | 교육 요구 분석, 커리큘럼 아키텍처, 커크패트릭 평가 계획 |
| `org-design-framework` | 설계 원칙, 직무 체계, 시나리오별 인력 계획, 구조조정 프로세스 |
| `org-readiness-assessment` | 변화 수용 준비도 점수, 역량 격차 분석, 변화 관리 비용 추정 |
| `performance-system-design` | 평가 프레임워크 선택, 목표 캐스케이드, 평정·캘리브레이션, 보상 연계 |
| `stakeholder-alignment` | 이해관계자 매핑, 저항 분석, 영향력-관심도 우선순위, 커뮤니케이션 전략 |
| `talent-acquisition-strategy` | 수요 인테이크, 소싱 전략, 편향 완화 선발 설계, 퍼널 지표 |

### 한국 공공데이터 API 스킬

| 스킬 | 출처 |
|------|------|
| `k-dart` | 금융감독원 DART OpenAPI — 기업 공시, 재무제표 |
| `k-ecos` | 한국은행 ECOS — 기준금리, 환율, 통화량, GDP, 100대 통계지표 |
| `k-kosis` | 통계청 KOSIS — 인구, 물가지수, 거시 경제 지표 |
| `k-krx` | KRX 데이터 마켓플레이스 — KOSPI/KOSDAQ 거래, ETF/ETN, 채권, 파생상품 |
| `k-law` | 법제처 — 법령, 판례, 조례 |
| `k-opendata` | data.go.kr 통합 게이트웨이 — 하나의 키로 수십 개 정부기관 Open API |

보안, 디자인, 문서화, i18n, 라이프사이클/동기화 거버넌스 등 공통 워크스페이스 스킬도 함께 전달됩니다 — 전체 레지스트리는 `skills/SKILLS.md`를 참고하세요.

## 협업 방법

협업 방식은 품질을 극대화하고 충돌을 방지하도록 구조화되어 있습니다. 표준 워크플로는 다음과 같습니다:

### A. PM 게이트웨이

항상 요청을 시작할 때 **PM**과 먼저 대화하세요. 전문 에이전트를 직접 호출하지 마세요. PM이 요청을 분석하고 적절한 전문가를 불러옵니다.

### B. 표준 워크플로 단계

1. **팀 구성:** PM이 필요한 전문 에이전트/스킬을 생성합니다.
2. **분류:** PM이 요청을 분류하고 읽기 전용 에이전트를 병렬로 배치합니다.
3. **분석:** PM이 조사 결과를 요구사항 + 완료 기준으로 종합합니다.
4. **설계:** 아키텍트가 구현 계획 + ADR을 작성합니다.
5. **구현:** 전문가가 구현하고, PM은 실패 시 최대 3회까지 반복합니다.
6. **마무리:** PM이 결정을 기록하고 `/sync`를 실행한 뒤 PR을 엽니다.

### C. 사용 가능한 명령어

일상적인 작업은 슬래시 명령어(Claude Code 및 Gemini CLI에서 Skill로 등록됨)로 구동됩니다:

- `/sync "feat: ..."` — 전체 파이프라인: memlog → changelog → audit → commit → PR.
- `/changelog "..."` — `CHANGELOG.md`에 항목 추가.
- `/memlog "summary"` — 오늘 세션 로그에 요약 추가.
- `/meeting` — 2026-09-26부로 폐지되었습니다; 구조화된 인라인 다중 에이전트 토론은 `meeting-facilitation` 스킬을 명시적으로 호출하세요.

## 자동화 및 스크립트

스크립트는 Bun/TypeScript 기반이며 `scripts/SCRIPTS.md`에 등록됩니다. 주요 진입점(`bun run <alias>`):

- `bun run audit` — 워크스페이스 감사 게이트(`scripts/audit.ts`).
- `bun run dev-sync` — 유일한 필수 커밋/푸시/PR 경로(`scripts/dev-sync.ts`).
- `bun run qa-gate` — 랜딩 전 품질 게이트 배터리.
- `bun run test` / `test:unit` / `test:e2e` / `test:full` — `scripts/test-runner.ts` 기반 템플릿 인프라 스위트.
- `bun run agent:create|agent:list|agent:delete|agent:verify` — 에이전트 명단 관리.
- `bun run readme-lifecycle-audit` / `translate-readme` — README 라이프사이클 및 EN↔KO 패리티.

## 테스트 및 CI

- **로컬 스위트**: `bun scripts/test-runner.ts` (unit / integration / scenarios) — 러너가 CI 표면이며, 현재 프로젝트 전용 케이스는 등록되어 있지 않습니다.
- **CI** (`.github/workflows/ci.yml`): **문서 감사**(`bun scripts/audit.ts`), **의존성 감사**(취약점 스캔 + 외부 의존성 매니페스트 게이트), **시크릿 스캔**(gitleaks), **단위 테스트**(다중 OS 매트릭스). 수동 전체 실행은 `workflow_dispatch`로 가능합니다.

## 문서 지도

| 경로 | 내용 |
|------|------|
| `docs/context.md` / `docs/co-hr.context.md` | 아키텍처 SSOT — 스택, 워크플로, 에이전트 시스템 |
| `docs/engagement-orchestration.md` | 4단계 참여 오케스트레이션 |
| `docs/phase-definitions.md` | 단계 정의 |
| `docs/iso-30414-metrics-mapping.md` | ISO 30414 인적자본 보고 지표 매핑 |
| `docs/metric-dictionary-schema.md` / `.json` | HR 지표 사전 스키마 |
| `docs/countries/KR.md` | 한국 국가 프로필(지원: KR) |
| `docs/user-guide.md` / `docs/user-guide_ko.md` | 사용자 가이드(EN/KO 쌍) |
| `docs/security.md` | 보안 정책 및 보고 |
| `schemas/` | JSON 스키마: artifact, decision, evidence, graph-delta, process, RACI |
| `process/stages.yaml`, `governance/raci.yaml`, `decisions/gates.yaml` | 참여 단계, RACI, 게이트 정의(`variant.json` `process_manifest` 선언) |
| `docs/designs/`, `docs/specs/`, `docs/decisions/`, `docs/governance/` | 설계 문서, 스펙 레지스트리, 결정 기록, 거버넌스 |
| `docs/VERSION_MANIFEST.md` | 스킬/스크립트 버전 레지스트리 |

## 변형 유형

**유형**: consulting

이 변형은 HR/노무 컨설팅에 중점을 둡니다: 노동법령 컴플라이언스(관할권 국가 프로필), HRM/HRD, 조직 설계, 변화 관리.

> **⚠️ 베타 변형** — 프로덕션 용도가 아닙니다.

- **클라이언트 참여**: 0/2 (변형 거버넌스 규칙 참조)
- **베타 기간**: 0/2개월
- **추가 검증**: 대기 중

승급 기준은 워크스페이스 레벨의 `scripts/helpers/variant-governance-rules.ts`(L0)에 정의되어 있으며, 이 프로젝트의 라이프사이클 상태는 `variant.json`에서 추적됩니다.

---

*최근 갱신: 2026-11-29*

<!-- COMMON-DISCLAIMER:START sha256=f8cbf02cb27e -->
### 책임과 면책 안내

여기에서 사용하는 워크스페이스 템플릿은 도구입니다. 결과물은 의사 결정을 돕는 자료이며, 전문 자문이 아닙니다.

다음 사항의 책임은 템플릿을 도입한 개인이나 회사에 있습니다.

- 템플릿과 결과물을 사용하는 방식
- 데이터의 수집, 보관, 처리, 공유
- 적용되는 법령과 규정의 준수
- 활동에 필요한 인허가
- 결과물을 참고했는지와 관계없이 내리는 모든 결정

보증과 책임 조건은 LICENSE 파일에 있습니다.
<!-- COMMON-DISCLAIMER:END -->
