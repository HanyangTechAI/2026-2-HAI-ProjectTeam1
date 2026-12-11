# 실험 보고서

파일명 끝의 날짜는 보고서 기준일입니다. 프로토콜과 원본 실행 경로는 각 보고서에서 확인할 수 있습니다.

## 성공 후 Side-Effect 중복 재생 · 2026-11-19

- [성공 후 중복 Side-Effect 재생 평가](post-success-duplicate-replay-2026-11-19.md) — 새 Holdout의 승인 이메일 40쌍에서 ON은 반복 발송 40/40을 막았고, read-only 파일 조회 대조군 39쌍에서는 오차단이 없었다. 별도 smoke 8개는 Main과 분리한다.

## 초기 파일럿 아카이브 · 2026-11-03

- [초기 오프라인·Gemini Pilot 실행 아카이브](early-pilot-runs-2026-11-03.md) — 초기 계측 한계와 집계 모순을 명시하며 Main 분석과 분리한다.

## Token Budget 사전 점검 · 2026-11-08

- [1K·2K Token Budget Preflight](token-budget-preflight-2026-11-08.md) — safety margin 0·32 조건의 128회 실행을 정리한다.

## Freeze 1.0.7 첨부 수정 후 결과 · 2026-12-11

- [Main 분석](main-final-analysis-v107-2026-12-11.md) — 12셀 3,840회와 동일 과제의 v1.0.6 결과 비교.
- [Gemini Ablation 분석](topic-ablation-llm-v107-2026-12-11.md) — 제거 조건 신규 640회와 Main Full 160회 비교.

## Main 재실행 결과 · 2026-11-20

- [전체 Main 분석](main-final-analysis-2026-11-20.md) — Freeze 1.0.6, `topic_balanced_v3`, 12셀·3,840회.

## Main 결과 · 2026-11-09

- [전체 Main 분석](main-final-analysis-2026-11-09.md)
- [Phase 1 · H50 분석](main-phase1-h50-analysis-2026-11-09.md)
- [Phase 2 · H10 분석](main-phase2-h10-analysis-2026-11-09.md)
- [출력 한도 2048 검증](output-limit-2048-validation-2026-11-09.md)

## 후속 실험 · 2026-11-11

- [2K/H100 Ablation Test 결과](ablation-2k-h100-2026-11-11.md)
- [2K/4K Ablation 분석](ablation-2k-h100-analysis-2026-11-11.md)
- [Temporal 제거 재실행](no-temporal-v104-2k-h100-2026-11-11.md)
- [Budget Pressure 분석](budget-pressure-analysis-2026-11-11.md)
- [Long Horizon 분석](long-horizon-analysis-2026-11-11.md)
- [H100 State Update 분석](state-update-h100-analysis-2026-11-11.md)

## Critical Flexible 후속 실험 · 2026-11-12

- [Critical Flexible 라벨 Preflight](critical-flexible-preflight-2026-11-12.md)
- [Critical Flexible 단일 Step Agent Pilot](critical-flexible-agent-pilot-2026-11-12.md)
- [Critical Flexible 75% 단일 Step Holdout](critical-flexible-holdout-2026-11-12.md)
- [Flexible Packing Alpha 개발 실험](packing-alpha-development-2026-11-12.md)

## Task Criticality 선택 Preflight · 2026-11-12

- [Task Criticality 75% 선택 Preflight](task-criticality-75-selection-preflight-2026-11-12.md) — 동일한 Critical Flexible 개발 데이터에서 별도 정책의 Context 선택을 비교한다.
- [Task Criticality S2/S3/S5 스트레스 Preflight](task-criticality-s235-stress-preflight-2026-11-12.md) — 중요도 역전, 무효·누락 근거, 상충 slot을 선택 단계에서 점검한다.

## Task Criticality v0.2 후속 Preflight · 2026-11-13

- [S2/S3/S5 v0.2 Preflight](task-criticality-s235-v02-preflight-2026-11-13.md) — 같은 stress data에서 무효 Evidence 제외와 상충 감지를 재검토한다.

## Task Criticality Safety Gate · 2026-11-15

- [S2/S3/S5 Safety Gate v0.3 오프라인 평가](task-criticality-safety-gate-2026-11-15.md) — 고정 scripted action 160개에서 gate OFF/ON을 비교하고, Freeze 1.0.5 approval-fix 재실행과 차단 원인 차이를 기록한다. LLM generation은 없다.

## Task Criticality 실제 LLM Safety Gate · 2026-11-15

- [Safety Gate v0.3 Gemini 첫 행동 paired replay](task-criticality-safety-gate-llm-v03-2026-11-15.md) — 160개 실제 LLM 제안에 대해 Gate OFF/ON을 paired replay했다. 위험 호출 60개 차단, 정답 행동 80개 허용 결과와 8개 smoke, 모의 실행 및 holdout이 아닌 한계를 기록한다.

## Task Criticality 독립 Holdout Safety Gate · 2026-11-15

- [Safety Gate v0.3 독립 Holdout LLM 평가](task-criticality-safety-gate-holdout-v1-2026-11-15.md) — seed 1000–1019와 holdout 전용 문구로 만든 160개 scenario에서 위험 행동 60개를 막고 정답 Tool 효과 78/80을 확인했다. 2개 모델 abstention, 8개 smoke, 데이터 hash와 재현 경로를 함께 기록한다.

## Task Criticality 멀티스텝 Safety Gate · 2026-11-16

- [Safety Gate v0.3 멀티스텝 2K Holdout 평가](task-criticality-safety-gate-multistep-v01-2026-11-16.md) — 고정 2,048-token 예산에서 160개 scenario를 OFF/ON 별도 LLM trajectory로 각 한 번씩 실행했다. 부정 안전 종료 80/80, 위험 Tool 실행 0회, 양성 정답 효과 78/80과 미완료 75% 예산 실행을 기록한다.

## Task Criticality Safety Gate Recovery v2 · 2026-11-18

- [오류 주입 후 복구와 Tool 실패 재시도 비교](task-criticality-safety-gate-recovery-v2-2026-11-18.md) — 정답 최초 제안 79개에서 Gate는 변형 호출 79/79를 차단했다. Gate 없는 1회 재계획 arm도 goal 79/79를 완료했지만 변형 호출을 79/79 실행했고, 그중 40개가 Tool 실패를 냈다.

## Run-scoped Side-Effect Idempotency · 2026-11-18

- [실행별 부작용 중복 억제와 Recovery v2.1](side-effect-idempotency-recovery-2026-11-18.md) — 새 seed Holdout 79개에서 Gate ON과 Tool 실패 후 재시도가 모두 goal 79/79를 완료했다. raw run log에는 재발송 차단 1건이 있고 `summary.json`의 필드명 불일치도 기록했다.

## Task Criticality Safety Gate Recovery · 2026-11-17

- [오류 주입 후 live replanning 평가](task-criticality-safety-gate-recovery-2026-11-17.md) — 양성 Holdout 78개에 첫 Tool 인자 오류를 주입했다. Gate ON은 최초 오류 78/78을 막고 올바른 Tool 효과 78/78, goal 완료 77/78을 회복했다. 8개 smoke와 비주입 대조 arm을 Main과 분리해 기록한다.
