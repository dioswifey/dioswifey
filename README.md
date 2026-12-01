<a name="top"></a>

## Sohyun Kim · 김소현

**Technical Product Manager · AI/AX Engineering**

<p align="center">
  <img src="assets/headhunterai-hero.png" width="54%" alt="headhunterAI — A new standard for discovering talent">
  <img src="assets/headhunterai-mercari-showcase.png" width="28%" alt="headhunterAI private AI interview, and Mercari ML price prediction">
</p>

---

I work end to end — from choosing the stack and writing the spec to tuning the system in production.
I design and build LLM-orchestrated, RAG-based agents, and I author the PRDs and TRDs that define what gets built.
Founder of **headhunterAI**, a private AI recruiting platform that runs fully on-premise.

기술 선정과 기획서 작성부터 운영 단계의 시스템 최적화까지 직접 다룹니다.
LLM 오케스트레이션과 RAG 기반 에이전트를 설계·구현하고, PRD·TRD로 개발 요구사항을 직접 정의합니다.
사내망에서 완결되는 프라이빗 AI 채용 플랫폼 **headhunterAI**를 만들고 있습니다.

### Core Engineering
Data · Backend · Machine Learning · Deep Learning · Web Services · Generative AI

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Featured Projects

#### 🎯 [headhunterAI](https://github.com/dioswifey/headhunterAI) — AI interviews grounded in a company's internal docs

`LangGraph` `Ollama` `RAG` `FastAPI` `PostgreSQL` `Redis` `Chroma` `Docker`

Generates interview questions **grounded in the company's own internal documents**, runs the voice interview, and produces the evaluation report.
The hard part was using those documents as evidence without leaking anything confidential. I solved it with **two layers of defense**:
18 masking rules at the data layer, and a validation gate on every generated question at the output layer.

사내문서를 근거로 면접 질문을 생성하고, 음성 면접을 진행해 평가 리포트까지 만듭니다.
핵심 난점이었던 "근거로는 쓰되 기밀은 새지 않아야 한다"는 마스킹 18규칙(데이터 층)과 생성 질문 검사 관문(출력 층)의 **2층 방어**로 풀었습니다.
지원자 데이터는 외부 API로 나가지 않고, Ollama 자체 호스팅이 기본 경로입니다.

- **Three compiled graphs** — question generation / interview loop (checkpointer) / evaluation. 29 agent modules, roughly 10k lines of Python
- **The LLM never decides scores or pass/fail** — the graph state has no score field at all, so the boundary is enforced by structure
- **Quality is managed by the numbers** — metrics M-31 through M-44 defined; zero hard-constraint violations (confidential leaks); mean ≥ 4.0 **and**
  95% CI lower bound ≥ 3.7; bootstrap and Wilson intervals; even the allowed regression margin is pinned as a baseline
- **No candidate data goes to an external API** — self-hosted Ollama is the default path
- 9 tests plus 14 quality-measurement scripts

#### 📊 [Mercari-priceprediction](https://github.com/dioswifey/Mercari-priceprediction) — Price prediction for a resale marketplace

`scikit-learn` `LightGBM` `SciPy` `pandas`

Predicted sale prices from item name, description, category, and brand across 1.48M listings.
Studied the most-upvoted Kaggle solutions and the papers behind them, then adopted the approach that fit this problem.
**RMSLE 0.49220 to 0.41778 (15.1% improvement).**

Kaggle에서 가장 많이 추천받은 솔루션들과 그 근거 논문을 분석한 뒤, 이 문제에 가장 알맞은 접근을 골라 도입했습니다.
`wordbatch`를 쓸 수 없는 환경이라 FM-FTRL을 NumPy/SciPy로 직접 구현했고, 개선의 원천은 ablation으로 분리해 실측했습니다.
실패한 전략과 leakage 측정 결과도 숨기지 않고 남겨 뒀습니다.

- **Isolated where the gain came from** — an ablation split an improvement that had bundled an encoding swap with n-gram expansion,
  and showed the real contribution came from the encoding
- **Implemented FM-FTRL from scratch** — in an environment where `wordbatch` couldn't be installed, I wrote a vectorized FTRL-proximal
  with second-order FM terms in NumPy/SciPy, then smoke-tested it on synthetic data before using it
- **Measured leakage instead of hiding it** — confirmed the impact was negligible and documented the evidence
- The strategy that failed (staged residual LGBM) is left in as a failure
- Notebook outputs are saved, so **you can read the results on GitHub without running anything**

### AI & Automation
Designing and building AI applications and agents

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Chroma](https://img.shields.io/badge/Chroma-FF6F61?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

LLM orchestration · RAG (retrieval-augmented generation) · Tool calling · Prompt engineering
LLM quality evaluation (LLM-as-judge) · Data processing and retrieval · Automating service development workflows

### Bilingual Competency
B.A. in Psychology, minor in Economics — State University of New York

I pick up new AI work as it's published in English and put it to use quickly.
I review and analyze international papers and technical docs fast, and turn them into working implementations.

영어로 공개되는 최신 AI 기술을 빠르게 흡수해 구현으로 연결합니다.

### Other Work

**In-app gamified coupon promotion** — a customer-engagement format widely used by Korean e-commerce platforms.
Designed the progression loop and reward tiers (coupons of up to 20% off), and repurposed an in-house Unity/C# mobile game
into a ready-to-integrate Android APK, cutting overall development time by more than 50%.

**Internal asset-management automation** — a trading agent integrated with the Korea Investment & Securities API.
Compared brokerage Open APIs to select the data source, then designed the Python/FastAPI order-execution server
covering the workflow from market-data collection through order execution.

### Currently

- Focused on applying generative AI and agent systems to real business problems
- Sitting for CFA Level I in May 2027

### Contact

[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:lsk99013@gmail.com)
[![Website](https://img.shields.io/badge/headhunterAI-121C63?style=flat-square)](https://headhunterai.up.railway.app/)

[↑ Back to top](#top)
