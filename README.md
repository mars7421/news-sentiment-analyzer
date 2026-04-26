# 📊 News Sentiment Analysis Project

## 🧭 프로젝트 개요

본 프로젝트에서는 영화 리뷰(NSMC) 데이터를 활용해 머신러닝 기반 감성 분석 모델을 학습하고,  
이를 실제 네이버 뉴스 데이터에 적용하여 도메인 차이에 따른 성능 변화와 한계를 분석하였다.  
  
또한 뉴스 데이터 크롤링을 통해  
텍스트 수집 → 전처리 → 모델 적용까지의 흐름을 하나의 파이프라인으로 구성한다.  
  
---
  
## 🎯 프로젝트 목표

- 텍스트 기반 감성 분석 모델 구축
- TF-IDF 기반 NLP 파이프라인 이해
- feature engineering에 따른 성능 변화 분석
- 다양한 머신러닝 모델 비교
- 도메인 차이에 따른 일반화 성능 평가  
  
---
  
## 📚 데이터 구성

### 📌 학습 데이터 (NSMC)

- 네이버 영화 리뷰 감성 데이터
- Train: 150,000
- Test: 50,000
- Label: 0 (부정), 1 (긍정)

### 📌 적용 데이터 (뉴스)

- 네이버 뉴스 금융 섹션 크롤링 데이터
- title + content 결합
- 상위 약 10개 기사 사용
  
---
  
## 🛠️ 기술 스택

- Python
- Pandas
- Requests
- BeautifulSoup
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression
- Naive Bayes
- SGD Classifier
  
---
  
## ⚙️ 전체 수행 과정

### 1️⃣ 뉴스 데이터 수집 (크롤링)

- requests + BeautifulSoup 사용
- 네이버 뉴스 금융 섹션 크롤링
- 기사 제목 및 본문 추출

---

### 2️⃣ 데이터 전처리

- HTML 태그 제거
- title + content 결합
- 결측값 제거

```python
df['text'] = df['title'].fillna('') + " " + df['content'].fillna('')
```
  
---
  
### 3️⃣ 텍스트 벡터화 (TF-IDF)

```python
TfidfVectorizer(max_features=5000)
```
  
---
  
## 4️⃣ 모델 학습

- Logistic Regression (baseline + tuned)
- Naive Bayes
- SGD Classifier
  
---
  
## 5️⃣ 하이퍼파라미터 실험

### 📌 max_features 변화 실험

- TF-IDF feature 개수 증가에 따른 성능 변화 확인  

### 📌 n-gram 적용 실험

- (1,2) n-gram 적용 후 성능 변화 확인  

### 📌 short text 제거 실험

- 짧은 문장 제거 후 성능 변화 확인  

### 📌 Logistic Regression C 값 튜닝

- regularization strength 변화에 따른 성능 비교  
  
---
  
## 📈 주요 실험 결과

## 📈 주요 실험 결과

| 실험 | 설정 | Accuracy | 특징 |
|------|------|----------|------|
| Baseline | TF-IDF (5000) | 0.778 | 기준 모델 |
| Feature 확장 | max_features 증가 | 0.792 → 0.803 | feature 증가에 따라 성능 상승 |
| n-gram | (1,2) | 0.775 | baseline 대비 성능 감소 |
| n-gram + 확장 | 20000 | 0.801 | feature 확장 시 성능 개선 |
| **최적 모델** | **C=1** | **0.8036** | **최종 선택** |
  
---
  
## 🤖 모델 비교

| Model | Accuracy | Note |
|------|----------|------|
| Naive Bayes | ~0.79 | 빠르지만 표현력 제한 |
| SGD Classifier(Base) | ~0.78 | 속도 빠르나 성능 낮음 |
| SGD Classifier(Tuned) | ~0.78 | 튜닝 효과 제한적 |
| **Logistic Regression** | **0.80+** | **BEST performance** |
  
➡️ **최종 모델: Logistic Regression**  
  
---
  
## 📰 뉴스 데이터 적용 결과

- 대부분 긍정으로 분류되는 경향
- 감성 분포 편향 발생
  
---
  
## 🔍 원인 분석

- 학습 데이터(NSMC) vs 뉴스 데이터 도메인 차이
- 학습 데이터(NSMC) vs 뉴스 데이터 표현 방식 차이
- 뉴스는 감정 표현이 간접적
- 중립 데이터 부재
- 학습 데이터 대비 적용 데이터(뉴스) 수 부족
  
---
  
## 🧠 핵심 인사이트

- 모델 성능은 알고리즘보다 데이터 특성에 크게 의존
- feature engineering 효과는 일정 수준 이후 감소
- 도메인 차이가 성능에 가장 큰 영향
  
---
  
## 🔮 향후 개선 방향

- 뉴스 데이터 대규모 자동 수집 파이프라인 구축
- 3-class 감성 (긍정/부정/중립) 확장
- BERT / Word2Vec 기반 모델 고도화
- 실시간 뉴스 감성 대시보드 구축
  
---
  
## 🏁 결론

본 프로젝트에서는 TF-IDF 기반 감성 분석 모델을 구축하고,  
다양한 설정 실험과 모델 비교를 통해 성능을 개선하였다.  
  
최종적으로 Logistic Regression이 가장 안정적인 성능을 보였으며,  
하이퍼파라미터 튜닝을 통해 추가적인 성능 향상이 가능함을 확인하였다.  
  
또한 뉴스 데이터에 적용하는 과정에서  
데이터 수와 도메인 차이에 따른 성능 한계를 확인할 수 있었다.  
  
이를 통해 감성 분석에서 중요한 요소는  
모델뿐 아니라 데이터 수와 도메인 차이라는 것을 확인하였다.  
  
---
  
## 🚀 실행 방법 (Notebook 기반)

**👉 반드시 노트북 셀 위에서부터 순차 실행**  
  
### 1️⃣ 저장소 클론

```python
git clone https://github.com/mars7421/news-sentiment-analysis.git
cd news-sentiment-analysis
```
  
---
  
### 2️⃣ 가상환경 설정 (권장)

```python
python -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows 
```
  
---
  
### 3️⃣ 라이브러리 설치

```python
pip install -r requirements.txt 
```
  
---
  
### 4️⃣ 데이터 준비

/data
 ├─ ratings_train.txt
 └─ ratings_test.txt
  
--- 
  
### 5️⃣ Jupyter Notebook 실행

```python
jupyter notebook
```
