# 이커머스 고객 세분화와 재구매 전략

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) [![검증](https://github.com/jinwon25/ecommerce-customer-segmentation/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/jinwon25/ecommerce-customer-segmentation/actions/workflows/quality.yml)

첫 구매 뒤 고객이 언제 돌아오는지, 어떤 고객군에 매출이 집중되는지 살펴봤습니다. 쿠폰을 사용한 고객과 클릭만 한 고객도 비교해 다음 실험에서 확인할 가설을 정했습니다.

## 프로젝트 한눈에 보기

| 항목 | 내용 |
|---|---|
| 데이터 | 2019년 판매 기록 52,924행(거래 상품 단위) · 고객 1,468명 · 상품·쿠폰·마케팅·세금 정보 |
| 분석 | RFM 세분화 · 첫 구매월 코호트 · 구매 간격 · 성향점수 매칭 · A/B 테스트 설계 |
| 도구 | BigQuery Standard SQL · Python · pandas · statsmodels · Tableau 설계 |
| 산출물 | [분석 노트북](./notebooks/analysis_workbook.ipynb) · [SQL 파이프라인](./sql/README.md) · [팀 발표자료](./reports/team_project_presentation.pdf) |
| 팀과 역할 | 2025년 4인 팀에서 EDA·전처리·해석·시각화 담당(기여도 30%). 이 저장소에서 SQL·코호트·매칭·실험 설계를 구현 |

## 핵심 결론과 실행 제안

| 분석 결론 | 관측 결과 | 제안 액션 | 핵심 KPI |
|---|---|---|---|
| 매출이 상위 고객군에 집중 | 성장형·핵심 파트너가 관측 매출의 **68.3%** | 핵심 파트너는 이탈 방어, 성장형은 상향 전환 캠페인으로 분리 | 세그먼트별 재구매율·매출 유지율 |
| 첫 구매 직후 재구매가 급감 | 관측 가능한 코호트의 m1 리텐션 단순평균 **9.68%** | 첫 구매 후 30일 온보딩·두 번째 구매 유도 실험 | 30/60일 재구매율·두 번째 구매까지의 기간 |
| 현재 데이터로 가입 전환은 측정 불가 | 1,468명 중 **1,343명(91.49%)이** 서로 다른 거래ID 2개 이상 | 구매 고객 활동 단계로만 운영하고 가입·방문 이벤트를 추가 수집 | 가입→첫 구매 전환율·구매일수 |
| 쿠폰 사용군의 이후 성과가 높게 관측 | 72쌍에서 60일 재구매율 **+34.72%p**, 상품매출 **+$964.75** | 인과효과로 확정하지 않고 무작위 쿠폰 실험의 가설·효과 범위로 활용 | 증분 재구매율·증분 매출·기여이익 |

## 분석 과정과 주요 발견

### 1. RFM으로 고객가치 집중 구간을 정의

![세그먼트별 관측 매출 비중](visualizations/segment_revenue_concentration.png)

RFM의 금액 지표인 `Monetary`에는 누적 매출이 들어갑니다. 따라서 매출 비중은 각 고객군이 차지하는 규모를 나타냅니다. 캠페인 성과는 별도 실험에서 측정해야 합니다.

### 2. 첫 구매월 코호트로 CRM 개입 시점을 탐색

![첫 구매월 코호트 리텐션](visualizations/cohort_retention_heatmap.png)

첫 구매 다음 달까지 추적할 수 있었던 11개 코호트에 같은 가중치를 주어 평균을 냈습니다. 첫 주문 후 30일을 재구매 실험의 우선 구간으로 잡았습니다.

일부 코호트의 m5–m7 반등은 흥미로운 재구매·계절성 가설이지만, 한 해 데이터만으로 특정 캠페인의 효과라고 해석하지 않았습니다.

### 3. 구매 활동 단계와 획득 퍼널을 구분

![거래 고객 활동 단계](visualizations/purchase_activity_ladder.png)

고객 테이블의 1,468명 모두 거래 기록이 있었습니다. 이 차트는 구매 이력이 있는 고객이 관측 기간에 얼마나 자주 거래했는지 보여 줍니다.

또한 같은 날 여러 거래ID가 존재하므로 거래ID 수와 재구매 일수를 분리했습니다. 향후 가입일·방문·장바구니·결제 이벤트를 수집해야 실제 획득 퍼널과 단계별 전환율을 측정할 수 있습니다.

### 4. 쿠폰 관찰 결과를 다음 실험으로 연결

![쿠폰 사용 고객의 60일 결과 차이](visualizations/matched_outcome_differences.png)

![쿠폰 매칭 전후 공변량 균형](visualizations/psm_love_plot.png)

쿠폰 `Used` 고객과 `Clicked only` 고객을 1:1로 매칭한 72쌍에서는 60일 재구매율과 상품매출 모두 양의 차이가 관측됐습니다. 그러나 1,208명 처치군 중 일부만 매칭됐고, 매칭 후에도 16개 공변량 중 6개가 `|SMD| ≥ 0.1`이었습니다.

따라서 이 값을 전체 고객의 쿠폰 효과로 보고하지 않고, **누가·언제·어떤 쿠폰을 받는지 무작위화한 A/B 테스트**의 방향과 측정 지표를 정하는 탐색 근거로 사용했습니다.

## CRM 실행안

| 우선순위 | 대상과 시점 | 실행안 | 판정 기준 |
|---:|---|---|---|
| 1 | 첫 구매 후 0–30일 | 상품 연관 추천·두 번째 구매 혜택을 대조군과 비교 | 30/60일 재구매율, 주문당 기여이익 |
| 2 | 성장형 고객 | 구매주기 직전 개인화 리마인드·카테고리 추천 | 핵심 파트너 전환율, 구매 간격 단축 |
| 3 | 핵심 파트너 | 무차별 할인 대신 이탈 신호 기반 혜택·서비스 | 매출 유지율, 할인 후 기여이익, 이탈률 |
| 4 | 신규 유입 | 가입·방문·장바구니 이벤트 계측 설계 | 단계별 전환율과 이탈 지점 |

[A/B 테스트 설계](./reports/ab_test_design.md)에는 재구매율, 할인 비용을 뺀 증분 기여이익, 고객군별 효과 차이를 함께 측정하도록 명시했습니다.

## 바로 보기

- [보고서 안내와 용어 풀이](reports/README.md)
- [코호트·구매 간격 분석](./reports/cohort_retention_findings.md) · [관측 고객가치 지표](./reports/customer_value_methodology.md)
- [쿠폰 매칭 방법](./reports/psm_methodology.md) · [쿠폰 효과를 해석할 수 있는 범위](./reports/causal_identification_review.md)
- [Tableau 대시보드 설계](./tableau/dashboard_spec.md)

## 지표 정의와 해석 범위

| 지표 | 정의 | 해석 범위 |
|---|---|---|
| RFM Frequency | 고객별 `COUNT(DISTINCT 거래ID)` | 구매일수·재구매 횟수와 같지 않음 |
| 코호트 월 | 고객의 첫 거래가 발생한 달 | 실제 회원 가입월이 아님 |
| 월차 리텐션 | 첫 구매월 고객 중 월차 N에 거래한 고유 고객 비율 | 마지막 코호트는 관측기간이 짧음 |
| 관측 고객가치 | 2019년 내 고객당 누적 매출 | 미래 LTV 예측이 아님 |
| IPT | 고객의 서로 다른 구매일 사이 간격 | 같은 날 복수 거래ID는 한 구매일로 압축 |
| 매칭 차이 | 매칭된 72쌍의 평균 outcome 차이 | 모집단 ATT·확정적 인과효과가 아님 |

- 12개월 데이터만으로 미래 생애가치를 안정적으로 추정하기 어려워 `LTV` 대신 관측 누적매출·활성월·구매일수·구매 간격을 분리했습니다.
- Tableau 연결 데이터와 화면 설계는 포함하지만, 공개 워크북 URL이 없으므로 게시 완료로 표현하지 않습니다.
- 원본 데이터는 이용 조건과 개인정보 보호를 위해 저장소에 포함하지 않았습니다.

## 프로젝트 실행

공개 집계 결과와 코드·산출물의 일관성은 아래 명령으로 확인할 수 있습니다.

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell에서는 .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
make check
```

원본 데이터는 [데이콘 데이터 페이지](https://dacon.io/competitions/official/236222/data)에서 내려받을 수 있습니다. `make check`는 저장된 비식별 집계로 노트북, 테스트, Tableau용 데이터, README 차트를 확인합니다. 원본을 사용한 검증 절차와 BigQuery Standard SQL 실행 조건은 [분석 검증 안내](./reports/reproducibility.md)에 분리했습니다.

---

최진원 · [GitHub](https://github.com/jinwon25) · 2025–2026
