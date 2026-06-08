# 네이버 클라우드 서비스 정리

RAG 파이프라인에서 사용하는 네이버 클라우드 서비스 목록입니다.

---

## CLOVA Studio (핵심 AI API)

| 단계 | 서비스 | 모델/엔드포인트 | 설명 |
|------|--------|----------------|------|
| **LLM** | Chat Completions | `HCX-003` | HyperCLOVA X 메인 모델 |
| **LLM (빠름)** | Chat Completions | `HCX-DASH-001` | 경량화 버전, 빠르고 저렴 |
| **임베딩 (Dense)** | Embeddings | `clova-emb-float-001` | 의미 기반 벡터 변환 |
| **임베딩 (Sparse)** | Embeddings | `clova-emb-bm25-001` | 키워드 기반 BM25 벡터 |
| **리랭킹** | Reranker | ClovaX Reranker | 검색 결과 재순위 (Cross-encoder) |
| **요약** | Summarization | - | 긴 문서 압축 전처리용 |

---

## 인프라 서비스 (Naver Cloud Platform)

| 서비스 | 역할 | 비고 |
|--------|------|------|
| **Object Storage** | 원본 문서 저장 | S3 호환 → boto3 사용 가능 |
| **AI Search** | 관리형 검색 (인덱싱 + 하이브리드 검색) | Dense + Sparse 동시 지원 |
| **CLOVA OCR** | 스캔 문서, 표, 영수증 파싱 | 일반 PDF는 PyMuPDF로 대체 가능 |
| **Cloud DB** | 메타데이터 저장 | MySQL, PostgreSQL 등 |

---

## 하이브리드 검색 전략

한국어 RAG에서 가장 효과적인 검색 방식:

```
Dense 검색 (clova-emb-float-001)   → 의미적으로 유사한 문서 검색
         +
Sparse 검색 (clova-emb-bm25-001)  → 키워드가 정확히 일치하는 문서 검색
         ↓
     결과 병합 (RRF 등)
         ↓
   리랭킹 (ClovaX Reranker)        → 최종 순위 정렬
```

---

## 참고 링크

- [CLOVA Studio 콘솔](https://clovastudio.ncloud.com)
- [Naver Cloud Platform 콘솔](https://console.ncloud.com)
- [langchain-naver 패키지 문서](https://pypi.org/project/langchain-naver/)
