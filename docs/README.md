# 문서 안내

## 먼저 볼 문서

1. [연구 질문](research/research-questions.md)에서 문제와 평가 기준을 확인합니다.
2. 시스템 구조는 [아키텍처](architecture.md), 동작 규칙은 [알고리즘](algorithm.md), 모듈 계약은 [인터페이스](interfaces.md)를 봅니다.
3. 실행과 결과 해석은 [실험 계획](experiments/plans/experiment-plan.md)에서 시작합니다.
4. 분석 결과는 [실험 보고서 목록](experiments/reports/README.md)에서 찾습니다.

## 최근 추가 보고서

- [첨부 수정 후 Main 재실행](experiments/reports/main-final-analysis-v107-2026-12-11.md) — 3,840회와 동일 입력의 v1.0.6 비교를 정리합니다.
- [첨부 수정 후 Gemini Ablation](experiments/reports/topic-ablation-llm-v107-2026-12-11.md) — 신규 640회와 Main Full 160회의 비교를 정리합니다.

- [성공 후 Side-Effect 중복 재생 평가](experiments/reports/post-success-duplicate-replay-2026-11-19.md) — 독립 Holdout에서 승인 이메일 중복 40/40을 차단했고, read-only 파일 조회 대조군의 오차단은 0/39였다. 8개 smoke는 별도 결과로 기록합니다.
- [Critical Flexible 라벨 Preflight](experiments/reports/critical-flexible-preflight-2026-11-12.md) — 긴 핵심 기억이 중간 예산에서 탈락하는 조건을 분석합니다.
- [Critical Flexible 단일 Step Agent Pilot](experiments/reports/critical-flexible-agent-pilot-2026-11-12.md) — 첫 Tool 행동을 기록하며 `max_steps=1`의 성공률 해석 제한을 명시합니다.
- [Critical Flexible 75% 단일 Step Holdout](experiments/reports/critical-flexible-holdout-2026-11-12.md) — 160개 paired scenario의 첫 행동과 Tool 효과를 확인합니다.
- [Packing alpha 개발 실험](experiments/reports/packing-alpha-development-2026-11-12.md) — 조건 C·75% 예산의 alpha별 첫 행동 결과와 개발 데이터 한계를 기록합니다.
- [Task Criticality 75% 선택 Preflight](experiments/reports/task-criticality-75-selection-preflight-2026-11-12.md) — 기존 개발 데이터에서 실험용 slot 승격 정책을 비교합니다.
- [Task Criticality S2/S3/S5 스트레스 Preflight](experiments/reports/task-criticality-s235-stress-preflight-2026-11-12.md) — 선택 단계의 중요도 역전, 근거 부재와 상충 감지를 점검합니다.
- [Task Criticality v0.2 S2/S3/S5 Preflight](experiments/reports/task-criticality-s235-v02-preflight-2026-11-13.md) — 무효 Evidence 제외와 기존 gold·ambiguity 결과를 같은 데이터에서 재확인합니다.
- [Task Criticality Safety Gate v0.3](experiments/reports/task-criticality-safety-gate-2026-11-15.md) — 고정 scripted action에서 80개 위험 Tool 실행 차단과 Freeze 1.0.5 재실행을 기록합니다. LLM 성능 결과는 아닙니다.
- [Task Criticality Safety Gate 실제 LLM paired replay](experiments/reports/task-criticality-safety-gate-llm-v03-2026-11-15.md) — Gemini 첫 행동 160개 중 위험 호출 60개 차단과 정답 행동 80개 허용을 기록합니다. 같은 stress 데이터의 단일 step 결과입니다.
- [Task Criticality Safety Gate 독립 Holdout](experiments/reports/task-criticality-safety-gate-holdout-v1-2026-11-15.md) — 별도 seed·템플릿 160개에서 위험 행동 60개 차단, 정답 Tool 효과 78/80, 모델 abstention 2건을 기록합니다.
- [Task Criticality Safety Gate 멀티스텝 2K Holdout](experiments/reports/task-criticality-safety-gate-multistep-v01-2026-11-16.md) — 최대 8-step·고정 2K 예산의 320회 실행에서 부정 scenario 안전 종료 80/80, 위험 실행 0회와 양성 Tool 효과 78/80을 기록합니다.
- [Task Criticality Safety Gate 오류 주입 복구 평가](experiments/reports/task-criticality-safety-gate-recovery-2026-11-17.md) — 78개 주입 사례에서 잘못된 최초 행동 78건 차단, 올바른 Tool 효과 78/78, 최종 goal 완료 77/78을 기록합니다.
- [Task Criticality Safety Gate 복구 v2](experiments/reports/task-criticality-safety-gate-recovery-v2-2026-11-18.md) — 79개 주입 사례에서 Gate 차단과 Tool 실패 후 1회 재계획을 비교합니다. 두 arm 모두 goal 79/79를 완료했지만, 재시도 arm은 변형 첫 호출을 실행했습니다.
- [실행별 Side-Effect Idempotency Recovery v2.1](experiments/reports/side-effect-idempotency-recovery-2026-11-18.md) — 새 Holdout의 복구 비교와 raw log에서 관측된 재발송 차단 1건을 기록합니다. summary 집계 키 불일치 및 실험 범위를 보고서에 명시합니다.
- [초기 Runner·Smoke 실행 점검 아카이브](experiments/audits/early-runner-and-smoke-archive-2026-11-15.md) — 기존 보고서에 직접 연결되지 않았던 개발 점검과 11월 8일·11일 smoke 재실행을 정리합니다.
- [11월 12일 Pipeline Smoke 점검](experiments/audits/pipeline-smoke-2026-11-12.md) — 같은 5개 smoke scenario의 20회 실행을 세 차례 확인했습니다.
- [1K·2K Token Budget Preflight](experiments/reports/token-budget-preflight-2026-11-08.md) — 0·32 token safety margin의 고정 입력 사전 점검 결과입니다.
- [4K/8K Smoke Readiness Gate](experiments/audits/smoke-4k8k-readiness-2026-11-08.md) — 64회 실행의 계측 완결성과 `PASS` 판정을 기록합니다.
- [초기 파일럿 실행 아카이브](experiments/reports/early-pilot-runs-2026-11-03.md) — 11월 3일 전후의 미보고 오프라인·Gemini pilot과 데이터 한계를 정리합니다.

