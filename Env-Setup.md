# 환경변수 설정 가이드

`.env` 파일 구성 및 각 키 발급 위치 안내입니다.

---

## .env 파일 구조

```env
# ─────────────────────────────────────
# CLOVA Studio (LLM / 임베딩 / 리랭킹)
# ─────────────────────────────────────
NCP_CLOVASTUDIO_API_KEY=
NCP_APIGW_API_KEY=

# ─────────────────────────────────────
# Naver Cloud Platform (Object Storage)
# ─────────────────────────────────────
NCP_ACCESS_KEY=
NCP_SECRET_KEY=
NCP_REGION=kr-standard
NCP_ENDPOINT_URL=https://kr.object.ncloudstorage.com
NCP_BUCKET_NAME=

# ─────────────────────────────────────
# AI Search (관리형 검색 서비스)
# ─────────────────────────────────────
NCP_AI_SEARCH_API_KEY=
NCP_AI_SEARCH_DOMAIN_ID=
NCP_AI_SEARCH_ENDPOINT=
```

---

## 키 발급 위치

| 환경변수 | 발급 위치 |
|----------|----------|
| `NCP_CLOVASTUDIO_API_KEY` | CLOVA Studio 콘솔 → API 키 관리 |
| `NCP_APIGW_API_KEY` | NCP 콘솔 → API Gateway |
| `NCP_ACCESS_KEY` / `NCP_SECRET_KEY` | NCP 콘솔 → 마이페이지 → 인증키 관리 |
| `NCP_BUCKET_NAME` | NCP 콘솔 → Object Storage → 버킷 생성 |
| `NCP_AI_SEARCH_*` | NCP 콘솔 → AI Search → 도메인 생성 |

---

## 코드에서 사용하는 방법

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("NCP_CLOVASTUDIO_API_KEY")
```

---

## 주의사항

- `.env` 파일은 절대 Git에 커밋하지 않는다
- `.gitignore`에 `.env` 추가 필수
- 팀 공유 시 `.env.example` 파일(값 비운 것)만 커밋

---

## 관련 문서
- [[Naver-Services]]
- [[RAG-Pipeline]]
