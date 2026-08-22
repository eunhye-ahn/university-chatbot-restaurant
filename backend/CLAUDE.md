# CLAUDE.md

이 파일은 이 저장소에서 작업할 때 Claude Code(claude.ai/code)에게 제공되는 가이드입니다.

## 프로젝트 개요

순천대학교 컴퓨터공학과 웹 챗봇의 FastAPI 백엔드입니다. 학생들의 교육과정/졸업요건 질문, 학교 일반 정보(시설, 연락처, 학사일정), 강의평가 관련 질문에 답변합니다. 이 `backend/` 디렉토리는 상위 저장소의 일부이며, `frontend/`(React + Vite + TS + Zustand + Tailwind)도 함께 존재합니다 — 이 문서는 백엔드만 다룹니다.

데이터 저장소는 Supabase(Postgres + pgvector)이며, 최상위 README에 언급된 MySQL/RDS가 아닙니다 — 해당 문서는 오래되어 최신 상태가 아니므로, `app/config.py`와 `.env.example`을 기준으로 판단하세요.

## 명령어

Python 3.11 가상환경을 활성화한 상태로 `backend/`에서 실행합니다 (저장소에는 로컬 개발용으로 만들어진 `nvenv`/`uvenv` 가상환경 폴더가 있지만, 이를 재사용하기보다 직접 `venv/`를 새로 만드는 것을 권장합니다).

```bash
pip install -r requirements.txt

# 개발 서버 실행 (settings.debug에 의해 reload 활성화)
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
# 또는: python -m app.main

# Docker
docker build -t backend .
docker run -p 8000:8000 backend
# 또는 저장소 루트에서: docker-compose up
```

이 프로젝트에는 테스트 스위트, 린터, 포매터가 설정되어 있지 않습니다 — `pytest`/`ruff`/`black`이 연결되어 있다고 가정하지 마세요.

환경 변수는 `app/config.py`의 `pydantic-settings`를 통해 `backend/.env`(`.env.example` 참고)에서 로드됩니다. 필수 값: `OPENAI_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_SERVICE_KEY`, `GOOGLE_SHEET_ID`.

### 데이터/임베딩 파이프라인 (일회성 스크립트, 실행 중인 앱의 일부가 아님)

- `supabase_schema.sql` — Supabase SQL 에디터에서 수동으로 실행하여 모든 테이블(`curriculums`, `equivalent_courses`, `graduation_requirements`, pgvector를 사용하는 `documents`, `academic_calendar`, `laboratories`, `library_hours`)과 벡터 검색에 사용되는 `match_documents` RPC를 (재)생성합니다.
- `data/prepare_data.py` / `data/create_embeddings.py` — `data/text_data/*.txt`(`===CATEGORY: ...` 마커로 구분된 섹션)를 읽어 `settings.embedding_model` SentenceTransformer 모델로 임베딩을 생성한 뒤 `documents` 테이블에 업로드합니다.
- `google_sheets_sync.py` — 구글 폼/시트에 제출된 강의평가를 `pending_reviews` 테이블로 가져와 `/admin/reviews`를 통한 관리자 승인을 거치도록 합니다.

## 아키텍처

### 요청 흐름

`app/main.py`가 유일한 FastAPI 진입점입니다. 여기서 독립적으로 개발된 두 라우터 그룹을 함께 연결합니다:
- `app/routes/`(`graduation.py`, `review_admin.py`) — 챗봇/교육과정/관리자 쪽.
- `app/routers/`(`autocomplete.py`, `calendar.py`, `faq.py`) — 다른 팀원이 만든 FAQ/자동완성 쪽.

이 분리는 의도된 것이며(`main.py`의 주석 참고) 이름이 우연히 갈린 게 아닙니다 — 새 엔드포인트를 추가할 때는 목적에 맞는 쪽에 넣거나, 통합하기 전에 먼저 확인하세요.

핵심 채팅 엔드포인트는 `POST /chat`입니다. 인메모리 세션(`app/models/session.py`, 싱글톤 `SessionStore`, `main.py`의 `lifespan` 백그라운드 태스크로 30분마다 자동 만료 처리)을 관리한 뒤 `chatbot.chat()`으로 위임합니다.

### 챗봇 오케스트레이션 (`app/services/chatbot.py`)

