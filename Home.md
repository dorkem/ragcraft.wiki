# ragcraft Wiki

HyperCLOVA X 기반 RAG 챗봇 프로젝트 문서 모음입니다.

## 목차

- [[Project-Structure]] - 프로젝트 구조 및 모듈 설명
- [[RAG-Pipeline]] - 전체 RAG 파이프라인 구조
- [[Parser-Comparison]] - 파서별 비교 및 선택 근거
- [[Naver-Services]] - 네이버 클라우드 서비스 정리
- [[Use-Tool]] - 사용 라이브러리 정리
- [[Env-Setup]] - 환경변수 설정 가이드

## 구현 현황

| 단계 | 모듈 | 상태 |
|------|------|------|
| PDF 변환 | `rag/converter.py` | ✅ 완료 |
| 문서 파싱 | `rag/parsers/` | ✅ 완료 |
| 결과 저장 | `rag/writer.py` | ✅ 완료 |
| 청킹 | - | 🔲 미구현 |
| 임베딩 | - | 🔲 미구현 |
| 벡터 DB | - | 🔲 미구현 |
| 검색 / 리랭킹 | - | 🔲 미구현 |
| 답변 생성 | - | 🔲 미구현 |
