# 📂 04_XAI — 모델 해석 (Explainable AI)

## 개요

앙상블 모델(Hard Voting Classifier)의 예측 결과를 SHAP으로 해석하여  
직무 스트레스 예측에 영향을 미치는 핵심 변수를 파악합니다.

---

## 📄 파일

| 파일 | 설명 |
|------|------|
| `explainable_ai.ipynb` | SHAP 기반 전체 XAI 분석 노트북 (69셀) |

---

## 🔍 분석 내용

### 1. SHAP KernelExplainer 설정
- 대상 모델: **Hard Voting Classifier**
- `X_train` 샘플 100개를 background data로 사용 (속도 최적화)
- `X_test` 샘플 50개에 대해 SHAP 값 계산

### 2. 전체 피처 영향도 시각화
- **Summary Bar Plot**: 전체 피처를 평균 SHAP 절댓값 기준 중요도 순 정렬
- **양/음 방향 구분 시각화**: 직무 스트레스를 높이는 변수 vs 낮추는 변수 구분
- Top 20 피처 집중 시각화

### 3. 통계 요약
- 총 피처 수 / 양수 SHAP 피처 수 / 음수 SHAP 피처 수
- 직무 스트레스에 가장 강하게 영향을 미치는 상위 변수 목록

### 4. 개별 샘플 예측 분석
- 특정 샘플 인덱스에 대한 피처별 SHAP 기여도 Bar chart

---

## 📦 사용 라이브러리

```
shap, pandas, numpy, matplotlib
```
