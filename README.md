# 안녕하세요, AI 장인영입니다 👋

> **심리학의 시선으로 사람과 현상을 이해하고, 데이터와 시계열 분석으로 근거 있는 인사이트를 찾습니다.**

데이터를 단순히 요약하는 데 그치지 않고 **문제 정의 → 품질 점검·정제 → 통제 비교 및 시계열 분석 → 시각화·앱 구현**까지, 근거가 분명하고 누구나 이해하기 쉬운 결과물로 정리하는 과정을 중요하게 생각합니다.

---

### 🛠 Tech Stack

**Data & Database**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Parquet](https://img.shields.io/badge/PyArrow%20%2F%20Parquet-2E7D32?style=flat-square)

**Visualization & Dashboard**  
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)

**Workflow & AI Automation**  
![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter%20%2F%20Colab-F37626?style=flat-square&logo=jupyter&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square)
![Git](https://img.shields.io/badge/Git%20%2F%20GitHub-181717?style=flat-square&logo=github&logoColor=white)

---

### 📂 Featured Projects

| 프로젝트 | 핵심 주제 & 방법론 | 주요 결과 |
| --- | --- | --- |
| **[adbe-timeseries-eda](https://github.com/justinjang123/adbe-timeseries-eda)** | **Adobe(ADBE) 10년 펀더멘탈 괴리 & 증권사 목표주가 시차 EDA**<br>`SEC EDGAR` + `Yahoo Finance` (2,500거래일, 누수 없는 `backward` 병합) | 최고점 대비 매출(+72%)·EPS(+96%) 성장 및 최근 성장률 재반등에도 PER 8.8배로 역행하는 괴리 확인 · 20일 변화율 시차 분석으로 목표주가의 약 10거래일 후행성 규명 (`r=0.446`) |
| **[incheon-airport-fsc-lcc-eda](https://github.com/justinjang123/incheon-airport-fsc-lcc-eda)** | **인천국제공항 국적 FSC vs LCC 노선 통제 EDA**<br>인천국제공항공사 실측 데이터 (공통 취항 35개 공항 교란 통제) | 장거리 노선 편향을 통제한 동일 도착지 기준에서도 FSC의 편당 승객·1인당 수하물·환승률·벨리카고 우위 유지 여부와 예외 노선 구조 분석 |
| **[eda-timeseries-study](https://github.com/justinjang123/eda-timeseries-study)** | **시계열 · 제조 · 음원 탐색적 데이터 분석(EDA) 아카이브**<br>서울 공공자전거 시계열 · 강판 결함(Steel Plates) · Spotify 트랙 | 시간대·요일 반복 패턴, 관측 간격·결측 점검, 이동평균·이동표준편차, 범주별 교차표 및 이상치 탐색 실습 정리 |

---

### 🧪 Additional Capstone & App Practice

- **캡스톤 분석 프로젝트 (팀)**:
  - *대중음악 정서 특성(Spotify)과 빌보드 차트 흥행 분석* — 오디오 정서 사분면과 20주+ 장기 흥행 관계 탐색 및 외부 합성 데이터(3,000건) 진위 검증
  - *제조업 산업재해 유형 분석(KOSHA 32,847건)* · *뉴욕시 승강기 점검 기록 분석(NYC DOB 120,865건)* — 공공데이터 품질 점검·정제·교차 집계 및 분석 보고서 작성
- **자동화 · 대시보드 실습**:
  - *제조 설비(AI4I) 품질 점검·자동 전처리 및 LLM 리포트 앱* — `Streamlit` · `Plotly` · `PostgreSQL` · `Parquet 스냅샷` · `OpenAI API` · `fpdf2` 차트 PDF 자동화
  - *Tableau 쇼핑 전환 통합 대시보드* — 계산된 필드 및 전환 퍼널 시각화

---

### 💡 What I Focus On

- **관찰 사실과 해석의 엄격한 분리**: 데이터로 확인된 사실, 가능한 해석, 원인으로 단정할 수 없는 한계를 명확히 구분합니다.
- **시간 정합성과 누수(Leakage) 방지**: 휴장일·결측 구분, 공시일 기준 `backward` 병합, 사후 탐색(`center=True`)과 예측 입력의 경계를 지킵니다.
- **실행 가능한 결과물**: 노트북 분석에 머무르지 않고 대시보드(`Streamlit`/`Tableau`)와 문서화로 공유 가능한 형태까지 마무리합니다.

---

### 📫 Contact

- **Email**: `jiy2614@gmail.com`
