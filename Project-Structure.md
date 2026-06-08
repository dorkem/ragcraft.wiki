# 프로젝트 구조

## 디렉토리 구조

```
ragcraft/
├── app.py                        # 진입점: 파일 선택 → PDF 변환 → 파싱 → 저장
├── .env                          # 환경변수 (git 제외)
├── .env.example                  # 환경변수 템플릿
├── requirements.txt              # 의존성 패키지
│
├── core/
│   └── logger.py                 # 공통 로깅 유틸리티
│
├── rag/
│   ├── converter.py              # 파일 → PDF 변환
│   ├── writer.py                 # 결과 파일 저장 (파싱/청킹 공용)
│   └── parsers/
│       ├── base.py               # ABC 추상 인터페이스
│       ├── pymupdf_parser.py     # 일반 PDF 파서
│       ├── clova_parser.py       # 스캔 문서 OCR 파서
│       └── factory.py            # 파서 선택 (Registry 패턴)
│
├── test_sample/                  # 테스트용 사내 문서 (git 제외)
└── result/                       # 파싱 결과 저장 (git 제외)
    └── parsing/
        └── yyyymmdd/
            └── (파일명)_(파서명).txt
```

---

## 모듈별 역할

### `app.py`
파이프라인 진입점. 파일 선택 → PDF 변환 → 파싱 → 결과 저장 순서로 오케스트레이션.

### `core/logger.py`
`setup_logging()`, `get_logger()` 제공. 전 모듈 공통 사용.

### `rag/converter.py`
입력 파일을 PDF로 통일. PDF는 그대로 통과, 이미지/Office는 변환.

| 입력 형식 | 변환 방법 |
|-----------|----------|
| `.pdf` | 그대로 반환 |
| 이미지 (jpg, png 등) | Pillow |
| Office (docx, pptx 등) | docx2pdf |
| HWP | 미지원 (NotImplementedError) |

### `rag/parsers/`
ABC 패턴으로 파서를 추상화. 파서 추가 시 파일 하나 + `factory.py` 한 줄만 수정.

```python
# 파서 추가 예시
# 1. rag/parsers/upstage_parser.py 생성
# 2. factory.py _REGISTRY에 한 줄 추가
_REGISTRY = {
    "pymupdf": PyMuPDFParser,
    "clova":   ClovaOCRParser,
    "upstage": UpstageParser,   # 추가
}
```

### `rag/writer.py`
파싱/청킹 등 어느 단계 결과든 동일한 인터페이스로 저장.

```python
writer = ResultWriter()
writer.save(result, source_file, tag="pymupdf", stage="parsing")
writer.save(chunks,  source_file, tag="recursive", stage="chunking")  # 청킹 단계도 동일하게
```

---

## 설계 원칙

- **단일 책임**: 파서는 파싱만, writer는 저장만, converter는 변환만
- **ABC 패턴**: 파서/청커/임베더에 동일하게 적용 예정
- **Factory Registry**: 파서 전환을 코드 수정 없이 `PARSER_TYPE` 환경변수로 제어
- **git 제외**: `test_sample/`(사내 문서), `result/`(결과물), `.env`(키) 모두 제외

---

## 관련 문서
- [[RAG-Pipeline]]
- [[Naver-Services]]
- [[Env-Setup]]
