# 📂 02_preprocessing — 데이터 전처리

## 개요

원본 데이터를 모델 학습에 적합한 형태로 가공하는 전처리 파이프라인입니다.

---

## 📄 파일

| 파일 | 설명 |
|------|------|
| `preprocessing.ipynb` | 전체 전처리 과정 노트북 (16셀) |

---

## 🔧 전처리 단계

### 1. 타겟 변수 생성
직무 스트레스 41개 항목 합산 → 중앙값 기준 이진 분류
- `Occupational_Stress_Target` = 0 (저스트레스) / 1 (고스트레스)

### 2. 원문항 삭제
합산에 사용한 개별 OS 항목(OS1~OS41) 제거 → 타겟 정보 누수 방지

### 3. 역코딩 (Reverse Coding)
부정적으로 서술된 JS, JP 항목을 긍정 방향으로 통일
- 5점 척도 역코딩 (`1↔5`, `2↔4`, `3=3`)
- 대상: `JS2`, `JS3`, `JS5`, `JS10`, `JS11`, `JS13`, `JS16`, `JS18~21`, `JS23~24`, `JS26`, `JS28~29`, `JS34~36`, `JP4~6`

### 4. Train / Test 분할
- 비율: 8:2 (Stratified)
- `random_state=42`

### 5. 정규화 (MinMaxScaler)
Train 기준으로 fit → Test에 transform 적용

### 6. 이상치 처리
- IQR 방법으로 이상치 탐지
- 이상치 값을 해당 컬럼 **평균값으로 대체**

---

## 📤 출력

전처리 완료된 `X_train`, `X_test`, `y_train`, `y_test`  
→ `03_modeling/` 폴더의 모델 학습에서 동일한 전처리 로직 사용

---

## 📦 사용 라이브러리

```
pandas, numpy, scikit-learn (MinMaxScaler, train_test_split), matplotlib
```
