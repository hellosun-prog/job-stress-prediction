# 💼 직무 스트레스 예측 모델 (Occupational Stress Prediction)

> 직무 스트레스, 직무 만족도, 직무 성과 설문 데이터를 기반으로  
> 직장인의 직무 스트레스 수준을 예측하는 머신러닝 팀 프로젝트

---

## 🔗 Repository

[https://github.com/hellosun-prog/main_repo](https://github.com/hellosun-prog/main_repo)

---

## 🛠 Tech Stack

| 분류 | 기술 |
|------|------|
| 언어 | Python |
| 모델 | GaussianNB, DecisionTree, RandomForest, AdaBoost, LogisticRegression, SVM, KNN, XGBoost, LightGBM |
| 앙상블 | Hard/Soft Voting Classifier |
| 피처 선택 | ANOVA F-test, RFECV |
| 하이퍼파라미터 튜닝 | RandomizedSearchCV |
| 모델 해석 | SHAP (KernelExplainer) |
| 데이터 처리 | Pandas, NumPy, Scikit-learn |
| 시각화 | Matplotlib, Seaborn |

---

## 📊 데이터

| 항목 | 내용 |
|------|------|
| 파일 | `DATA/dataset.csv` |
| 타겟 변수 | `Occupational_Stress_Target` (이진 분류: 고스트레스 / 저스트레스) |
| 주요 피쳐 | OS (직무 스트레스, 41항목), JS (직무 만족도, 36항목), JP (직무 성과, 6항목), 인구통계 변수 |
| 코드북 | `DATA/codebook.xlsx`, `DATA/codebook_kor.xlsx` |

---

## ✨ 주요 내용

### 📊 1. EDA
- 인구통계 변수 (연령, 종교, 민족, 혼인 상태 등) 분포 시각화
- 직무 스트레스 / 직무 만족도 / 직무 성과 항목별 분포 분석
- 카테고리별 문항 그룹 시각화

### 🔧 2. 데이터 전처리
- 직무 스트레스 합산 점수 생성 → 이진 타겟 변환
- 역코딩 (JS, JP 일부 항목 긍/부정 방향 통일)
- MinMaxScaler 정규화
- 이상치 처리 (IQR 기반 → 평균값 대체)
- Train/Test 8:2 분할 (Stratified)

### 🤖 3. 모델링 (3가지 피처 선택 전략)
| 파일 | 피처 선택 방법 |
|------|--------------|
| `feature_selection_anova.ipynb` | Zero Variance 제거 → ANOVA F-test → RFECV (두 방법 각각) |
| `feature_selection_combine.ipynb` | ANOVA + RFECV 결합 (합집합 피처) |
| `ensemble_model.ipynb` | 최적 피처 선택 후 앙상블 모델 구성 |

- RandomizedSearchCV로 9개 모델 하이퍼파라미터 최적화
- Hard Voting / Soft Voting 앙상블 비교

### 🔍 4. XAI (Explainable AI)
- SHAP KernelExplainer로 Hard Voting 모델 해석
- Summary Plot (전체 피처 영향도)
- Bar Plot (피처 중요도 순위)
- 개별 샘플 예측 분석

---

## 📁 프로젝트 구조

```
main_repo/
├── 01_EDA/
│   └── eda.ipynb                         # 탐색적 데이터 분석
├── 02_preprocessing/
│   └── preprocessing.ipynb               # 전처리 파이프라인
├── 03_modeling/
│   ├── feature_selection_anova.ipynb     # ANOVA / RFECV 피처 선택
│   ├── feature_selection_combine.ipynb   # 결합 피처 선택
│   └── ensemble_model.ipynb              # 앙상블 모델 학습 및 평가
├── 04_XAI/
│   └── explainable_ai.ipynb              # SHAP 기반 모델 해석
├── final_model.ipynb                     # 최종 통합 코드
├── DATA/
│   ├── dataset.csv                       # 원본 데이터
│   ├── codebook.xlsx                     # 변수 설명 (영문)
│   ├── codebook_kor.xlsx                 # 변수 설명 (한글)
│   └── 데이터 정의서.docx
└── README.md
```

---

## 🚀 실행 방법

### 1. 의존성 설치

```bash
pip install pandas numpy scikit-learn xgboost lightgbm shap matplotlib seaborn
```

### 2. 실행 순서

```
01_EDA/eda.ipynb
        ↓
02_preprocessing/preprocessing.ipynb
        ↓
03_modeling/feature_selection_anova.ipynb
03_modeling/feature_selection_combine.ipynb
        ↓
03_modeling/ensemble_model.ipynb
        ↓
04_XAI/explainable_ai.ipynb
```

> 데이터 파일(`DATA/dataset.csv`)은 레포에 포함되어 있어 별도 다운로드 없이 바로 실행 가능합니다.
