# 신민석 | AI Engineer

**LLM Application · RAG · AI Agent · Evaluation**

LLM 기반 시스템을 설계하고, 정량적 평가를 통해 개선하는 AI 엔지니어입니다.

Python을 기반으로 Text-to-SQL, RAG, AI Agent 시스템을 개발하며,
단순한 기능 구현을 넘어 평가 데이터셋 설계, 비교 실험,
실패 사례 분석을 통해 기술적 의사결정을 내리는 개발을 지향합니다.

[Portfolio](https://living-close-fa6.notion.site/39b6e83065dc806b8757ebc6f11e8595) · [Tech Blog](https://velog.io/@zczc729/posts) · [Email](mailto:zczc729@naver.com)

---

## Selected Projects

### [GameOps Copilot](https://github.com/zczc729/gameops-copilot)

**Text-to-SQL과 RAG를 통합한 게임 운영 분석 AI Agent**

`2026.09 – 2026.12` · `Personal Project` · `Local MVP`

가상의 모바일 수집형 RPG 운영자를 대상으로 정형 데이터와
비정형 운영 문서를 통합 분석하는 AI Agent입니다.

- LangGraph 기반 질의 분류, 하위 질문 분해 및 실행 흐름 제어
- 게임 도메인, 관계형 데이터베이스 및 합성 데이터 생성기 설계
- SQLGlot AST 검증 및 PostgreSQL 최소 권한 제어
- 모듈별 독립 평가, Ablation Study 및 End-to-End 평가

| Metric | Result |
| :--- | :--- |
| Text-to-SQL Execution Accuracy | **90.0% (36/40)** |
| SQL Generation Latency Reduction | **74.6%** |
| Router Regression Accuracy | **98.3% (59/60, 경로 분류)** |
| End-to-End Final Accuracy | **56.7% (17/30)** |

**Tech Stack:** Python · LangGraph · FastAPI · PostgreSQL · SQLGlot · Pytest

---

### [RAG RetrieverBench](https://github.com/zczc729/rag-retrieval-evaluation)

**Gold Label 기반 Retrieval 성능 비교 및 평가 시스템**

`2026.06 – 2026.07` · `Personal Project`

동일한 평가 데이터셋을 기반으로 검색 및 재정렬 전략의
성능을 정량적으로 비교하는 Retrieval Benchmark입니다.

- 공개 문서 6개, 1,833개 청크 기반 평가 환경 구축
- 평가 질의 30개 및 Gold Label 설계 · 직접 근거 질의–청크 쌍 61개(고유 청크 17개, Relevance ≥ 2)
- Dense · BM25 · Hybrid Search · Reranking 구성 8종 비교
- 검색 순위 평가 및 질의별 실패 사례 분석

| Metric | Result |
| :--- | :--- |
| Best nDCG@10 | **0.8757** |
| Improvement over BM25 | **32.0%** |

**Tech Stack:** Python · BGE-M3 · Jina Embeddings v3 · BM25 · 3-way RRF(BM25·Jina-v3·BGE-M3) · `BAAI/bge-reranker-v2-m3`

---

### Legal RAG

**국내 법령 기반 RAG 시스템 및 검색 방식 개선 실험**

`초기 2025.02–03 · 후속 2026.04–05` · `Personal Project`

국내 법령 문서의 조문 단위 인덱싱 및 근거 기반 답변 생성 시스템을
구축하고, 도로교통 관련 법령을 대상으로 Hybrid Search를 실험했습니다.

- 원본 법령 PDF 5,832개 기반 데이터 선별 및 전처리
- 법령 PDF 5,402개에서 160,730개 청크 인덱싱
- 초기 40문항 평가 · 별도 PDF 5,397개·120,730개 청크 스냅샷에서 Jina-v3 Dense + BGE Reranker
- 후속 도로교통법 Hybrid Search · PDF 3개·553개 청크에서 Jina-v3 + BM25 + RRF + GTE Reranker
- 검색 실패 및 LLM 조문 오인용 사례 분석

**Tech Stack:** Python · LangChain · ChromaDB · Jina Embeddings v3 · BM25 · BGE/GTE Reranker

[Legal RAG Repository](https://github.com/zczc729/legal-rag) · [Hybrid Search Experiment](https://github.com/zczc729/legal-rag-hybrid-search))

---

## What I Do

| Area | Focus |
| :--- | :--- |
| AI System Engineering | Agent Workflow · Text-to-SQL · RAG |
| AI Evaluation | Gold Label · Benchmark · Ablation Study |
| Retrieval Engineering | Dense · Sparse · Hybrid Search · Reranking |
| Backend Engineering | API Design · SQL Safety · Automated Testing |

## Technical Skills

| Category | Technologies |
| :--- | :--- |
| Programming | Python · SQL |
| AI / LLM | LangGraph · LangChain · PyTorch · Transformers |
| Retrieval | BM25 · Dense Retrieval · RRF · CrossEncoder |
| Backend / Database | FastAPI · PostgreSQL · ChromaDB · SQLGlot |
| Development / Testing | Docker · Git · GitHub · Pytest |

---

## Contact

- **Portfolio:** [Notion Portfolio](https://living-close-fa6.notion.site/39b6e83065dc806b8757ebc6f11e8595)
- **Blog:** [Velog](https://velog.io/@zczc729/posts)
- **Email:** zczc729@naver.com
