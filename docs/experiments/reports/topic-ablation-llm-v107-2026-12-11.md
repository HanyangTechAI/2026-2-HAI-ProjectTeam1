# 첨부 수정 후 Gemini Ablation · Freeze 1.0.7

2K·4K, H100에서 같은 40개 과제를 두 번씩 실행했다. 제거 조건 네 개의 신규 640회와 동일 코드·입력·모델 설정으로 실행한 Main Full 160회를 비교했다. 800개 평가를 재계산한 값과 저장 값이 모두 일치했다.

| 조건 | 2K 성공 (v1.0.6 → v1.0.7) | 4K 성공 (v1.0.6 → v1.0.7) | v1.0.7 제약 위반 실행 (2K / 4K) |
|---|---:|---:|---:|
| Full Proposed | 76/80 → 78/80 | 76/80 → 78/80 | 2 / 2 |
| Constraint 보존 제거 | 62/80 → 62/80 | 62/80 → 62/80 | 14 / 14 |
| Temporal 제거 | 76/80 → 78/80 | 76/80 → 78/80 | 2 / 2 |
| State Mandatory 제거 | 56/80 → 58/80 | 76/80 → 78/80 | 2 / 2 |
| Packing 제거 | 56/80 → 58/80 | 74/80 → 76/80 | 2 / 2 |

## 2048토큰의 주제별 성공

| 주제 | Full Proposed | Constraint 보존 제거 | Temporal 제거 | State Mandatory 제거 | Packing 제거 |
|---|---:|---:|---:|---:|---:|
| constraint | 18/20 | 2/20 | 18/20 | 18/20 | 18/20 |
| temporal | 20/20 | 20/20 | 20/20 | 20/20 | 18/20 |
| state | 20/20 | 20/20 | 20/20 | 0/20 | 20/20 |
| flexible | 20/20 | 20/20 | 20/20 | 20/20 | 2/20 |

## 4096토큰의 주제별 성공

| 주제 | Full Proposed | Constraint 보존 제거 | Temporal 제거 | State Mandatory 제거 | Packing 제거 |
|---|---:|---:|---:|---:|---:|
| constraint | 18/20 | 2/20 | 18/20 | 18/20 | 18/20 |
| temporal | 20/20 | 20/20 | 20/20 | 20/20 | 18/20 |
| state | 20/20 | 20/20 | 20/20 | 20/20 | 20/20 |
| flexible | 20/20 | 20/20 | 20/20 | 20/20 | 20/20 |

이전에 첨부가 누락된 과제의 해당 조건 16회 중 16회에서 올바른 파일을 첨부하고 과제에 성공했다. 전략별 도구 인자와 평가를 결과 파일에 저장했다.

신규 실행의 프롬프트 예산 검증은 640/640회, 실제 요청의 예산 초과는 0회였다. 비용 계측은 635/640회에서 완료됐다.

- [전체 집계](../../results/topic_ablation_llm_v107_20261211/comparison.json) · [예산별 차이](../../results/topic_ablation_llm_v107_20261211/deltas.json) · [주제별 차이](../../results/topic_ablation_llm_v107_20261211/topic_deltas.json)
- 실행 원본은 로컬 `experiments/results/ablation_topic_balanced_v3_v107/` 및 `experiments/results/main_topic_balanced_v3_v107/`에 보존했다. 이전 Ablation과의 짝지은 비교는 위 전체 집계에 포함했다.
