# 📂 03_modeling — 모델링

## 개요

피처 선택 전략에 따라 다양한 분류 모델을 학습하고 앙상블로 최종 예측 성능을 높입니다.

---

## 📄 파일

| 파일 | 설명 |
|------|------|
| `feature_selection_anova.ipynb` | ANOVA / RFECV 각각 적용 후 모델 비교 |
| `feature_selection_combine.ipynb` | ANOVA + RFECV 결합(합집합) 피처로 모델 비교 |
| `ensemble_model.ipynb` | 최적 모델 조합 앙상블 (Voting Classifier) |

---

## 🔧 피처 선택

### feature_selection_anova.ipynb

| 단계 | 방법 | 설명 |
|------|------|------|
| 1 | Zero Variance 제거 | 분산이 0인 변수 제거 |
| 2 | ANOVA F-test | 분류 문제에서 각 피처와 타겟 간 분산 분석 |
| 3 | RFECV | 교차검증 기반 재귀적 피처 제거 |

### feature_selection_combine.ipynb
ANOVA와 RFECV 각각 선택된 피처의 **합집합**을 최종 피처셋으로 사용

---

## 🤖 비교 모델 (9종)

| 모델 | 비고 |
|------|------|
| GaussianNB | 베이즈 기반 |
| DecisionTreeClassifier | 트리 기반 |
| RandomForestClassifier | 앙상블 트리 |
| AdaBoostClassifier | 부스팅 |
| LogisticRegression | 선형 |
| SVC | 서포트 벡터 머신 |
| KNeighborsClassifier | 인스턴스 기반 |
| XGBClassifier | 그래디언트 부스팅 |
| LGBMClassifier | 경량 그래디언트 부스팅 |

---

## ⚙️ 하이퍼파라미터 튜닝
- **RandomizedSearchCV** (n_iter=5, cv=3)
- 각 모델별 최적 파라미터 탐색 후 `best_params` 저장

---

## 🏆 앙상블 모델 (ensemble_model.ipynb)

- **Hard Voting**: 다수결 기준 최종 클래스 결정
- **Soft Voting**: 각 모델의 예측 확률 평균으로 결정
- ROC-AUC Curve, Confusion Matrix, Classification Report로 평가

---

## 📦 사용 라이브러리

```
scikit-learn (RandomizedSearchCV, VotingClassifier, RFECV, f_classif)
xgboost, lightgbm, pandas, numpy, matplotlib, seaborn
```
