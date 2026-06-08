# RAG 파이프라인 구조

HyperCLOVA X 기반 RAG 챗봇의 전체 흐름입니다.

---

## 전체 흐름

```
[1] 문서 수집
        ↓
[2] 문서 저장 (Object Storage)
        ↓
[3] 문서 파싱
        ↓
[4] 청킹 (Chunking)
        ↓
[5] 임베딩 변환
        ↓
[6] 벡터 DB 저장 (인덱싱)
        ↓
────────────────────── 여기까지 오프라인 사전 처리 ──────────────────────
        ↓
[7] 사용자 질문 입력
        ↓
[8] 질문 임베딩
        ↓
[9] 하이브리드 검색 (Dense + Sparse)
        ↓
[10] 리랭킹
        ↓
[11] 프롬프트 구성 (검색 결과 + 질문)
        ↓
[12] HyperCLOVA X 답변 생성
        ↓
[13] 응답 반환
```

---

## 단계별 상세

### [2] 문서 저장 → [3] PDF 변환 ✅
`rag/converter.py` — 모든 파일을 PDF로 통일한 뒤 파싱 단계로 전달.

### [3] 문서 파싱 ✅
`rag/parsers/` — ABC 패턴으로 파서 추상화. `PARSER_TYPE` 환경변수로 전환.

| 문서 유형 | 파서 | 모듈 |
|-----------|------|------|
| 일반 PDF | PyMuPDF | `pymupdf_parser.py` |
| 스캔 PDF / 이미지 | CLOVA OCR | `clova_parser.py` |

파싱 결과는 `rag/writer.py`의 `ResultWriter`가 `result/parsing/yyyymmdd/` 에 저장.

### [4] 청킹
- 기본: `langchain-text-splitters` (RecursiveCharacterTextSplitter)
- 한국어 형태소 기준 분할: `konlpy` (Okt, Mecab 등)
- 권장 청크 크기: 500~1000자, overlap 100~200자

### [5-6] 임베딩 & 인덱싱
```python
from langchain_naver import ClovaXEmbeddings

embeddings = ClovaXEmbeddings(model="clova-emb-float-001")
```
- 로컬 벡터 DB: FAISS (`faiss-cpu`)
- 관리형: AI Search (인덱싱 + 검색 통합)

### [9] 하이브리드 검색
- Dense: `clova-emb-float-001` (의미 유사도)
- Sparse: `clova-emb-bm25-001` (키워드 매칭)
- 결과 병합: RRF (Reciprocal Rank Fusion) 권장

### [10] 리랭킹
```python
from langchain_naver import ClovaXReranker

reranker = ClovaXReranker()
```
- 상위 N개 검색 결과를 Cross-encoder로 재정렬
- 보통 검색 20개 → 리랭킹 후 상위 3~5개 사용

### [12] 답변 생성
```python
from langchain_naver import ChatClovaX

llm = ChatClovaX(model="HCX-003")
```

---

## 관련 문서
- [[Naver-Services]]
- [[Use-Tool]]
- [[Env-Setup]]
