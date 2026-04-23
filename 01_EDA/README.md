# 📂 01_EDA — 탐색적 데이터 분석

## 개요

원본 데이터의 구조와 분포를 파악하는 탐색적 분석(EDA) 단계입니다.

---

## 📄 파일

| 파일 | 설명 |
|------|------|
| `eda.ipynb` | 전체 EDA 노트북 (14셀) |

---

## 🔍 분석 내용

### 1. 데이터 기본 정보
- `df.info()`, `df.describe()`로 변수 타입 및 기초 통계량 확인
- 변수 유형별 분류 (명목형 / 순서형)

### 2. 인구통계 변수 분포 (명목형)
Bar chart + Pie chart로 분포 시각화
- 연령대, 종교, 민족, 혼인 상태, 결혼 기간, 자녀 수
- 학력, 고용 형태, 근무 기간, 가구 소득

### 3. 직무 스트레스 항목별 분포 (순서형)
카테고리별 문항 그룹핑 후 분포 시각화
- **Demand** (OS1~8): 업무 요구도
- **Control** (OS9~14): 업무 자율성
- **Manager Support** (OS15~): 관리자 지원

### 4. 직무 만족도 항목별 분포
- **Pay** (JS1~4), **Promotion** (JS5~8), **Supervision** (JS9~12)
- **Fringe Benefits**, **Contingent Rewards**, **Operating Procedures**
- **Coworkers**, **Nature of Work**, **Communication**

### 5. 직무 성과 항목별 분포
- **Completing Work** (JP1~3)
- **Avoiding Distraction** (JP4~6)

---

## 📦 사용 라이브러리

```
pandas, numpy, matplotlib, seaborn
```