`SchoolChatbot.chat()`이 중심 디스패처입니다:

1. `query_router.classify()`(`app/services/query_router.py`)가 LLM 분류 프롬프트로 메시지를 `"curriculum"`, `"general"`, `"review"` 중 하나로 분류하며, LLM 호출이 실패하면 키워드 기반 폴백(`_fallback_classify`)을 사용합니다. 분류 로직은 "동일대체" 관련 질문을 교육과정 키워드가 있어도 항상 `general`로 보내는 예외 처리를 포함합니다.
2. **`general`** → `_handle_general_query`: 대화 이력을 이용해 질문을 재구성하고("그거" 같은 대명사 해소), `vector_service.search()`(Supabase RPC `match_documents`)로 벡터 검색을 수행한 뒤, 검색된 내용을 컨텍스트로 LLM이 답변을 생성합니다.
3. **`curriculum`** → `_handle_curriculum_query`: `UserProfile`(입학년도 + 이수 과목)이 필요합니다. 메시지 자체에 충분한 정보가 있으면 `entity_extractor.extract_course_info()`가 즉석에서 프로필을 만들고, 그렇지 않으면 세션에 저장된 프로필을 재사용하거나 입학년도/이수과목을 다시 물어봅니다. 두 가지 하위 흐름이 있습니다:
   - 개인 졸업사정(`_is_graduation_check_intent`로 LLM이 의도 판단) → `curriculum_service.calculate_remaining_credits()`(규칙 기반, 아래 참고).
   - 특정 학번/영역의 전체 요건 리스트 조회(예: "2024학번 전공필수 뭐야?") → `curriculums` 테이블을 직접 조회.
4. **`review`** → `_handle_review_query`: 교수명/강의명을 추출(`review_service.extract_professor_and_course`)하여 승인된 후기를 검색하거나, 사용자가 후기를 작성하고 싶어하면 구글 폼 링크를 반환합니다.

### 교육과정/졸업 규칙

졸업 학점 계산은 데이터만으로 이루어지지 않습니다 — `app/rules/graduation_rules.py`(입학년도별 `GRADUATION_RULES` 딕셔너리)가 학번별 특수 케이스(예: "택1" 과목 쌍, 선택교양의 심화교양으로의 overflow)를 정의하고, `app/services/curriculum_service_optimized.py`가 이를 `curriculums`/`graduation_requirements` 테이블 위에 적용합니다. 입학년도별 규칙이 바뀌면 DB 데이터와 이 파일을 모두 확인해야 합니다.

"optimized" 버전과 그렇지 않은 버전의 서비스 모듈이 중복으로 존재합니다(`curriculum_service.py` vs `curriculum_service_optimized.py`, `equivalent_course_service.py` vs `equivalent_course_service_optimized.py`). `chatbot.py`는 `_optimized` 버전을 import합니다(활성 import 위에 주석 처리된 import가 그 흔적입니다) — 별도 지시가 없다면 optimized가 아닌 파일들은 대체된 legacy 코드로 간주하세요.

### 데이터 액세스

- `app/database/supabase_client.py` — **service key**를 사용하는 싱글톤 Supabase 클라이언트(백엔드 전용, 쓰기 시 RLS를 우회함; `supabase_schema.sql`의 RLS 정책은 공개 읽기만 허용).
- `app/services/vector_service.py` — `SentenceTransformer(settings.embedding_model)`과 `match_documents` Supabase RPC를 감싸서 `documents` 테이블에 대한 의미 기반 검색을 제공합니다.
- 최상위 README의 설명과 달리 SQLAlchemy/ORM은 사용하지 않습니다 — 모든 DB 접근은 Supabase Python 클라이언트(`supabase.table(...).select(...)` 등)나 raw RPC 호출을 통해 이루어집니다.

### 스키마와 세션

`app/models/schemas.py`는 라우터와 서비스 전반에서 공유되는 Pydantic 요청/응답 스키마(`UserProfile`, `CourseInput`, `ChatRequest`/`ChatResponse` 등)를 정의합니다. `UserProfile`은 프론트엔드가 학생의 입학년도 + 이수 과목 정보를 알고 있을 때 보내는 형태이며, 세션에 캐시되어 동일한 `session_id`의 이후 대화 턴에도 다시 붙습니다.
