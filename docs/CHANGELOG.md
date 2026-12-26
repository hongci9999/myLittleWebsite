# 패치노트

월별 변경 내역. 항목 분류(Added / Changed / Fixed 등)는 [Keep a Changelog](https://keepachangelog.com/) 관례를 따릅니다.

## 2026년 12월

### Added

- **부트캠프 기록 2건 추가** — SFaaS 라인 가동 모니터링(FLOW), CELLO 셀 생산 디지털 트윈(언리얼·ROS 2). 과정 소개를 7건 기준으로 갱신하고 프로젝트 카드 2개를 추가했다.
- **CELLO 언리얼 작업 기록 (`/bootcamp/cello-unreal`)** — 담당한 언리얼 공장(차량·셀·로봇팔·AGV·최적화)과 ROS 2 연동을 블루프린트 화면·측정값과 함께 정리한 페이지. CELLO 카드의 「기록 보기」 옆에 「언리얼 작업 기록 보기」 버튼(`extraDocs`)을 두고, CELLO 기록 본문에서도 연결한다. `import-bootcamp`에 일부 문서만 올리는 `--only` 추가.
- **프로젝트 카드 추가: 무인차량 능동 서스펜션** — 2024년 기계공학 졸업 프로젝트. 시뮬레이션 결과와 1/10 RC카 구현을 정리하고, 팀원 이름과 논문 초안 원문은 싣지 않았다.

## 2026년 10월

### Added

- **원문 조각 벡터 검색 (RAG)** — 대화창·MCP가 제목·요약엔 없고 원문(유튜브 자막·README·웹 글)·정리 본문 속에만 있는 내용을 찾는다. 새 MCP 도구 `search_sources`: 1,000자 조각을 Gemini 임베딩(768차원) + Supabase pgvector로 검색해 소속 자료 링크와 함께 반환. 대화창은 기존 목록 도구와 같은 회차에 병렬로 부른다. Vercel cron(하루 1회)이 빠진 원문을 모으고 바뀐 문서만 재색인 — 사이트에서 직접 등록한 자료도 자동 반영(유튜브는 Gemini 영상 요약, 로컬 백필이 자막으로 교체). 측정(질문 21개 × 3회): 원문 속 질문 정답률 33% → 82%, 자료 찾기 97% → 100%, 응답 +0.9초·입력 토큰 +2.5%(`list_scraps`가 사이트 전체 주소 대신 경로 `sitePath`를 반환해 조각 추가분 상쇄). 측정 스크립트 `npm run eval-chat -w server`. [ADR 0033](decisions/0033-source-chunk-rag.md), [learnings 0039](learnings/0039-agentic-vs-vector-rag-eval.md).
- **현대오토에버 부트캠프 기록 (`/bootcamp`)** — 모빌리티 SW스쿨 팀 프로젝트 5건(CPS 시뮬레이션·PHM 진동 진단·EV 배터리·비전 휴대폰 탐지·비전 키팅 검사)의 기록 페이지. 본문은 DB `bootcamp_docs`, 슬라이드는 Supabase Storage. 프로젝트 페이지에 카드 5개와 「기록 보기」 버튼(`docPath`). 폴더를 올리는 `import-bootcamp` 스크립트. 마크다운 내부 링크는 새로고침 없이 이동, 이미지 지연 로딩. 대화창·MCP도 기록을 읽는다(`get_portfolio`에 목록, 새 도구 `get_project_record`로 전문). 프로젝트 카드의 링크(GitHub README·구축 후기·라이브)도 `get_source` 허용 목록에 추가 — 그 외 임의 URL은 계속 거부. [ADR 0031](decisions/0031-bootcamp-docs.md).
- **마크다운 한국어 렌더링 수정 (사이트 전체)** — `**"인용"**는`처럼 굵게가 문장부호로 끝나고 바로 한글이 붙으면 별표가 그대로 보이던 문제를 `remark-cjk-friendly`로 해결. `10~1kHz … 10~2kHz`처럼 범위 표기 `~` 두 개 사이가 취소선으로 묶이던 문제는 GFM `singleTilde: false`(취소선은 `~~`만).
- **AI 채우기 진행 표시·헤더 모델 배지** — 칼럼·게임 개발·AI 도구 「AI 채우기」 중 실제 단계(자막 받기 → 자막 막히면 Gemini 영상 시청 → AI 1~3단계, 각 Gemini 응답 시간)를 NDJSON 스트림으로 받아 다이얼로그에 표시. 3초 heartbeat로 「서버 살아 있음 / n초째 신호 없음」 구분. 헤더 옛 AI 선택 자리에 사용 중인 Gemini 모델명(툴팁에 영상 분석 모델). `GET /api/meta`에 `ai.model`·`ai.youtubeModel`·`ai.keyConfigured`. 끝나면 패널이 완료(초록·소요 시간)·실패(빨강)로 바뀌고 버튼은 「✓ 다시 채우기」. [ADR 0032](decisions/0032-ai-fill-progress-stream.md).
- **사이트 대화창** — 화면 중앙 하단 입력창에 질문하면 입력창 위로 대화가 펼쳐지며 답한다. `POST /api/chat`: Gemini function calling으로 MCP와 같은 도구(`knowledgeTools`)를 불러 저장 자료·포트폴리오·개발 기록을 찾아 사이트 링크와 함께 답변. 로그인 무제한, 비로그인 IP별 하루 10회(`chat_usage` + `chat_hit` RPC). MCP `list_scraps`도 `siteUrl`을 함께 반환. [ADR 0030](decisions/0030-site-chat-dock.md).

- **원클릭 저장 파이프라인** — 개인용 크롬 확장에서 버튼 하나로 지금 탭을 저장. `POST /api/quick-save`(로그인 필요): 링크 하나를 중복 확인·섹션 분류·AI 채우기 후 저장. 유튜브 자막을 같이 받으면 그걸 근거로 쓰고 `scrap_sources`도 바로 채운다(Vercel 자막 차단 우회). 오분류는 `/move`로 섹션 이동. bulk-youtube 로직을 `services/quick-save/`로 옮겨 공유. 확장 코드는 비공개(레포 제외). [ADR 0029](decisions/0029-quick-save-pipeline.md).
- **MCP 연결 가이드 페이지 (`/mcp`)** — 메인 머릿말 「AI 연결(MCP) →」 진입점. Claude Code·Codex·Claude 웹·Cursor·VS Code 연결법, 질문 예시, 도구 목록. 원본 `docs/mcp-guide.md`를 빌드 시 복사해 렌더(패치노트와 같은 방식, 공용 `MarkdownDocPage`).
- **사이트 지식 MCP 서버** — `POST /api/mcp`(Streamable HTTP, 인증 없음·읽기 전용). Claude·ChatGPT 등이 저장 자료(AI 도구·칼럼·게임 개발·유용한 링크), 원문(유튜브 자막·README·페이지), 포트폴리오(about·프로젝트), 개발 기록(ADR·학습 노트)을 읽어 답변·자소서에 쓴다. 원문 캐시 `scrap_sources` + 로컬 `npm run backfill-sources -w server`. 프로젝트 목록 데이터를 `projects.json`으로 분리. [ADR 0028](decisions/0028-site-knowledge-mcp.md).
- **유튜브 링크 일괄 등록 스크립트** — `npm run bulk-youtube -w server -- prepare <links.txt>` → 미리보기 JSON 검토 → `save`. 중복 확인(세 섹션 메인·추가 링크), AI 섹션 분류, 섹션별 AI 채우기, GitHub 레포 추가 링크. AI 개발 도구 영상은 도구 레포·공식 사이트를 메인 링크로, 영상은 「소개 영상」 추가 링크. 검토 중 url을 고친 항목만 다시 채우는 `refill`. 첫 실사용으로 23건 저장. [ADR 0027](decisions/0027-bulk-youtube-import-script.md).
- **Gemini YouTube 직접 분석 점검** — `/ai-smoke-test`에 입력칸, `POST /api/ai-smoke/gemini-youtube`(로그인 필요).

### Fixed

- **사이트 대화창 — 있는 자료를 못 찾던 문제** — 「루프 엔지니어링 알려줘」에 칼럼의 관련 글을 두고 AI 개발 도구의 무관한 항목으로 답했다. 모델이 태그를 띄어 써서(`루프 엔지니어링` ≠ `루프엔지니어링`) 0건이 나오자 섹션을 짐작해 좁혔기 때문. 태그 비교를 띄어쓰기·대소문자 무시 + 부분 일치로, 대화창은 필터 없이 전체 목록에서 의미로 고르게 함 — 섹션이 흩어진 질문 10개 전부 통과, 도구 호출 1회. 도구 한도에 닿으면 「답변을 만들지 못했어요」가 나오던 문제(마지막 회차는 도구를 빼고 모은 결과로 답함), 후속 질문(「두 번째 거 더 자세히」)에 목록부터 다시 찾던 문제(`get_scraps`가 사이트 링크도 받음)도 수정. MCP `read_dev_notes`가 버그 기록(`error-fixes/`)·개발 일지(`journal/`)도 읽는다. [error-fixes 0009](error-fixes/0009-chat-search-misses.md).
- **메인 D2 Hello world — 최신 글이 안 올라오던 문제** — 네이버TV 영상이 있는 글만 고르는 조건 때문에, 최근 Hello world 글(전부 텍스트 기사)이 걸러지고 6/30 영상 글이 계속 최신으로 보였다. 영상 조건을 없애고 텍스트 글은 본문 첫 이미지를 썸네일로, 요약은 첫 비어 있지 않은 문단으로. [error-fixes 0008](error-fixes/0008-d2-helloworld-video-only-filter.md).
- **원클릭 저장 — 도구 일부만 저장된 영상이 통째로 중복 처리되던 문제** — 이전에 도구 5개만 저장된 「트렌딩 Top 10」 영상을 다시 저장하면, 그 영상이 기존 항목의 「소개 영상」 링크라는 이유로 바로 중복 처리됐다. 메인 링크로 저장된 경우만 중복으로 보고, 소개 링크로만 쓰였으면 계속 진행해 아직 없는 도구만 저장한다. 도구 목록 영상에 섞인 강좌·가이드 레포(예: ai-engineering-from-scratch)는 버리지 않고 칼럼으로 저장(메인 = 레포, 영상은 소개 링크).

### Changed

- **원클릭 저장 보강** — ① 도구 여럿인 자료가 순차 AI 채우기로 Vercel 300초를 넘겨 멈추던 문제: 항목별 병렬 채우기, Gemini 호출 120초 타임아웃. 확장에 「중단」 버튼·290초 타임아웃, 서비스 워커가 죽어 '저장 중'에 갇힌 상태 감지. 중단되면 서버도 남은 항목 저장 생략. ② AI 개발 도구 자료에서 소개된 도구를 최대 10개까지 각각 저장. 분류 프롬프트에 판단 순서(게임 개발 → AI 도구 소개 → 칼럼)를 넣어 AI 도구를 쓰는 게임 개발·활용 팁 자료가 AI 개발 도구로 빨려 들어가던 문제를 고침 — 기존 저장 재분류 시 게임 개발 최근 6건 중 2→6건, 섹션별 12건씩 36건 중 32건 일치, 점검 스크립트 `npm run eval-classify -w server`. ③ 일반 웹 글은 확장이 렌더링된 탭 본문을 보내 SPA(D2 등)·봇 차단 사이트도 처리, AI 도구 소개 글이면 도구 레포를 메인으로·글은 「소개 글」 추가 링크. ④ 웹 페이지가 글이 아니라 써먹는 사이트 자체(웹 도구·리소스 모음·레퍼런스)면 「유용한 링크」로 분류해 링크 섹션 AI 추천(사이트 요약·분류 태그)으로 저장 — 사이트 홈 4·글 2·AI 도구 2건 시험 8/8. AI 3D·모션 생성 툴과 에이전트 관리 도구는 AI 개발 도구, 웹 표준·브라우저 API는 칼럼으로 규칙 추가하고 기존 3건 이동(Kimodo·Buzz → AI 개발 도구, 메인 = 레포 / HTML in Canvas → 칼럼). ⑤ 문제 보고용 「로그 복사」 — 확장·서버 단계 로그(경과 초)와 결과를 한 번에 복사, 멈추면 마지막 단계가 popup에 보인다.
- **유튜브 AI 채우기 — 자막 fetch 실패 시 Gemini 영상 직접 분석 폴백** — 배포 서버(Vercel) IP에서 유튜브 자막이 막혀 자막 있는 영상도 AI 채우기가 실패하던 문제. 자막을 못 받으면 Gemini가 영상 URL을 직접 보고 자막 대체 텍스트를 만들어 기존 섹션별 AI 정리를 그대로 탄다(Obsidian 클립 붙여넣기 불필요). `maxDuration` 60→300. 게임 개발 도서관 상세에 유튜브 원문 임베드, iframe lazy 로딩. [ADR 0026](decisions/0026-youtube-gemini-digest-fallback.md).
- **About 현행화** — 프로덕션 배포 절을 Vercel 기준으로 다시 쓰고 AWS 절은 「이전 기록」으로 정리. 게임 개발 도서관·MCP 라우트·바로가기·ADR 요약 추가. `mylittlewebsite.p-e.kr`은 현재 사이트에 연결돼 있지 않음을 명시.

### Removed

- **로컬 AI(Ollama) 선택지 제거** — AI 제안은 전부 Gemini. 헤더 AI 전광판(로컬/API 전환)·`X-AI-Provider` 헤더·`aiProvider` 필드·`/api/meta`의 `ai`·`/api/ai-smoke/local`·`ollama-text-provider`·bulk-youtube `--local` 삭제.
- **칼럼·게임 개발 AI 채우기 — Obsidian 클립 입력 제거** — 유튜브도 URL만 넣으면 요약(서버 자막 → 실패 시 Gemini 영상 직접 분석, ADR 0026). 클립 붙여넣기 UI·`youtubeClip` 필드·`parse-obsidian-youtube-clip` 삭제.

## 2026년 7월

### Added

- **CS 면접대비 학습 섹션** — `/learning/cs-interview`. 운영체제·네트워크·자료구조·DB·언어 면접 Q&A 문서, 학습 config(빌드 스크립트·client/server) 등록.

### Changed

- **배포 인프라 — AWS에서 Vercel로 이전** — 프론트(S3+CloudFront)·API(Elastic Beanstalk) 분리 호스팅을 **Vercel 단일 호스팅**으로 통합. Express 앱을 `server/src/app.ts`로 분리(export), 로컬 dev는 `server/src/index.ts`가 `listen`, Vercel은 `api/index.ts`가 서버리스 함수로 감싼다. `vercel.json`(build·output·`/api` rewrite·SPA fallback·`maxDuration`·`includeFiles: docs/learnings/**`) 추가. 프론트·API가 **same-origin**이 되어 CORS·커스텀 API 도메인·`VITE_API_BASE_URL`이 불필요해짐. `project-learning` 섹션 FS 의존은 `includeFiles` + 프로젝트 루트 cwd 폴백([`learning-sections.ts`](../server/src/config/learning-sections.ts))으로 해결. `deploy-aws.yml` 자동 트리거 제거(수동 전용). 자기소개 카드 데모 URL·태그를 Vercel로 갱신. [ADR 0025](decisions/0025-vercel-single-hosting.md), [walkthrough](plans/2026-07-23-vercel-migration.md).

### Fixed

- **Vercel 서버리스 함수 크래시** — `youtube-transcript-text.ts`가 모듈 로드 시점에 `require.resolve`로 패키지 경로를 계산해, 번들에 패키지가 없으면 앱 로드 자체가 실패(모든 `/api` 500 `FUNCTION_INVOCATION_FAILED`). resolve·import를 자막 조회 시점으로 지연. 진단용으로 `api/index.ts`가 초기화 오류를 JSON 응답으로 노출.
- **도메인 만료 알림 — 연장 반영이 +3개월로 계산되던 문제** — 등록/만료 기본값이 3개월 주기(`2026-05-16`~`2026-08-16`)로 남아 있어 「오늘 연장 반영」이 오늘+92일(2026-10-19)로 계산됐다. 실제 도메인(만료 `2027-08-16`, 1년 주기)에 맞춰 등록일을 만료 1년 전(`2026-08-16`)으로 두어 등록~만료 기간을 365일로 정정. client·server config 및 seed SQL 동기화, 기존 DB 행은 `UPDATE`로 현행화. [error-fixes 0007](error-fixes/0007-domain-renew-period-mismatch.md).

## 2026년 6월

### Added

- **게임 개발 도서관 (`/game-dev`)** — 게임 개발 정보(방법론·이론·기술·프로그램)를 유튜브·기사·Git 저장소·블로그글·문서 등 **형식**(`mediaKind`)으로 모으고, 그래픽스·물리·AI·게임플레이·엔진·네트워크·사운드·최적화·기타 **분야**(`category`, 1급 필드)별 **좌측 네비**로 구분. 목록(형식 필터·검색)·상세·관리자 CRUD. 새 테이블 `game_dev_resources`(마이그레이션 `plans/2026-06-22-game-dev-resources-migration.sql`), API `/api/game-dev-resources`, 상단 네비·우측 바로가기 노출. [ADR 0024](decisions/0024-game-dev-library.md).
  - 같은 날 후속: **AI 채우기**(칼럼과 같은 URL·Obsidian 유튜브 클립 방식), og:image·클립 썸네일 **표지** 자동 추출, 형식에 **에셋**(`asset`) 추가, 카드 메뉴 클릭 시 상세 이동·배지 겹침 수정.

- **랜딩 페이지 — 셰이더 오로라 배경** — 진입 페이지(`/`)에 three.js GLSL 프래그먼트 셰이더 오로라 배경(`components/ui/animated-shader-background.tsx`) 적용. 슬로건·가치 칩(Reason-First / Always Extensible / For Humans)·시작하기 CTA를 글래스모피즘으로 재구성. `three`·`lucide-react` 의존성 추가, `index.css` `float` 키프레임. [ADR 0023](decisions/0023-animated-shader-landing.md).

- **프로젝트 페이지 — 치지직 그라데이션 스토어 링크** — [Chrome 웹 스토어](https://chromewebstore.google.com/detail/ooipicoekgocpjfpakkffnibmpkdhjla) 게시 링크(`demoUrl`) 추가.

- **프로젝트 페이지 — CHEESESTORM** — 치지직 스트리머 HotS 내전 전적·티어리스트 [CheeseStorm-website](https://github.com/hongci9999/CheeseStorm-website), [Vercel 데모](https://cheese-storm-website.vercel.app), 스크린샷 `client/public/projects/cheese-storm/`.

- **타로 — 카드 이미지 출처·저작권 안내** — 오늘의 타로 운세 위젯 우상단 정보 버튼. 호버·포커스 시 이영도 『눈물을 마시는새』 아트북 『한계선을 넘다』 AI 변형 출처와 비영리·수익 창출 금지 안내.

- **메인 — 최신 기술 콘텐츠 블로그 RSS** — D2 Hello world 영상과 함께 [GitHub Blog](https://github.blog/)·[NVIDIA Blog](https://developer.nvidia.com/blog/)·[MIT Technology Review Korea](https://www.technologyreview.kr/)·[Google Developers KR](https://developers-kr.googleblog.com/) 최신글 1건씩 표시. `rss-feed.ts`·`tech-blogs.ts`, `GET /api/d2-helloworld/latest` → `{ d2Video, blogs }`.

- **메인 — D2 Hello world 최신 영상 위젯** — [NAVER D2 Hello world](https://d2.naver.com/helloworld) Atom 피드(`d2.atom`)에서 Engineering Day 영상 최신 1건 표시. `GET /api/d2-helloworld/latest`, NAVER TV oembed 썸네일, 메인 그리드 하단 전폭 슬롯.

- **메인 — CS 한 조각 위젯** — [gyoogle/tech-interview-for-developer](https://github.com/gyoogle/tech-interview-for-developer)의 CS·알고리즘·디자인 패턴·웹·언어 폴더에서 무작위 `.md` 1건 표시. `GET /api/tech-interview/random`, GeekNews 아래 그리드 슬롯(`col-start`/`row-start` 고정). 새로고침·「다른 문서」·「원문 보기」.

- **유용한 링크 — 즐겨찾기만 보기** — `?featured=1` URL 필터, 사이드바·모바일 「즐겨찾기만」 토글. 메인 즐겨찾기 위젯 링크를 `/links?featured=1`로 연결.

- **칼럼 스크랩 — Obsidian 유튜브 클립 붙여넣기** — Web Clipper `raw/youtube` 노트(frontmatter·JSON 템플릿·트랜스크립트)를 textarea에 붙여넣거나 파일로 가져와 AI 요약. `POST /api/column-scraps/ai-fill`에 `youtubeClip` 필드, `parse-obsidian-youtube-clip.ts`. 비표준 JSON(`noteNameFormat` 따옴표 깨짐)도 regex 폴백 파싱. [ADR 0022](decisions/0022-obsidian-youtube-clip-column-scrap.md), [learnings 0037](learnings/0037-obsidian-youtube-clip-column-scrap.md).

- **프로젝트 페이지 — LLM Wiki** — Karpathy LLM Wiki 패턴 기반 Obsidian·Claude Code·Graphify 개인 지식 베이스 카드 추가. [LinkedIn 구축 후기](https://www.linkedin.com/posts/ingee-hong99_llmwiki-graphify-obsidian-share-7468332115928133632-h891/) 링크(`postUrl`), LinkedIn URL일 때 구축 후기 버튼에 아이콘 표시. 스크린샷 `client/public/projects/llm-wiki/`.
- **프로젝트 페이지 (`/project`)** — 2열 그리드, 포트폴리오 등록 최신순(맨 아래가 최초 등록). **HICC 동아리 박람회**([hicc-expo-project](https://github.com/hongci9999/hicc-expo-project)), **치지직 구독채널 그라데이션**([chzzk-subscribe-gradation](https://github.com/hongci9999/chzzk-subscribe-gradation)) 카드·스크린샷(`client/public/projects/`).

### Changed

- **프로젝트 카드 — 라이브/스토어 버튼 위치** — `demoUrl` 버튼을 하단 버튼 행에서 **제목 옆**으로 이동, ping 도트로 강조. Chrome 웹 스토어 링크면 「스토어」, 그 외 「라이브」 라벨(`isChromeStoreUrl`).

- **프로젝트 페이지 — 세미나 통합** — 「발표 · 세미나」 별도 섹션 제거. Docker 세미나를 프로젝트 그리드 맨 아래 카드로 이동, `ProjectCard`에 `pdfUrl`·PDF 커버 지원. `ProjectPresentationCard` 삭제.

- **메인 — 최신 기술 콘텐츠 레이아웃** — 2열 그리드 → D2·블로그 항목당 1행 스택. 그리드 `row-span`·`h-full` 조정으로 카드 하단 빈 여백 축소.

- **스크롤바** — 테마 변수 기반 얇은 둥근 thumb(WebKit·Firefox), `scrollbar-gutter` 유틸. 페이지·위젯·사이드바 스크롤 영역에 적용.

- **유튜브 AI 요약 — 자막·메타데이터 통합** — API(Gemini) 모드의 영상 직접 분석(`completeWithYoutubeUrl`)을 제거하고, InnerTube·caption track으로 **제목·채널·설명+자막**을 추출한 뒤 Ollama·Gemini 모두 텍스트 `complete`로 요약한다. `youtube-content.ts` 추가, `GET /api/meta` `features.columnScrapYoutubeTranscript`. [ADR 0021](decisions/0021-youtube-transcript-unified-ai-path.md), [learnings 0036](learnings/0036-youtube-content-bundle-transcript.md).
- **패치노트 (`/patch-notes`)** — `CHANGELOG` 월별 `## YYYY년 M월` 구조, 카테고리 뱃지·월 제목 스타일, 본문 가독성(`doc-reader`). `[Unreleased]`·버전 목차 제거.
- **About** — 패치노트 안내에 월별 정리 명시.

### Fixed

- **목록 검색 한글 IME** — URL 즉시 동기화 제어 input에서 자음·모음 분리되던 문제. `useListPageSearchInput`(로컬 state + composition + 디바운스 URL)을 칼럼·AI 도구·링크 검색에 적용.

- **메인 즐겨찾기 위젯 overflow** — 링크가 카드 밖으로 넘치던 문제. `min-h-0`·내부 `overflow-y-auto`·그리드 슬롯 `overflow-hidden`.

- **GitHub Actions EB 배포 IAM 권한 부족** — `main` 푸시 후 프론트(S3·CloudFront)만 갱신되고 API는 `update-environment` 실패로 구버전 유지. 역할 `github-actions-mylittlewebsite-deploy` 인라인 정책 `deploy-github-minimal`에 S3 ACL·버킷 정책·DeleteObject, CloudFormation `DescribeStackResource`, Auto Scaling, (권장) EC2 Describe 등을 순차 추가 후 2026-06-08 배포 성공. [error-fixes 0006](error-fixes/0006-github-actions-eb-iam-deploy.md).

- **배포 환경 유튜브 URL만으로 칼럼 AI 요약 실패** — 로컬에서는 YouTube URL→서버 자막 fetch→AI가 됐으나 EB 등 배포에서는 YouTube가 서버 IP에 자막을 잘 주지 않아 「자막 없음」 400이 잦았음. Obsidian 클립 붙여넣기로 **클라이언트(Clipper)가 받은 자막**을 서버에 넘기는 경로 추가. URL-only는 fetch 성공 환경에서 계속 사용.

- **목록 페이지 뒤로가기·링크 UX** — 칼럼·AI 도구·링크 모음: 상세(또는 다른 화면)에서 뒤로가기 시 검색·필터·스크롤이 초기화되던 문제 수정. 카드를 `<Link>`로 교체해 휠 클릭(새 탭) 지원. 필터·검색은 URL 쿼리, 스크롤은 `sessionStorage` 복원(`useListPageScrollRestore`). [ADR 0020](docs/decisions/0020-list-page-navigation-state.md)

## 2026년 5월

### Changed

- **About 자기서술** — `about.md` 전면 개정(foundation 3원칙, 방문자 시나리오, 왜/ADR, 라우트·midnight 동기화, Mermaid 안내 수정). **AWS 프로덕션 배포** 절(URL·S3/CF/EB·CI/CD·CORS·도메인·문서 링크). `/about` 목차·heading 앵커·로딩 스켈레톤. 계획: `docs/plans/2026-05-25-about-page-self-documentation-design.md`. ADR `0008`·`0009` 다크 테마 id `midnight` 반영.

### Added

- **메인 도메인 만료 알림** — `/main` `DomainExpiryNotice`: 내도메인.한국 `mylittlewebsite.p-e.kr`, 등록~만료(기본 2026-05-16~08-16) **경과 비율** 그라데이션 바, **만료 30일 전** 하단 쐐기 마커. 관리자 **「오늘 연장 반영」** → `POST /api/site-domain/renew`. DB `site_domain_settings`([SQL](docs/plans/2026-05-19-site-domain-settings.sql)), [ADR 0019](docs/decisions/0019-site-domain-expiry-notice.md), [api-spec §9](docs/api-spec.md).

### Changed

- **정보처리기사 실기 학습 폴더** — `00_안내`·`Templates` 제거, `10_체계형_학습자료` → `01_과목별_핵심정리`(과목별 이론·키워드 노트). `SQL_프로그래밍`은 실습·문제 폴더로 유지. `npm run build:learning-config` 반영.

### Fixed

- **학습 기록 프로덕션(CloudFront+EB)** — API가 빈 `nodes`를 줄 때 config 폴백 미적용으로 「준비 중」만 보이던 문제 수정; `/learnings/*` md는 `learningMarkdownUrl`로 정적(CloudFront) fetch; 섹션 목록 SQLD·빅데이터 순서 깜빡임은 `mergeLearningSectionSummaries`로 config 순서 고정; 과목 **부가 설명** 깜빡임은 config 트리가 있으면 상세 API 미호출(`shouldUseLearningConfigOnly`). [error-fixes/0005](error-fixes/0005-learning-production-split-hosting.md)
- **타로 위젯 배포 시 카드 이미지 미표시** — `/src/...` 개발 전용 경로를 `import.meta.url` 기반 에셋 URL로 변경(`TarotCard.tsx`, `tarot-major.ts`). 프로덕션 빌드에 PNG가 `dist/assets/`로 포함됨. 문서: [error-fixes/0004](error-fixes/0004-tarot-deploy-image-paths.md), [learnings/0035](learnings/0035-vite-src-asset-import-meta-url.md)

### Changed

- **문서** — `docs/journal/2026-05.md` (`## 2026-05-16`): S3·CloudFront(OAC)·Origin path 실수 정리; `docs/plans/2026-05-04-aws-first-deploy-walkthrough.md` §3에 Origin path vs Default root object 주의 추가
- **문서** — 첫 AWS 프로덕션 배포 성공 회고·운영 URL·트러블슈팅 정리 ([0034](docs/learnings/0034-aws-first-production-deploy-success.md), [0018](docs/decisions/0018-aws-production-split-hosting.md), [error-fixes/0003](docs/error-fixes/0003-aws-eb-cloudfront-cors-deploy.md)); walkthrough §7·체크리스트 갱신

### Added

- **API 서브도메인 이전 가이드** — [plans/2026-05-19-api-subdomain-migration.md](docs/plans/2026-05-19-api-subdomain-migration.md): `api.mylittlewebsite.p-e.kr` + 루트 CloudFront 커스텀 도메인, ACM(서울/us-east-1)·DNS·EB·GitHub Variables·CORS·체크리스트

### Added

- **SQLD 학습 기록 섹션** — `client/public/learnings/SQLD/`, `learning-sqld.ts`(빌드 스크립트), `LEARNING_SECTIONS`·`/learning/sqld/*` 라우팅; 1과목 데이터 모델링 노트 14편
- **프로젝트 페이지 (`/project`)** — `shared/config/projects.ts`·`ProjectCard` 위젯: GitHub·라이브 데모 링크, 스크린샷(단일·3열 갤러리), 태그·상태; 항목 **myLittleWebsite**(프로덕션 캡처), **hum-my**(졸업 프로젝트·3단 UI 캡처)
- **GitHub Actions AWS 배포** — `.github/workflows/deploy-aws.yml` (`main` / `workflow_dispatch`): 프론트 S3 sync·CloudFront invalidation, EB zip·`create-application-version`·`update-environment`; `scripts/package-eb-bundle.sh`
- **첫 AWS 배포 실습 가이드** — `docs/plans/2026-05-04-aws-first-deploy-walkthrough.md` (로컬 빌드·LISTEN_HOST·S3·CloudFront·**Elastic Beanstalk**(zip·환경 속성·헬스·CORS)·GitHub 연동 안내); [0025 허브](docs/learnings/0025-aws-deployment-series-hub.md)에서 링크
- **AWS 배포 학습 시리즈 (`docs/learnings/0025`–`0033`)**
  - 허브·목차(0025), 배포 공통 개념(0026), 네트워크·HTTPS(0027), AWS 계정·IAM·과금(0028)
  - Vite 정적 배포 S3·CloudFront(0029), Express API 호스팅 선택지(0030), 프론트·API 연결·CORS(0031)
  - GitHub Actions·OIDC 개요(0032), 운영·보안·트러블슈팅(0033)
  - `docs/README.md` 학습 표에 시리즈 안내 및 행 추가

## 2026년 4월

### Added

- **메인 타로 운세 위젯(메이저 아르카나 3장)**
  - `TarotDailyWidget` 추가: 초기 흐림 뒷면 3장 + `운세보기` 시작 버튼
  - 카드별 독립 연출: 클릭 시 회전→정/역 방향 확정→앞면 공개
  - 애니메이션 중 재클릭 시 해당 카드만 즉시 앞면 공개
- **타로 해석 API 통합**
  - `POST /api/tarot/reading` 추가
  - 로컬(rule-based)/API(LLM) 경로 모두 공통 `TarotReadingResponse` 스키마 반환
  - API 출력 비정형 시 서버 정규화로 필드 보정
- **타로 해석 로컬 엔진/프롬프트**
  - `tarot-local-interpreter`(규칙 기반) 및 `tarot-reading.prompts`(API JSON 강제) 추가
- **타로 관련 설계·구현 계획 및 ADR**
  - 계획: `docs/plans/2026-04-08-tarot-daily-widget-design.md`, `docs/plans/2026-04-08-tarot-daily-widget-implementation.md`
  - 결정: `docs/decisions/0017-tarot-reading-schema-and-provider-strategy.md`

- **링크 AI: 분류 태그(`valueIds`) 자동 제안** — `POST /api/links/ai-suggest`가 DB 분류 축·값 카탈로그를 프롬프트에 넣고, 검증된 id만 응답; `LinkForm`에서 기존 선택에 병합
- **연결 테스트** — 페이지 `/ai-smoke-test`, `GET /api/health`(Vite 프록시용), `GET /api/ai-smoke/local`(Ollama tags + 짧은 generate)
- **클라이언트 AI 제공자 기본 설정** — `shared/lib/ai-provider-preference.ts`: `localStorage` + 요청 헤더 `X-AI-Provider` + POST 본문 `aiProvider`(프록시 환경 대비)

- **서버 AI: Gemini(Google) 텍스트 제공자**
  - API 모드: `X-AI-Provider: api` 또는 JSON `aiProvider: "api"`, `GEMINI_API_KEY` 또는 `GOOGLE_AI_API_KEY`, 선택 `GEMINI_MODEL`
  - `server/src/services/ai/providers/gemini-text-provider.ts`, 레지스트리 `getAiTextProvider(preference)` 분기
  - 의사결정: [0016](decisions/0016-gemini-youtube-transcript-and-public-meta.md), 학습: [0023](learnings/0023-youtube-transcript-cjs-load.md)
- **유튜브 URL → 자막 텍스트 병합** (`youtube-transcript`, `createRequire`로 CJS 로드)
  - `fetchWebsiteContent`에 자막 병합·`youtubeMissingTranscript` 플래그
  - 링크 AI 제안·칼럼 스크랩·AI 도구 스크랩 AI 경로: 유튜브인데 자막 없으면 400(고정 안내 메시지)
- **공개 `GET /api/meta`**
  - 응답 `ai: { local, api }` — 각각 `mode`·`label`(모델·호스트 요약), 헤더 제공자 UI·툴팁용
- **헤더 AI 상태** (`AiStatusTicker`)
  - 닫힌 상태: 「로컬 AI」/「API」만 표시. 클릭 시 드롭다운으로 전환, `localStorage` 저장(기본 로컬). 상세 라벨은 툴팁·메뉴

- **메인 위젯 섹션 벤토 그리드 기초 적용**
  - `WidgetGrid` 추가: `/main` 위젯 영역을 12컬럼 기반 그리드로 관리
  - `main-widget-layout` 설정 추가: 위젯별 `col-span`/`row-span` 배치 메타 분리
  - `EmptyPlaceholderWidget` 추가: 우측 7x7 슬롯을 임시 위젯으로 시각화
- **GeekNews 최신 위젯 추가**
  - 메인 빈 슬롯을 `오늘의 GeekNews` 위젯으로 교체, 최신 5개 노출
  - 서버 API `GET /api/geeknews/latest?limit=5` 추가
  - RSS 파싱(`item`/`entry`) + 메모리 캐시 TTL 적용
- **RSS 학습 문서 추가/보강**
  - `learnings/0024-rss-basics.md` 추가
  - GeekNews 위젯 적용 사례와 구현 포인트 정리
- **에러 픽스 문서 추가**
  - `error-fixes/0002-main-widget-reload-cache.md` 추가
  - 메인 위젯 페이지 이동 후 재로딩 이슈 원인/수정/재사용 패턴 기록
- **메인 위젯 섹션 리디자인 계획 문서**
  - `docs/plans/2026-04-01-main-widget-section-refinement-design.md` 추가
  - 구조 강조(벤토 리듬·위계·상태 일관성) 방향으로 개선 범위/검증 기준 정리

## 2026년 3월

### Added

- **칼럼 스크랩 (`column_scraps`)**
  - DB: `source_kind`에 `x`(X/트위터), `extra_links` JSONB(라벨+URL 배열). 신규: `docs/plans/2026-03-24-column-scraps-migration.sql`, 기존 DB: `2026-03-24-column-scraps-add-x-kind.sql`, `2026-03-24-column-scraps-extra-links.sql`
  - API: `GET/POST/PATCH/DELETE /api/column-scraps`, `GET .../by-slug/:slug`, `POST .../ai-fill`(인증, 로컬 Ollama로 폼 자동 채움)
  - 서버: `fetch-website`에 `og:image` 추출(표지용), `ollama.suggestColumnScrapFromUrl` — HTML 심층 분석 → JSON 필드, 본문 짧으면 확장 재생성; X/Twitter는 fetch 생략(오류 HTML 오염 방지)
  - 클라이언트: `/column`, `/column/:slug`, `ColumnScrapAdminDialog`, 목록 카드 그리드·필터·⋮ 메뉴(편집·삭제), 상세에 추가 링크·유튜브 형식 임베드(기존)
  - 마크다운: `MarkdownWithMath`에서 본문 내 YouTube `href`면 iframe(nocookie) + 링크
  - decisions 0014, learnings 0020, `docs/api-spec.md` §6·§7 스크랩 API
- **AI 개발도구 목록 UX**
  - `AiDevToolsPage`: 행 우측 ⋮ 메뉴로 편집·삭제; `AiToolScrapAdminDialog`에서 하단 「전체 목록」 제거(목록은 페이지에서만)
- **공통 `OverflowMenu`** (`client/src/shared/ui/OverflowMenu.tsx`)
  - 세로 점 메뉴, 바깥 클릭 닫힘, 카드 클릭과 분리(`stopPropagation`)
- **칼럼·AI 개발도구 목록·상세 좌우 여백**
  - `px-5 sm:px-8 md:px-10` 등으로 가독성 개선
- **링크 관리 페이지 · 태그 관리**
  - `/links/admin`에서 「링크 관리」 / 「태그 관리」 전환
  - 목적(purpose)·종류(medium): 상위 태그 추가, 이름 수정, 삭제, 목적은 하위 태그 추가
  - API: `PATCH /api/links/values/:valueId`, `DELETE /api/links/values/:valueId`, `POST /values`에 `parentId`(목적만) 지원
  - 위젯: `widgets/LinksTagManager`
- **즐겨찾기 링크 DB 전환 (사이트 대표 추천)**
  - `links` 테이블: `is_featured`, `featured_sort_order` 컬럼 추가
  - `GET /api/links/featured` (공개): 메인 추천 링크 목록
  - 관리자만 메인 추천 토글 (Links 페이지 별 아이콘, Links 관리 LinkForm 체크박스)
  - FavoriteLinksWidget: API 조회로 전환, "메인 추천 링크" 문구
  - decisions 0013: DB 저장 방식 채택
  - 마이그레이션: `docs/plans/2026-03-23-featured-links-migration.sql`

### Fixed

- **`npm run build`(server)** — `learning.ts` 와일드카드 경로에서 `req.params[0]` 타입 오류 수정(`wildcardTail` 헬퍼).
- **`youtube-transcript` 로드** — `node dist/index.js`·Elastic Beanstalk에서 `ERR_PACKAGE_PATH_NOT_EXPORTED` 방지: `package.json` 경로로 패키지 루트를 잡은 뒤 `dist/youtube-transcript.esm.js` 를 동적 `import` ([0023](docs/learnings/0023-youtube-transcript-cjs-load.md) 보강).

### Changed

- **서버 리스닝 주소** — 배포 시 외부에서 붙을 수 있도록 `LISTEN_HOST` 환경 변수 추가(기본 `127.0.0.1`, AWS 등에서는 `0.0.0.0`)
- **AI 제공자 라우팅** — 전역 `AI_TEXT_PROVIDER` 환경 변수 단일 분기 제거. 요청마다 `X-AI-Provider` / `aiProvider`로 Ollama·Gemini 선택(미지정 시 로컬)
- **기본 Ollama 모델** — `gemma4` (`DEFAULT_OLLAMA_MODEL`, `ollama-text-provider.ts` + 레지스트리 메타)
- **Vite 개발 서버 `/api` 프록시** — 대상 `127.0.0.1`, 장시간 AI 채우기용 `proxyReq.setTimeout(600_000)`
- **문서** — 루트/README, `docs/README`, `docs/api-spec`(메타·헬스·스모크·ai-suggest·ai-fill), decisions [0012](decisions/0012-ollama-ai-links.md), learnings [0020](learnings/0020-column-scrap-markdown-youtube.md)

- **메인 위젯 섹션 UI 조정**
  - `FavoriteLinksWidget`: 헤더 영역 축소, 제목 톤을 회색 계열로 조정, 로딩 스켈레톤/포커스 스타일 정리
  - 링크 타이틀 hover 시 전체 글자색이 바뀌던 동작 제거(가독성/일관성 개선)
  - 문구 정리: "메인 추천 링크" → "즐겨찾기 링크"
  - 우측 빈 슬롯을 GeekNews 위젯으로 전환
- **메인 위젯 데이터 로딩 방식 개선**
  - 페이지 이동 후 메인 복귀 시 위젯이 매번 재로딩되는 문제를 완화
  - 공통 캐시 유틸 `shared/lib/resource-cache.ts` 추가
  - `FavoriteLinksWidget`, `GeekNewsWidget`에 캐시 우선 렌더 + 중복 요청 방지 적용
- **메인 히어로 정리**
  - `Hero`의 미사용 `introWidget` 참조 제거 (타입체크 오류 예방)
- **그리드 셀 크기 동기화 방식 개선**
  - `WidgetGrid`에서 `ResizeObserver` 기반으로 셀 단위 크기를 계산해 열/행 1칸 스케일을 동일하게 적용

- **서버 AI 제안 코드 구조** (`server/src/services/ai/`)
  - `AiTextProvider` + Ollama 구현(`createOllamaTextProvider`) + `getAiTextProvider()` 레지스트리
  - 기능별 프롬프트 객체: `prompts/link-meta`, `column-scrap`, `ai-tool-scrap`
  - 유스케이스: `suggest-link-meta`, `suggest-column-scrap`, `suggest-ai-tool-scrap`; `services/ollama.ts`는 라우트 호환 재export
  - decisions [0015](decisions/0015-ai-text-provider-abstraction.md), learnings [0021](learnings/0021-server-ai-prompt-provider-layout.md)
- **스크랩 관리 다이얼로그 피드백**
  - `ColumnScrapAdminDialog`·`AiToolScrapAdminDialog`: 인라인 `message` state 제거, 저장·AI 채우기 실패 시 `window.alert`
- **칼럼 스크랩 AI 채우기 품질**
  - 1단계 분석 분량·항목 확대(주제·사실·구조·독자·활용·한계)
  - `summary`(한 줄)와 `bodyMd`(`## 요약` / `## 상세 정리`) 구조 명시, 상세 분량 목표(1200자+ 등)
  - 본문이 짧게 나오면 심층 분석 기반으로 마크다운 본문만 한 번 더 생성하는 폴백
- **스크랩 관리 다이얼로그**
  - `ColumnScrapAdminDialog`·`AiToolScrapAdminDialog`: 하단 「전체 목록」 제거 → 편집·삭제는 목록 페이지 ⋮ 메뉴에서만
  - 동 다이얼로그: AI 자동 입력 버튼 문구 「AI 채우기」 등 정리

### Added (이전)

- **Supabase Keep-Alive + GitHub Actions**
  - Supabase 무료 티어 7일 비활성 정지 방지
  - `keepalive` 전용 테이블 (id, pinged_at), REST API로 매일 조회
  - `.github/workflows/supabase-keepalive.yml` cron 스케줄
  - GitHub Secrets: `SUPABASE_URL`, `SUPABASE_ANON_KEY` 필요
  - 설계: `docs/plans/2026-03-13-supabase-keepalive-github-actions.md`
  - 학습: `docs/learnings/0019-github-actions.md`
- **링크 AI 자동 설명·분류 구현**
  - POST /api/links/ai-suggest: Ollama(lfm2:24b) 호출, **URL만** 있어도 제목·설명·태그 추천
  - LinkForm (widgets): 링크 추가·수정 공통 폼, AI로 채우기, 진행 상태(URL 전송→AI 분석→완료) 시각화
  - AddLinkDialog: LinksPage 검색창 "추가", LinksAdminPage "새 링크 추가" → 팝업
  - LinksAdminPage: LinkForm으로 수정 폼 통합
- **태그 추가·분류 (목적/종류)**
  - POST /api/links/values: dimensionSlug(purpose|medium) 필수, 목적 또는 종류에 새 태그 생성
  - LinkForm: 목적·종류 각각 "새 태그" 입력 + 추가 버튼
  - AI suggest: suggestedLabels에 dimension 포함, 새 태그는 지정 dimension에 생성
  - custom 축 태그 → 종류 마이그레이션: `docs/plans/2026-03-13-migrate-custom-tags-to-purpose.sql`
- **AI 링크 추천 2단계 분석**
  - 1단계: 웹사이트 fetch(cheerio) → AI가 사이트 내용 분석
  - 2단계: 분석 결과를 바탕으로 제목·설명·태그 생성
  - fetch 실패 시 URL만으로 기존 방식 폴백
- **AI 분석 결과 보기**: LinkForm에서 "AI 분석 결과 보기" 버튼 → Dialog로 원시 응답 표시
- **링크 AI 자동 설명·분류 설계**
  - 설계: `docs/plans/2026-03-13-links-ai-suggest-design.md`
  - decisions 0012: Ollama 서버 방식 채택 ADR
  - 옵션: WebLLM(브라우저), Ollama(클라이언트/서버) 비교
  - 추천: Ollama 서버 방식 (어느 PC에서 접속해도 동작, AWS 배포 시 동일)
  - learnings 0018: Ollama, WebLLM 기술 상세
- **학습 기록 동적 폴더 스캔** (1번 방식)
  - 서버: `server/src/config/learning-sections.ts` 섹션 정의, `services/learning-scan.ts` 런타임 스캔
  - API: `GET /sections` DB 우선 → config 폴백, `GET /sections/:id` DB 우선 → 폴더 스캔 폴백
  - 클라이언트: API에서 섹션 목록 조회, `learning/:sectionId/*` 동적 라우팅
  - `.md` 폴더 추가 시 빌드 없이 즉시 목록 반영
  - `decisions 0011` - 학습 기록 동적 섹션 (새 섹션 추가 방법)
- **즐겨찾기 링크 위젯** (→ 2026-03 DB 전환으로 변경됨)
  - 유용한 링크 페이지: 링크 카드에 별 아이콘, 클릭 시 즐겨찾기 토글
  - 메인 페이지: 위젯 영역에 즐겨찾기 링크 표시, 없으면 "즐겨찾기 링크 없습니다"
  - `useFavoriteLinks` 훅 (DB 전환 시 제거), `FavoriteLinksWidget`
- **유용한 링크 페이지 + 사이트 전체 관리자 인증**
  - 설계: `docs/plans/2026-03-03-links-admin-design.md`, 구현 계획, 스키마·RLS SQL
  - 인증: Supabase Auth, JWT 기반 서버 검증, Remember Me, `/login` 전용 페이지
  - 링크 API: `GET/POST/PATCH/DELETE /api/links`, `GET /api/links/dimensions` (공개/인증 분리)
  - 라우트: `/links` (목록), `/links/admin` (CRUD), `/admin` (관리자 허브), `/login`
  - 분류: 축(dimension) + 계층형 값(목적·종류), 필터·검색·정렬
- **학습 폴더 DB API** (Phase 2·3)
  - 서버: Supabase 연동 (`db/supabase.ts`, `db/queries/learning.ts`), `GET /api/learning/sections`, `/sections/:sectionId`
  - 클라이언트: `fetchLearningSection()` API 호출, API 실패 시 config 폴백
  - env 선행 로드 (`server/src/env.ts`), dotenv
- **에러 픽스 기록** - `docs/error-fixes/` 폴더, 오류·원인·수정 방법 정리
  - 0001: 학습 폴더·config 관련 (EADDRINUSE, env 로드, API 폴백, config 자동생성, 99_노트 children)
- **학습 폴더 config 자동 생성** - `scripts/build-learning-config.mjs`, `npm run build:learning-config`
  - `public/learnings/정처기` 폴더 스캔 → `learning-info-engineer.ts` 자동 생성 (95개 md 반영)
- **decisions 0010** - 학습 폴더 config 자동 생성
- **파일 구조형 패턴 재귀화** - 깊이 제한 없이 확장 가능
  - `FileStructureNode`: children(재귀) 또는 docs
  - `FileStructureBrowserPage`: splat 라우트로 node-list/doc-list/doc 통합
  - `resolveFileStructurePath()`: 경로 기반 재귀 해석
  - 라우트: `learning/info-engineer/*` (splat)
- **학습자료 페이지 - 정보처리기사 프로토타입** (Phase 1 MVP)
  - 파일 구조형 3단계 네비게이션: `/learning` → `/learning/info-engineer` → `/learning/info-engineer/:categoryId` → 문서 뷰어
  - `FileListItem` 공통 컴포넌트: 가로 전체 직사각형, 세로 배치, 제목·부가설명
  - Learning* 페이지는 FileStructure* 래퍼로 전환
  - 샘플 md: `client/public/learnings/정처기/01_소프트웨어설계/` (sdlc.md, uml.md)
- **헤더 breadcrumb** - 파일 경로 형태 (`myLittleWebsite / 학습자료 / 정보처리기사 / ...`)
  - `useBreadcrumb` 훅, 경로별 클릭 가능 링크
- **@tailwindcss/typography** - prose 클래스로 마크다운 본문 스타일링

### Changed

- **링크 카드 UI**
  - 표시 순서: 제목 → 태그 → 설명 → URL
  - 태그: 목적/종류 구분 표시, 알약 크기 축소 (text-[10px], rounded-full)
  - 설명: 폰트 축소(text-xs), 더보기 버튼(호버 시 전문 툴팁)
  - URL: 카드 하단, 매우 작게(text-[9px])
- **AI 링크 추천 프롬프트**
  - 제목: 사이트 이름(브랜드명)만, 설명 아님
  - 설명: 문어체, "이 사이트는" 등 구어체 금지
  - 종류 태그 필수 포함, 웹사이트와 무관한 태그 금지
- **헤더 관리자 링크**
  - '관리' → '관리자 페이지' (로그인 시), shadcn Button variant="outline" size="sm" 적용
  - 브레드크럼 `/admin` 경로: '관리' → '관리자 페이지'
- **디자인 룰 (0009)** - 토큰별 용도·호버 기준
  - primary: 메인 링크(기본), CTA, 포커스 링
  - secondary: 호버, 강조(선택·활성), 즐겨찾기, 배지
  - 인터랙션: `hover:border-secondary/20`, `hover:text-secondary`
  - 네비게이션 활성: `border-secondary`, `text-secondary`
- **유용한 링크 페이지 색상** - 새 룰에 맞춰 secondary 적용
  - 필터 칩 선택: `bg-secondary`, 미선택 호버: `hover:text-secondary`
  - 링크 카드·제목·즐겨찾기 별 호버: secondary
  - 로딩 스피너: `border-secondary`
- **다크 모드(dark-slate) secondary**
  - `oklch(0.35 0.05 260)` → `oklch(0.6 0.1 260)` (호버 텍스트 가독성)
  - secondary-foreground: `oklch(0.1 0 0)` (배경 사용 시 대비)
- **유용한 링크 페이지 레이아웃**
  - 검색창: 상단 중앙 고정 (`sticky top-16`), pill 스타일
  - 좌측 사이드바(lg+): 태그 선택, 정렬, 링크 관리, 필터 초기화
  - 모바일: 상단에 필터·정렬·링크관리 한 줄 배치
- **링크 관리 페이지 UI**
  - 로그아웃: LinksAdminPage에서 제거 → AdminPage로 이동
  - 추가 폼: 버튼 제거, 상단에 항상 노출(새 링크 추가/링크 수정)
  - pill 스타일 입력·버튼, rounded-xl 폼
- **유용한 링크·링크 관리 디자인**
  - pill 검색·필터 칩, 카드 호버 lift, 외부 링크 아이콘
  - 레퍼런스: `docs/plans/2026-02-26-design-references.md` §4 링크/북마크 UI
- **학습 문서 뷰어(DocViewer)** - 읽기용 디자인 개선
  - 최적 읽기 폭 65ch, 줄간격 1.75, 본문 0.9375rem
  - 제목(h1~h4) 계층·여백·구분선, 인용문·코드블록·테이블 스타일
  - 문서 제목 상단 배치, "← 목록" 버튼 스타일 조정
- **바로가기(RightSidebar)** - 플로팅 패널로 전환
  - 고정 사이드바 → 오른쪽 세로 중앙 플로팅 (fixed right-0 top-1/2)
  - 메인 영역 `lg:pr-40`로 플로팅 영역 침범 방지
  - 버튼·아이콘 크기 축소 (w-40, compact 스타일)
- **헤더** - 로고+라벨 → breadcrumb 형태로 전환, text-xl font-semibold 유지
- **FileListItem** - 왼쪽 패딩(pl-12), 높이(py-6), 폰트(text-lg), 부가설명 제목 하단 배치
- **학습자료 페이지** - 카드 그리드 → 파일 구조형 풀폭 리스트로 전환

## 2026년 2월

### Added

- **디자인 플레이그라운드** (`/design-playground`) - 폰트·색상·컴포넌트 스타일 실시간 비교·결정 도구
  - 폰트: 본문 7종, 코드 8종
  - 색상 테마: 복수 선택 가능, 20+ 테마 (light, dark, warm, cool, forest, navy 등)
  - 모서리·그림자·트랜지션
  - 컴포넌트 미리보기: Button, Card, 선택지(단일/다중/토글), 메뉴, 코드블록, 입력칸, 타이포그래피(굵기·줄간격·제목/본문 크기), 탭, 배지, 토글, 페이지네이션, 프로그레스, 토스트, 드롭다운
  - 선택 결과 마크다운 복사 (AI 전달용)
- **About 페이지** - 사이트 소개, 디자인 플레이그라운드 링크 추가
- **랜딩 페이지** - 스크롤 기반 표어 애니메이션 ("끊임없이 배워나가는..."), 홈 버튼으로 메인 이동
- **메인 허브** - About/Portfolio/Blog 카드 그리드, config 기반 확장 가능
- **플레이스홀더 페이지** - About, Portfolio, Blog (준비 중)
- **ESLint + Prettier** - .prettierrc, .prettierignore, eslint-config-prettier, 루트 format/format:check 스크립트
- **react-refresh 규칙 전역 비활성화** - shadcn 컴포넌트(컴포넌트+variants export) 패턴 허용
- **Superpowers 프로젝트 전용 설치** - .cursor/skills/superpowers 클론, superpowers-bootstrap.mdc 룰 (이 프로젝트에서만 적용)
- learnings 0002 보강: 수동 설치 CLI (PowerShell 경로 수정, 프로젝트 전용 방법 C), Bootstrap 역할·출처
- **파일 구조형 패턴 학습 자료** (learnings 0010~0014)
  - Part 1: 배경·목표·아키텍처 개요
  - Part 2: 재귀 타입 (FileStructureNode, ResolveResult)
  - Part 3: 경로 해석 (resolveFromNodes 재귀)
  - Part 4: UI 통합 (FileStructureBrowserPage, splat 라우트)
  - Part 5: 확장 방법 (새 섹션, 깊은 중첩)
- **docs/learnings/** - 학습 내용 정리용 (개념·동작 방식)
- docs-record 룰에 learnings 규칙 추가
- learnings 0001: npm workspaces 동작 방식, 0002: Superpowers 에이전트 워크플로우
- **client/** - Vite + React + TypeScript 프론트엔드 (components, pages, hooks, utils)
- **server/** - Express + TypeScript 백엔드 (routes, controllers, services, db)
- 루트 package.json - npm workspaces, concurrently로 client/server 동시 실행
- .gitignore - node_modules, dist, env, 로그 등
- 프로젝트 핵심 원칙 룰 (foundation.mdc) - 이유 기반, 자기서술, 확장성
- Git 작업 규칙 (git.mdc) - Conventional Commits, 브랜치 전략, Windows 한글 인코딩
- 기술 스택·폴더 구조 룰 (stack-structure.mdc) - React, Node, Supabase
- 프로젝트 기록 룰 (docs-record.mdc) - CHANGELOG, ADR, journal
- docs/ 폴더 및 초기 구조 (CHANGELOG, decisions, journal)
- 의사결정 기록: 0001 기술 스택, 0002 프로젝트 기초 구조, 0003 Superpowers 적용

### Changed

- **Hero 섹션 패딩** - md 뷰포트에서 상·하 패딩 56px → 27px (`md:py-14` → `md:py-[27px]`)
- **테마 전환 애니메이션** - oklch 색상이 자연스럽게 이어지도록 `index.css`에 transition 적용 (background-color, color, border-color, box-shadow, fill, stroke, 0.4s ease)

### Fixed

- **학습 콘텐츠 미표시** - API가 빈 nodes 반환 시 config 폴백 (`LearningBrowserPage` hasNodes 체크)
- **md 문서 일부만 표시** - config 하드코딩(sdlc, uml 2개) → 폴더 스캔 스크립트로 전체 자동 생성
- **99_노트 하위 누락** - `scanDir` 반환값(객체)을 배열처럼 사용하던 버그 수정