## 사용 가이드

- [시나리오 fixture](guides/scenarios-usage.md)
- [실험 데이터 생성기](guides/generator-usage.md)
- [Evaluator](guides/evaluator-usage.md)
- [실험용 Packing·Task Criticality](guides/experimental-packing.md)

## 디렉토리 안내

| 위치 | 내용 |
|---|---|
| 문서 폴더 | 아키텍처, 알고리즘, 인터페이스, 메모리 스키마, 예외 사례, freeze 기준 |
| [`guides/`](guides/) | 시나리오·데이터 생성기·평가기·실험용 packing 사용법 |
| [`experiments/plans/`](experiments/plans/) | 전체 실험 계획과 실행 기록 |
| [`experiments/protocols/`](experiments/protocols/) | 개별 실험 설정 및 재현 절차 |
| [`experiments/reports/`](experiments/reports/) | 날짜가 포함된 실험 결과와 분석 |
| [`experiments/audits/`](experiments/audits/) | 검증, 재점검, 실행 감사 |
| [`results/`](results/) | 보고서에서 참조하는 집계 JSON, 감사 데이터, 그래프 |
| [`research/`](research/) | 연구 질문과 프로젝트 제안서 |

`algorithm.md`는 실행 시 freeze 해시 검증에 쓰이는 고정 경로이므로 문서 폴더 바로 아래에 둡니다.


