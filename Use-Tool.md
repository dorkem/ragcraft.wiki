# 사용 라이브러리 정리

RAG 파이프라인 구현에 사용하는 Python 패키지 목록입니다.

---

## 설치 명령어

```bash
pip install langchain-naver
pip install langchain-core langchain-text-splitters
pip install langchain-community
pip install boto3
pip install pymupdf
pip install faiss-cpu
pip install konlpy
pip install python-dotenv
```

---

## 패키지별 역할

| 패키지 | 역할 | 비고 |
|--------|------|------|
| `langchain-naver` | HyperCLOVA X, 임베딩, 리랭킹 연동 | 공식 네이버 패키지 |
| `langchain-core` | LangChain 핵심 인터페이스 | |
| `langchain-text-splitters` | 문서 청킹 | |
| `langchain-community` | S3FileLoader 등 커뮤니티 로더 | |
| `boto3` | Naver Object Storage 연동 (S3 호환) | |
| `pymupdf` | PDF 파싱 | 스캔 문서는 CLOVA OCR 사용 |
| `faiss-cpu` | 로컬 벡터 DB | 프로토타입용, 운영은 AI Search 권장 |
| `konlpy` | 한국어 형태소 분석 기반 청킹 | Java 환경 필요 (JPype1) |
| `python-dotenv` | .env 파일 로드 | |

---

## 주요 클래스 사용 예시

```python
from langchain_naver import ChatClovaX, ClovaXEmbeddings, ClovaXReranker
from langchain_community.document_loaders import S3FileLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import FAISS
from dotenv import load_dotenv

load_dotenv()

# LLM
llm = ChatClovaX(model="HCX-003")

# 임베딩
embeddings = ClovaXEmbeddings(model="clova-emb-float-001")

# 리랭킹
reranker = ClovaXReranker()
```

---

## 관련 문서
- [[RAG-Pipeline]]
- [[Naver-Services]]
- [[Env-Setup]]
