# 변경 이력

**한국어** | [English](CHANGELOG.md)

Mossland Agentic Orchestrator의 모든 주요 변경 사항을 이 파일에 문서화합니다.

이 형식은 [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)를 기반으로 하며,
이 프로젝트는 [Semantic Versioning](https://semver.org/spec/v2.0.0.html)을 준수합니다.

## [Unreleased]

### 변경 — 유료 티어 둘을 끔: 유료 생성 중단 (2026-12-06)

`config.yaml`의 `llm.paid_tiers.debate.enabled` 와 `review.enabled` 를 `false` 로 바꿨다. 재단의 2026-12-02 결정(유료 생성은 12월에 먼저 중단, 사이트는 1월에 읽기 전용 보관)의 첫 단계다. 직전 원장: 11월 9,258콜·$78.44(자체 추정).

- **토론은 계속 돈다, 로컬 `gemma3:4b` 로.** 스케줄과 신호 수집은 그대로다. 토론 로그에는 실행당 한 번 강등 WARNING(`tier 'debate' is disabled`)이 찍힌다.
- **새 플랜은 승격되지 않는다.** 2차 심사는 자기 티어 없이는 판정을 내지 않으므로 후보는 `scored` 에 보류된다. `second_pass.enabled` 는 켜 둔 채다 — 끄면 로컬 채점만으로 승격·자동 승인이 일어난다.
- **`/status` 와 `/usage` 의 모양은 같다.** `llm_router.paid_tiers.*.enabled` 가 `false` 가 되고 `status` 는 `healthy`(전부 로컬인 배포는 강등이 아니다)다. `/usage` 의 `promotion_review` 에는 `unavailable` 만 쌓이고, 기존 판정이 조회 기간에서 빠지면 `status` 가 `insufficient_data` 로 바뀐다 — 고장이 아니라 이 중단의 결과다.
- **서버 `.env` 의 `MOSS_LOCAL_LLM_ONLY=false` 는 그대로다.** 수동 `ao` 레거시 경로는 여전히 원장과 예산 상한으로만 묶인다.
- 되돌리려면 두 값을 `true` 로. 켜진 티어의 동작을 보던 시험 다섯 개는 배포 설정 대신 고정값(`enabled_paid_tiers`)을 쓰고, 배포 설정이 아무것도 쓰지 않는다는 시험을 더했다.

### 수정 — 코드 주석·문서·사이트가 이 시스템이 아닌 LLM 구성을 설명하던 곳들

주장을 하나씩 코드·`config.yaml`·운영 로그·공용 Ollama 서버에 대조해서 찾았고(모두 읽기 전용, 2026-09-11), 병합 전 리뷰 두 번으로 바로잡았다.

- **아무것도 호출하지 않는 임베딩 모델이 올라가 있다고 적혀 있었다.** `llm/hierarchy.py`·`project/generator.py`·`config.yaml`·`CLAUDE.md` 는 `qwen3-embedding:0.6b` 가 `gemma3:4b` 옆에 GPU 에 상주한다고 적었고(`CLAUDE.md`: 상주 모델 두 개), 그중 둘은 다른 모델 이름은 404 가 난다고 덧붙였으며, https://ao.moss.land 의 `/projects` 파이프라인 카드는 그것을 Embedding 모델로, 플랜 모달의 생성 화면은 사용 모델로 보여 줬다. `src/` 이력의 어떤 커밋도 임베딩 호출을 넣은 적이 없고(`api/embed`·`embeddings.create`·`/api/embeddings`·`def embed(` 에 대한 `git log -G`), 운영 Ollama 의 `/api/tags` 에는 그 모델이 없고 `/api/ps` 에는 `gemma3:4b` 만 올라가 있으며, `gemma3:1b`·`llama3.2:1b`·`qwen3:1.7b`·`qwen3:4b`·`qwen3:8b`·`qwen3:14b`·`nomic-embed-text` 가 설치돼 있으니 다른 이름이 404 가 나지도 않는다. 주석은 이제 그 모델을 예약 슬롯으로 적고, 한 열 그리드가 된 카드와 모달은 d42dd01 이후의 대시보드처럼 `gemma3:4b` 하나만 보여 주며, `CLAUDE.md` 는 더 이상 `config.yaml` 의 `project.llm` 을 프로젝트 생성 모델의 출처로 적지 않는다 — 그 키를 쓰는 코드는 없고 `project/generator.py`·`project/parser.py` 가 `gemma3:4b` 를 하드코딩한다. 9B 모델이 늘 올라가 있는 유일한 로컬 모델이라던 `get_fallback_model` 주석은 `qwen3.5:9b` 통합(135db9c, 2026-05-01)에서 왔고, 그 주석이 붙은 폴백은 `gemma3:4b` 를 돌려준다.
- **API 장애가 유료 티어를 로컬로 강등시키고, 그 강등이 조용하다고 적혀 있었다.** `CLAUDE.md`("예산 초과·API 장애 시 gemma로 자동 강등", "설계상 조용히 로컬로 강등된다 (API 장애가 토론을 죽여선 안 되므로)"), `llm/router.py` 의 `describe_paid_tier`·`route()` docstring, `providers/openai.py` 의 주석 셋(하나는 `retry-once-then-fall-back-to-local`), `tests/test_paid_tier_routing.py` 의 주석 둘이 그렇게 적었고, `config.yaml` 은 예산을 다 쓰면 토론이 SILENTLY 강등된다고, `providers/base.py` 는 라우터가 조용히 강등한다고 적었다. `route()` 가 실제로 하는 일: 유료 티어는 프로세스 환경에서 `MOSS_LOCAL_LLM_ONLY` 가 꺼져 있고, 티어가 모델과 함께 켜져 있고, 프로바이더 객체가 있고(API 키), 예산의 `can_use_api` 가 참일 때만 잡히며, 이것은 호출마다 확인한다. 아니면 그 호출은 로컬 선택(`gemma3:4b`)으로 가고 `_warn_tier_degraded` 가 라우터 인스턴스·티어당 WARNING 을 한 번, 즉 토론 실행당 한 번 남긴다(호출자가 `model`·`force_local` 을 줬으면 DEBUG). 티어가 잡힌 뒤 실패한 호출은 `MOSS_PAID_TIER_RETRIES`(기본 2)만큼 재시도한 뒤 예외를 올리고 로컬에서 돌지 않으며, 토론 단계는 그 에이전트의 응답을 뺀다. `route()` docstring 의 장애 문구와 위에 인용한 첫 `CLAUDE.md` 문장은 ba3e4fd(2026-08-06 07:05 KST)가 썼고, 09:11 KST 에 32252d3 이 티어를 고정해 API 오류를 재시도 후 올리게 했으며, 13:41 KST 에 f8125c0 이 WARNING 을 추가한 커밋에서 두 번째 `CLAUDE.md` 문장과 `describe_paid_tier` 문장을 썼으니 그 둘은 들어온 날부터 낡아 있었다. 라우터 docstring 은 API 가 원인을 `/status`·`/usage` 에 보고한다고 적었지만 `/status` 는 예산을 읽지 않으며, 이제 docstring 이 그렇게 적는다. `CLAUDE.md` 의 모델 표에는 빠져 있던 행이 생겼다: 2차 승격 심사는 `llm.paid_tiers.review`(`gpt-5.4-mini`)로 돌고, 그 티어가 활성이 아니거나 호출이 실패하면 아이디어를 보류한다.
- **공개 모델 목록이 틀린 모델을 적었고, API 의 역할도 거꾸로 적었다.** 두 README 의 기능 목록은 클라우드 API 폴백을 약속했다(ed86571, 2026-01-22 이후): API 로 폴백하는 라우터 경로는 없고, 유료 티어는 그것을 지정한 호출의 첫 경로이며 폴백은 로컬뿐이다. 아키텍처 다이어그램은 `gemma3:4b` 가 모든 작업을 돈다고(644c57d, 2026-08-05) 적고 API 쪽에 Claude·OpenAI·Gemini 를 올렸다: 라우터에 Gemini 프로바이더가 있었던 적은 없고(`llm/router.py` 에 대한 `git log -G gemini` 는 비어 있다), 실제로 쓰는 유일한 유료 모델인 토론·심사 티어의 `gpt-5.4-mini` 는 적혀 있지 않았다. 유료 티어 절은 토론을 유료 API 가 허용된 유일한 작업으로, 토론의 두 스위치가 켜지기 전에는 아무것도 쓰지 않는다고, 토론 호출 지점을 넷으로(`tests/test_paid_tier_routing.py` 의 docstring 도), 점수화가 유료 모델로 돈다고 적었다: 심사 티어는 e6cb6f7(2026-08-06) 이후로 있었고 자기 `enabled` 로 돈을 쓰며, 호출 지점은 다섯(발산, 수렴 평가, 기획 초안, 기획 리뷰, 기획 수정 — 다섯 번째는 2026-08-19 #3660 에 병합된 c4f7919)이고, `IdeaScorer` 는 `force_local` 이다. `config.yaml` 의 유료 라우팅 머리말도 토론 말고는 전부 로컬이라고 적었다. `docs/pipeline.md` 의 개요 다이어그램은 로컬 Auto-Scorer 에서 `promoted (≥7.0)` 로 곧장 이어졌고 2절은 로컬 Ollama 만 적었다. 이제 다이어그램은 7.0 이상을 유료 2차 심사로 보내고(CONFIRM 은 `promoted`, REJECT 는 `archived`, 나머지는 `scored` 에 보류 — 아래 메모가 풀어 적는다), 상자 테두리가 한 칸 어긋나 있던 줄을 다시 맞췄으며, LLM 줄은 두 모델을 모두 적는다. `llm/router.py`·`llm/hierarchy.py` 는 API 를 중요한·최종 출력에 쓴다고 적었다: `_select_model` 은 어떤 `quality` 에도 로컬 모델을 돌려주고 `force_api` 는 로컬 모델만 있는 작업 맵을 거치므로, 유료 모델에 닿는 것은 이름이 붙은 유료 티어나 명시적인 Claude·OpenAI `model` 뿐이며, hierarchy docstring 은 이제 라우터에 Gemini 프로바이더가 없다는 것도 적는다. `response_schema` docstring 은 OpenAI 경로가 로컬 전용 운영에서 쓰이지 않는다고 적었는데, d6d36b5 가 2026-08-05 에 쓸 때는 참이었고 지금은 두 유료 티어가 그 경로를 쓴다. `docs/deployment.md` 는 Ollama 가 앱 서버에서 돈다고 적었지만 별도 호스트에서 돈다.
- **토론 시간, 주제 예시, convergence 설명의 낡은 사본.** 시간: `CLAUDE.md` 는 `~30분+`(612dda1, 2026-01-24), `db/restore.py` 는 `a debate for ~30 min`(86b9baf, 2026-08-06), `docs/deployment.md` 는 `토론 1회 ~30분`, `scripts/deploy.sh` 는 `A debate takes ~30 min`(둘 다 4222a19, 2026-08-05)이라 적었고, `scripts/deploy.sh` 의 wedge 한도 주석은 정상 실행을 약 30-40분으로, `debate/multi_stage.py` 의 `DEBATE_TIMEOUT_SECONDS` 주석은 운영이 로컬 Ollama 에서 planning 라운드당 5명으로 돌고 약 45–50분에 끝난다고 적었다. #3660 배포 뒤 첫 토론인 2026-08-19 06:25 UTC 부터 2026-09-11 00:25 UTC 까지의 운영 토론 92회는 3단계가 113.1–231.9초(중앙값 157.5초), 클러스터링·채점·2차 심사·번역·저장까지의 사이클 전체가 575.7–1249.7초(중앙값 932.8초)였다. 2026-08-05 의 로컬 `gemma3:4b` 실행 두 번은 3단계가 571.8초·646.0초, 사이클이 2142.5초·2080.9초였고, 그다음 세 번은 5400초 상한에 걸렸다. 그러니 그 두 로컬 사이클에 가까웠던 30분 사본은 토론이 유료 티어로 옮긴 2026-08-06 부터 낡았고, 45–50분이라는 3단계 수치는 이 실행 어느 것과도 맞지 않았다. 그 상한은 3단계에만 걸리는데 `config.yaml`(두 곳)과 두 README 는 사이클 예산·사이클 타임아웃이라 적었고 이제 토론 단계의 상한으로 적으며, `request_timeout` 주석은 더 이상 14B 폴백 모델의 planning 프롬프트로 값을 설명하지 않는다 — eebd8e7 이 2026-05-02 에 쓴 그 문장의 모델은 14분 뒤 a3cd1ae 가 지웠다. 주제 예시: `CLAUDE.md` 는 Nvidia AVO 가 2026-08-22 의 네 슬롯을 전부 가져갔고 SDK 헤드라인 하나가 토론 8개를 시딩했다고, `_select_debate_trend` docstring 은 AVO 토론 네 번 연속과 SDK 여덟 번을 적었다(둘 다 2026-08-26). UTC 로 08-22 00:25 는 Nvidia Harness 트렌드였고 AVO 는 06:25·12:25·18:25 뿐이었으며, 08-21 의 네 슬롯은 전부 GPT-5 Agent SDK 소식이었고, 그 소식은 08-19 부터 08-25 까지 문구가 다른 헤드라인들로 토론 9개를 시딩했다. convergence: `debate/multi_stage.py` 의 모듈·클래스 docstring, `_run_convergence_phase`, `debate/protocol.py` 의 `DebatePhase` 주석(모두 5e1fb6a, 2026-01-22), `merge_threshold` 주석, `CLAUDE.md`(7da6909, 2026-01-24), 두 README 토론 표의 수렴 행, 웹사이트 에이전트·토론 페이지 문구가 이 단계가 아이디어를 거르거나 병합하거나 통합하거나 공통점을 찾는다고 적었다. 이 단계는 에이전트 점수를 붙이고 상위 5개(`top_ideas_to_keep`)를 기획의 입력으로 삼을 뿐이며, `src/` 이력에서 `merged_from` 을 채운 적은 없고 `merge_threshold` 는 직렬화만 되며, 아이디어는 전부 `all_ideas` 에 남아 자동 점수화로 가서 클러스터링이 중복을 묶는다.

주석·docstring·문서·사용자에게 보이는 문구와 레이아웃 클래스 하나만 바꿨다: 동작 변화도 버전 변경도 없다. `docs/pipeline.md` 의 토론 절은 #5095 의 몫이었다.

### 수정 — `docs/pipeline.md` 가 토론이 로컬 gemma3:4b 로, planning 은 라운드당 5명으로 돈다고 적고 있었다

#5094 를 리뷰하다 찾았고, 그 PR 의 범위 밖이었다. Multi-Stage Debate 절은 토론 LLM 을 원격 Ollama `gemma3:4b` 와 `qwen3-embedding:0.6b` 로 적고 있었다. `debate/multi_stage.py` 의 에이전트 호출은 전부 `paid_tier="debate"` 로 라우팅되고, `config.yaml` 의 `llm.paid_tiers.debate` 는 `openai` `gpt-5.4-mini` 로 켜져 있으며, 임베딩 모델을 호출하는 코드는 없다. 2026-09-09 00:25 ~ 2026-09-11 00:25 UTC 에 시작한 운영 토론 9회는 `Paid tier 'debate' active: routing to openai:gpt-5.4-mini` 줄을 토론당 39개씩 351개 남겼고 `NOT active` 경고는 없었다. 이 줄의 `gemma3:4b` 쪽은 유료 티어가 들어온 ba3e4fd(2026-08-06) 이후로 틀려 있었고, 임베딩 쪽은 한 번도 맞은 적이 없다: 1a47bc9(2026-05-02)가 그 모델을 적었고, 그것을 호출하는 코드를 넣은 커밋은 없다. 이제 이 줄은 티어를 적고 네 가지를 적는다. 프로세스 환경에 `MOSS_LOCAL_LLM_ONLY=false` 가 없거나 티어의 `enabled`·API 키·예산 여유 중 하나라도 빠지면 호출이 로컬 `gemma3:4b` 로 강등된다. 이 판정은 호출마다 하므로 토론 도중 예산을 넘으면 그 뒤의 호출만 옮겨 가고, 실행 중인 PM2 앱은 `.env` 만 고쳐서는 바뀌지 않는다. 그것을 알리는 WARNING 은 토론 실행당 한 번이고, 티어로 라우팅된 호출은 호출마다 INFO 줄을 남긴다. `/usage` 의 `llm_routing` 은 네 원인을 모두 판정하지만 `/status` 의 `components.llm_router` 는 예산을 읽지 않아 예산으로 인한 강등을 보여 주지 않는다. 티어가 잡힌 뒤의 API 오류는 강등하지 않고 최대 2회(기본값) 재시도하며, 그래도 실패하면 그 에이전트의 응답만 빠진다.

다른 다섯 줄도 틀려 있었다. 라운드당 인원 표의 PRODUCTION 열은 planning 을 5명으로 적고 있었는데, `debate.normal.planning_agents_per_round` 는 eebd8e7(2026-05-02) 이후 3이고, 5는 그 키가 없을 때의 코드 기본값으로 남아 있다(`scheduler/tasks.py` 의 `_debate_config_from_dict`). `Idea` 객체 리스트라고 적던 출력 줄은 `final_plan`(비어 있지 않은 초안이 하나도 남지 않으면 `NO_PLAN_GENERATED` 문자열)도 함께 싣는 `MultiStageDebateResult` 를 적는다. convergence 줄은 평가·병합·필터링을 적고 있었지만, 이 단계는 아이디어를 채점해 상위 5개(`top_ideas_to_keep`)를 planning 에 넘길 뿐이고, `merged_from` 을 채우거나 `merge_threshold` 를 읽는 코드는 없으며, 아이디어는 전부 결과에 남는다. 주제 기억의 예시는 2026-08-22 의 네 슬롯이 전부 같은 뉴스였다고 적었지만 같은 뉴스(Nvidia AVO)는 세 슬롯이었고, 네 슬롯 전부가 같은 뉴스(GPT-5 Agent SDK 출시)였던 날은 그 기억이 생기기 전(#4073, 2026-08-26)인 2026-08-21 UTC 여서 예시를 그날로 바꿨다. 예상 시간 행은 PRODUCTION 을 ~30분+ 로 적고 있었지만, #3660 이 planning 수정 호출과 convergence 토큰 예산을 넣은 뒤 첫 토론인 2026-08-19 06:25 UTC 부터 2026-09-11 00:25 UTC 까지의 운영 토론 92회는 3단계가 113–232초, 채점·2차 심사·번역·저장까지 포함한 한 사이클이 576–1,250초였으므로 약 2–4분과 약 10–21분으로 적는다. 두 옛 수치는 d079895(2026-01-24)가 당시 로컬 모델 구성에서 적은 것이고, 2026-08-05 부터 남아 있는 운영 토론 로그에는 TEST 모드 실행이 없어서 TEST 칸은 미측정으로 적는다.

절의 나머지는 코드·설정과 맞다: 발산·수렴 라운드당 8·4명, 라운드 수 3/2/2, TEST 열의 인원·라운드 수, 1시간·6시간 스케줄, 최근 8세션 주제 기억. 절 바로 위 개요 다이어그램과 메모의 풀 정원 16/8/10(`personas/catalog.py`)도 맞다. 이 절은 토큰 예산을 적지 않는다. 문서만 바꿨고 버전은 올리지 않는다.

### 정리 (GitHub 트래커, 코드 변경 없음)

2026-09-11: 오너가 2026-06-26 에 손으로 남겼던 `curated:keep` 이슈 12건(#1, #5, #59, #62, #529, #570, #730, #731, #750, #762, #1011, #2820)도 not planned 로 닫았다. 각각에 GitHub 이슈는 이제 이 저장소의 기록이 아니고, 라벨은 그 선택의 기록으로 남으며, 다시 열 수 있다는 코멘트를 달았다. 열린 이슈는 없다(2026-09-11 확인). `CLAUDE.md`·`docs/labels.md` 도 그렇게 고쳤다.

### 삭제 — 수동 `ao backlog` GitHub 이슈 워크플로우

2026-09-11 오너 결정: GitHub 이슈를 기록으로 쓰던 것을 끝까지 은퇴시킨다. 스케줄된 미러는 #5092 가, 그 전환 작업은 #5093 이 지웠고, 이슈를 만들고 라벨·코멘트를 달고 닫는 마지막 코드는 수동 `ao backlog` 명령 그룹이었다. 그것을 지우고, 그것만 쓰던 것도 함께 지웠다: `backlog.py`, `github_client.py`, `utils/config.py` 의 환경 검증(`EnvironmentValidationError`, `validate_backlog_environment`, `validate_environment_for_command`), 레거시 4역할 플랜 토론(`debate/debate_session.py`, `discussion_record.py`, `moderator.py`, `roles.py` 와 그 re-export), `trends/storage.py`·`TrendIdeaLink`·`config.yaml` 의 `trends.storage` 블록, 트렌드 명령 뒤의 RSS 페치(`trends/feeds.py` 와 `FeedFetcher`, `TrendAnalyzer.analyze_all_periods`, `trends/models.py` 의 `FeedConfig`, `config.yaml` 의 `trends.periods`·`trends.fetch` 블록), 그 명령 그룹만 기록하던 `data/trends/idea_links.json` 과 그것을 읽던 1회용 스크립트 `scripts/migrate_to_db.py`, 그 파일이 있던 디렉터리를 가리키던 https://ao.moss.land 트렌드 카드의 GitHub 링크, 그리고 `idea.yml`·`plan.yml` 이슈 템플릿. 아무것도 읽지 않던 `Config.debate_*` 속성 넷과 `config.yaml` 의 `trends.ideas` 도 지웠다. 지운 코드를 설명하던 웹사이트 문구도 지웠다: `/debates`·`/transparency/debates` 의 4역할 카드와 순환 문구, 매일 GitHub Actions 실행을 적던 `/trends` 스케줄 패널(RSS 피드를 출처로 적던 페이지 부제는 수집된 시그널을 적는다), 에이전트 모달의 4역할 배지 색과 i18n 키를 그대로 찍을 수밖에 없던 역할 관점 카드, 그리고 이것들이 쓰던 i18n 키와 지워진 워크플로우를 적던 미사용 `system.workflow.*`·`system.debate.*`·`providers.*` 키. 지운 코드의 테스트도 함께 지웠다: `tests/test_backlog.py`, `tests/test_utils.py` 의 `TestEnvironmentValidation`, 지워진 클라이언트를 패치하던 `tests/test_debate_pipeline_gate.py` 의 `TestTheDebatePathHasNoGitHub`, 그리고 `tests/test_signals.py` 의 `test_both_consumers_load_the_same_feeds` 와 나머지 `FeedFetcher` 단언. 스케줄러 파일에 `github_client`·`GitHubClient`·`create_issue` 가 들어가면 `tests/test_issue_mirror_retired.py` 가 여전히 실패한다. 남는 것: `ao init`·`step`·`loop`·`status`·`resume`·`reset`·`push`, 프로바이더 팩토리, `github_issue_id`·`github_issue_url` 컬럼과 API 필드, 이슈 템플릿 선택 화면의 `config.yml`, 저장소의 라벨.

아무도 돌리고 있지 않았다. 이 CLI 가 만든 마지막 이슈는 #64(github-actions[bot], 2026-01-21T23:06Z)이고, 그것을 매일 23:00 UTC 에 돌리던 Actions 워크플로우는 5e1fb6a 에서 2026-01-22T00:16Z 에 지워졌다. 사람이 이 CLI 로 만든 마지막 이슈는 #22(2026-01-08T15:37Z)다 — 본문 스탬프가 "2026-01-09 00:37 UTC" 인 것은 CLI 가 `datetime.now()` 에 UTC 라는 이름을 붙였고 그 시계가 KST 였기 때문이다. 트렌드 분석 경로(`analyze-trends`, `generate-trends`, `-t`·`--analyze-trends` 를 준 `run`)는 e3f5402(2026-01-23T16:11Z)가 `TrendAnalyzer` 생성자를 바꾸면서 `claude=` 를 넘기던 `backlog.py` 를 고치지 않은 뒤로 동작하지 않았다 — 그렇게 만들면 지금도 `TypeError` 가 난다. 운영 서버에서 2026-09-11 에 확인: `~/.bash_history`(324줄, 타임스탬프 없음)에는 `ao` 를 실행한 줄도, `agentic_orchestrator`·`uv run`·`python -m` 이 들어간 줄도 없고, `ao backlog run`·`process` 가 락 파일을 만들고 지우는 `.agent/` 에는 `state.yaml.template` 하나뿐이며 ctime 은 2026-08-03T23:08:59Z 이고, `~` 아래(깊이 4까지)에 다른 `.agent/` 디렉터리는 없다. `ssh host 'cmd'` 로 실행한 명령, 다른 계정이 실행한 명령, 그리고 락을 잡지 않는 하위 명령 — 락을 잡는 것은 `run`·`process` 뿐이라 GitHub 에 쓰는 `generate`·`reject`·`setup` — 은 이것으로 드러나지 않는다.

트래커는 손으로 정리했다. 2026-09-11 00:53:57Z~00:54:35Z 에 오너가 #3, #12, #13, #14, #22, #36, #43, #48, #60, #698 을 `not_planned` 로 닫았고, 각각에 https://ao.moss.land 를 가리키는 코멘트를 남겼다. 열린 채 남은 12건 — #1, #5, #59, #62, #529, #570, #730, #731, #750, #762, #1011, #2820 — 은 `curated:keep` 이 붙은 이슈 전부이고, 그 라벨은 오너가 2026-06-26 에 붙였다. `docs/labels.md` 는 기존 이슈의 라벨이 무슨 뜻이었는지 적은 짧은 페이지가 됐다.

`GITHUB_TOKEN` 을 읽는 코드 중 GitHub 에 쓰는 것은 이제 없다. 읽는 곳은 둘이고 둘 다 공개 데이터에 대한 GET 이라 토큰은 레이트 리밋만 올린다: 배포의 CI 상태 조회와 GitHub Events 시그널 어댑터. `GITHUB_OWNER`·`GITHUB_REPO` 는 지워진 코드만 읽었으므로 `.env.example` 과 두 README 에서 뺐고, 아무것도 읽지 않던 `.env.example` 의 Backlog Workflow Settings 블록(`IDEA_GENERATION_COUNT`, `MAX_PROMOTIONS_PER_RUN`)도 뺐다. 배포 CI 조회에는 토큰을 선택으로 적던 두 README·`docs/deployment.md` 와 백로그 워크플로우에 필수로 적던 `.env.example` 은 이제 자동 배포 서버에는 필요하다고 적는다. 오너 할 일: 쓰기 권한 없는 토큰을 서버 `.env` 에 넣고, CLAUDE.md 의 삭제 후 재등록 루프로 `moss-ao-*` 앱을 다시 올린 뒤(PM2 는 시작 시점 값을 들고 있고 `scripts/deploy.sh` 는 `GITHUB_TOKEN` 이 비어 있을 때만 `.env` 를 읽는다), 옛 토큰을 폐기하고, 다음 `moss-ao-signals` 실행의 `logs/signals-error*.log` 에서 `api.github.com` 줄이 `401` 이 아니라 `200` 인지 확인할 것. 모든 `moss-ao-*` 앱은 같은 `pm2 start` 에서 토큰을 받으므로 `401` 이면 폐기한 토큰을 아직 들고 있다는 뜻이고 다음 배포의 CI 조회도 막힌다 — 다시 재등록한다. 폐기 전에 확인하는 것은 아무것도 증명하지 못한다: 두 토큰 모두 통과하고, 폴러는 `origin/main` 이 움직인 뒤에만 CI 를 조회한다.

문서도 따라간다. `docs/pipeline.md` 에서 `IdeaGenerator`·`TrendBasedIdeaGenerator` 절과 존재하지 않는 명령 둘 — `agentic-orchestrator backlog generate`, `agentic-orchestrator backlog run-cycle`(콘솔 스크립트는 `ao` 다) — 을 지웠고, `agentic-orchestrator run --stage ideation` 은 `ao step` 이 됐다. `CLAUDE.md` 에서는 라벨 워크플로우 절을 지웠고, 레거시 유료 경로에 닿는 명령으로 적던 `ao step`·`ao loop`·`ao backlog run`·`process` 는 `ao step`·`ao loop`·`ao resume` 이 됐으며, `trend_based` 소스를 적던 아이디어 소스 표는 측정값으로 바꿨다: 운영 DB 의 아이디어 3,467건이 전부 `debate` 다(2026-09-11). 두 README 의 휴먼 인 더 루프 항목은 라벨 프로모션 대신 승인을 기다리는 draft 플랜(`POST /plans/{id}/approve`)을 적고, 이슈·PR 분석을 적던 GitHub Events 행은 트렌딩 저장소·릴리스를 적는다. 두 README·`CLAUDE.md`·`config.yaml`·`adapters/rss.py` 의 `feeds` 목록 설명은 더 이상 트렌드 분석을 그 목록을 읽는 곳으로 적지 않는다. `providers/base.py`·`tests/test_paid_provider_gating.py`·`config.yaml` 의 레거시 경로 설명에서도 `ao backlog` 를 뺐다. 버전은 올리지 않는다.

### 삭제 — 이슈 미러 은퇴의 임시 전환 작업

`scheduler/mirror_retirement.py` 를 지우고, 그것 때문에만 있던 것을 함께 지웠다: 백로그 틱 연결을 포함해 전환용 테스트를 전부 담고 있던 `tests/test_mirror_retirement.py`, `_process_backlog` 안의 호출, `config.yaml` 의 `backlog.mirror_retirement` 블록, 그리고 이 모듈이 유일한 호출자였던 `GitHubClient` 기능 넷 — `list_issues`, `list_comments`, `update_issue` 의 `state_reason` 파라미터, `GitHubIssue.comments` 필드와 그 파싱 — 과 `tests/test_backlog.py` 의 해당 테스트(그러고 나면 비는 `TestClientEndpoints` 도 함께). 이 파일 밖에서 전환을 설명하던 곳도 모두 지웠다: `CLAUDE.md` 의 트리·PM2 행, `CLAUDE.md`·`docs/pipeline.md` 의 스케줄 행, `CLAUDE.md`·`docs/labels.md`·`docs/pipeline.md` 의 전환 작업 문단, 두 README 에서 그것을 적어 두던 `GITHUB_TOKEN` 행, 그리고 `db/models.py` 의 주석 한 곳. 그것을 추가한 아래 항목은 무엇을 하려던 것인지의 기록으로 남긴다.

실제로 한 일, 돌고 난 뒤 읽기 전용으로 측정(2026-09-10 22:50Z). 새 코드의 첫 백로그 틱(20:45Z)이 draft 플랜 222건을 `placeholder` 로 옮겼다 — 내용 기준 seed 149·빈 본문 38·아이디어 복사본 35 로, 병합 전에 센 세 분류와 같다 — 남은 draft 는 9건이고 전부 작성된 기획서라 `/plans/pending-approval` 과 `/status` 의 `plans_open` 은 9, `plans_created` 는 50 이다. 같은 틱이 20:47:13Z~20:52:18Z 에 열린 봇 이슈 84건을 `not_planned` 로 닫았고, 모두 은퇴 코멘트가 달렸다. 열린 채 남은 이슈는 22건 — `curated:keep` 12, `source:trend` 8, 그리고 지위 있는 사람의 코멘트가 있는 #12·#698 이다. 새 코드의 첫 토론(18:25Z)은 아이디어 둘을 승격해 첫째에만 플랜 행(승인, 기획 문서 포함)을 쓰고 둘째에는 쓰지 않았으며, 이슈는 하나도 열지 않았다.

지워도 안전한 이유는, 두 단계가 찾던 것을 이제 스케줄된 어떤 것도 쓰지 않기 때문이다. 재분류는 기획 문서 없는 `draft` 플랜 행을 찾았는데, 그런 행을 쓰는 코드는 이제 없다 — 플랜 행을 만드는 코드는 토론 사이클 하나이고 planning 이 문서를 만들었을 때만 만든다. 백로그 트리아지는 만들지 않는다. 이슈 닫기는 `generated:by-orchestrator` 라벨이 붙은 열린 이슈를 찾았는데, 이제 어떤 스케줄된 프로세스도 그 라벨을 붙이거나 이슈를 열거나 코멘트하거나 닫지 않는다 — 그 라벨을 붙이는 것은 수동 CLI 가 만드는 이슈뿐이다. 달라지는 동작은 하나다: 수동 `ao backlog` CLI 는 사람이 돌리면 지금도 이슈를 열고, 전환 작업이 배포돼 있는 동안에는 그 CLI 가 `generate_ideas` 로 만든 `[IDEA]` 이슈를, `curated:keep` 이 붙었거나 저장소에서 지위 있는 사람(OWNER·MEMBER·COLLABORATOR·CONTRIBUTOR)이 코멘트한 경우가 아니면 백로그 틱이 닫았을 것이다. 이제 그런 이슈는 열린 채 남는다. 전환 작업이 쓴 것은 아무것도 되돌리지 않는다. `placeholder` 행은 메타데이터의 `reclassified_from`·`reclassified_reason` 과 함께 영구히 남고, 그것을 읽는 것도 전부 남는다 — `PlanStatus.PLACEHOLDER`·`NON_PLAN_STATUSES`, `PlanRepository` 의 기본 필터, `approve`·`generate-project` 의 409, 플랜 모달의 placeholder 배지. 그 행의 설명도 `CLAUDE.md` 에 남는다.

`tests/test_issue_mirror_retired.py` 는 "GitHub 이슈 클라이언트를 써도 되는 것은 전환용 모듈 하나"에서 "어떤 스케줄러 파일도 쓰지 않는다"로 조인다: `github_client`·`GitHubClient` 를 언급하는 스케줄러 파일의 집합이 이제 비어 있어야 하고, 테스트 이름도 `test_nothing_in_the_scheduler_uses_the_issue_client` 로 바꿨다. 우연히 통과하지 못하게 하는 두 가드 — 파일을 다섯 개 이상 읽었는지, 매처가 이슈 클라이언트 import 를 잡아내는지 — 는 그대로다. 백로그 틱에서 GitHub 에 닿을 수 있는 것이 없으므로 `TestTheBacklogTickCallsTriage` 는 더 이상 환경에서 `GITHUB_TOKEN` 을 지우지 않는다. 삭제 전 트리에서 확인했다: 조인 스캔은 `mirror_retirement.py` 를 지목하며 실패했고, `GitHubClient` 생성을 모두 기록하는 일회용 pytest 플러그인은 `TestTheBacklogTickCallsTriage` 동안 한 번을 셌다. 삭제 후에는 스캔이 통과하고 그 수는 0 이다.

### 삭제 — 아이디어·플랜별 GitHub 이슈 미러

오케스트레이터는 아이디어마다, 승격된 플랜마다 이 저장소에 이슈를 하나씩 열었고, 그 트래커를 DB 와 맞추는 장치를 계속 돌렸다 — 승격·아카이브·14일 방치 시 닫기, 열린 아이디어가 많으면 미러를 멈추는 캡, 마크다운이 남은 제목을 고쳐 쓰는 옵션. 어느 것도 기록이 아니었다. 기록은 SQLite 이고 https://ao.moss.land 가 그것을 보여준다. 2026-09-10 오너 결정으로 미러를 은퇴시킨다. 스케줄된 파이프라인은 더 이상 어떤 이슈도 만들거나, 라벨·코멘트를 달거나, 닫지 않는다. 유일한 예외는 아래의 전환 작업이고 그것도 임시다.

함께 사라진 것: 토론 경로의 모든 GitHub 호출(`[Idea]`·`[Plan]` 이슈, 그 라벨, 승격 시점의 인라인 닫기), `scheduler/issue_lifecycle.py` 전체 — 파이프라인 연동 닫기, 아카이브 연동 닫기, 에이징 스위프, 효과라고는 미러를 멈추는 것뿐이던 캡 `backlog.max_open_ideas`, `clean-titles --issues` 와 `textutil.clean_issue_title`, `GET /plans/pending-approval` 의 `plan_authored` 필드(그 대기열이 돌려줄 수 있는 행은 이제 전부 작성된 플랜이다), 그리고 사이트의 아이템별 GitHub 링크 전부 — 클릭하면 사이트 밖으로 나가던 백로그 카드, 아이디어·플랜 행, 상세 모달의 Links 카드, 프로젝트 헤더의 Plan Issue 버튼 — 와 "View All Issues on GitHub", 스토리지 목록의 "GitHub Issues".

`tests/test_issue_mirror_retired.py` 가 `scheduler/*.py` 를 훑는다: `github_client`·`GitHubClient` 를 언급해도 되는 것은 전환용 모듈 하나뿐이고 `create_issue` 는 어디에도 없다. 스캔이 파일을 다섯 개 이상 읽었고 매처가 GitHub import 를 잡아낸다는 것도 확인하므로, 아무것도 읽지 않거나 아무것도 잡지 않고는 통과할 수 없다.

### 변경 — 플랜 행이 있다는 것은 기획 문서가 있다는 뜻이다

토론의 planning 단계가 쓰는 문서는 하나다. 그 사이클에서 처음 승격된 아이디어가 가져가고 그 아이디어만 플랜 행을 얻는다. 이후 승격은 행 없이 `promoted` 로 남는다. planning 이 아무것도 쓰지 못했으면 — `None`, 빈 문자열, 또는 빈 값 대신 보고하는 `"No plan generated"` 문자열(이제 `NO_PLAN_GENERATED`) — 그 토론은 플랜 행을 하나도 쓰지 않는다. 백로그 트리아지도 쓰지 않는다. 트리아지에는 planning 단계가 없고, 예전에 쓰던 씨앗(아이디어 렌더링 위에 안내문을 얹은 것)은 승인할 draft 인 것처럼 승인 대기열에 앉아 있었다. 지금까지는 승격마다 행이 생겼다 — 토론의 이후 승격은 빈 행, 트리아지 승격은 씨앗. 그 이후 승격이 "백로그 트리아지를 통해 planning 에 도달한다"던 주석은 틀렸고(트리아지는 결정되지 않은 아이디어만 가져간다) 삭제했다.

그렇게 이미 쓰인 행은 `placeholder` 가 된다: 열린 것도 결정된 것도 아니고 플랜도 아니다(`NON_PLAN_STATUSES`). 리텐션이 그 행이 가리키는 토론 세션을 계속 봐야 하므로 행은 남기고, `PlanRepository` 가 목록·카운트에서 기본으로 빼므로 `GET /plans`, 승인 대기열, `/ideas/{id}` 와 계보, `/pipeline/live`, `/activity` 에서 사라진다. `GET /plans/{id}` 와 `?status=placeholder` 는 여전히 돌려주고, 플랜 모달은 전용 배지와 함께 기획 문서가 없다고 말하며, `approve`·`generate-project` 는 `force_regenerate` 를 포함해 409 로 거부한다. `/status` 의 `plans_open`·`plans_created` 는 이름도 뜻도 그대로이고 플랜이 아니었던 행만 빠진다 — 아래 스냅샷 기준으로 열린 수 229 → 9, 생성 수 269 → 49.

같은 블록에서 세 가지를 더 고쳤다. 플랜 쓰기가 실패하면 그 `except` 가 롤백하지 않아 세션이 이후 모든 문장을 거부했다 — 2026-09-10 SQLite 에서 첫 플랜 flush 를 일부러 실패시켜 재현하면, 다음 아이디어가 채점·리뷰·번역까지 마친 뒤 행을 잃었다. 한 토론에 플랜 하나를 고정한다던 테스트는 아무것도 승격시키지 않았다 — 픽스처에 리뷰어가 없어 2차 심사 게이트가 모든 아이디어를 보류했다(재현: 승격 0, 플랜 0). 이제 CONFIRM 을 스텁하고, 플랜 행을 raw 쿼리로 세기 전에 승격이 둘 이상 일어났음을 확인한다. 그리고 한국어 기획 문서의 영어 번역이 빈 문자열로 돌아와도 이제 `final_plan` 에 문서가 남는다.

### 추가 — 옛 규칙이 남긴 것을 정리하는 임시 전환 작업

`scheduler/mirror_retirement.py` 가 백로그 틱마다, 트리아지 스위치 밖에서 돈다. 이것을 싣고 나가는 배포가 곧 실행이므로 서버에서 누가 손댈 일이 없다. 멱등한 두 단계이고 각자 세션과 `try` 를 따로 가지므로, GitHub 이 죽었거나 설정되지 않아도 DB 단계는 멈추지 않는다. **플랜:** 프로젝트가 없는 `draft` 중 `final_plan` 이 비었거나, 트리아지의 옛 씨앗 안내문으로 시작하거나, 아이디어의 description 과 바이트 단위로 같은 것이 `placeholder` 가 되고 메타데이터에 `reclassified_from`·`reclassified_reason` 이 더해진다. 아무것도 지우지 않으므로 되돌릴 수 있다. **이슈:** 열린 `generated:by-orchestrator` 이슈를 오래된 것부터 한 번씩 `not_planned` 로 닫고, ao.moss.land 의 해당 아이디어 페이지를 링크하는 코멘트 하나를 남긴다(이슈에 대응하는 행이 없으면 사이트 루트). `curated:keep`·`source:trend` 라벨이 있는 이슈는 남고, 저장소에 지위가 있는 사람(OWNER·MEMBER·COLLABORATOR·CONTRIBUTOR)이 코멘트한 이슈도 남는다 — 봇 자신의 서명된 라이프사이클 코멘트는 치지 않는다. 코멘트를 읽을 수 없는 이슈도 남는다. 라벨은 보내지 않고, 코멘트 안의 표식이 사람이 다시 연 이슈를 또 닫지 않게 하며, 쓰기 요청마다 — 닫기든 코멘트든, 성공했든 아니든 — 1초 쉬고, 닫기나 코멘트가 실패한 이슈가 연속 셋이면 그 회차를 멈춘다. 스위치와 회차당 상한(100)은 `backlog.mirror_retirement` 에 있다. 운영에서 전환이 확인되면 후속 PR 이 이것을 지운다 — 함께 지울 것의 목록은 모듈 docstring 에 있다.

머지 전에 읽기 전용으로 쟀다. 플랜 — 2026-09-10 12:50–12:51Z, 상태별 `GET /plans` 와 `GET /ideas/{id}`: 269행, draft 229·approved 40. draft 는 씨앗 147, 빈 것 38, 아이디어 복사 35, 작성된 플랜 9 로 나뉘고, approved 중 세 분류에 드는 행은 없었다. 이슈 — 12:52Z, GitHub GraphQL API: 열린 이슈 114개 전부 `generated:by-orchestrator`. 닫을 대상 92, 남는 것 22(`curated:keep` 12, `source:trend` 8, 멤버 코멘트로만 남는 것 2). 이 숫자는 전환이 실제로 다룰 숫자가 아니다. 규칙은 id 목록이 아니라 틱이 도는 시점의 행에 적용되고, 행은 계속 움직이고 있었다 — 같은 시간대의 앞선 스냅샷은 세 분류 합계를 216 으로 셌고 이 스냅샷은 220 이었으며, 12:45Z 백로그 틱에서 옛 라이프사이클이 이슈 13개를 닫았다.

### 일부러 건드리지 않은 것

`github_issue_id`·`github_issue_url` 컬럼은 남기고 기존 행의 값도 그대로다. 쓰는 코드는 없고 사이트는 더 이상 링크하지 않는다. 수동 `ao backlog` CLI 는 스케줄 밖이라 건드리지 않았다 — 사람이 돌리면 지금도 이슈를 만들고 라벨을 붙이며, `ao backlog setup` 도 라벨 레지스트리를 그대로 만든다. 다만 전환 작업이 배포돼 있는 동안에는, 그 CLI 가 `generate_ideas` 로 만든(`ao backlog generate`, `run`, `process`) `[IDEA]` 이슈 중 아무도 코멘트하지 않은 것을 백로그 틱이 닫는다 — `promote:to-plan` 라벨이 있어도 닫힌다. 트렌드 아이디어는 `source:trend` 가 붙어 남고, CLI 가 직접 코멘트한 이슈(CLI 가 만드는 `[PLAN]` 이슈, 기획하거나 되돌린 아이디어)도 남는다 — 그 코멘트는 서명이 없고 지위 있는 계정이 쓰기 때문이다. 남기려면 `curated:keep` 을 붙일 것. `GITHUB_TOKEN` 은 계속 쓰인다: 그 CLI, 전환 작업, 배포의 CI 상태 조회, 그리고 GitHub Events 시그널 어댑터(선택, 레이트 리밋용)가 읽는다. `.github/ISSUE_TEMPLATE/` 의 이슈 템플릿도 그대로다. 버전은 올리지 않는다 — 0.6.19 이후의 모든 변경과 같다.

### 수정 — 트렌드 저장이 번역 왕복마다 SQLite 쓰기 잠금을 쥐고 있었고, 한 행이 실패하면 배치를 통째로 잃었다

#4989 가 `signals/aggregator.py::_save_to_db` 에서 제거한 바로 그 결함이 트렌드 writer 에 그대로 살아 있었다. 하루 열두 번 도는 잡이다. 원인은 하나, 실패는 둘, 그리고 두 번째는 조용한 데이터 유실이다.

`TrendRepository.create()` 는 flush 한다 — SQLite 의 단일 쓰기 트랜잭션이 열린다. 그리고 루프는 아무것도 커밋하지 않은 채 다음 트렌드의 이름과 설명, 번역 왕복 두 번을 await 했다. 즉 쓰기 잠금이 첫 행부터 마지막 행 뒤까지, 배치에 남은 모든 번역을 가로질러 유지됐다. **얼마나 오래인지는 잰 적이 없다** — 이 루프 위의 주석은 쌍당 "몇 초"라 하고 `_save_to_db` 는 같은 헬퍼에 대해 필드당 ~15초를 기록한다. 어느 쪽이든 아홉 쌍이면 `busy_timeout`(30초)을 넘는다. 30분 주기 시그널 수집기가 부딪히던 것이 이것이다 — 2026-09 에 수집 4회가 죽었고 전부 정확히 HH:36:01, 저장 시작 30초 뒤였다. #4989 의 행 단위 커밋은 피해를 묶었고, 이 변경은 경합 자체를 없앤다.

그리고 `except ... continue` 는 복구가 아니었다. SQLAlchemy 는 flush 실패 후 세션을 잠그므로, 첫 실패가 이후의 모든 행을 `PendingRollbackError` 로 만들고 닫는 `session.commit()` 까지 같이 터졌다 — 배치 전체가 버려졌다. 조용하지는 않았다: 그 커밋이 실행을 끌어내리고 바깥 핸들러가 `Trend analysis failed` 를 traceback 과 함께 남긴다. 다만 그것은 "사이클이 실패했다"고 말할 뿐 "끝난 분석을 버렸다"고 말하지 않고, 그동안 `saved_count` 는 아무도 저장하지 않은 행을 세고 있었다. 새 테스트에서 수정을 되돌려 재현했다: 셋 중 한 행만 실패시켰는데 테이블에 **0행**이 남고, 같은 실행에서 다른 커넥션이 `database is locked` 를 맞는다.

둘 다 쓰기 지점에서 커밋하고 continue 전에 롤백하는 것으로 고친다. 그러면 모든 쓰기가 실패한 회차도 커밋에서 죽지 않고 자기 요약 줄까지 **도달하게** 되므로, INFO 의 "Saved 0 trends to database"(자기가 대체한 traceback 보다 조용하다) 대신 WARNING 을 남긴다.

같은 누락된 `rollback()` 이 토론 사이클의 아이디어 루프(`scheduler/tasks.py`)에도 있다. 다만 거기에 롤백을 넣는 것은 **그 루프가 지키려는 모든 행이 자기 쓰기 지점에서 커밋된 뒤에만** 안전하고, 플랜은 그렇지 않았다. 아이디어는 `promoted` 로 커밋되는데 플랜은 flush 만 된 상태라, *다음* 아이디어가 자기 행이 생기기 전에 실패하면(채점·2차 리뷰·번역 셋이 모두 그보다 앞이다) 롤백이 플랜을 가져가고 플랜 없는 승격 아이디어가 남는다. SQLite 실측: 아이디어 1, 플랜 0. 둘을 같이 넣는다. 플랜을 자기 자리에서 커밋하면 두 번째 긴 잠금 보유 — GitHub 호출과 `_auto_generate_project` 를 가로지르던 것 — 도 함께 닫힌다.

테스트는 소스 형태가 아니라 동작을 확인한다: 번역 await 동안 **다른 커넥션**이 실제 쓰기를 시도해 막히지 않아야 하고, 일부러 실패시킨 가운데 행이 나머지 둘의 커밋을 가져가지 않아야 한다. "루프 안에 커밋이 있다"는 리팩터링이 빠져나가는 성질이지만, "이 루프가 await 하는 동안 다른 커넥션이 쓸 수 있다"는 그렇지 않다.

#### 정정 — 저장소가 자기 소스에 컴파일해 둔 문장 하나

`_save_to_db` 의 docstring 은 네 번의 사고가 "6시간 주기 토론이 쓰기 잠금을 쥐고 있는 동안" 일어났다고 적고 있었다. 시각은 맞다. 귀속은 시계에서 나온 추론이었고, **어느 프로세스가 실제로 쥐고 있었는지는 이 저장소 어디에도 기록돼 있지 않다.** docstring 은 이제 그렇게 말하고, 하나를 고르는 대신 같은 형태의 writer 둘을 나란히 적는다: 위의 트렌드 저장 루프(여기서 수정됨), 그리고 토론 사이클 자신의 *아이디어* 루프 — plan 행을 flush 하고 다음 반복까지 커밋하지 않으며, 그 사이에 GitHub 호출과 `_auto_generate_project` 와 다음 아이디어의 LLM await 들이 있다. 후자는 **아직 열려 있고**, `CLAUDE.md` 도 계속 그렇게 말한다.

토론의 *메시지* writer 는 행마다 커밋한다. 실제로 추적된 것은 그 부분이고, 그것은 무언가를 쥐고 있는 루프가 아니다.
### 수정 — ao.moss.land 의 9시간 오차, 실제로 틀려 있던 두 곳

24분 전 실행이 KST 방문자에게 "about 9 hours ago" 로 그려졌고, 옆의 괄호 시계도 같은 만큼 어긋나 있었다. 원인은 서로 독립적인 두 결함이고, 직전 수정은 둘 중 어느 것에도 닿지 않았다.

**행에서 나가는 시각은 여전히 마커가 없었다.** #5002 는 모니터가 읽는 여섯 개의 시각에만 `utc_iso()` 를 적용했고 그 사실을 커밋 메시지에 직접 적어 두었다("범위는 상태 표면으로 한정했다"). 나머지 열한 개는 `db/models.py` 의 `to_dict()` 에 있다 — 사이트가 그리는 시그널·트렌드·아이디어·토론·메시지·플랜·프로젝트를 전부 직렬화하는 그 자리다. 저것들이 *독자*가 보는 시각이고, 상태 표면은 *모니터*가 보는 시각이다. 마커 없는 ISO 문자열을 브라우저는 로컬 시간으로 읽으므로 KST 에서는 전부 자기가 가리키는 순간에서 9시간 떨어져 그려졌고, 값이 그럴듯하게 남는 탓에 한 번도 소리 내어 실패하지 않았다.

규칙을 모니터에 답하는 호출부가 아니라 행이 직렬화되는 자리로 옮긴다. `GET /signals/{id}` 는 `Signal.to_dict()` 와 같은 열세 개 키를 같은 순서로 손으로 베껴 두고 있었고 — 그것이 정확히 이 엔드포인트가 표류한 방식이다 — 이제 그것에 위임한다. 다음 직렬화 규칙은 한 번만 틀릴 수 있다.

한 필드는 의도적으로 그대로 두고 테스트로 고정했다. `APIUsage.date` 는 `DateTime` 이 아니라 `Date` 다. 달력의 하루에는 표시할 순간이 없고, `utc_iso()` 는 여기서 이상한 문자열을 만드는 정도가 아니라 `.tzinfo` 를 읽으므로 **예외를 던진다**. `.isoformat()` 을 grep 으로 훑는 다음 사람이 "마저 끝내면" `/usage` 가 500 이 된다.

**그리고 배너는 애초에 다른 행을 읽고 있었다.** `SignalRepository.get_recent()` 은 `desc(Signal.score)` 로 정렬했다 — "recent" 라는 이름의 메서드가 창 안에서 점수가 가장 높은 시그널을 돌려주고 있었고, 호출부는 전부 이름을 믿었다. 대시보드는 0번 행을 "파이프라인이 마지막으로 돈 시각"으로 읽었고 `PipelineDetail` 은 앞의 다섯 개를 "Recent Signals" 제목 아래 그린다 — 마커와 무관하게 하루 지난 행일 수 있었다. 이제 창이 이미 필터링하는 바로 그 컬럼(`collected_at`)으로 최신순 정렬한다. 바로 아래의 `IdeaRepository.get_recent()` 가 처음부터 하던 방식이고, 순위 매기기는 `min_score` 가 할 일이다.

배너는 이제 자기 답을 만들지 않는다. 리스트의 머리가 아니라 테이블 전체의 `MAX(collected_at)` 인 `stats.last_signal_at` 을 읽고, 대시보드의 팬아웃에서 HTTP 요청 하나가 줄어든다. 프런트는 이미 갖고 있던 `parseUTCDate` 헬퍼를 채택한다 — 이미 마킹된 문자열에 멱등이므로 두 번째 방어층이지 이중 보정이 아니다. 규칙을 다시 구현하는 여섯 번째 컴포넌트를 만들지 않는다.

`next_run` 은 삭제한다. 매 렌더에 `undefined` 를 받아 "대기 중" 말고는 출력할 수 없었다. 영구 플레이스홀더는 상태가 아니다.

이 실패는 UTC 가 아닌 시간대에서만 재현되므로 두 곳에서 고정한다. `tests/test_status_public_surface.py` 는 모델마다 한 행씩 심고 실제 엔드포인트를 통해 **넣은 순간이 그대로 돌아오는지** 확인한다 — 로컬 시간에 "Z" 만 붙인 값은 마커 검사는 통과하고 이 검사는 통과하지 못한다. `website/src/lib/date.test.ts` 는 파일 자신이 `process.env.TZ = 'Asia/Seoul'` 을 설정한다. 러너의 TZ 가 UTC 여도(=`ubuntu-latest`) 실제로 적용되는 것을 확인했다.

#### 의도적으로 건드리지 않은 것

`/activity` 의 `time` 과 `/signals/timeline` 의 `label` 은 마커를 넣을 자리가 없는 UTC 벽시계 문자열이다. 고치려면 프런트 대응이 따라오는 응답 형태 변경이고, 직렬화 규칙이 아니다. `plans/{id}/approve` 의 `approved_at` 은 어떤 응답도 내보내지 않는 JSON 컬럼에 저장된다. `trends/models.py` 와 `state.py` 의 `.isoformat()` 은 같은 모듈의 `fromisoformat` 이 되읽는다 — 마커를 붙이면 aware 가 되고 다음 naive `utcnow()` 비교에서 터진다.
### 추가 — `/status` 의 수치가 읽는 사람이 받아들이는 뜻과 같아지도록

공개 상태 엔드포인트의 숫자 셋이 물어본 것과 다른 질문에 답하고 있었고, 셋 다 소리 내어 실패하지 않았다.

**`signals_today` 는 자정 기준 누계이지 처리량이 아니다.** 00:00 UTC 부터 세므로 서울 기준 09:00 이다 — 한국 근무일이 시작되는 몇 시간 동안 수집이 완벽히 돌고 있는데도 0 에 가까운 값을 보고한다. 이 값을 "24h" 로 그린 대시보드는 실제 1,402 건에 225 를 보여주고 있었고(2026-09-09 실측), 오류의 형태는 "매일 아침 파이프라인이 죽어 보인다" 이다. `signals_24h`·`debates_24h` 가 롤링 윈도이고, 필드 이름이 어느 창인지 말한다. `signals_24h` 는 `created_at`(AO 가 행을 쓴 시각)으로 센다 — `/adapters` 가 **정확히 같은 이름**으로 이미 내보내는 컬럼이다. 이름 하나에 뜻 하나, API 전체에서. `signals_today`·`last_signal_at` 은 `collected_at`(상류 사건 시각)에 남는다. 이미 공개된 필드이고, 이 변경은 필드를 **추가**하지 재정의하지 않기 때문이다. 두 컬럼은 SignalMap 에서만 갈라진다. 자정 기준 두 필드는 남긴다 — 이미 공개돼 있고, 이름은 정직하며, links.moss.land 레지스트리가 가리키는 엔드포인트에서 키를 빼는 것의 파급 범위는 이 저장소 안에서 확인할 수 없다. 여기서 필드는 추가만 하고 이름을 바꾸지 않는다.

**`ideas_generated`·`plans_created` 는 아무것도 삭제하지 않는 테이블의 누계다.** 늘기만 하므로 가동 여부에 답할 수 없고(Q2 리포트가 누적 카운터에 제기한 바로 그 지적이다), "활성"이라는 말 아래에서는 두 자릿수 배율로 틀렸다 — 누적 3,282 건 대 실제로 열려 있는 24 건. `ideas_open`·`plans_open` 이 소비자가 정직하게 라벨링할 수 있는 수치다.

이 구분은 자기가 나누는 상태 어휘 바로 옆인 `db/models.py` 에 둔다. 같은 질문이 이제 세 곳에서 나오기 때문이다 — GitHub 미러 캡, 백로그 트리아지, 그리고 이 엔드포인트. 그리고 enum 이 선언한 것이 아니라 파이프라인이 **쓰는** 것을 기준으로 한다: `"duplicate"` 는 토론 사이클의 클러스터링 게이트가 쓰고 의도적으로 `IdeaStatus` 멤버가 아니므로, enum 에서 유도한 구분이었다면 이것을 열린 것으로 셌을 것이다. 백로그 트리아지는 이 상수의 별칭이 아니라 자기 튜플을 유지한다 — "트리아지가 소비해도 되는 것"과 "아직 결정되지 않은 것"은 오늘 값이 같을 뿐 다른 질문이고, 묶어 두면 트리아지의 소비 범위 변경이 공개 수치를 조용히 움직인다. 대신 두 값이 일치한다는 것을 테스트가 고정한다.

시그널 관련 세 수치는 이제 테이블을 세 번이 아니라 한 번 훑는다. `/adapters` 도 같은 방식으로 24시간 창을 계산하지만 60초 캐시 뒤에 있다. `/status` 는 캐시가 없고 탭마다 30초에 한 번 폴링되므로, 형태만 빌리고 비용은 빌리지 않는다.

### 수정 — `/pipeline/live` 는 진행 중인 토론을 찾을 수 없었다

"지금 처리 중" 목록이 `DebateSession.status == "in-progress"` 로 필터링하고 있었다. 스케줄러는 `"active"` 를 쓰고 `DebateSessionStatus.ACTIVE` 도 `"active"` 다. `"in-progress"` 는 **한 번도 쓰인 적이 없다.** 이 필터는 매 호출 0행을 매칭했고, 그래서 라이브 뷰에 토론이 등장한 적이 없다 — `multi_stage.py` 가 프로덕션 1회를 45~50분으로 잡는 그 구간에도. 프런트는 같은 리터럴의 **두 복사본 중 하나만** 고치고 주석을 남겼고(`transparency/debates/page.tsx:47`), 같은 페이지의 상태 드롭다운은 아직 `in-progress` 를 제시하며 아무것도 돌려주지 않는다. 백엔드 것도 그대로였고, 여기서 고치는 것은 백엔드 쪽이다. 이제 손으로 친 문자열이 아니라 enum 과 비교하고, 토론 태스크 자신의 고아 회수 스윕이 쓰는 90분으로 창을 묶는다 — 그게 없으면 SIGKILL 된 토론이 최대 6시간 동안 "지금 처리 중"에 앉아 있고, 렌더된 항목에는 그것을 알아챌 단서가 없다.

### 수정 — 대시보드의 "활성", 그리고 지어낸 상태 분해

`fetchPipeline` 이 단계의 활성 여부를 `ideas_generated`/`plans_created` 로 판정했다. 몇 달째 0 보다 큰 단조 증가 누계이므로 Plans 단계는 영구히 "active" 로 그려졌고, 그렇지 않다고 말하려던 삼항 연산자는 양쪽 가지가 모두 `'idle'` 을 돌려주고 있었다. 이제 단계는 열린 개수를 읽고, 결정되지 않은 일을 들고 있지만 아무것도 돌고 있지 않은 단계는 "지금 실행 중"이라는 단어를 빌려 쓰는 대신 `pending` 을 보고한다. 폴백 파이프라인의 세 번째 타일 `In Dev` 도 함께 사라진다 — 하드코딩된 `count: 0` 옆에 하드코딩된 `status: 'idle'`, 아래의 0 상자들과 같은 종류의 비-측정값이었다. `PipelineDetail` 의 `dev` 분기는 이제 도달 불가다.

`StatsDetail` 은 "Ideas breakdown by status" 라는 네 칸짜리 표를 그렸는데, 누계가 "Pending" 으로 라벨링돼 있고 나머지 세 칸은 리터럴 0 이었다. Plans 도 같은 형태였다. `/status` 가 아이디어에 대해 아는 것은 둘이다 — 지금까지 몇 개였는가, 그중 몇 개가 아직 열려 있는가. 그래서 칸도 둘이다. 엔드포인트가 제공할 수 없는 분해는 분해가 아니다. 시스템 페이지의 `TODAY_STATS` 패널은 다섯 칸 중 둘만 "오늘"이었으므로 `PIPELINE` 이 되고 롤링 윈도를 쓴다.
### 변경 — twitter 어댑터를 끄고, 두 번째 Nitter 경로는 삭제한다

이 어댑터가 닿을 수 있는 Nitter 미러가 전부 사라졌다. 2026-09-10 재실측: `nitter.net` 은 HTTP 410 Gone, `nitter.privacydev.net` 은 `disabled.privacydev.net` 으로 해석되고 연결이 거부되며, `nitter.poast.org` 는 아예 해석되지 않는다.

상태 코드는 더 약한 근거다 — 움직이기 때문이고, 이 저장소에는 이미 `nitter.net` 이 2026-08-11~08-26 사이 하루 약 1,008건에 200 을 돌려준 기록이 있다. 스위치를 정당화하는 것은 두 국면 모두에서 같은 값인 **수율**이다: 이 소스는 signals 테이블이 보존하는 30일 내내 **0행을 저장**했고, 그동안 하루 약 1,440줄의 `Error fetching` 을 남겼다. 200 을 돌려주는 빈 피드와 410 을 돌려주는 피드는 하류에서 구별되지 않지만 행 수는 구별된다. 상태 코드가 아니라 행 수를 근거로 적을 것.

수정은 뿌리의 한 줄이다 — `AdapterConfig.enabled`, 그리고 이것을 읽는 유일한 곳인 `BaseAdapter.is_enabled()`. 수집 루프는 비활성 어댑터를 네트워크 호출 전에 건너뛰고, `GET /adapters` 는 같은 필드를 낸다. 이게 중요한 이유: 엔드포인트는 `_default_adapters()` 와 별개로 자기 하드코딩 목록에서 인스턴스를 새로 만든다. 그래서 비활성화가 수집기 쪽에만 있었다면 엔드포인트는 "돌지 않는 어댑터"를 `enabled: true` 로 계속 보고했을 것이다. 설정 스키마도, 새 fail-open 판단도, 어댑터 레지스트리도 필요 없다. 되살리는 방법은 `enabled=False` 를 지우는 것이다.

어댑터는 **등록된 채로 남는다**. 12개는 그대로이고 그중 하나가 아니라고 답할 뿐이다. 지워 버리면 한때 갖고 있던 소스에 대해 시스템이 침묵하게 되는데, 운영자가 "그건 어떻게 됐지"를 확인하러 가는 곳이 바로 `/adapters` 다. 되살릴 사람을 위한 메모: `TWITTER_BEARER_TOKEN` 만으로는 부족하다 — `fetch()` 는 Nitter 경로를 무조건 실행하고 API 검색은 대체가 아니라 추가다.

**`SocialMediaAdapter` 안에 같은 죽은 미러 세 개의 복사본이 하나 더 있었다.** 열다섯이 아니라 계정 다섯 개 깊이로 매 사이클 돌았으므로, twitter 어댑터만 끄면 `Error fetching` 줄의 약 4분의 1이 남는다(twitter 의 하루 1,440줄에 대해 약 480줄). 이 어댑터는 같이 끌 수 없다(나머지가 Reddit 이다). 그래서 Nitter 경로 자체를 삭제하고, 이 모듈이 한 번도 구현한 적 없는 Farcaster 경로를 주장하던 docstring 도 같이 정리한다. 다시 자라나지 않도록 소스 불변식 테스트를 둔다.

**`signalmap.enabled: false` 는 반쪽만 배선돼 있었다.** 가드가 `fetch()` 안에 있어서, 꺼진 피드도 매 사이클 호출돼 빈 결과를 돌려주었고 `/adapters` 가 내보내는 `is_enabled()` 는 계속 `true` 였다. 두 줄이고, 배포된 설정은 켜져 있으므로 현재는 잠재적 문제다.

#### 의도적으로 건드리지 않은 것

`discord`·`lens`·`farcaster` 도 30일간 0행이지만 켜 둔다. 수율 0 은 상류가 죽었다는 것과 같은 발견이 아니고, 여기서 죽었다고 확인된 것은 없다. 다만 근거가 셋 다 같지는 않고 "설정되지 않았으니 no-op 한다"는 절반만 참이다. `discord` 는 봇 토큰이 없으면 실제로 일찍 반환한다. `farcaster` 는 키가 없어도 Warpcast 폴백을 호출한다. `lens` 는 **크리덴셜 자체가 없어** 설정되지 않았다고 할 것도 없고, 매 사이클 GraphQL POST 9건을 그대로 보낸다 — 셋 중 추정이 아니라 측정이 필요한 것은 이쪽이다. `BAIR` RSS 는 대부분의 사이클에서 타임아웃하는데, 타임아웃은 410·NXDOMAIN 보다 약한 근거다. `config.yaml` 에서 이미 꺼 둔 피드 4건은 모두 서버의 확정적 응답을 근거로 껐다.
### 삭제 — 공개 대시보드에서 아무것도 재지 않은 숫자들

전부 측정값처럼 그려지지만 측정값이 아니다. 합쳐 놓고 보면, 독자가 ao.moss.land 의 어떤 수치를 믿어야 할지 알 수 없게 만든 이유다.

**문자열 리터럴로 적힌 달러 두 개.** `config.yaml` 의 `daily_limit_usd: 3.0` 에 대해 `daily_budget: $50.00`, 2026-09-09 확인 시점에 `/usage` 가 그날 지금까지로 보고한 $0.65 에 대해 `used_today: $12.45` — 공개 페이지에 있었고 둘 다 아무것도 계산하지 않았다. (한도는 이 저장소에서 확인되는 값이고, 지출은 한 번의 판독이며 그날은 아직 끝나지 않았다.) 배선하지 않고 삭제한다: 실제 지출은 이미 `/usage` 를 읽는 `/system` 에 있고, 설정된 한도를 내보내는 엔드포인트는 없다. `CostDashboard` 의 예산 막대도 같은 이유로 삭제한다 — 상한이 `const monthlyBudget = 100`, 즉 아무도 맞춰 주지 않는 `config.yaml` 의 복사본이었고, 막대는 **오늘** 지출을 그 **월간** 상한으로 나누는데 바로 아래 캡션은 이달 누계를 보고하고 있었다.

**`Math.random()` 으로 만든 합의도.** `DebateEvolution` 이 라운드마다 `50 + round * 15 + Math.random() * 10` 을 계산해 매 렌더마다 다시 굴리고 "Consensus: NN%" 로 출력했다. 옆의 "필터링됨"은 `round > 1 ? Math.floor(proposed * 0.3) : 0` — 라운드 2부터 실제 숫자에 고정 할인을 건 값이지 무언가를 센 값이 아니었고, 그래서 "순 아이디어"도 측정이 아니라 할인이었다. 둘 다 제거한다. 제안 수는 메시지에서 실제로 센 값이므로 남긴다.

**자기 이력을 지어내던 차트.** `SignalTimeline` 은 `data` 가 없으면 `Math.random()` 과 "근무 시간엔 많다"는 가정으로 그럴듯한 24시간·7일 히스토그램을 만들었다. 그런데 `data` 가 없던 적이 없다: 유일한 호출부는 `timelineData ?` 가드 뒤에서만 이 컴포넌트를 마운트하고 그 외에는 자기 로딩 상태를 그린다. 즉 생성기는 **쓰인 날부터 도달 불가**였다 — 무언가 도달했다면 아무것도 없는 데서 정상처럼 보이는 히스토그램을 그렸을 죽은 코드다. 이제 `data` 는 필수라 실수로 되살아나지 않는다.

**에이전트 34명 전원에게 같은 성격 점수 네 개.** agents 페이지가 `{creativity: 7, analytical: 7, risk_tolerance: 5, collaboration: 7}` 을 리터럴로 넘겼고, 삼항의 **양쪽 가지가 모두 같았으므로** API 의 답은 어느 쪽이든 버려졌다. `AgentDetail` 은 그것을 게이지로 한 번, ASCII "특성 레이더"로 또 한 번 그렸다. 백엔드가 모델링하는 성격은 **범주형 4축**(사고·결정·소통·실행)이고, 모달은 이제 그것을 보여준다. 정적 폴백 명단에는 이 값이 없으며, 없으면 기본값이 아니라 아무것도 그리지 않는다.

**손으로 베낀 피드 표, 두 페이지에 걸쳐.** `src/data/mock.ts` 에 RSS 카테고리 5개·합계 16개 피드가 있었다. `config.yaml` 이 실제로 활성화한 것은 31개다. 프런트 페이지의 `signals.conf` 패널은 이제 이미 가져오고 있는 어댑터를 묶어서 보여주고, trends 페이지의 다섯 타일은 대응하는 측정값이 없으므로 없앤다. 파일은 삭제하고, 그것을 쓰던 유일한 다른 소비자이자 아무도 import 하지 않던 `DebateVisualization.tsx` 도 함께 삭제한다.

**언제나 초록인 RUNNING 배지.** 모든 페이지에 있었고 props 도 fetch 도 없다 — API 가 안 잡혀도 RUNNING 이었고, 바로 아래에 `/status` 를 읽어 같은 순간 SYSTEM DEGRADED 를 띄우는 배너가 있었다. `SystemStatus` 와 `Pipeline` 도 같은 결함이 있었고 각각 `/status` 를 읽는 것으로 고쳤다. 사이트 전역 크롬이 읽을 것 중 배너가 이미 보여주지 않는 것은 없다.

**그리고 같은 mock 파일에서 온 "API Models" 목록.** 벤더 셋을 이름으로 적었고 그중 하나(Gemini)는 라우터가 생성조차 하지 못하며, 어느 것이 실제로 닿는지·과금 중인지 확인하는 코드도 없었다. 백엔드는 같은 공개 표면에서 이 지점을 조심스럽게 다룬다 — `_public_router_view()` 는 `/status` 에서 **티어별 `provider`/`model` 결합**을 지우고, 그 함수의 docstring 은 프로바이더 구성 자체는 의도적으로 공개돼 있다고 적는다. 프런트의 목록은 둘 중 어느 쪽도 아니었다: 의도된 공개도, 지워야 할 결합도 아닌, 아무도 관리하지 않는 상수였다.

`/system` 의 낡은 문자열 둘은 삭제 대신 정정한다. "GPT-4 (OpenAI)" 는 라우터가 1년째 쓰지 않는 모델이고 "45+ RSS Feeds" 는 설정된 31개와 어긋난다. 숫자와 모델 핀은 고치는 대신 **뺀다** — 여기 있는 숫자를 맞춰 줄 장치가 없고, 측정된 값은 `/adapters` 에 있다.

`website/src/lib/invented-numbers.test.ts` 가 두 패턴을 고정한다: `src/` 아래 실행되는 `Math.random()` 0건, 어떤 `.tsx` 에도 하드코딩된 달러 금액 0건.

### 수정 — transparency 페이지에 하필 그 멈춘 단계가 빠져 있었다

파이프라인 행이 Signals → Trends → Ideas → Debates → Plans 였다. 같은 사이트 첫 화면에는 있는 Projects 가 행에서 통째로 빠져 있었다 — 의도적으로 일시정지된 그 단계(`project.auto_generate.enabled: false`)가 하필 페이지가 언급하지 않는 단계였다. 이제 행에 있고 나머지와 같은 방식으로 그려지며, 행과 화살표 개수는 하드코딩 인덱스가 아니라 하나의 목록에서 유도된다. 다만 행이 "일시정지"라고 **말하지는** 않고, 페이지의 섹션 그리드에도 Projects 카드는 아직 없다 — 둘 다 별개의 변경이다.
### 수정 — 문서가 이 시스템이 아닌 다른 시스템을 설명하던 아홉 곳

무언가 실패해서가 아니라 주장을 하나씩 코드에 대조해서 찾았다. 그것을 믿었을 때 운영자가 잘못할 일의 크기 순이다.

- **`CLAUDE.md` 가 배포 시 `git clean -fdx -e data -e .env` 를 쓰라고 적고 있었다.** 저장소의 다른 모든 권위는 `git clean` 을 전면 금지한다 — 열한 페이지 뒤의 배포 절, `docs/deployment.md`, `scripts/deploy.sh` 자신의 헤더 주석, 그리고 스크립트에 그 문자열이 나타나면 실패하는 테스트. untracked 인 SQLite DB 와 `.env` 를 지우기 때문이다(2026-07 사고). 하필 그 반대로 적힌 한 줄이 복원 절차 바로 옆에 있었다.
- **wedged 판정 한도가 네 곳에서 30/60/90/120 으로 적혀 있었다** — `deploy.sh` 자신의 `DEPLOY_SCHEDULER_STALE_MIN` 주석(자기가 다시 적는 `LIMITS` 딕셔너리에서 300줄, 함수 하나 떨어져 있다), `CLAUDE.md`, 그리고 두 changelog. 코드는 `226dd33` 에서 signals·trends 를 내린 뒤로 20/45/90/120 이다. 이제 주석과 값이 일치하는지 테스트가 고정한다.
- **`project.auto_generate` 가 `config.yaml` 을 못 읽으면 *열린 쪽*으로 실패한다고** `CLAUDE.md`·`docs/direction.md`·두 changelog 에 적혀 있었다. 닫힌 쪽으로 실패한다: 기본값이 `enabled: False` 이고, 실제 boolean `True` 만 활성화하며, 예외 경로도 닫힌 기본값을 돌려준다. direction 문서의 서술은 쓰인 시점에는 참이었으므로 조용히 고쳐 쓰지 않고 시점을 밝혀 두었다.
- **Ollama 타임아웃 절이 300초 에러를 예로 들고 600 으로 올리라고 안내했다.** 설정 기본값은 1800 이라 그대로 따르면 3분의 1로 **내리는** 것이 되고, 함께 바꾸라고 적힌 나머지 두 값은 이미 정확히 그 값이다. 이제 메시지의 숫자는 그 호출에 적용된 타임아웃이라고 말한다(호출별 덮어쓰기가 있고, 채점은 `IdeaScorer.SCORING_TIMEOUT = 120` 을 쓴다) — 그리고 무엇이든 올리기 전에 "혼잡 vs 멈춤" 진단부터 하라고 말한다.
- **Plan → Project 가 여전히 "구현 예정"** 이었다 (`docs/pipeline.md`, `docs/projects.md`). `project/` 아래 모듈 일곱 개, API 엔드포인트 둘, 설정 블록 하나가 있는데도. 일시정지된 것은 스케줄러의 인라인 호출이고 API·버튼은 동작한다. 저장소의 `projects/` 가 비어 보이는 것은 생성물을 커밋하지 않기 때문이다.
- **TEST_MODE 스케줄이 전부 틀렸다** (`CLAUDE.md`, `docs/pipeline.md`: 10분/30분/1시간/30분, 실제는 30분/1시간/1시간/1시간). signals 는 두 모드에서 주기가 같은 유일한 **파이프라인** 잡인데(`health`·`deploy` 도 같지만 애초에 달랐던 적이 없다) 문서에서는 가장 크게 다른 잡이었다.
- **`promote:to-plan` 과 `promote:to-dev` 가 둘 다 향후 구현 라벨로 적혀 있었다.** 둘 다 같은 `run_cycle` 안에 소비자가 구현돼 있다 — `find_ideas_to_promote`, 그리고 `find_plans_to_promote` → `DevScaffolder.scaffold_from_plan`(프로젝트 트리를 만들고 커밋하고 이슈에 코멘트한다). 둘 다 없는 것은 스케줄러 엔트리다: `run_cycle` 은 수동 `ao backlog run` / `ao backlog process` 에서만 도달한다. `docs/labels.md` 는 앞 라벨에 대해 이미 그렇게 적고 있었지만, 정작 그것을 호출하지 않는 PM2 잡에 대한 설명이 낡아 있었다.
- **백로그 잡이 "처리 상태 집계/리포트" 로 설명돼 있었다** (`CLAUDE.md` 스케줄 표, `docs/labels.md`). 실제로는 백로그 트리아지를 — 그 안에 second-pass reviewer 를 두고 — 돌리고, 이슈 라이프사이클과 리텐션까지 수행한다.
- **`ensure_schema()` 가 명령 하나를 제외한다고 적혀 있었다.** 둘을 제외한다: `backup-db` 와 `restore-db`. 둘 다 스냅샷을 뜨거나 교체하려는 DB 의 스키마를 건드려선 안 된다.

그리고 저장소 전체에 해당하지만 적힐 자리가 없던 사실 하나를 추가했다: `Base.metadata.create_all(checkfirst=True)` 는 **이미 존재하는 테이블을 통째로 건너뛴다** — 그 테이블에 새로 선언한 컬럼도 `Index()` 도 함께. 즉 `db/models.py` 를 고치는 것만으로는 운영 DB 에 아무 일도 일어나지 않는다. 이걸 모르면 "새로 설치한 곳에서만 존재하는 인덱스"를 배포하고 나서야 알게 된다.

### 삭제 — 캐시, 그리고 그것을 자기 자신으로 검사하던 헬스체크

`/status` 의 `components.cache` 는 API 가 처음 나온 날(2026-01-22)부터 2026-08-06 까지 `"healthy"` 로 **하드코딩**돼 있었고, 그때 `"unknown"` 으로 내려갔다 — 처음에는 한 번도 프로브한 적 없는 대상에 대해 건강을 단언했고, 그다음에는 정직하게 답을 거부했다. 어느 쪽이든 그것이 설명하는 대상은 **소비자가 없는 서브시스템**이었다. `redis` 는 의존성이 아니고 한 번도 아니었으므로, 캐시는 프로세스마다 따로인 인메모리 dict 였고 헬스 프로브 말고는 아무도 건드리지 않았다.

프로브는 키를 하나 쓰고, 같은 키를 다시 읽고, `Cache: healthy (in-memory)` 를 로그했다 — 캐시 자신의 `health_check()` 가 `"fallback"` 을 돌려주는 동안. 그 판정은 버리고 옆의 `type` 만 가져갔다. 그리고 헬스 리포트 전체를 같은 프로세스-로컬 dict 에 저장한 뒤 종료했다. 이 잡은 `autorestart: false` + `cron_restart` 다. 아무도 읽을 수 없었다 — API 는 다른 프로세스다. `/adapters` 의 `last_fetch` 를 영구히 null 로 만든 것과 **똑같은 구조적 함정**이다.

424줄, importer 하나, 소비자 0. 셋 다 삭제한다.

`/system` 의 컴포넌트 격자에는 세 번째 색이 생긴다. `healthy ? 초록 : 빨강` 이라 나머지 모든 값을 장애로 칠했다 — 백엔드가 "재지 않았다"는 뜻으로 쓰는 `unknown` 과, 누군가 의도적으로 껐다는 뜻의 `disabled` 까지. 의도된 설정을 장애로 보고하는 것은 그 반대와 같은 종류의 오류다.

### 수정 — 상태 엔드포인트가 UTC 라고 말하지 않는 시각을 내보내고 있었다

`GET /status` 는 links.moss.land 레지스트리가 이 서비스의 상태 엔드포인트로 가리키는 곳이고, Q2 리포트가 이곳에 요구한 것은 하나다 — 외부에서 파이프라인 가동 여부를 판별할 수 있는 수치. 2026-09-09 실측에서 이 응답은 `"timestamp": "2026-09-09T07:26:51.117534"` 를 냈다. 마커가 없다. 바로 옆 `"last_signal_at": "2026-09-09T07:05:06.668596Z"` 에는 있었다. `components.signal_feed.last_success_at` 도 `"2026-09-09T03:35:01.578349"` 로 마커가 없었다.

마커 없는 ISO 문자열을 브라우저는 *로컬 시간*으로 읽는다. KST 에서는 저 값들이 가리키는 순간보다 9시간 뒤로 그려진다 — 신선도 필드가 사실의 반대를 보고하는 것이고, 값 자체는 그럴듯하게 남으므로 아무 데서도 소리 내어 실패하지 않는다.

규칙 자체는 이미 `api/main.py` 의 `_utc_iso()` 로 있었고, DB 에서 읽어온 시각에만 적용되고 있었다. 이것을 `timeutil.utc_iso()` 로 옮긴다 — 애초에 이 규칙이 필요한 이유인 `utcnow()` 의 naive 반환값 바로 옆이다. naive 는 `DateTime` 컬럼과 모든 경과 시간 비교가 요구하는 형태이고, 마커는 문자열로 프로세스를 떠나는 모든 값이 요구하는 형태다. 외부 모니터가 읽는 네 개의 시각(`/health`, `/ready`, `/status`, `/adapters` 의 `probed_at`)과 SignalMap 상태 파일의 두 스탬프가 이제 이곳을 통과한다. "지금" 전용 헬퍼를 따로 두지 않고 datetime 을 받는 함수로 남긴 것은, 테스트가 이미 고정하고 있는 단일 패치 지점이 `utcnow()` 이기 때문이다.

`feed_report()` 는 `last_success_at` 을 디스크의 문자열 그대로 내보내지 않고 다시 직렬화한다. 상태 파일은 배포보다 오래 살고, 절대 다시 쓰이지 않는 상태 파일은 폴링이 매번 실패하는 피드의 것이다 — 바로 그 필드를 사람이 들여다보는 순간이다. 파싱되지 않는 저장값은 자기 자신이 아니라 `null` 로 나간다. `/adapters` 가 이미 지키는 0-과-null 구분과 같은 규칙이다.

### 일부러 건드리지 않은 것

나머지 `utcnow().isoformat()` 11곳. 어느 것도 상태 표면이 아니고, 그중 둘은 마커를 그냥 붙이면 깨진다. `trends/models.py` 는 이 문자열을 *파싱의 기본값*으로 쓰므로 `Z` 가 붙는 순간 naive 인 `analysis_date` 옆에 aware datetime 이 생겨 다음 비교에서 터지고, `trends/storage.py` 는 이미 자기가 `Z` 를 붙이고 있다. 나머지는 프로젝트 작업 레코드(`GET /jobs/{id}`, `data/project_jobs.json` 에도 저장된다), 플랜의 `approved_at` 감사 필드(JSON 컬럼), 생성된 프로젝트의 `.moss-project.json`, 그리고 캐시에 쓰고 아무도 읽지 않는 스케줄러 헬스 dict 다. 지금 이 문자열들을 파싱하는 코드는 없으니 나중에 옮길 수 있다. 다만 어느 것도 리포트가 물은 질문에 답하지 않는다.

### 수정 — 시스템이 자기 동작에 대해 사실이 아닌 것을 보고하던 세 곳

셋 다 2026-09-09 운영 점검에서 찾았다. 누가 장애를 겪어서 발견된 것이 아니다. 어느 것도 에러를 내지 않았고 `/status`는 내내 `operational`이었다.

**쓰기 잠금 한 번이 수집 회차를 통째로 날렸다.** `_save_to_db`는 배치의 모든 시그널을 트랜잭션 하나에 flush 하면서 루프 안에서 시그널별 예외를 잡았다. 잡는 것과 복구하는 것은 다르다. SQLAlchemy는 flush 실패 후 세션을 잠그므로, 첫 실패가 남은 수백 건을 전부 `PendingRollbackError` 로 만들고 마지막 커밋이 회차 전체를 버렸다. 2026-09 에 네 번 발생했고(09-02 06:36, 09-05 18:36, 09-06 12:36, 09-09 00:36 UTC) **남아 있는 시그널 로그 어디에도 0건**이었다. 보존 범위는 2026-08-05 와 08-10 이후이고(08-06~09 는 로테이션으로 사라졌다) 첫 사고 전 연속 구간은 23일이다 — 모두 HH:36:01, 저장 시작 후 정확히 `busy_timeout` 시점, 매번 6시간 주기 토론이 쓰기 잠금을 쥐고 있을 때였다. 사고마다 같은 시그널 이름을 단 에러 ~560줄을 남기고 아무것도 저장하지 않았다. 2026-09-06 12:35 회차는 테이블에 행 자체가 없다.

이제 시그널마다 트랜잭션을 따로 가진다 — 토론 메시지에 이미 쓰던 패턴이다 — 그리고 `except` 가 계속 진행하기 전에 롤백한다. 쓰기 실패의 피해 범위는 실패한 그 행 하나다. DB 가 잠긴 경우에는 남은 행마다 `busy_timeout` 을 다시 물지 않고 회차를 멈춘다. 행별 커밋에서는 그것이 30초짜리 회차를 10분으로 만들고, 답은 어차피 전부 같기 때문이다. 멈추기 전에 커밋된 것은 그대로 남는다.

**가용성 리포트가 짧은 다운을 전부 우리 탓으로 돌렸다.** `classify()` 가 netpath 창을 앞뒤로 프로브 간격 2배씩 덧댄 뒤 그 창의 과반이 죽어야 네트워크로 판정했다. 그래서 덧댄 길이보다 짧은 다운은 네트워크가 무슨 짓을 했든 어느 계층에서도 과반에 도달할 수 없었고, `CAUSE_APP` — "앱/서버 (네트워크 정상)", CLAUDE.md 가 "우리 버그"로 읽으라고 안내하는 바로 그 판정 — 으로 떨어졌다.

2026-08-18..09-09 실측에서 판정은 길이의 순수 함수였고 겹치는 구간이 없었다. 3분 30초 이상 5건은 전부 LAN, 2분 30초 이하 4건은 전부 우리 버그. 그 4건 모두 다운 구간 안에 네 계층이 전부 죽은 샘플이 있고, 그중 2건은 구간 내내 그랬다. 나머지 2건은 회복 중인 장애라 덧댄 창으로는 분해되지 않았다. 이제 창은 다운 구간 자체다. 같은 기간을 다시 돌리면 9건 전부 사무실 네트워크로(LAN 8, 라우터 WAN 1) 판정되고 우리 것은 0건이다.

`CAUSE_APP` 은 더 이상 fall-through 가 아니다. 이제 적극적 증거를 요구한다 — 다운 구간에 찍힌 모든 샘플에서 모든 계층이 응답 — "네트워크는 정상이었다" 는 기본값이 아니라 주장이기 때문이다. 부분 장애나 이동하는 장애(라우터가 다운 중간에 돌아오면 이렇게 보인다)는 우리 탓으로 분류되는 대신 자기 판정을 가진다.

가드 두 개가 함께 붙는다. 창은 반열림이다 — `Outage.end` 는 회복한 첫 샘플이라 닫힌 구간이면 회복 후 샘플이 다운을 증언한다. 2026-08-11 19:30:37 에서는 안쪽 프로브가 다운 내내 조용해서 그 샘플이 유일한 증인이었다. 그리고 판정에는 구간 안 샘플이 `CONFIRM_SAMPLES` 개 이상 필요하다. 샘플 1개면 어느 계층이든 자동으로 과반이라, 같은 증거로 에코 하나 빠지면 계층을 지목하고 정상 샘플 하나면 네트워크를 무혐의로 만든다. 그보다 적으면 `불명` 이고 그 상수는 그러라고 있다. 두 가드 모두 현재 구간 9건의 판정을 바꾸지 않는다.

### 추가 — `/adapters` 가 소스별 실제 저장량을 보고한다

그 자리에는 `last_fetch` 가 있었고, 구조상 null 이외의 값이 될 수 없었다. 이 값은 어댑터 인스턴스에 있고 시그널 크론 프로세스의 `fetch_with_retry` 가 쓰는데, 읽는 쪽은 API 프로세스가 새로 만든 일회용 인스턴스다. 서로 다른 프로세스이고 크론 쪽은 30분마다 종료한다. 그래서 하루 수백 행을 만드는 셋(github 744, signalmap 331, rss 282)을 포함해 12개 어댑터 전부가 `never` 로 표시됐고, 필드는 독자에게 자신을 무시하라고 가르쳤다.

이것이 중요한 이유는 건강과 수율이 조용히 어긋나기 때문이다. nitter.net 은 2026-08-11(로그가 남은 가장 이른 날)부터 08-26 까지 하루 1,008건의 요청에 200 을 돌려주는 동안 twitter 어댑터는 0행을 저장했다. 비어버린 피드에 대한 정상 응답은 건강한 응답과 구별되지 않는다. 08-26 부터는 410 Gone 이고 그건 health probe 가 보고한다 — 침묵했던 것은 수율뿐이다. 12개 중 4개(twitter·discord·lens·farcaster)는 시그널 테이블이 보존하는 30일 동안 한 행도 저장하지 않았다.

`last_signal_at` 과 `signals_24h` 가 그 자리를 대신한다. 어댑터 본체와 `health` 양쪽에서 걷어냈다 — 모달이 health 딕셔너리를 키 단위로 그리므로 한 단계 아래에 남겨 두면 12개 전부에 `null` 이 그대로 보인다. 둘 다 `created_at`(AO 가 행을 쓴 시각)에서 재고 `adapter.name == signals.source` 로 조인한다. `collected_at` 이 아니다 — SignalMap 은 그 컬럼을 상류 사건 시각으로 의도적으로 채우므로, 그걸로 묶으면 발행자의 시계를 우리 적재 시계로 보고하게 된다. 2026-09-09 실측으로 SignalMap 은 24시간 기준 두 값이 45% 어긋난다(219 대 398). 과거 사건 백필은 카운트를 아예 움직이지 않는다. 아무것도 만들지 못한 소스는 `null` 이 아니라 `0` 이다 — 0 은 발견이지 측정 실패가 아니고, 둘이 같아 보여선 안 된다. `null` 은 DB 를 읽지 못한 경우 전용이다. 그래야 DB 기반 엔드포인트가 500 일 때 `/adapters` 는 200 을 유지한다. 그 차이가 SQLite 파일 유실의 문서화된 지문이므로, 수율 측정이 그것을 지워선 안 된다.

### 수정 — 21일간 승격 0건: 한 번도 "예"라고 한 적 없는 게이트

승격은 2026-08-05, 계획서 생성은 08-06에 멈췄다. 그동안 토론은 하루 네 번, 유료 티어로, 약 $2.3/일을 쓰며 정상 완료됐고 아이디어도 하루 ~96개씩 계속 나왔다. 에러는 없었고 `/status`는 내내 `operational`이었다.

원인은 객체 하나다. `SecondPassReviewer`는 `promoted`로 가는 유일한 문이며 — 토론 사이클과 백로그 트리아지, **두 승격 경로 모두** 이 객체의 명시적 CONFIRM을 요구한다 — 도입 이후 전 기간 동안 **DEMOTE 3,166건, REJECT 2건, CONFIRM 0건**을 반환했다. 3,168회 시행에서 리뷰어 자신의 독립 점수가 6.8을 넘은 적이 한 번도 없다. **전부 거부하는 게이트와 그냥 엄격한 게이트는 집계 없이는 구별되지 않는다** — 그리고 `GET /usage`는 3주 내내 `no_confirmations`를 정확히 보고하고 있었다. 아무도 읽지 않았을 뿐이다.

중복 때문이 아니었다(중복은 실재하고, 아래에서 따로 고쳤다). 전체 demote 사유를 집계하면 **75.6%가 "1-2주 MVP 범위를 검증할 수 없다", 45.9%가 "Mossland와의 직접 연관성이 약하다", 20.5%가 "제안이 너무 넓다"이고, 중복을 언급한 것은 20.0%뿐이다.** 상위 둘은 리뷰어가 답할 방법이 없는 질문이었다.

- **Mossland가 무엇인지 한 번도 알려주지 않은 채 Mossland 적합도를 채점하게 했다.** 전 호출 경로를 추적해 확인: 스케줄된 어떤 경로에서도 조직 설명이 리뷰어에 도달하지 않는다. 프롬프트의 유일한 조직 언급은 "당신은 Mossland 신규 사업 심사위원입니다"라는 역할 문장 — 지시 대상이 없는 호칭이다. 설명 자체는 저장소에 있지만(`stages/ideation.py`, `backlog.py`) 둘 다 수동 `ao` CLI에서만 도달한다. 근거를 주지 않은 질문에 대한 정직한 답은 "불분명"이고, "불분명"은 demote로 착지한다. 이제 `config.yaml`에 `org_profile`이 있고, 비어 있으면 프롬프트가 그 사실을 밝히고 **해당 기준을 채점에서 제외하라고 명시한다** — 모델이 알아서 처리하게 두지 않는다.
- **"1-2주 MVP로 검증 가능"을 confirm의 전제 조건으로 요구했다.** 그런데 승격이란 바로 그 실행 계획을 쓰는 기획 단계로 아이디어를 보내는 일이다. 다음 단계의 산출물을 그 단계에 도달하기 위한 입장료로 요구한 것이다. 이제 프롬프트는 MVP 범위가 안 적혀 있거나 검증할 수 없어도 그것이 demote 사유가 아님을 밝히고, confirm이 실제로 사는 것도 사실대로 적는다 — **기획서가 실제로 작성되며, 토론 경로에서 그 사이클의 첫 confirm은 토론 자신의 `final_plan`을 물고 가고 그 아이디어의 로컬 점수가 `auto_generate.min_score`(8.0) 이상이면 — 전체 아이디어의 절반이 그렇다 — 사람 승인 없이 `approved`로 확정된다. 8.0 미만이면 승인 대기열의 draft다.**
- **프롬프트는 리뷰어에게 "잘못된 demote는 싸다"고 말하고 있었다.** 코드는 반대다. 백로그 트리아지는 DEMOTE 하나를 스트라이크로 바꾸고 두 번째에 아이디어를 **영구 아카이브**한다(`max_strikes: 2`). 잘못된 손실함수를 쥐여준 심사자는 보정하지 않는다 — 비싸다고 들은 쪽 오류를 정확히 0으로 몰아붙였다. 이제 양쪽 비용을 사실대로 적는다.

**게이트의 이빨은 그대로다.** CONFIRM은 여전히 필수이고, 부재는 여전히 승격시키지 않으며, 로컬로 강등된 티어는 여전히 거부하고, 형제 아이디어 비교도 남아 있다. 바뀐 것은 **답할 수 있는 기준**과 **참인 비용 모델**이다.

- **"아무것도 confirm하지 않았다"를 이제 소리 내어 말한다.** `SecondPassReviewer.log_cycle_summary`가, 한 사이클에서 결정적 판정이 5건 이상 나왔는데 confirm이 0이면 WARNING을 남기고, 7일 롤링 집계까지 `no_confirmations`일 때만 ERROR로 올리며 `GET /usage` → `promotion_review`를 가리킨다. 한 사이클만으로는 증거가 못 된다 — 게이트가 되살아난 2026-08-26 당일 세 사이클이 0/17, 1/12, 2/20을 확정했고, confirm rate 6%에서 17건짜리 사이클이 우연히 0건일 확률은 약 35%다. 사이클마다 ERROR를 내면 셋 중 하나꼴로 울리고 곧 아무도 안 본다 — 이 신호가 막으려던 바로 그 실패다. 엔드포인트는 당겨 오는 것(pull)이고 이것은 밀어 보내는 것(push)이다 — 심사를 실제로 수행한 프로세스가, 산출이 조용해지면 운영자가 이미 들여다보는 로그에 적는다. 두 호출부가 모두 이 경로로 보고하므로 서로 어긋날 수 없고, 토론 경로는 "리뷰어에 도달하지 못함"을 "리뷰어 불가"에 섞어 세던 것을 멈춘다 — 질문을 아예 하지 않은 사이클이 리뷰어가 죽은 사이클처럼 읽히던 문제다.

### 수정 — 토론이 어제 뉴스를 하루 네 번 다시 열었다

트렌드는 2시간마다 재분석되는데 주제 선택기에는 기억이 없다. 그래서 시끄러운 헤드라인 하나가 매 배치 상단에 계속 재진입하며 6시간마다의 선택을 반복해서 이겼다. 2026-08-18~26 실측: **GPT-5 Agent SDK 헤드라인이 서로 다른 토론 8개를 시딩했고, 08-22는 네 슬롯 전부가 Nvidia AVO, 08-23은 셋이 Faraday였다** — 매일 **서로 다른** 트렌드가 ~45개씩 들어오는 동안에. 재방송마다 유료 토론 한 회분이 직전 회차를 다시 쓰는 데 쓰였고, 리뷰어는 그 결과를 "한 축의 재표현"이라고 — 정확하게 — 판정했다.

`_select_debate_trend`는 이제 최근 8세션에 이미 토론된 주제와 너무 가까운 후보를 건너뛰고 차순위를 고른다. 판정에는 `backlog.clustering`이 쓰는 것과 **같은 TF-IDF 공간**을 재사용하므로, 무시할 단어("ai", "agent", "launch")는 배치에서 학습되고 결정하는 단어("avo", "faraday", "zcash")는 희소어다. 옆의 클러스터링 임계값과는 **일부러 반대 방향으로** 튜닝했다: 거기서의 오병합은 아이디어를 삭제하지만, 여기서의 오탐은 45개 중 차순위 트렌드를 고르는 비용뿐이다. 후보가 전부 재방송이면 최고점 트렌드가 그대로 이기고 경고를 남긴다 — 반복 토론은 낭비지만 토론 부재는 그날 산출에 뚫린 구멍이다.

후보 풀도 5 → 25로 넓혔다. 5는 분석 배치 하나였고, 한 스토리가 모든 배치 상단을 잡고 있으면 물러설 대안 자체가 없었다.

### 수정 — 평가 점수 830건이 실제 값의 1/5로 저장됐다

수렴 평가 템플릿은 `X/10` 기준 5개와 `XX/50` 총점을 요구하는데, 두 섹션 아래의 가중 공식은 10점 만점 가중평균을 만든다. 합산 대신 평균을 낸 모델은 /10 숫자에 /50 라벨을 달아 쓰고, 그 줄만 봐서는 알 방법이 없다. 50으로 나눈 `7.0/50`은 바로 위에 [9, 7, 5, 6, 8]이라는 자기 기준 점수를 두고 **1.40**으로 저장됐다.

이 점수는 기획 단계로 올라갈 top-5를 정하는 순위표다. 따라서 라벨이 잘못된 블록은 조용히 top-5에서 탈락한다 — 평가자가 가장 좋게 본 아이디어에 대해, 그 평가가 뒤집힌 채로. 다만 이것이 승격 정지의 원인은 **아니다**: 승격은 `IdeaScorer`라는 전혀 다른 숫자로 돌아간다. 이것이 망가뜨리는 것은 기획에 주어지는 재료다.

양쪽 끝에서 고쳤다. 템플릿이 더는 모호함을 만들어내지 않는다 — `X.X/10`을 요구하고, 루브릭이 실제로 가중하는 기준을 이름으로 요구한다. 그동안 템플릿은 루브릭에 없는 `Innovation`과 `Risk`를 요구하면서, 가중치가 가장 큰(30%) `Novelty`는 이름으로 요구한 적이 없었다. 둘 중 `Risk`가 더 나빴다: 극성이 다른 모든 기준과 반대인데 기준 평균 폴백은 높을수록 좋은 값처럼 평균에 넣고 있었다.

파서도 더는 선언된 분모를 그대로 믿지 않는다. 블록 자신의 기준 줄을 먼저 읽는다 — 올바른 두 해석 모두 기준 평균으로 정규화되므로, 일관된 블록에서는 지는 해석이 총점의 약 0.8배만큼 빗나가 판정이 명백하다. 자기모순인 블록은 두 거리가 비슷해지므로 추측하지 않고 라벨을 따른다. 최근 25일치 전체 평가 블록에 구/신 파서를 나란히 돌린 결과: **블록 10,530개 중 830개 변경, 전부 `/50` 라벨** — 819건은 5배 보정, 11건은 작은 `/50` 총점이 1.0 하한 아래로 떨어져 미채점이던 블록의 복구다. **`/10` 라벨 총점 7,105건은 하나도 바뀌지 않는다.**

### 수정 — 백로그 트리아지가 해놓고 버리는 일에 값을 치르고 있었다

`backlog.triage.per_run`은 25, `backlog.second_pass.max_reviews_per_cycle`은 20인데 두 숫자를 잇는 것이 아무것도 없었다. 승격에는 2차 판정이 필요하고 로컬 채점기는 보는 것 거의 전부에 승격을 제안하므로, 트리아지 후보는 거의 전부가 심사를 원한다 — 실측으로 만석 사이클의 25건 전부가 그랬다. 루프는 허용량이 소진됐다는 사실을 **로컬 채점 한 번씩을 치른 뒤에** 한 건씩 발견하고 결과를 버렸다. 2주치 로그에서 이 패턴은 결정론적이다: `examined=25`면 언제나 정확히 5건이 보류됐다. 하루 6회, 다른 서비스 둘과 공유하는 GPU에서.

이제 허용량이 소진되면 **보류밖에 할 수 없는 아이디어를 더 채점하지 않고 멈춘다.** 멈춰도 아무것도 고립되지 않는다 — 후보 피드가 오래된 순이라 손대지 않은 꼬리가 그 자리를 지키고 다음 사이클 맨 앞이 된다. 이건 예전 동작에서도 이미 참이었고 측정된다: 보류된 269건 중 다음 사이클에도 다시 밀린 것은 3건뿐이다. 그래서 이 결함을 "아이디어가 영원히 종결되지 않는다"로 읽는 것은 데이터를 만나면 살아남지 못한다. 실제로 망가져 있던 것은 **낭비, 그리고 그 낭비가 안 보인다는 것**이다.

보이게도 했다. 요약 줄이 보류·연기 건수를 찍는다(세기만 하고 안 찍고 있었다). 그리고 두 보류 사유를 더는 섞지 않는다 — "리뷰어가 판정을 못 냈다"(장애, 재시도)와 "허용량이 소진됐다"(배급, 중단)가 한 줄을 공유했고, 그 문구가 하필 둘을 or로 나열한 문장이었다. 같은 김에 사이징 규칙도 서로 어긋나 있던 네 곳(docstring, `config.yaml`, `CLAUDE.md`, `docs/pipeline.md`)에서 함께 바로잡았다: 분모는 `per_run`이 아니라 `min(per_run, max_reviews_per_cycle)`이고, 일일 생산은 주장하던 ~40이 아니라 ~96개 중 절반이 즉시 dedup된 값이며, **리뷰는 결정이 아니다** — DEMOTE는 스트라이크일 뿐이라 아이디어 하나가 `archived`에 닿기까지 `max_strikes`번의 리뷰를 쓴다. 그래서 실제 하한은 ~60결정/일 대 도달 ~50/일, 리뷰 수만 세어 계산한 2.4배가 아니라 **1.2배**다.

### 일부러 건드리지 않은 것

- **`project.auto_generate.enabled`는 `false` 그대로 둔다.** 2026-08-06에 "토론 다양성 게이트 검증 중"이라며 내려간 스위치이고, 승격을 되살리는 것이 그 검증은 아니다. 승격이 돌아오면 계획서가 돌아오지만 프로젝트는 0으로 남는다 — 누군가 라이브 토론 한 건을 끝까지 지켜보고 **의도적으로** 다시 켤 때까지. 그게 그 스위치의 존재 이유다.
- **로컬 점수 문턱을 낮추거나 리뷰어를 끄지 않았다.** 둘 다 숫자만 되살리고 아무것도 고치지 않는다. 리뷰어가 자기가 본 아이디어에 대해 내린 판단은 대체로 옳았다.
- **로컬 채점기는 여전히 변별력이 거의 없다** — 3주간 아이디어 1,128건 중 561건이 정확히 8.0, 전체 구별값 9개. 2차 심사가 존재하는 이유가 그것이고, 별도 작업이다.
- **백로그 트리아지는 아직 아이디어를 미결로 남길 수 있다.** `per_run`(25) 후보를 다 보기 전에 `max_reviews_per_cycle`(20)이 소진되면 나머지는 스트라이크도 상태 변경도 받지 않아, 모듈 자신의 "유계 백로그" 불변식과 어긋난다. 지금은 demote가 전부 아카이브해 가려져 있고 백로그가 빠지는 동안은 자가 치유되지만, confirm이 돌아오면 드러난다. 고치려면 캡을 올릴지 아무도 심사하지 않은 아이디어에 스트라이크를 쓸지 골라야 한다 — 버그 수정이 아니라 정책 결정이다.
- **모델·컨텍스트 변경 없음.** 공용 Ollama 호스트는 모델 인스턴스를 하나만 상주시키고 `num_ctx`가 다르면 별개 인스턴스다. 어느 쪽이든 핀하면 그 박스를 쓰는 다른 서비스 전부의 상주 인스턴스를 축출한다.


### 수정 — 위 수정들을 리뷰하다 나온 결함

병합 전 브랜치를 반증 리뷰에 걸어 잡은 이 브랜치 자신의 버그다. 여섯 건 모두 추론이 아니라 직접 재현했다.

- **평가 템플릿이 필수로 요구하는 마감 섹션이 상위 점수를 지웠다.** 템플릿은 `### Final Analysis` 를 요구하고 그 "Top 3 Ideas" 줄은 `**Idea 3** is the strongest...` 로 시작한다. 새 파서가 이걸 블록 헤더로 읽으면 그게 idea 3의 마지막 블록이 되는데 점수 줄이 없으므로 last-one-wins 가 진짜 점수를 지운다. 재현: 5개 ballot 이 마감 섹션 없이는 `{1: 7.4, 2: 5.0, 3: 9.2, 4: 6.0, 5: 4.0}`, 있으면 `{2: 5.0, 4: 6.0, 5: 4.0}` — **9.2가 사라진다.** 점수 없는 아이디어는 `total_score == 0.0` sentinel 로 떨어져 planning 에서 탈락한다. 편향이 특히 나쁘다: "Top 3" 에 이름이 오르는 건 최고점 아이디어이므로, 지워지는 것이 정확히 planning 이 가장 필요로 하는 것들이다. 이제 블록 헤더는 실제 구분자(`### Idea 3: …`, `**Idea 3**: …`)를 요구하고 — 문장에는 없다 — 마감 섹션은 블록 분할 전에 잘라낸다. 덕분에 `**Idea 4** and **Idea 6** overlap; combined Total Score: 35/50` 같은 통합 노트가 idea 4의 점수를 조용히 덮어쓰는 것도 함께 막힌다.
- **흔한 `Total Score` 표기를 파싱하지 못했다.** 놓칠 때마다 아이디어 하나가 미채점으로 토론을 끝낸다. `**Total Score:** 41/50`(콜론이 강조 안쪽), `Total Score = 41/50` 둘 다 `None` 이었다. 별개로 기준값 폴백이 출력 템플릿 명칭(`Innovation`, `Risk`)만 알고 **같은 프롬프트가 두 섹션 앞에서 쓰는** 가중 루브릭 명칭(`Novelty`, `Mossland Relevance`)을 몰라서, 루브릭 이름으로 쓴 블록은 가중치가 가장 큰 기준을 빠뜨린 부분 평균을 냈다.
- **메인테이너의 "Quote reply" 가 봇의 혼잣말로 읽혔다.** GitHub 인용 답글은 원문을 그대로 복사하므로, 오너가 lifecycle 판정에 답하면 그 서명이 본인 본문 안에 들어온다. substring 테스트가 이걸 보고 이슈를 닫았다. DB row 는 안 바뀌므로 재오픈해도 4시간 뒤 다시 닫힌다. 이제 인용 줄을 걷어낸 뒤, **사람이 실제로 쓴 것**에 대해서만 서명을 확인한다.
- **trend 이름 정리기가 평범한 산문을 잘랐다.** 규칙이 "닫는 따옴표 + 쉼표" 였고 그 뒤를 아무것도 검사하지 않았다. 그래서 `"Proof of Play", a Verifiable Session Attestation Layer for Mossland Quests` 가 `"Proof of Play` 로, `The rise of “AI agents”, DePIN, and RWA tokenization` 이 `The rise of “AI agents` 로 잘렸다. 이 값은 분석 주기마다 `trends.name` 에 그대로 쓰이고 원본 사본은 어디에도 없다. 이제 쉼표 뒤에 **또 다른 직렬화 값의 시작**(따옴표나 숫자)이 와야 하고, 프로젝트 자체 하한인 30자보다 짧게 남기는 절단은 거부한다.
- **새 승격 게이트 리포트가 verdict 의 절반을 못 봤다.** 백로그 트리아지는 verdict 를 `triage` 아래 중첩해 쓰고, debate 경로는 최상위에 쓴다. 트리아지 모양만 읽으면 **게이트를 보이게 하려고 만든 유일한 리포트가 debate 시점 리뷰를 전부 놓친다.** 혼재 모집단에서는 눈먼 것보다 나쁘다 — 트리아지 demote 옆에 보이지 않는 debate confirm 이 있으면 "아무것도 승인하지 않는 게이트" 로 읽힌다. 이제 두 모양을 모두 읽는다.
- **revision 이 완성된 계획서를 개요로 바꿔치기할 수 있었다.** 섹션 커버리지가 부분문자열 매칭이라, 여섯 섹션명을 **나열만 한** 한 줄 답변이 6/6 만점을 받았다 — 그리고 revision 프롬프트가 모델에게 그 명단을 그대로 건네준다. 이제 섹션은 줄머리를 열어야 하고, revision 은 대체 대상과 비슷한 분량이어야 한다. 헤딩 6개에 "TBD" 만 붙인 skeleton 은 14,000자 계획서에 맞서 165자다.
- **제목 정리기가 강조 마커를 제목 가운데로 옮겼다.** `_WRAPPED` 가 여는 마커를 **다른 구간의** 닫는 마커와 짝지어서, `**Real-Time** MOC Treasury Dashboard for **DAO Voters**` 가 `Real-Time** MOC Treasury Dashboard for **DAO Voters` 로 나왔다. 정리 안 한 것보다 나쁘고 고정점이라 피해가 영구적이며, 쓰기 경로 4곳 전부에 걸린다. 이제 감싼 본문에 같은 마커가 다시 나오면 매치하지 않는다.
- **백필의 `--limit 0` 이 무제한이었다** — 사람이 칠 수 있는 가장 조심스러운 입력이 테이블 전체를 쓸고, `--issues` 와 함께면 열린 봇 이슈를 전부 rename 했을 것이다. 함께 정정: `clean_issue_title` 이 고정점이 아니었고(`**Idea:** X` 가 두 번 돌아야 했다 — `[Idea] Idea:` 를 고치려고 만든 명령이 한 패스 모자랐고 재실행하면 같은 공개 이슈를 또 rename 한다), `list_comments` 는 docstring 주장과 달리 **오래된 것부터** 반환한다.

### 수정 — 화면이 조용히 틀린 것을 말하던 것들

- **plans 테이블의 79.5%가 아이디어 텍스트였고, 사람이 승인하는 큐는 raw JSON 이었다.** 백로그 트리아지에는 planning 단계가 없어 계획서를 만들 수 없는데 `idea.description` 을 `final_plan` 에 복사했다. 그 필드는 모델의 raw 응답 — fenced JSON — 이라 44개 plan 중 35개가 아이디어와 byte-identical 이고, `GET /plans/pending-approval` 의 20개 행이 전부 `{"idea_title": ...` 로 시작한 채 **사람에게 승인 대상으로 제시됐다.** 행을 그냥 안 만들 수는 없다 — `run_issue_lifecycle` 은 plan 이 존재해야 승격된 아이디어의 이슈를 닫는다. 그래서 지어내는 대신 정직한 자리표시자를 쓴다: 이미 있는 `_format_idea_summary` 로 JSON 을 읽을 수 있는 마크다운으로 바꾸고, 아직 아무것도 작성되지 않았음을 맨 위에 명시하고, `extra_metadata.plan_authored` 로 큐가 어떤 행이 seed 인지 말하게 한다. 플래그 이전 행은 `true` 가 아니라 `null` 이다 — 모름과 작성됨은 다른 답이고, 44개 중 35개가 실제로 seed 다.
- **`/activity` 가 12일 된 행을 방금 일어난 것처럼 보여줬다.** 모든 행을 `%H:%M:%S` 로 렌더했다. 이 피드는 24시간 창이 아니라 각 테이블의 최신 행을 가져오므로, 무엇이 멈췄든 그만큼 과거로 늘어난다. 정지 기간 중 가장 최신 plan 이 12일 전이었고 피드는 "08:45:09" 를 찍었다 — 누가 봐도 오늘 아침이다. **파이프라인이 움직이는지 보라고 만든 대시보드가, 하필 사람이 확인하러 오는 그 자리에서 진실의 반대를 말하고 있었다.** 오늘이면 시각만, 그보다 오래됐으면 날짜를 함께 붙인다.
- **trend 이름에 직렬화된 객체가 샜다.** 라이브의 한 이름은 1,050자였고 `"keywords": [...], "score": 8.7` 을 그대로 담고 있었다. 프로덕션에서만 보이는 두 가지: 누출은 **typographic quote** 를 쓰므로(`Web3”, “keywords”: […]`) 곧은 따옴표 규칙은 하나도 매칭하지 못하고, 키 있는 객체만이 아니라 **리스트 파편**도 샌다. 그래서 규칙은 키 이름이 아니라 **닫는 따옴표 + 쉼표** 경계다 — 산문에서는 드물고 누출에서는 항상 거기서 시작한다. 길이 상한은 단어 경계에서 자른다. 단어 중간에서 잘린 이름은 정리가 아니라 손상으로 읽힌다.
- **지나가던 사람의 스팸 코멘트가 봇 이슈를 영구히 열어뒀다.** 예외 조건이 `issue.comments > 0` 이라 **인터넷의 누구에게나 거부권**을 줬다. #3309·#3311·#3312·#3529 는 DB 에서 archived 인데 GitHub 에서는 영원히 열려 있다 — 영업 스팸과 `/claim` 봇 답글 때문이고, 그중 둘은 같은 계정이 32초 간격으로 남긴 byte-identical 코멘트다. 이제 `author_association` 으로 판단하며 **닫지 않는 쪽으로 실패한다**: 코멘트를 못 읽으면 이슈를 살려둔다. 놓친 닫기는 stale 이슈 하나지만, 잘못된 닫기는 진짜 대화를 봇의 판정 아래 묻는다. lifecycle 자신의 코멘트는 서명으로 제외한다 — 안 그러면 봇이 건드린 모든 이슈가 스스로를 면제한다.
- **divergence 라운드 1에는 차별화 압력이 아예 없었다.** 두 채널 모두 `previous_ideas` 에 의존하는데 첫 라운드에는 그게 비어 있다. 프롬프트의 "이것들과 확실히 다르게" 블록과 similarity feedback 이 **동시에 침묵**하고, 8명 전원이 같은 시드에 앵커링한다. 54개 토론 전수: 라운드 1 제목의 pairwise Jaccard 가 0.300 인 반면 라운드 2·3 은 0.177·0.178 이고(permutation test p < 0.00005), 라운드 1 출력의 65.8% 가 유료 티어로 생성된 뒤 중복으로 폐기된다. 이제 라운드 1 에이전트마다 서로 다른 관점을 배정한다 — 최종 사용자, 프로토콜, 비즈니스 모델, 공격자, 측정, 통합, 운영, 소외된 사용자. 같은 인덱스로 이미 배정되는 SCAMPER 기법과 **직교**한다: 기법은 *어떻게* 생각할지를, 관점은 *무엇을 볼지*를 정한다. 추가 호출도 지연도 없다. 뒤 라운드는 건드리지 않는다 — 이미 더 강한 채널이 있고, 라운드 3 은 토론이 만드는 가장 다양한 산출물이라 고칠 것이 없다.

### 추가
- **`clean-titles` — 이미 저장된 제목을 위한 백필.** 쓰기 쪽 수정은 새 행만 깨끗하게 한다. 아이디어 240개, plan 8개, trend 이름 29개가 이미 더럽고 공개 이슈 431건도 그렇다. 기본이 dry run 이고 멱등하며 **필드를 비우지 않는다** — 마크업만으로 된 제목은 건드리지 않고 센다. 보이는 `## Idea:` 는 깨끗한 제목보다 나쁘지만 제목 없음보다는 낫다. 이슈 제목 변경은 `--issues` 로 따로 옵트인한다. public 저장소를 향한 바깥 방향 동작이기 때문이다.

### 수정 — 토론 콘텐츠 품질 (2026-08-18 감사)

프로덕션 전수 감사 결과, 파이프라인은 흠 없이 돌면서 만들 수 있는 것보다 측정 가능하게 나쁜 산출물을 내고 있었다. 토론 51회 연속 성공, 오류 없음, 알림 없음, 유료 티어 정상 과금 — 그 아래에 여섯 개의 결함이 있었고 전부 같은 성질을 공유한다. **실패했을 때의 출력이 성공했을 때의 출력과 구별되지 않는다.** 그래서 어떤 화면도 이것을 보고할 수 없었다. 산출물에 미치는 영향이 큰 순서다.

- **convergence 평가가 매번 토큰 잘림으로 끝났고, 점수 파서가 그렇게 생긴 빈칸을 남의 점수로 채웠다.** 서로를 가려 준 두 결함이다. 잘림이 미채점 아이디어를 만들면 파서가 어차피 점수를 붙였으므로, DB 에는 늘 24개짜리 완결된 채점표가 있는 것처럼 보였다.

  `max_tokens_per_response` 는 dataclass 에 실재하고 매 LLM 호출에 쓰였지만 설정 로더가 **한 번도 읽지 않았다** — 바꾸려면 기본값을 코드에서 고치는 수밖에 없었다. 아이디어 24개 × 기준 5개 × "근거 50자 이상"은 2000 토큰에 들어가지 않는다. 유료 평가 416건 중 템플릿이 요구한 마감 분석에 도달한 것이 **하나도 없고**, 길이 변동계수가 0.031이었다 — 다 써서 끝난 게 아니라 하드 캡에 부딪힌 서명이다. 라운드별 채점 커버리지는 100% / 57.6% / **1.6%** 였는데, 라운드 3은 그 토론이 만드는 가장 덜 중복적인 산출물이다(제목 Jaccard 0.178 대 라운드 1의 0.300). 즉 **가장 차별화된 아이디어가 체계적으로 배제됐다.** 로컬 모델 대조군 세션은 아이디어 23번까지 도달해, 병목이 작업량이 아니라 캡이었음을 증명한다. 이제 평가 예산이 ballot 크기에 비례하고 두 값 모두 `config.yaml` 에서 조정된다.

  파서는 아이디어마다 **문서 전체**를 세 패턴으로 검색했다. 제목 패턴은 제목 뒤 첫 숫자를 잡는데 템플릿상 그건 총점이 아니라 Feasibility 줄이다 — 저장된 점수의 86.4%가 총점이 아닌 기준값 하나였다(어느 평가자가 쓴 `Total Score: 5.15/10` 에 대해 저장된 값은 그 아이디어의 Feasibility 인 7.0이었다). 나머지 두 패턴은 아무 데도 앵커되지 않아, 평가자가 도달조차 못 한 아이디어가 Idea 1의 숫자를 물려받았다 — 저장된 (아이디어, 평가자) 쌍의 51.5%가 다른 아이디어의 점수다. 두 현상 모두 배포된 정규식을 라이브 메시지에 재실행해 byte 단위로 재현했다. 이제 점수는 그 아이디어에 대해 쓰인 `### Idea N` 블록 안에서만 나오고 `/50`·`/10` 을 정규화한다. 앵커 없는 폴백 2개는 삭제했다 — 미채점으로 남기는 쪽이 남의 점수를 붙이는 것보다 엄격히 낫고, 애초에 그 점수를 지어낸 것이 잘린 평가를 완결된 평가처럼 보이게 만든 원인이다. 채점 수가 ballot 보다 적으면 WARNING 을 남긴다. 응답은 정상 200 이고 provider 가 finish reason 을 노출하지 않으므로 이것이 유일하게 가능한 신호다.

- **프롬프트 세 곳이 `Idea.to_dict()` 가 내보낸 적 없는 키를 읽고 있었다.** `dict.get` 이 매번 조용히 기본값을 돌려주므로 문자열은 늘 멀쩡했고 이상해 보이는 것이 없었다. 모든 evaluation 프롬프트가 `Proposer: Unknown` 이었다. 모든 2라운드 평가자가 `Score: N/A` 를 보며 1라운드가 내린 결론에 눈이 먼 채 재채점했다. 그리고 planning 프롬프트는 아무도 공급하지 않는 `summary` 를 요구하다 `content[:200]` 로 폴백했는데, JSON 아이디어에서 그 200자는 여는 중괄호와 제목 일부다 — **최종 계획서가 그걸 보고 쓰였다.** `Idea` 가 이제 아이디어 JSON 에서 뽑은 실제 `summary` 를 갖는다. 테스트는 문자열이 아니라 구조적 계약을 고정한다. 이번 버그에서 문자열은 한 번도 깨진 적이 없기 때문이다.

- **planning 리뷰 라운드가 계획서를 바꿀 수 없었다.** 리뷰 162건, 그중 141건이 `[Needs Revision]`, 승인 0건 — 그런데 54개 토론 전부에서 `final_plan` 이 가장 긴 draft 와 byte-identical 이었다. `feedback` 을 결과 튜플에서 언패킹만 하고 다시 읽지 않았기 때문이다. 리뷰 품질이 낮아서가 아니었다. 한 리뷰는 대표 지표를 "엔지니어링 목표가 아니라 마케팅 문구"라고 지적하며 빠진 기준선을 요구했다. 이제 리뷰가 draft 를 교체하는 revision 패스로 들어가고, 필수 섹션 수가 draft 보다 적은 revision 은 거부된다 — 리뷰에 changelog 로 답한 모델이 아무것도 안 한 것보다 나쁜 결과를 만들 수 없어야 한다. draft 선정도 `max(drafts, key=len)` 에서 필수 섹션 커버리지로 바꿨다. 기존 규칙에는 "use first comprehensive one" 이라는 인라인 주석이 붙어 있었지만 사실이 아니었고 — 가장 긴 draft 가 첫 draft 가 아닌 경우가 63% 였다 — 장황함이 아니라 구조가 이기게 했다.

- **토론이 배치에서 가장 낮은 점수의 trend 로 열렸다. 59번 중 59번.** 각각은 맞아 보이는 세 조각이 합쳐진 결과다. analyzer 는 trend 를 score 내림차순으로 내보내고, writer 는 저장 루프 **안에서** `analyzed_at = utcnow()` 를 찍었으며(번역 두 번 사이라 행마다 수 초씩 벌어진다), `get_latest` 는 `(analyzed_at DESC, score DESC)` 로 정렬한다. 모든 타임스탬프가 달라지면 score tiebreak 는 도달 불가능해지고 배치가 정확히 뒤집혀 나온다 — 최고점 trend 가 가장 오래된 스탬프를 갖기 때문이다. 152개 배치 전수 확인: 최고점 선택 0회, 최저점 선택 59회. 2026-08-18에는 9.8점을 두고 8.7점을 골랐다. writer 가 배치당 한 번만 찍도록 바꿨고(같은 호출을 재채점 컨텍스트로 읽는 백로그 트리아지도 함께 고쳐진다), 토픽 선정은 위치가 아니라 점수로 고른다. 이미 기록된 583개 행은 어긋난 스탬프를 그대로 갖고 있기 때문이다.

- **아이디어 제목의 19.0%가 마크다운을 달고 있었고, 공개 GitHub 이슈 431건이 `[Idea] Idea: ...` 로 읽힌다.** 제목은 어디서도 마크다운으로 렌더되지 않는다 — `<h3>` 의 텍스트 노드로, 그리고 마크다운을 전혀 렌더하지 않는 GitHub 이슈 제목으로 간다. 주 원인은 제목을 `` `## Idea: [Title]` `` 로 시작하라는 프롬프트 규칙이었다. git 고고학으로 확정: 이 규칙은 프롬프트가 순수 markdown 이던 커밋에서 도입됐고, **2시간 뒤 JSON 출력을 추가한 커밋이 이미 무의미해진 규칙을 그대로 끌고 갔다.** 모델은 규칙을 지키느라 heading 을 JSON 문자열 **값 안에** 넣었다 — 해당 183개 제목 전부가 모델 출력과 byte 단위로 일치하며, DB 가 깨끗한 제목을 더럽힌 사례는 0건이다. 독립적인 두 소스가 뒤따랐다. translator(영어 제목은 깨끗한데 한글만 오염된 경우 57건 — 프롬프트만 고쳤으면 `title_ko` 는 그대로 깨져 있었다)와 `Plan: ## Mossland ...` 를 만드는 백로그 트리아지의 정리 없는 f-string 이다. 소스가 셋이라는 게 정리를 모든 writer 가 호출하는 함수 하나에 둔 이유다. `Plan:` · `계획:` 은 의도적으로 남긴다 — 플랜을 원본 아이디어와 구별하는 표시다.

  프론트엔드에서는 `stripMarkdown` 이 그 `Plan: ` 접두사 뒤의 heading 을 아예 매칭하지 못했다. 더 근본적으로 `getLocalizedText` 가 8개 파일에 복제돼 있어 제목 지점마다 `stripMarkdown` 을 따로 감싸야 했다 — 그래서 `ideas/page.tsx` 는 561줄의 plan 제목은 감싸고 507줄의 idea 제목은 감싸지 않았다. **같은 버그를 54줄 아래에서 고쳐놓고 위에는 적용하지 않은 것이다.** 이제 `localizedTitle` 호출 하나가 19개 제목 지점 전부에서 두 단계를 함께 처리해 잊을 두 번째 단계가 없다. 기존 행은 그대로이며, 이 변경은 새로 쓰이는 값을 깨끗하게 한다.

### 추가
- **`GET /usage` 가 승격 게이트의 verdict 집계(`promotion_review`)를 보고한다.** 승격이 12일간 정확히 0이었다. 2026-08-06 이후 만들어진 아이디어 1,219개 중 승격 0개, archived 614개 중 613개가 승격 임계값을 **넘긴** 점수였다. 어떤 화면도 보고할 수 없는 방식으로 고장나 있었다 — second-pass reviewer 는 아이디어마다 verdict 를 반환했고 `extra_metadata.triage.second_pass` 에 기록했지만, 그것을 읽는 코드가 어디에도 없었다. `/status` 는 내내 `operational` 이었다. **전부 거부하는 게이트와 그냥 엄격한 게이트는, 아무도 세지 않은 집계 말고는 출력이 똑같기 때문이다.** 그 거부들이 옳았는지는 별개 문제이고 여기서 답하지 않는다 — 요점은 답할 수단 자체가 없었다는 것이다. 같은 엔드포인트가 빈 지출 원장에 대해 이미 세워 둔 선례를 같은 이유로 따른다. `unavailable` 은 confirm rate 에서 제외한다 — reviewer 에 닿지 못했다는 뜻이라 포함하면 프로바이더 장애가 "거부하는 게이트"로 보고된다. 표본이 작으면 늑대를 부르는 대신 `insufficient_data` 로 답한다.
- **`GET /plans/pending-approval` 이 페이지 크기가 아니라 대기열 크기를 보고하고 `offset` 을 받는다.** `total` 이 `len(result)` 였다 — 39건이 대기 중인데 `?limit=5` 는 "5건 대기"라고 답했다. **사람에게 얼마나 밀렸는지 알려주는 것이 유일한 존재 이유인 엔드포인트에서**, 대기열이 아무리 길어져도 자라 보이지 않았고 첫 페이지 밖은 닿을 수 없었다.

### 보안
- **모델이 작성한 build/test 코드는 더 이상 오케스트레이터 호스트에서 실행될 수 없다.** 배포 설정과 코드 fallback 모두 `project.build_gate.enabled=false`이며 잘못된 자동 생성 설정도 false로 정규화한다. 다시 켜려면 local Unix socket의 rootless Docker, cgroup v2/systemd, built-in seccomp와 미리 받은 digest 고정 이미지가 필수이며 원격 Docker context는 닫힌 쪽으로 실패한다. 생성 bytes를 복사하기 전에 inspect와 실제 `/proc`/cgroup 값으로 `network=none`, 서로 다른 숫자 비루트 supervisor/실행 사용자, capability 0, no-new-privileges, read-only root/input, 정확한 bounded tmpfs와 memory/swap/CPU/PID/file/전체 시간 제한을 모두 증명한다. 이번 생성에서 실제 쓴 파일만 비밀 제거 snapshot에 넣고, 프로세스 간 직렬화, TTL supervisor와 exact-name cleanup으로 합산 자원을 제한하고 프로세스 강제 종료 뒤에도 컨테이너가 사라지게 했다. host secret은 전달하지 않고 출력도 제한한다. 의존성은 integrity lockfile과 이미지에 미리 넣은 npm/Hardhat cache를 요구한 뒤 `npm ci --offline --ignore-scripts`로만 준비하며 host/online fallback은 없다. 결정적 생성기가 소유한 build/typecheck/test 명령만 허용하며 no-op 교체, lifecycle hook, toolchain root가 없는 source tree, 미검증 artifact 공개는 닫힌 쪽으로 실패한다. 현재 생성기는 아직 lock/cache를 만들지 않으므로 gate는 의도적으로 계속 꺼 두며, 일찍 켜도 닫힌 쪽으로 실패한다. 생성 pytest 호스트 실행은 제거했고 scaffold의 host `solc`/`esbuild`도 끄며 Claude Code CLI는 provider 기본값이 아니라 명시적 opt-in이 됐다.
- **Projects 화면이 앱 서버의 파일시스템 구조를, 실행 계정 이름까지 포함해 공개하고 있었다.** `Project.directory_path`에는 스캐폴드가 실제로 쓴 절대 경로 — `/home/<account>/agentic-orchestrator/projects/<name>` — 가 들어 있고, `to_dict()`가 곧 `GET /projects`·`/projects/{id}`의 응답 본문이라 ao.moss.land이 "프로젝트 경로"에 그대로 찍고 있었다. 저장소는 public이다. 같은 문자열이 `ProjectGenerationResult.to_dict()`를 통해 **인증이 없는** `GET /jobs/{id}`에도 실려 나갔다. 이 저장소가 나머지 전부를 gitignore된 `CLAUDE.local.md`에 넣어 두는 바로 그 종류의 식별자가, 정작 공개 대시보드에는 내내 떠 있었던 것이다. 이제 두 직렬화 지점 모두 공유 헬퍼 하나를 거쳐 저장소 기준 경로(`projects/<name>`)만 내보낸다. 컬럼은 실제 경로를 그대로 유지한다 — 스캐폴드·빌드 게이트·git이 전부 그것을 필요로 한다. 쓰기 시점이 아니라 **직렬화 시점**에 좁혔기 때문에 이전에 기록된 행까지 마이그레이션 없이 함께 덮인다.

  경로 필드만 가렸다면 무의미했을 것이다 — 바로 옆의 실패 메시지가 같은 경로를 그대로 적어 놓기 때문이다. 파일시스템·서브프로세스 오류는 전부 `[Errno 2] No such file or directory: '/home/<account>/…/projects/<name>/src/backend/main.py'` 형태로 문자열화되고, `ProjectGenerationResult.error`는 job에 저장돼 **인증 없는** 같은 `/jobs/{id}`가 돌려준다. 이제 `redact_paths()`가 자유 텍스트 안의 절대 경로를 동일한 규칙으로 줄인다 — 생성 트리 안이면 `projects/<name>/…`, 그 밖이면 생략형 `.../<leaf>`. 실패한 생성이 **어느 파일에서 왜** 실패했는지는 그대로 남고, 체크아웃 위치만 사라진다. job 오류와 `/adapters`의 `str(e)` 두 곳에 적용했다. URL은 건드리지 않으며, 애매하면 더 지우는 쪽으로 실패한다.

  같은 모양의 잠재 사례 두 건도 추적 중에 함께 닫았다. `OllamaProvider.generate()`는 HTTP 실패를 상태 코드로만 줄이도록 **의도적으로** 짜여 있다 — httpx의 `HTTPStatusError` 메시지가 `... for url '<base_url>/api/generate'`로 끝나고 그 `base_url`이 사무실 LAN Ollama 주소이기 때문이다. 그런데 `generate_stream()`과 `chat()`은 예외를 통째로 문자열에 끼워 넣고 있었다. 둘 다 스케줄 경로에는 없어서(파이프라인은 `generate()`로만 Ollama에 닿는다) 실제로 새어 나간 적은 없다. 리팩터링 한 번이면 문제가 되는 상태 대신, `generate()`와 같은 처리로 맞춰 뒀다. 그리고 `docs/reviews/2026-08-05-…md`에는 리뷰어 노트북 기준 절대 경로 링크(`/Users/<name>/…`)가 77개 있었고, 저장소 기준으로 바꿨다 — 덤으로 GitHub에서 링크가 실제로 열린다.

  마지막으로, gitignore된 `CLAUDE.local.md`에 있어야 할 식별자 다섯 종류(앱서버 계정이 들어간 home 경로, 개발자 home 경로, 사무실 LAN 주소, 테일넷 주소, SSH 키 이름)를 CI가 추적 파일 전체에서 grep한다. 2026-08-07의 PR 두 건이 그것들을 손으로 걷어냈는데, 이번 변경은 하마터면 계정명을 **다시 넣을 뻔했다** — 그것을 걷어냈다고 *설명하는* 테스트와 CHANGELOG에서. 픽스처 값은 전부 의도적으로 가짜다 (`appuser`, 주소는 절대 실호스트가 될 수 없는 RFC 5737 TEST-NET-1). 가드는 다섯 종류 전부에 대해 변이 검증했다. 테스트 31개, 그중 하나는 httpx의 메시지 형식 자체를 고정해 이 방어가 조용히 무의미해지지 않도록 한다.

- **공개 대시보드의 plan 프록시가 익명 요청에 운영자 API 키의 권한을 빌려줬다.** v0.6.7은 브라우저가 `MOSS_API_KEY`를 보지 않도록 Next.js 서버 라우트 뒤에 뒀지만, 키를 감추는 것과 키의 *권한*을 감추는 것은 다르다. `/proxy/plans/{id}/approve`와 `/proxy/plans/{id}/generate-project`는 인증 없는 POST를 받아 키를 붙여 백엔드를 호출했고, ao.moss.land에는 사용자 계정 자체가 없다. 즉 누구나 플랜을 승인하고 LLM 프로젝트 생성을 원하는 만큼 돌릴 수 있었다(토론 파이프라인이 써야 할 GPU 시간, DB·디스크 쓰기 포함). approve 프록시는 UI 어디서도 호출하지 않는 순수 공격면이라 삭제했고, generate-project는 `MOSS_ENABLE_BROWSER_PROJECT_GENERATION=1` 없이는 동작하지 않으며, 켜더라도 동일 출처 브라우저 요청만 받고 백엔드가 허용하는 동시 생성 1건에 맞춰 rate limit을 건다. 이 동일 출처 검사가 무엇인지는 정확히 말해 둘 필요가 있다 — 브라우저에 대한 CSRF 방어이지 인증이 아니다. 브라우저가 아닌 클라이언트는 헤더를 마음대로 보낼 수 있으므로, 플래그를 켜면 익명 호출자도 rate limit 한도까지 생성을 돌릴 수 있다. 실제 통제는 기본 차단 플래그다.
- **토론 메시지를 통한 stored XSS.** 아이디어·플랜·토론 내용은 RSS와 GitHub 이슈로 만든 프롬프트의 LLM 출력인데, `marked.parse()` 결과를 그대로 `dangerouslySetInnerHTML`에 넣고 있었다. `marked`는 정화하지 않으며(v5에서 `sanitize` 옵션 제거) sanitizer 의존성도 없어서, 모델 응답에 포함된 raw HTML이 우리 origin에서 실행됐다. 이제 토큰 단계에서 두 가지를 막는다: raw HTML은 보이는 텍스트로 이스케이프하고, 링크·이미지 URL은 안전한 스킴만 허용한다(marked의 `cleanUrl`은 `encodeURI`만 돌려서 `javascript:`가 그대로 통과한다). 회귀 테스트 12건.
- **생성 프로젝트의 docker-compose가 PostgreSQL을 고정 슈퍼유저 자격증명으로 공개했다** (`postgres/postgres`, `5432:5432`). 포트 공개를 제거하고 자격증명은 환경변수에서만 받는다.
- **Next.js 16.2.9 → 16.3.0, sharp 0.34.5 → 0.35.3.** `npm audit --omit=dev`가 둘 다 high로 판정했다(미들웨어/프록시 우회, Server Action DoS·SSRF, 캐시 혼동, sharp의 libvips CVE). lockfile 없이 해석해도 취약 버전으로 돌아가지 않도록 선언된 하한도 올렸다.
- **nanoid 3.3.17 → 3.3.18** (postcss를 통한 전이 의존성). `npm audit --omit=dev`가 high로 판정 (GHSA-2v37-7h3g-55p8: size 0일 때 커스텀 생성기가 무한 루프). 이 권고가 머지 사이에 공개되면서 모든 PR의 audit 게이트가 빨간불이 됐고 — 배포 게이트는 CI 초록을 요구하므로 모든 배포가 막히기 직전이었다. 위와 같은 규칙으로 `overrides`에 하한을 선언했다.

### 수정
- **반복 상태 보고형 시그널이 같은 대상을 하루에 수십 번씩 다시 적재하고 있었다 — 정체성이 제목 속 변동 수치를 따라갔기 때문이다.** 시그널 id는 어댑터가 `external_id`를 주지 않는 한 `source:title:url`의 콘텐츠 해시인데, GitHub 트렌딩·Coingecko 무버·온체인 TVL은 30분 폴링마다 움직이는 값(별 개수, 퍼센트, 가격)을 제목에 끼워 넣는다. 그래서 매 틱이 "새" id를 만들었고 `_save_to_db`의 크로스-런 dedup은 한 번도 매치되지 않았다. 프로덕션 7일치 실측: coingecko 행의 88.2%, onchain 행의 94.8%, github 행의 23.8%가 이미 저장된 대상의 반복이었다 (`deepseek-ai/deepseek-harness` 하나가 하루 36행 — 틱마다 하나, 별 개수만 다름). 주당 약 2,050개의 잉여 행이 48시간 트렌드 분석 윈도우에 같은 저장소·코인을 반복 공급하고 있었던 것이다. 이제 이런 시그널은 합성된 `external_id`를 갖는다 — 대상 (+ 상승/하락이 서로 다른 뉴스인 곳은 방향) + UTC 날짜 버킷, 문서화된 헬퍼 하나(`adapters/base.py`의 `recurring_key`)로 생성 — 즉 정체성은 "대상 X가 오늘 상태 S였다": 대상당 하루 한 행, 날짜를 넘긴 재등장은 여전히 보이고, 변동 수치는 정체성이 아니라 정보로서 제목과 `raw_data`에 남는다. 일회성 이벤트는 날짜 버킷 없이 자연 키를 받았다: GitHub 릴리스는 `release:{repo}:{tag}`, 웨일 트랜잭션은 tx 해시. 제목·점수화·RSS/SignalMap의 정체성 규칙은 건드리지 않았고, 기존 중복 행은 30일 클린업으로 자연 소멸한다. 테스트 16개 — 별 개수만 바뀐 두 틱이 정확히 한 행으로 저장되는지 고정하는 엔드투엔드 테스트 포함.
- **프로젝트 상세 화면이 마크다운을 렌더링하지 않고 그대로 보여줬고, 무조건 404가 되는 버튼을 달고 있었다.** 한 화면에 서로 다른 세 가지. 아이디어 요약은 마크다운 리스트(`- **핵심 분석**: …`)인데 `<p>` 안에 텍스트 노드로 꽂혀 있어서, 별표가 그대로 보이고 항목들이 한 덩어리 산문으로 뭉개졌다 — 토론 화면이 쓰는 sanitize된 `MarkdownContent` 렌더러가 import 한 줄 거리에 있는데도. 제목은 같은 문제가 한 단계 위에서 났다: 번역기가 가끔 헤딩 마커를 그대로 남겨 `plan.title_ko`가 `## 계획: …`으로 들어오고, `<h3>`는 그 `##`까지 같이 그린다. 문자열을 그대로 렌더링하는 자리(제목)를 위해 마크다운을 평평하게 만드는 `stripMarkdown`을 추가했다 — 마크업으로 렌더링하는 자리를 위한 `renderMarkdown`과는 역할이 다르다. 그리고 "코드 보기 (GitHub)"는 `.../tree/main/projects/<name>`을 가리켰는데 이 경로는 존재할 수가 없다: `projects/`는 `.gitignore`에 있고 `git.auto_push`도 꺼져 있어 생성된 스캐폴드는 앱 서버를 떠나지 않는다. 버튼을 없앴고, 프로젝트가 실제로 가진 유일한 GitHub 목적지인 Plan 이슈 링크가 헤더와 하단에 중복돼 있던 것도 하나로 정리했다. `stripMarkdown` 테스트 5개.

- **매번 실패하는 SignalMap 피드가 더는 "아직 안 돈 피드"처럼 보고되지 않는다.** 첫 라이브 배포에서 발견: 상류 manifest가 일시적 `504`를 반환했고 어댑터는 정확히 옳게 행동했지만(커서 전진 없음, 성공 기록 없음, 오류 저장) `GET /status`는 `"unknown" / "never synced"`라고 말했다 — never-synced 분기를 `last_error`보다 먼저 검사했기 때문이다. 이 둘은 양자택일이 아니다: **폴링이 매번 실패하는 피드는 epoch도 없다.** `/adapters`에는 그 504가 내내 찍혀 있었으니 정보는 있었고, 운영자가 보는 요약에만 없었다. 이 어댑터가 없애려던 바로 그 실패 유형이 자기 보고 계층에서 한 겹 위로 재현된 것이다. 이제 `last_error`를 먼저 검사하고 stale watermark보다 우선한다(우리 폴링이 깨진 것이 그쪽 수집기가 조용한 것보다 최신이고 조치 가능한 정보다). `/status`는 공개 엔드포인트이고 한눈에 읽히는 값이어야 하므로 사유는 한 줄로 접어 길이를 제한한다. 테스트 3개.

### 추가
- **앱 서버가 물려 있는 사무실 회선에 대한 가용성 모니터링.** ao.moss.land이 2026-08-04에 약 16분, 08-06에 다시 약 16분 504를 냈다. 둘 다 사후에 nginx error.log를 손으로 뒤져 재구성했고 그 로그는 logrotate가 14일 뒤 지운다 — 그리고 둘 다 실시간으로 잡을 방법이 애초에 없었다. 앱 서버는 테일넷으로만 닿는 사무실 VM이라, 회선이 끊기면 그 사실을 아는 유일한 호스트가 하필 그것을 알릴 능력을 방금 잃은 호스트다. 그동안 PM2도 호스트도 DB도 전부 정상이었다; 사라진 건 경로뿐이었다. 그래서 `scripts/monitor/`는 측정을 **고장 도메인 양쪽에 나눠서** 한다. `probe_uptime.py`는 Lightsail nginx 호스트 — 사무실 네트워크 **밖** — 에서 돌아 다운 중에도 계속 기록하고, 상태가 *바뀔 때만* Discord로 알린다 (조용한 달은 알림이 0건이다). `probe_netpath.py`는 사무실 VM에서 30초마다 경로를 바깥으로 훑는다 (기본 게이트웨이 → 생 IP `1.1.1.1` → systemd-resolved를 통한 DNS → Lightsail로 `tailscale ping`); 자기가 재는 링크의 고장 나는 쪽에 앉아 있으므로 알림은 절대 보내지 않는다. 이 계층화가 "504"를 원인으로 바꾼다: 게이트웨이는 살아 있는데 `1.1.1.1`이 죽었으면 ISP, DNS만 죽었으면 리졸버, 그리고 **다운 구간에 전 계층이 정상이면 네트워크는 무혐의고 버그는 우리 것이다.** `report.py`가 둘을 시간으로 조인해 각 다운을 가장 바깥의 실패 계층에 귀속시키되 구간의 *과반*을 요구한다 — ICMP 한 방 빠졌다고 16분짜리 다운의 원인이 바뀌면 안 되기 때문이다. 다운 확정은 연속 2샘플 실패를 요구하고 1샘플짜리는 따로 센다: nginx 로그를 08-04~06 구간에서 클러스터링하면 에러 뭉치 19개가 나오지만 진짜 다운은 2건뿐이고, 합쳐 세면 "3일에 2번"이 "하루 6번"이 되어 그 뒤로는 아무도 숫자를 믿지 않는다. 알림 임계값도 같은 상수라 리포트와 알림이 서로 다른 말을 할 수 없다. 두 프로버 모두 사용자 crontab에서 돌고(사무실 VM에는 sudo가 없다) `flock`으로 중복을 막으며, nginx 로그 보존도 14 → 90일로 늘려 증거가 사고보다 오래 남게 했다.
- **SignalMap 신호 피드 — 12번째 어댑터이자, 서드파티 API가 아니라 다른 모스랜드 서비스를 읽는 첫 어댑터.** SignalMap이 2026-08-06에 발행 계층을 열었고(`/api/signal/v1/*`, 구 `/api/ao/v1/*`도 같은 바이트를 계속 서빙), 그 서비스가 Media·Alpha·지도가 함께 인덱싱하는 canonical 엔티티·토픽·이벤트 ID를 **소유**한다. AO는 소비만 하고 만들지 않는다. 어댑터 자체는 작고, 코드의 대부분은 **성공과 똑같이 생긴 실패**들 때문에 존재한다:
  - **커서에는 타이브레이크가 필요하다.** 와이어 커서는 `"<updatedAt>|<id>"`이고, 첫 발행에서는 11,859건이 *전부 같은* `updatedAt`(= epoch)을 갖는다. 타임스탬프만으로 페이징하면 1페이지를 영원히 받거나 동률의 나머지를 통째로 건너뛴다. 라이브 피드로 확인: `cursor.next`는 배타적이고 `limit`은 2000에서 조용히 클램프되며, `cursor.next`를 따라가면 코퍼스를 정확히 한 번 걷는다. 어댑터는 서버가 준 불투명 문자열을 그대로 되돌려주고 직접 재구성하지 않는다.
  - **새 `epoch`은 저장된 모든 리비전을 무효화한다.** 리비전 원장은 서버별이라, 발행 측이 원장을 다시 만들면 모든 레코드가 `revision: 1`로 돌아온다. "들어온 revision > 저장된 revision"으로 쓰기를 막는 소비자는 그 뒤로 **모든 업데이트를 영구히 무시**하는데, 폴링은 계속 200에 새 레코드 0건을 반환하고 어디에도 빨간불이 켜지지 않는다. epoch이 바뀌면 커서를 버리고 전체 재동기화하며, 리비전 비교 자체는 엄격한 단조로 남는다 — 두 방어는 서로를 대신하지 않는다.
  - **`sourceWatermark`만이 작동하는 생존 신호다.** `generatedAt`은 상류 수집이 죽어도 재발행마다 움직이고, 레코드 수는 수집기가 죽어도 줄지 않고 **늘기를 멈출 뿐**이라 조용한 날과 구별되지 않는다. watermark는 구별된다. WARNING 로그와 `GET /status`의 `components.signal_feed`로 노출하되 설정·상태 파일 수준으로만 판정한다(네트워크·DB 접근 없음 — 이 엔드포인트는 공개·핫 경로). `llm_router`와 마찬가지로 **최상위 status는 바꾸지 않는다**: 상류가 멈춘 것은 아이디어 품질 문제이지 사이트 장애가 아니다.
  - **발행 중간 읽기는 거부한다.** 데이터 파일이 manifest보다 먼저 쓰이므로 발행 도중 읽으면 두 릴리스가 섞일 수 있고, 피드는 이를 `verified: false`로 알린다(본문과 `x-signalmap-export-verified` 헤더, 둘 중 하나만 false여도 거부). 커서를 전진시키지 않고 중단하며 **성공한 폴링으로도 기록하지 않는다** — 재시도가 4시간 뒤가 아니라 다음 틱이 되도록.
  - **레코드 정체성이 발행자를 따른다.** `SignalData.id`는 `source:title:url` 해시였다. RSS처럼 덧붙이기만 하는 피드에는 맞지만, 레코드를 제자리에서 개정하는 소스에는 틀리다. SignalMap은 canonical 토픽이 나중에 붙으면 같은 `id`에 `revision + 1`로 다시 발행하므로, 상류의 제목 수정 한 번이 관계없어 보이는 두 번째 행이 된다. 선택 필드 `SignalData.external_id`가 있으면 정체성이 그것을 따르고, 중복 제거와 기존 행 확인도 함께 따라간다. `revision`이 오르면 건너뛰는 대신 기존 행을 갱신하며, canonical 링크는 잃지 않는다 — 아직 매칭되지 않은 개정판이 이미 기록한 canonical을 지우지 못한다. 다른 어댑터는 전부 기존 동작(첫 쓰기 우선) 그대로다.
  - **발행자 규칙 셋을 하류에 맡기지 않고 적재 시점에 강제한다.** 외래키는 `canonical.*` ID만(cluster id는 재클러스터링 시 바뀌고, 원본 라벨은 `unstable_labels` 아래 둬서 키 이름 자체가 조인하지 말라고 말하게 했다. `null` 항목은 원본 리스트와 자리를 맞춘 자리표시자이지 ID가 아니다). `policy.politicalSafety` 레코드는 **정제가 아니라 제외** — `evidence.claims`가 설계상 비어 있고 title+summary로 입장을 재도출하는 것이 바로 그 플래그가 금지하는 일인데, AO의 하류 전 단계가 "텍스트를 모델에 주고 뜻을 묻는" 일이다. 적재하지 않는 것만이 나중의 프롬프트 변경으로 깨질 수 없는 형태다. `stance`는 `stance_axis_required` 표시와 함께 불투명 라벨로 저장한다 — 묶음의 갈림 축에 대한 위치라 `axis.statement` 없이는 뜻이 없고, `axis.comparable: false`면 아예 집계 불가다.
  - `collected_at`은 폴링 시각이 아니라 상류 사건 시각이다. 아니면 backfill이 6개월치 영상을 "오늘 수집된 신호"로 만들고 하류의 모든 시간창 쿼리가 그것을 믿는다. `max_age_days`를 넘는 레코드는 저장하지 않되 **커서는 지나간다** — 꼬리에 도달하려면 전부를 통과해야 한다. 커서 상태는 파일(`data/signalmap_state.json`)이며 페이지마다 원자적으로 쓴다. 유실은 "처음부터 재동기화"로 강등되고(발행자의 안정적 id 덕에 멱등) 결코 "조용히 건너뜀"이 되지 않는다.
  - **커서는 aggregator가 실제로 받은 레코드보다 앞에 있어서는 안 된다.** 출시 전 적대적 리뷰가 이 불변식을 깨는 세 곳을 찾아 고쳤다. (1) 걷는 도중 HTTP 실패 시, 이미 전진한 커서 아래에서 그때까지 변환한 페이지를 버리는 대신 **되돌려준다**(RSSAdapter와 같은 형태로 `success` + `error`) — 실제 모듈로 재현했고, `cursor.next`가 배타적이라 레코드 2건이 영구히 사라졌다. (2) `asyncio.wait_for` 만료는 `CancelledError`로 오는데 이는 `BaseException` 파생이라 `except Exception`에 절대 걸리지 않았다 — 페이지별 커서가 살아남으려고 만든 바로 그 실패가 **아무 흔적도 남기지 않는** 유일한 실패였다. 이제 커서를 회차 시작 지점으로 되돌리고 재-raise한다. (3) 걷는 도중 epoch이 바뀌면 더는 성공한 폴링으로 기록하지 않는다 — 정상 상태에서 그 기록이 "다음 회차에 재동기화" 약속을 4시간 동안 무효로 만들었다(그동안 manifest를 다시 읽지 않으므로 epoch 게이트가 발동할 수 없다).
  - **새 epoch은 커서뿐 아니라 리비전 게이트 자체도 풀어줘야 한다.** 원장이 다시 만들어지면 모든 레코드가 `revision: 1`로 오는데 이는 저장된 값보다 *낮으므로*, 엄격한 단조 비교는 그 업데이트와 그 이후 모든 업데이트를 거부한다 — epoch 게이트가 막으려던 바로 그 실패가 한 층 아래에서 재현되는 것이다. 그래서 epoch을 리비전 옆에 함께 실어 보내고, epoch이 달라지면 "비교 불가 — 들어온 레코드가 현재의 진실"로 처리한다. 같은 epoch 안에서는 비교가 그대로 엄격하다. 중복 제거는 한 회차에 같은 레코드의 두 버전이 실려 오면 더 높은 리비전을 남기며, 리비전을 발행하지 않는 소스는 기존의 첫 쓰기 우선 동작 그대로다.
  - `tests/test_signalmap.py` 테스트 77개. 설정은 `config.yaml`의 새 `signalmap:` 섹션, 계약·운영·각 기본값의 근거는 **`docs/signalmap.md`**.

- **`docs/direction.md` — AO의 장기 방향 제안과, 지금 만들지 않을 것들의 목록.** AO의 제품 모델은 여전히 "자율 마이크로서비스 아이디어 공장"이다. 제안은 이를 *의사결정 준비 워크벤치*로 고정하는 것이다: 하나의 Case가 출처가 붙은 근거, 현상 유지안을 포함한 대안, 기록된 반대 의견, 중단·롤백 조건, KPI 책임자를 갖춘 버전 있는 Decision Packet이 되고, AO는 공식 결정 **직전에서 멈춘다** — 결정은 Agora나 명시된 권한자가 한다. 현재 코드에 대한 진단은 `8a677be` 기준으로 주장별로 검증했고, 그 과정에서 초안의 여러 부분을 양방향으로 수정했다: 수동 승인 엔드포인트는 API 키를 기록하지 않는다(단일 공유 비밀을 검증하고 버린다 — 저장할 행위자 정체성 자체가 없으므로 `approved_by` 컬럼을 오늘 추가해도 넣을 값이 없다). `project.auto_generate.enabled: false`는 호출 지점 **한 곳**만 막으므로 생성이 "일시정지"인 지금도 API와 대시보드 버튼은 프로젝트를 만든다(이 글을 쓸 때는 config.yaml을 못 읽으면 **열린 쪽으로 실패**했다 — 지금은 닫힌 쪽으로 실패한다). "이미 있는 합의 판정을 연결만 하면 된다"는 무효다 — `VOTE` 메시지를 세는데 계획 단계는 구조적으로 그것을 발행할 수 없다. 그리고 스키마의 어떤 상태 컬럼도 enum이 아니다. 성공 지표는 생성된 아이디어 수가 아니라 **결과까지 검증된 Case 수**이며, 첫 완성선은 실제 Case 하나가 출처부터 사람의 결정, 결과 측정까지 끊기지 않는 것이다.
- **백로그 트리아지 승격도 이제 토론과 동일하게 서명 두 개를 요구한다.** 2차 심사는 토론 경로에만 적용됐는데, 트리아지가 *더 큰* 승격자다 — 토론 몇 건에 비해 4시간마다 25건이다. 즉 심사가 고치려던 역전(강한 모델의 산출물을 4B 로컬 채점기가 단독 채점)이 하필 가장 많이 일하는 자리에 그대로 남아 있었다. 2026-08-06 라이브 증거: DB에 승격 44건, 트리아지 로그에 `2 promoted` — 전부 16개 아이디어에 *정확히* 8.00점을 준 그 채점기가 결정한 것이다. 이제 트리아지가 승격 후보를 `SecondPassReviewer`에 통과시킨다: CONFIRM은 승격, DEMOTE는 보류 + 스트라이크 1(실제 판정이므로 아이디어는 여전히 종결로 수렴), REJECT는 아카이브, **UNAVAILABLE은 승격도 스트라이크도 아니다** — 장애가 검증 안 된 아이디어를 승격시켜서도, 소모전으로 아카이브해서도 안 된다(채점기 폴백과 동일한 계약). 승격만 게이트한다; 기각에 심사비를 쓰는 건 낭비다. 리뷰어 없이 트리아지를 돌리는 것도 여전히 가능하지만 더는 조용하지 않다 — 그게 무슨 뜻인지 명시하는 WARNING을 남긴다. 새 테스트 6개; 게이트와 UNAVAILABLE 계약 모두 뮤테이션 검증.

- **테마 그룹핑: 한 아이디어의 다섯 가지 표현이 플랜 다섯 개가 되지 않는다.** 다양성 게이트의 첫 실전(2026-08-06)은 토론 아이디어 24개를 대표 16개로 줄였지만, 그 16개 중 4개가 같은 OpenZeppelin/Slither 컨트랙트 스캐너였고 3개가 더 같은 TEE 어테스테이션 서비스였다. 이건 좁은 임계값이 설계대로 동작한 결과다 — 거기서 병합하면 대표만 통과하므로 아이디어가 *삭제*되기에, 정밀도 우선으로 의도적으로 덜 병합한다. 해법은 **복구 가능한** 결정에 쓰는 두 번째 느슨한 그룹핑이다: `theme_threshold`(0.12, 실측 — 그 배치를 9개 테마로 묶고 사람이 고르는 그룹과 정확히 일치한다; 0.08은 7개짜리 덩어리로 과병합)가 **주기당 테마별 승격 1건**으로 제한한다. 잘못 묶인 아이디어도 행·이슈·백로그 자리를 그대로 유지하고 한 주기 기다릴 뿐이다. 심사자도 이제 같은 테마의 형제 아이디어를 함께 보므로, 변주를 하나씩 따로 보며 각각 그럴듯하다고 판단하는 대신 중복을 직접 기각할 수 있다. `theme_threshold: 0`으로 비활성화 가능.
- **`second_pass.max_reviews_per_cycle` 8 → 20.** 같은 실행에서 실측: 대표 16개 전부가 로컬 채점기로부터 *정확히* 8.00점을 받았다 — 인플레이션이 아니라 변별력 0이다. 따라서 16개 전부가 승격 후보였는데 캡이 8이라 절반이 미심사로 보류됐다. 심사 1건 비용은 **$0.00049**($0.4459짜리 토론에 8건이 $0.0039 추가)라 배치 전량 심사가 1센트 미만이다.

- **2차 승격 심사 — 강한 모델의 산출물을 약한 모델이 단독 채점하던 구조를 끝냈다.** 파이프라인에 역전이 있었다: 토론은 gpt-5.4-mini로 돌지만, 그 산출물이 플랜(나아가 스캐폴드된 프로젝트)이 될지 결정하는 게이트는 로컬 gemma3:4b 재채점이었다. 2026-08-05에 그 채점기는 22건 연속 8.0을 부여했고 그중 상당수가 서로 근사 중복이었으며 3건이 각각 프로젝트를 만들었다. 이제 승격에는 서명이 둘 필요하다: 로컬 채점기가 여전히 전부 채점하고(무료이며 명백한 탈락을 거르는 데 충분), 그중 **승격** 판정을 받은 것만 유료 심사자(`scoring/second_pass.py`, 새 `review` 유료 티어)에게 간다. 심사자는 아이디어와 로컬 판정을 함께 보고 CONFIRM / DEMOTE / REJECT를 근거와 함께 반환한다. 프롬프트에 로컬 점수 인플레이션을 명시해 심사자가 거기에 끌려가지 않게 했다.
  - **심사자가 동작할 수 없으면 승격이 아니라 보류다.** 키 없음·예산 소진·프로바이더 장애·응답 파싱 실패·주기 예산 소진 — 전부 `scored`로 남아 트리아지가 나중에 다시 올린다. 자동 승인과 프로젝트 생성은 승격의 하류이므로, 조용한 심사자 장애가 검증 안 된 아이디어를 그 어느 쪽에도 보낼 수 없다. **로컬로 강등된 응답도 거부한다**: 유료 티어는 설계상 로컬로 강등되는데, 여기서의 로컬 응답은 두 번째 의견이 아니라 첫 번째 의견을 두 번 듣는 것이다.
  - 깔때기가 좁아 비용이 작다: 토론당 대표 ~11개 중 승격 후보만 심사(`min_local_score`, `max_reviews_per_cycle`) — 토론당 약 $0.03.
  - 새 테스트 25개(`tests/test_second_pass_review.py` + `tests/test_debate_pipeline_gate.py` 5개). 통합 테스트를 쓰는 도중 실제 구멍을 잡았다: 주기 심사 예산이 소진되면 후보가 **심사 없이 승격**되고 있었다 — 이 게이트가 막으려던 바로 그 실패다. 수정했고, 다른 두 안전 속성(UNAVAILABLE을 승격 가능으로 취급, 로컬 강등 응답 인정)과 함께 뮤테이션 검증했다.

### 테스트
- **다양성 게이트의 알고리즘뿐 아니라 배선도 이제 커버된다.** `tests/test_idea_clustering.py`는 클러스터링 모듈을 단독으로 검증했지만, 이 게이트가 고치려는 버그는 전부 *배선* 버그였다 — `result.all_ideas`가 이미 계산된 `selected_ideas`를 무시한 것, 그리고 `final_plan` 문서 하나가 승격된 플랜마다 바이트 단위로 복사된 것. 새 `tests/test_debate_pipeline_gate.py`(테스트 9개)가 실제 `_auto_score_and_save_ideas`를 실제 골든 24개로, 인메모리 DB + 스크립트된 채점기 + GitHub 클라이언트 없이 구동한다 — 그래서 공유 GPU를 못 쓰는 동안에도 돌아간다. 고정하는 것: 대표만 채점됨, 탈락분은 살아있는 대표를 가리키는 `duplicate` 행으로 보존되고 GitHub에 미러되지 않음, 배치 전체가 누락 없이 계상됨, 토론 문서를 지닌 플랜은 최대 1개, 문서 없는 플랜은 자동 승인되지 않음, 게이트 비활성화는 진짜 no-op, 클러스터링 실패는 토론을 죽이지 않고 게이트 이전 동작으로 열림. 뮤테이션 검증: 게이트를 `all_ideas`로 되돌리기·`final_plan` 복사 복원·중복 저장 생략 각각이 대응 테스트를 실패시킨다.

### 수정
- **유료 토론 티어가 하루 동안 조용히 죽어 있었고, 그것을 알려줄 수단이 아무것도 없었다.** v0.6.19가 `llm.paid_tiers.debate`(gpt-5.4-mini)를 넣었고 서버 `.env`도 `MOSS_LOCAL_LLM_ONLY=false`였지만, 실행 중이던 PM2 프로세스들은 여전히 `true`를 들고 있었다. `/usage`에는 2026-08-05에 $0.4459(티어가 돈 유일한 1회), 그 뒤로는 $0.00이 찍혔고 모든 토론이 로컬 gemma3:4b로 돌아갔다 — 이 티어가 없애려고 만들어진 바로 그 품질 상한이다. 원인은 서로 독립된 두 가지.
  - **PM2 환경을 갱신하라고 문서가 안내해 온 명령이 갱신을 못 한다.** CLAUDE.md와 docs/deployment.md의 운영 명령은 `pm2 restart ecosystem.config.js --update-env`였다. PM2 7.0.3에서 프로브 변수로 실측: **설정 파일**을 주면 PM2는 파일의 `env:` 블록만 적용하고 호출한 셸의 환경은 병합하지 **않으며**, **앱 이름**을 주면(`pm2 restart moss-ao-api --update-env`) 병합한다. `MOSS_LOCAL_LLM_ONLY`·`GITHUB_TOKEN`처럼 `.env`에만 있는 키는 인라인 로더가 `pm2` CLI의 `process.env`에 실어 주는 경로, 즉 `pm2 start` 시점 스냅샷으로만 앱에 들어간다. 그래서 문서가 안내한 그 형태가 하필 이 키들을 절대 갱신할 수 없는 유일한 형태였다. 게다가 `scripts/deploy.sh`는 2026-08-05 cron_restart 오염 때문에 의도적으로 `--update-env` 없이 재시작하므로 배포도 갱신하지 않는다. 두 문서 모두 이 저장소가 cron 오염 제거에 이미 쓰던 방법 — 삭제 후 재등록 — 으로 고쳤고, `scripts/deploy.sh`가 5분마다 찍던 `REMINDER ecosystem.config.js changed` 안내도 함께 고쳤다. 운영자에게 무엇을 실행하라고 알려주는 **유일한 채널**이 계속 깨진 명령을 안내하고 있었다. `tests/test_deploy.py`가 이제 그 안내에서 `--update-env` 언급은 경고여야 하며 처방이어서는 안 된다는 것을 고정한다. 삭제도 루프로 바꿨다: `pm2 delete a b c`는 없는 이름에서 중단하고 `moss-ao-deploy`는 `MOSS_AO_AUTO_DEPLOY=1` 없이는 존재하지 않으므로, 한 줄 형태는 `moss-ao-debate`·`web`·`api` — 유료 티어 소비자와 그것을 보고하는 프로세스 — 를 낡은 env인 채로 남겼다.
  - **전제조건이 하나라도 빠지면 아무 말 없이 로컬로 강등됐다.** 이 폴백 자체는 옳다 (API 장애가 토론을 죽여선 안 된다). 다만 그 탓에 "한 번도 켜진 적 없음"과 "완벽히 동작 중"이 구별되지 않았다 — 에러도 알림도 없고 `/status`는 정상이며 유일한 증거는 텅 빈 원장뿐. 강등은 남기고 침묵만 없앴다 (추가 참조).

### 추가
- **no-op이 된 유료 티어가 이제 로그를 뒤지지 않아도 보인다.** 관측 지점 셋이 하나의 판정 소스(`llm/router.py`의 `describe_paid_tier()`)를 공유하므로 런타임과 관측이 어긋날 수 없다. 라우터는 `Paid tier 'debate' requested but NOT active — ... Reason: <원인>`을 **WARNING**으로 남기고(프로세스당 1회 — 토론 1회가 ~38콜이므로 — 호출자가 `model`/`force_local`로 직접 옵트아웃한 경우는 DEBUG라서 정상 동작이 WARNING 채널을 갉아먹지 않는다), `GET /status`는 `components.llm_router`를 `{status, local_only, degraded_tiers, paid_tiers{...}}`로 보고한다(공개·핫 경로라 네트워크·DB를 건드리지 않고 설정과 환경만으로 판정). `GET /usage`에는 예산까지 확인하는 `llm_routing` 블록이 추가돼, `$0.00`이 "쓸 일이 없었다"인지 "티어가 죽었다"인지 드디어 구별된다. 최상위 `/status`는 여전히 DB만 반영한다 — 티어가 죽은 것은 장애가 아니라 품질 문제이므로 페이징 대상이 아니다. 원인 우선순위는 운영자가 **먼저** 만져야 할 스위치 순: 킬 스위치 → `enabled` → 모델/프로바이더 → API 키 → 예산. 보고는 `llm.paid_tiers`에 있는 티어를 그대로 순회하므로 v0.6.22의 `review` 티어도 코드 변경 없이 함께 잡힌다. config.yaml은 요청마다가 아니라 **프로세스당 한 번** 파싱한다: `/status`는 공개·캐시 없음·단일 인스턴스의 `async def`라 22 KB YAML 재파싱이 이벤트 루프를 ~8 ms 막았고, 이는 핸들러의 나머지 비용을 몇 배 넘는 값이었다. 캐시하는 것은 파일 파싱뿐이며 `local_only`·API 키·예산은 매번 다시 읽으므로 킬 스위치를 내리면 다음 요청에 바로 반영된다. `tests/test_paid_tier_routing.py`·`tests/test_api.py`에 22개 테스트 추가 (존재 여부만 쓰는 API 키 값이 응답에 새지 않는지, 10회 요청에 파싱이 1회인지, 캐시가 판정을 얼어붙게 하지 않는지 포함). 원인 우선순위는 뮤테이션 검증됨 (두 분기를 바꾸면 테스트가 깨진다).
- **일 예산 $2.00 → $3.00.** 예약된 토론 4회가 ~$1.78이라 기존 한도는 여유가 ~$0.21뿐 — 레거시 `ao` 완성 2건(`gpt-5.2-chat-latest`, 토큰당 토론 모델의 3.3배)이면 그날 남은 토론이 로컬 gemma로 돌아갔다. $3.00은 토론 + 재시도 + 수동 세션을 감당하면서 그대로 둔 월 한도 $100을 넘지 않는다 (31 × $3 = $93).

### 수정
- **`ready`가 이제 실제로 빌드된다는 뜻이다.** 생성된 프로젝트의 상태는 `unresolved = [검증에 FAILED한 파일]`로 결정됐는데, `CodeVerifier`는 해당 언어의 툴체인이 없으면 FAILED가 아니라 SKIPPED를 반환한다. 운영 호스트에는 node만 있고 `tsc`·`esbuild`·`solc`가 없어서 모든 프로젝트의 TypeScript·Solidity 파일이 전부 SKIPPED로 돌아왔고, `unresolved`는 비었고, 프로젝트는 **아무것도 검사되지 않은 채 `ready`**로 표시됐다. 새 `project/build_gate.py`가 실제 툴체인을 돌린다(`npm install` → `build` → `typecheck` → `test`, `package.json`이 있는 모든 워크스페이스에 대해). 깨끗이 통과해야만 `ready`이고, 실패·툴체인 부재·게이트 비활성화는 전부 `ready_with_warnings`다. 어느 쪽이든 파일은 그대로 전달되고 [Plan] 이슈도 닫힌다 — 차이는 "컴파일된다"고 주장하느냐뿐이다. `install`은 의도적으로 **검증으로 계상하지 않는다**: 빌드 스크립트가 아예 없는 프로젝트에서도 성공하므로, 한 단계 위에서 같은 혼동이 반복된다(테스트를 쓰다가 잡았다). `npm`은 `--ignore-scripts`로 실행한다 — 생성된 `package.json`은 어떤 의존성이든 지명할 수 있고, install 훅은 37개 프로젝트가 도는 박스에서 임의의 레지스트리 코드를 실행하기 때문이다. 모든 단계에 하드 타임아웃과 출력 절단이 있다. 새 테스트 17개(대부분 목이 아니라 실제 `npm` 바이너리 대상), SKIPPED≠PASSED 규칙·install≠검증 규칙·`--ignore-scripts` 가드를 각각 뮤테이션 검증했다.

- **`SCORING_NUM_CTX = 4096` 제거 — 해결하려던 문제를 스스로 만들고 있었다.** v0.6.18은 공유 Ollama에서 16k 로드가 무한정 멈추고 상주 4k만 즉답한다고 믿고 채점을 4k에 고정했다. 2026-08-06에 그 호스트를 함께 쓰는 팀과 재측정한 결과: **비상주 컨텍스트는 4.46초에 로드되고 정상 완료**되며 hang은 재현되지 않았고, 16384가 8192보다 VRAM을 오히려 덜 쓴다(2.89GB vs 3.03GB). 호스트는 **한 번에 모델 인스턴스 하나**만 서비스하므로 서로 다른 `num_ctx`는 각각 다른 인스턴스이고, 작업별 고정은 상주 인스턴스를 축출한다: 두 서비스가 16384로 합의한 뒤에는 우리 채점 호출만이 유일하게 인스턴스를 4k로 되돌리며 양방향 재로드를 유발하고 있었다. 이제 파이프라인 전체가 한 가지 컨텍스트 크기를 쓰는 것이 규칙이고, 옛 상수 대신 그 불변식을 테스트로 고정했다(`test_no_task_pins_its_own_num_ctx`). 검증 중 함께 측정한 사실: 호스트는 **실제로 직렬화한다**(2000토큰 생성 3초 뒤에 쏜 5토큰 요청이 기준 0.50초 대비 8.09초 소요). 다만 198 tok/s와 우리 주기 기준 합산 듀티 사이클이 ~2~3%라 직렬화 비용은 가끔 몇 초이지 1800초 정체가 아니다 — 완전히 없애려면 두 팀 모두 접근할 수 없는 호스트의 `OLLAMA_NUM_PARALLEL`이 필요하다.
- **프론트엔드 빌드가 한 번 실패하면 배포기가 영구히 멈췄다.** 빌드는 `website/.next.new`에 스테이징해서 실패가 라이브 `.next`를 반쯤 쓴 채로 남기지 못하게 한다 — 그런데 정작 그 스테이징 디렉터리는 **없을 때만** 만들었다. 그래서 실패한 빌드가 남긴 잔여물(빌드 캐시 포함)을 이후 모든 빌드가 그대로 물려받았다. 서버에서 확인했다: 완전히 동일한 379개 설치가 잔여물이 있을 때는 실패하고, 그 디렉터리를 지우자마자 성공했다. 이제 매 빌드 전에 스테이징 디렉터리를 지우고, 잔여물이 있으면 건너뛰던 웜 캐시 시드도 항상 수행한다.
- **배포가 매번 실패하고 롤백까지 실패했다 — `npm ci`가 `next build`에 필요한 devDependencies를 빼먹었기 때문이다.** 폴러는 PM2에서 `NODE_ENV=production`을 물려받고 npm은 이를 `--omit=dev`로 읽는다. 382개 중 45개만 설치돼 빌드가 `Can't resolve '@vercel/turbopack/postcss'`로 죽었고, 롤백도 직전 커밋을 똑같은 방식으로 다시 빌드했으니 같이 실패해 매 틱마다 `CRITICAL rollback did not come back healthy`가 찍혔다. 사용자에게 닿은 영향은 없다 — 빌드는 스테이징 디렉터리에 만들어 통째로 교체하므로 실패한 빌드가 라이브 `.next`를 건드리지 않고, 떠 있던 프로세스가 마지막 정상 번들을 계속 서빙했다 — 그러나 자동 배포는 멈춰 있었다. 일부러 두 곳을 고쳤다: `scripts/deploy.sh`는 `--include=dev`를 넘기고, `website/.npmrc`는 `include=dev`를 고정한다. 이미 루프에 빠진 서버를 풀어 주는 쪽은 후자다 — bash는 시작 시점에 스크립트를 통째로 파싱하므로 수정을 실어 나르는 배포조차 *옛* deploy.sh로 돌지만, `npm ci`가 실행될 때 체크아웃은 `.npmrc`까지 포함해 이미 새 커밋이다.
- **GPU 하나가 멈추면 백로그 트리아지와 모든 백엔드 배포가 몇 시간씩 멈췄다.** 2026-08-06 공유 Ollama 박스의 모델 러너가 걸렸다: `/api/version`·`/api/tags`·`/api/ps`는 0.1초에 응답하며 `gemma3:4b`가 상주 중이라고 보고하는데, *모든* generate가 아무것도 돌려주지 않았다 — 어떤 모델이든, 어떤 컨텍스트 크기든, 스트리밍 요청조차 45초 동안 0바이트였으니 "느린" 것이 아니었다. 이 장애 하나가 몇 시간짜리 복합 장애가 된 것은 서로 독립된 결함 셋 때문이고, 각각을 따로 고쳤다:
  - **채점이 토론용 1800초 타임아웃을 물려받았다.** `throttling.ollama.request_timeout`은 가장 긴 작업에 맞춘 전역값 하나다. 그래서 채점 호출 — 프롬프트 ~2.5k 토큰, 출력 상한 1,024 토큰, 정상이면 수 초 — 이 백엔드가 죽었다는 사실을 알기까지 30분을 기다렸다. `max_concurrent_requests: 1`과 겹쳐 아이디어당 30분으로 직렬화됐고, 00:45 실행은 14개 기준 ~7시간이 필요해 다음 4시간 틱과 겹치면서 소비량은 **0**이었다. 이제 `generate()`가 호출별 `timeout`을 받고 `router.route()`가 Ollama 경로 4곳(폴백 2곳 포함 — 한 곳만 빠뜨려도 행이 조용히 되살아난다) 전부로 전달하며, `IdeaScorer.SCORING_TIMEOUT = 120`이 채점에 자기 예산을 고정한다. 이 시계는 HTTP 요청만 덮는다 — 스로틀 대기와 동시성 슬롯은 그 전에 획득하므로, 토론 뒤에 단순히 줄 서 있는 호출은 불이익을 받지 않는다.
  - **트리아지에 서킷 브레이커가 없었다.** 모든 아이디어가 똑같이 실패하는데도 실행을 계속해 죽은 백엔드 하나를 `per_run`배로 곱했다. 이제 `max_consecutive_scorer_failures`(기본 3) 연속 scorer-unavailable이면 **백엔드를 직접 프로브**하고, 그 프로브까지 실패할 때만 중단한다. 이 프로브가 브레이커를 안전하게 만드는 핵심이다: `score_idea`는 개별 아이디어의 파싱 실패도 같은 `except`로 잡아 전송 장애와 **동일한** flat 5.0(빈 reasoning)을 반환하고, 건너뛰는 경로는 행에 아무것도 쓰지 않는다 — 그래서 단순 연속 카운트만으로는 큐 앞머리의 채점 불가 아이디어 3개에서 이후 모든 실행이 같은 자리에 멈춰 백로그가 영원히 비지 않게 된다. 바로 2,866개 이슈 폭주를 낳은 그 실패 양식이다. 백엔드가 응답하면 문제는 GPU가 아니라 그 아이디어들이므로 실행을 계속해 남은 쿼터를 소비한다. 누적이 아니라 **연속**이며, 일시적 딸꾹질은 카운터를 초기화한다.
  - **deploy.sh가 "실행 중"을 "동작 중"으로 취급했다.** 이 작업들은 백엔드가 멈춰도 죽지 않는다 — HTTP 대기에 앉아 내내 `online`으로 남고, busy-scheduler 가드는 무조건 연기했다. 그 결과 머지된 커밋들이, 자기 cron 주기조차 끝낼 수 없는 프로세스 뒤에서 배포되지 못한 채 쌓였다(5분마다 `scheduler busy (moss-ao-backlog) -- deferring`). 이제 가드가 작업별 한도(signals/trends/backlog/debate = 20/45/90/120분, 실제 실행시간보다 넉넉하게 — 가장 긴 debate의 ~30분에 대해 120분)로 경과 시간을 재고, 넘으면 busy가 아니라 **wedged**로 판정해 배포를 진행하고 알림을 발사한다. 판정은 작업별이라 멈춘 backlog가 정상 실행 중인 debate까지 무시하게 만들지 않는다. 시작 시각을 알 수 없거나 pm2 출력을 파싱할 수 없으면 busy로 센다 — 가드는 항상 연기하는 쪽으로 실패하지, 살아있는 작업 위로 배포하는 쪽으로 실패하지 않는다. `DEPLOY_SCHEDULER_STALE_MIN`으로 네 한도를 일괄 덮어쓸 수 있다.

  이 변경 자체를 머지 전에 적대적으로 리뷰해 결함 3건을 더 찾아 고쳤고 전부 테스트로 고정했다: `moss-ao-signals`의 stale 한도가 30분인데 cron 주기도 30분이라 `cron_restart`가 `pm_uptime`을 리셋하는 이상 **영원히 도달 불가**였다(= 고치려던 바로 그 버그. 이제 소스 불변식이 *활성* 스케줄 기준으로 네 한도를 모두 검사한다); "wedged, 진행" 로그와 웹훅이 busy 검사·레디니스 가드·`--check`보다 **먼저** 발사돼 실제로는 연기하는 경로에서 배포했다고 알리고 5분마다 재발사했다(이제 실제로 배포가 확정된 지점에서만 출력); `scheduler_state`가 `json.load`만 감싸고 있어 파싱은 되지만 형태가 다른 pm2 출력이 fail-**open** `|| echo`로 떨어져 살아있는 토론 위로 배포할 수 있었다(본문 전체를 감싸고, 폴백이 줄을 덧붙이지 않고 대체하도록 수정).

  당장의 장애는 `keep_alive: 0`으로 원격에서 해소했다 — 컨트롤 플레인은 내내 정상이었고 러너만 걸려 있었다. **`num_ctx`는 어느 쪽으로도 이번 원인이 아니었다**: v0.6.18의 핀은 종단 간으로 올바르게 동작함을 확인했고, 제거되는 이유는 이와 무관한 더 나은 근거다(위 `SCORING_NUM_CTX` 항목 참조). 이 항목의 초안은 복구 직후 측정치(4096에서 411ms, 16384에서 8.5초)를 근거로 핀을 유지할 값어치가 있다고 주장했는데, 그건 **이미 상주 중인 인스턴스와 콜드 로드를 맞붙인 것**이라 비교 자체가 성립하지 않았다. 호스트를 함께 쓰는 팀과의 공동 재측정이 이를 대체하며, 채점은 더 이상 컨텍스트 크기를 고정하지 않는다. 브레이커의 백엔드 프로브도 같은 이유로 `num_ctx`를 보내지 않는다. `tests/test_deploy.py`·`tests/test_backlog_triage.py`·`tests/test_trend_json_parsing.py`에 새 테스트 19개.
- **CI를 확인할 수 없는 배포가 더 이상 영원히 조용히 실패하지 않는다.** `ci_conclusion`이 모든 비정상 응답을 `unknown` 하나로 뭉갰고, 게이트는 "CI: status unavailable (network/API)" 한 줄만 남기고 연기했다. 일시적 네트워크 장애에는 맞는 처리지만 다른 원인에는 치명적이다: 토큰이 없으면 요청이 익명으로 나가고 GitHub가 서버의 공유 IP를 403으로 레이트리밋하며, 그러면 *이후 모든* 틱도 똑같이 연기된다. 배포가 영구히 멈추는데 증상은 일시적 잡음처럼 읽히는 로그 한 줄뿐이다. 세 가지 수정: `ci_conclusion`이 HTTP 상태를 읽어 **401/403(`unauthorized`)** 을 일시적 실패와 구분하고, `unauthorized`면 원인과 해결법을 담아 "DEPLOYS ARE BLOCKED"를 명시적으로 로그하고 알림 웹훅을 발사한다; 진짜로 판정 불가인 경우는 대상 SHA별로 연속 횟수를 세어 `DEPLOY_CI_UNKNOWN_ALERT`틱(기본 3회 ≈ 15분) 연속 실패하면 조용히 있지 않고 `ERROR`+알림으로 승격한다; 그리고 환경에 없으면 `.env`에서 `GITHUB_TOKEN`을 읽어, SSH 수동 실행도 PM2 폴러와 동일하게 인증한다(폴러는 `ecosystem.config.js`를 통해 상속받지만 SSH 세션은 아니며, 이 문제가 그렇게 발견됐다). dotenv 읽기는 `source`가 아니라 해당 키만 찾는 방식이다 — deploy.sh가 그 파일의 나머지를 상속하면 안 되기 때문. 새 테스트 5개; 세 가드 모두 각각 되돌려 대응 테스트가 실패하는 것을 뮤테이션 검증했다.

- **실패한 토론 턴이 조용히 gemma 턴으로 바뀌지 않는다.** 유료 티어 호출이 실패하면 라우터가 일반 처리로 흘러가 같은 요청을 로컬 Ollama로 다시 실행했다 — 한 토론 라운드에 gpt-5.4-mini와 gemma3:4b 출력이 섞이는데 로그에는 아무 표시가 없었고, 재시도가 하필 티어가 피하려던 그 혼잡한 GPU 경로로 떨어졌다(2026-08-05 토론 3건이 거기서 죽었다). 이제 고정된 티어는 **자기 자신을** 재시도하고(`MOSS_PAID_TIER_RETRIES`, 기본 2회, 짧은 백오프) 그래도 실패하면 예외를 던진다 — 진짜 재시도는 스케줄러의 다음 cron 틱이다. 태그 없는 호출의 로컬 폴백은 그대로 유지.
- **`throttling.ollama.max_concurrent_requests`는 죽은 설정이었다.** 세마포어가 코드 어디에도 없었다: 스로틀은 상태 갱신 동안만 락을 잡고 HTTP 호출 전에 놓았으므로 요청 *시작*만 `min_request_interval`로 벌렸고 그 뒤엔 모두가 동시에 GPU에 앉았다. 발산 라운드는 `asyncio.gather`로 8명을 펼치므로 8개가 단일 공유 GPU에 함께 도달했고, 이것이 KV-캐시 정체의 부하 패턴이다. 이제 요청이 HTTP 호출 시간 동안 in-flight 슬롯을 점유한다(generate·chat 양쪽). 명시적 `0`은 데드락이 아니라 여전히 "제한 없음"을 뜻한다. 가짜 트랜스포트로 실측: 한도 1에서 동시 8개 요청의 최대 in-flight가 1(이전 8).

### 추가
- **토론 다양성 게이트 — 한 토론이 같은 아이디어를 24번 내보내지 않는다.** 2026-08-05 토론 1회가 아이디어 24개를 냈는데 그중 8개가 같은 결제 게이트웨이의 다른 표현이었다. 24개 제목이 전부 다른 문자열이라 6단어 접두 지문은 하나도 못 걸렀고, 같은 테마 3개가 각각 승격돼 각각 프로젝트를 만들었으며 그 플랜 문서는 **바이트 단위로 동일**했다(정확히 16,453자짜리 3개). 근본 원인 네 가지를 모두 수정:
  - **창의성 기법이 에이전트가 아니라 라운드 단위로 배정됐다**(`protocol.py`): 키가 `round_num` 하나뿐이라 한 라운드 8명이 같은 SCAMPER/측면사고 프롬프트를 받았고, 라운드 전체가 하나의 `self.ideas` 스냅샷으로 동시에 돌기 때문에 그 외에 에이전트를 구분하는 것도 없었다. 지시를 잘 따르는 모델에 동일 지시를 주면 동일한 사고가 돌아온다 — gemma3:4b의 산만함이 우연히 다양성을 공급하고 있었을 뿐이다. 이제 에이전트마다 자기 기법을 뽑고 라운드마다 회전해, 8명이 1종이 아니라 6종 전부를 커버한다.
  - **채점·DB·GitHub 이전의 클러스터링 게이트**(신규 `scheduler/idea_clustering.py`): 손으로 짠 TF-IDF 코사인 + 그리디 최대차수 스타 클러스터링 — stdlib만, 결정적, O(n²). 사고를 낸 그 24개를 상대로 네 가지 방식을 **실측 비교**해 선정했다. `threshold: 0.18`에서 쌍별 정밀도 **1.00**(11개 클러스터, 교차 테마 병합 0건)이고 8개짜리 게이트웨이 테마를 정확히 대표 1개로 수렴시킨다. **클러스터 개수가 아니라 정밀도로 튜닝할 것** — 눈으로 세면 나오는 6~7개 테마는 0.11~0.14에서 실제로 나오지만, 서로 다른 아이디어를 병합해서 도달하는 것이고(정밀도 0.60~0.79), 대표만 통과하므로 병합된 아이디어는 영구 삭제다. `min_shared_terms: 2` 안전장치가 임계값 오설정을 견디게 한다: 무관한 24개가 threshold 0.04에서도 24개로 유지되는데, 가드 없는 버전은 같은 조건에서 15개로 뭉갠다.
  - **대표가 아닌 것도 버리지 않는다**: `duplicate_of`를 단 `duplicate` 상태 행으로 보존하며, 백로그 트리아지 큐 밖이고 GitHub 이슈도 LLM 채점도 없다. 잘못된 병합이 조용한 삭제가 아니라 감사·복구 가능한 상태로 남는다.
  - **토론당 플랜(및 프로젝트) 1개**: 기획 단계는 `final_plan` 문서를 정확히 하나 만드는데 그것이 승격된 플랜마다 복사되고 있었다. 이제 첫 승격만 받고, 자동 승인은 플랜 문서 존재까지 요구하므로 이후 승격이 빈 플랜으로 프로젝트를 만들 수 없다.
- `tests/test_idea_clustering.py`에 테스트 14개 — 실제 24개(`tests/data/golden_debate_x402.json`)로 사고를 외부 영향 없이 재생하고, 정밀도 가드·저임계값 안전장치·퇴화 배치(n=0,1,2)·결정성을 고정.
- **토론이 유료 허용 목록(paid-tier)을 통해 gpt-5.4-mini로 돌아간다 — 나머지 파이프라인은 전부 로컬·무료 유지.** 토론은 로컬 gemma3:4b가 품질 상한이던 유일한 작업이었고 (점수 인플레이션 — 트리아지 승격률 88%; "Mossland X + Y Implementation"류 밋밋한 제목), 공유 GPU 혼잡에 가장 노출된 작업이기도 했다 (로컬에선 16k 컨텍스트 필요 — 2026-08-05 토론 2건이 정확히 그 이유로 실패). 새 설정 `llm.paid_tiers`: 호출부가 티어를 지명하면 (`route(..., paid_tier="debate")`, 토론의 4개 호출부 전부에 태깅 — 발산·수렴·기획·품질게이트) 라우터는 티어가 config에서 enabled이고, 프로바이더가 초기화됐고, 예산에 여유가 있을 때만 존중한다. **한 푼이라도 나가려면 독립된 스위치 둘이 모두 켜져야 한다**: 서버 `.env`의 `MOSS_LOCAL_LLM_ONLY=false` (유료 프로바이더 활성화)와 config의 `enabled: true` (누가 쓸지 지명) — 환경 플래그만 풀어서는 아무 돈도 안 나간다는 걸 테스트로 고정 (`force_api` 호출자 0곳, `_select_model`은 어디서나 로컬 선호). 전제조건이 하나라도 빠지면 — 티어 비활성, 키/프로바이더 없음, 예산 소진, `force_local`, 명시적 `model` — 토론은 죽지 않고 조용히 로컬 gemma로 강등된다. 예산 상향 $1→$2/일, $30→$45/월 — 그리고 그 숫자를 실제로 작동하게 만들었다: config.yaml의 `budget:` 블록은 지금까지 한 번도 읽힌 적이 없었고(한도는 `DAILY_BUDGET_USD`/`MONTHLY_BUDGET_USD`에서만 왔는데 그 기본값이 우연히 파일과 일치했다), 그래서 파일만 올렸다면 아무것도 안 바뀌고 티어가 매일 중반부터 조용히 로컬로 강등됐을 것이다. 이제 config.yaml이 진실의 원천이고 환경변수가 여전히 우선한다. 토론당 상한은 38회 유료 호출(발산 8×3, 수렴 4×2, 기획 3+3, 종합·품질 포함) ≈ $0.30-0.50이며 기존 `api_usage` 테이블·`/usage` 엔드포인트로 추적; `gpt-5.4-mini`를 하이어라키·가격표에 $0.75/$4.50 per M으로 등록.
- **OpenAI 프로바이더: `max_tokens` → `max_completion_tokens`.** GPT-5 계열은 구형 파라미터를 400으로 거부한다 — 배포 전 gpt-5.4-mini에 실제 프로브($0.0001)로 검증 (temperature는 허용됨). 이 수정이 없으면 유료 티어는 조용한 무동작이 될 뻔했다: 라우터가 400을 잡아 매 호출 로컬 gemma로 폴백하니까. 머지 전 적대적 리뷰(14 에이전트)가 네 건을 더 잡아 전부 여기서 수정: 동기 OpenAI SDK 클라이언트를 코루틴에서 그대로 호출해 이벤트 루프를 막고 있었고(토론 라운드의 동시 에이전트가 직렬화됨 — `asyncio.to_thread`로 오프로드); SDK 기본 `max_retries=2`가 타임아웃·429/5xx에 조용히 재전송하는데 OpenAI는 모든 시도를 과금하고 `record_usage`에는 반환된 것만 도달했으며(이제 `max_retries=0` — 라우터가 이미 한 번 재시도 후 로컬 폴백); 과금되지만 빈 응답(GPT-5는 추론 토큰이 `max_completion_tokens`를 소진해 `finish_reason="length"` + 본문 없음이 가능)이 빈 토론 발언으로 그대로 흘러갔고(이제 예외를 던져 라우터가 폴백); YAML 티어 값 오타(`debate: true`)가 try 블록 바깥에서 `AttributeError`를 내 토론을 강등이 아니라 죽였다(이제 로드 시점에 제거). `tests/test_paid_tier_routing.py`의 테스트 21개 — 플래그만으로는 무과금, 모든 강등 경로, 레지스트리/가격표 엔트리, 프로바이더 파라미터, 4개 토론 호출부 태깅 소스 불변식.

### 제거
- **1월에 `src/projects/`로 커밋된 생성 프로젝트를 제거했다.** v0.6.15가 끄기 전까지 매 생성 후 무조건 실행되던 scaffold의 `_git_commit_and_push`로 들어온 것으로, 서버가 main에 남기던 로컬 커밋과 같은 경로다. 저장소 어디서도 참조하지 않고, 생성기가 실제로 쓰는 `output_dir` 밖에 있으며, 생성 프로젝트는 설계상 gitignore 대상이다("플랜에서 필요할 때 재생성하며, git에 두지 않아 저장소 비대화를 막는다"). 빌드도 불가능했다 — lockfile이 없어 `npm ci`부터 실패하고, 백엔드·프론트엔드 합쳐 TypeScript 오류 211건. 생성기 출력 샘플이 필요해지면 히스토리의 `958f8ea`에서 복구할 수 있다.

### 수정
- **자동 배포가 대시보드를 빌드하지 못했고, 원인은 폴러 자신의 환경이었다.** `moss-ao-deploy`가 `NODE_ENV=production`으로 돌고 npm은 이를 `--omit=dev`로 읽는다. 그래서 `npm ci`가 postcss·@tailwindcss/postcss·typescript를 건너뛴 채 — 382개가 아니라 45개 패키지로 — exit 0으로 끝났고, `next build`는 "Can't resolve '@vercel/turbopack/postcss'"로 죽었다. `npm ci`는 `website/package*.json`이 바뀔 때만 돌고 서버의 node_modules는 오래전에 손으로 설치된 것이라 그동안 드러나지 않았다 — 몇 달 만의 의존성 변경이 방아쇠였다. 이제 설치에 `--include=dev`를 명시한다. 스테이징 빌드와 롤백 가드는 내내 제대로 동작했다 — 실패한 빌드는 라이브 `.next`에 닿지 않았고 ao.moss.land는 계속 서비스됐다.
- **CI를 확인할 수 없는 배포가 더 이상 영원히 조용히 실패하지 않는다.** `ci_conclusion`이 모든 비정상 응답을 `unknown` 하나로 뭉갰고, 게이트는 "CI: status unavailable (network/API)" 한 줄만 남기고 연기했다. 일시적 네트워크 장애에는 맞는 처리지만 다른 원인에는 치명적이다: 토큰이 없으면 요청이 익명으로 나가고 GitHub가 서버의 공유 IP를 403으로 레이트리밋하며, 그러면 *이후 모든* 틱도 똑같이 연기된다. 배포가 영구히 멈추는데 증상은 일시적 잡음처럼 읽히는 로그 한 줄뿐이다. 세 가지 수정: `ci_conclusion`이 HTTP 상태를 읽어 **401/403(`unauthorized`)** 을 일시적 실패와 구분하고, `unauthorized`면 원인과 해결법을 담아 "DEPLOYS ARE BLOCKED"를 명시적으로 로그하고 알림 웹훅을 발사한다; 진짜로 판정 불가인 경우는 대상 SHA별로 연속 횟수를 세어 `DEPLOY_CI_UNKNOWN_ALERT`틱(기본 3회 ≈ 15분) 연속 실패하면 조용히 있지 않고 `ERROR`+알림으로 승격한다; 그리고 환경에 없으면 `.env`에서 `GITHUB_TOKEN`을 읽어, SSH 수동 실행도 PM2 폴러와 동일하게 인증한다(폴러는 `ecosystem.config.js`를 통해 상속받지만 SSH 세션은 아니며, 이 문제가 그렇게 발견됐다). dotenv 읽기는 `source`가 아니라 해당 키만 찾는 방식이다 — deploy.sh가 그 파일의 나머지를 상속하면 안 되기 때문. 새 테스트 5개; 세 가드 모두 각각 되돌려 대응 테스트가 실패하는 것을 뮤테이션 검증했다.
- **실패한 토론 턴이 조용히 gemma 턴으로 바뀌지 않는다.** 유료 티어 호출이 실패하면 라우터가 일반 처리로 흘러가 같은 요청을 로컬 Ollama로 다시 실행했다 — 한 토론 라운드에 gpt-5.4-mini와 gemma3:4b 출력이 섞이는데 로그에는 아무 표시가 없었고, 재시도가 하필 티어가 피하려던 그 혼잡한 GPU 경로로 떨어졌다(2026-08-05 토론 3건이 거기서 죽었다). 이제 고정된 티어는 **자기 자신을** 재시도하고(`MOSS_PAID_TIER_RETRIES`, 기본 2회, 짧은 백오프) 그래도 실패하면 예외를 던진다 — 진짜 재시도는 스케줄러의 다음 cron 틱이다. 태그 없는 호출의 로컬 폴백은 그대로 유지.
- **`throttling.ollama.max_concurrent_requests`는 죽은 설정이었다.** 세마포어가 코드 어디에도 없었다: 스로틀은 상태 갱신 동안만 락을 잡고 HTTP 호출 전에 놓았으므로 요청 *시작*만 `min_request_interval`로 벌렸고 그 뒤엔 모두가 동시에 GPU에 앉았다. 발산 라운드는 `asyncio.gather`로 8명을 펼치므로 8개가 단일 공유 GPU에 함께 도달했고, 이것이 KV-캐시 정체의 부하 패턴이다. 이제 요청이 HTTP 호출 시간 동안 in-flight 슬롯을 점유한다(generate·chat 양쪽). 명시적 `0`은 데드락이 아니라 여전히 "제한 없음"을 뜻한다. 가짜 트랜스포트로 실측: 한도 1에서 동시 8개 요청의 최대 in-flight가 1(이전 8).

### 테스트
- **다양성 게이트의 알고리즘뿐 아니라 배선도 이제 커버된다.** `tests/test_idea_clustering.py`는 클러스터링 모듈을 단독으로 검증했지만, 이 게이트가 고치려는 버그는 전부 *배선* 버그였다 — `result.all_ideas`가 이미 계산된 `selected_ideas`를 무시한 것, 그리고 `final_plan` 문서 하나가 승격된 플랜마다 바이트 단위로 복사된 것. 새 `tests/test_debate_pipeline_gate.py`(테스트 9개)가 실제 `_auto_score_and_save_ideas`를 실제 골든 24개로, 인메모리 DB + 스크립트된 채점기 + GitHub 클라이언트 없이 구동한다 — 그래서 공유 GPU를 못 쓰는 동안에도 돌아간다. 고정하는 것: 대표만 채점됨, 탈락분은 살아있는 대표를 가리키는 `duplicate` 행으로 보존되고 GitHub에 미러되지 않음, 배치 전체가 누락 없이 계상됨, 토론 문서를 지닌 플랜은 최대 1개, 문서 없는 플랜은 자동 승인되지 않음, 게이트 비활성화는 진짜 no-op, 클러스터링 실패는 토론을 죽이지 않고 게이트 이전 동작으로 열림. 뮤테이션 검증: 게이트를 `all_ideas`로 되돌리기·`final_plan` 복사 복원·중복 저장 생략 각각이 대응 테스트를 실패시킨다.

## [0.6.18] - 2026-08-05
- **DB 복원이 절차가 아니라 명령이 되었다.** `restore-db`가 스냅샷을 검증하고, 다른 프로세스가 쓰는 중이면 거부하고, 현재 DB를 따로 보관해 복원 자체를 되돌릴 수 있게 하고, WAL sidecar를 제거하고, 파일을 원자적으로 교체한 뒤 결과를 검증한다: `python -m agentic_orchestrator.scheduler restore-db [--list] [--from SNAPSHOT]`. 이 명령이 강제하려는 단계가 바로 `orchestrator.db-wal` 선삭제다. 쓰기 프로세스가 정상 종료가 아니라 크래시나 OOM kill로 죽은 상태 — 즉 백업을 꺼내야 하는 바로 그 상황 — 에서 스냅샷을 DB 파일 위에 복사하면 SQLite가 옛 WAL을 그 위에 재생한다. 복원은 조용히 무효가 되고 `PRAGMA integrity_check`는 여전히 "ok"를 반환한다. `tests/test_restore.py::TestTheHazard`가 이 현상(1행 스냅샷이 401행으로 복원, 무결성 ok)을 그대로 재현해 각 가드의 존재 이유를 남겨 둔다.

### 변경
- `project.auto_generate.enabled: false` — 다양성 게이트가 실제 토론으로 검증될 때까지 일시 정지. 검증 후 재활성화.
- **월 API 예산 $45 → $100.** v0.6.19의 조합이 앞뒤가 안 맞았다: 일 $2면 월 한도는 최소 $62(일×31)를 넘어야 월이 일보다 먼저 죽지 않는다. gpt-5.4-mini 토론 1회 실측 비용은 **$0.446**(38회 호출, 입력 273k / 출력 54k — 토론 컨텍스트가 라운드마다 누적돼 입력이 지배적)이라 하루 4회면 ~$1.78/일, ~$54/월이고, 기존 $45 한도는 25일차쯤 걸려 그 뒤 모든 토론을 조용히 로컬 gemma로 강등시켰을 것이다. $100이면 실측 사용량에 수동 실행 여유까지 덮는다.
- **대시보드가 더 이상 데이터를 지어내지 않는다.** `ScoreBreakdown`은 아이디어별 항목 점수를 `종합 + Math.random() * 1.5`로 그렸고 렌더마다 다시 뽑으면서 실제 가중치 옆에 소수 첫째 자리까지 찍었다. `TrendSparkline`은 같은 방식으로 7일 시그널 이력을 만들어 "모멘텀"과 "속도"를 유도했고, `IdeaDetail`은 `70 + 토론당 5, 최대 95`인 합의 퍼센트를 넘겼다. 어느 것도 DB에 없으며, 그것도 "transparency" 페이지에서 렌더됐다. 생성기를 제거하고 컴포넌트는 받은 것만 렌더하며, 없으면 "기록되지 않음"을 명시한다. 페처들도 API 실패뿐 아니라 정상적인 빈 목록에까지 데모 픽스처를 대입하면서 합성 데이터라는 표시가 없었다 — 이제 빈 것은 빈 것이다. 푸터의 "System Online" 배지와 대시보드의 "SYSTEM ONLINE" 배너는 상태와 무관한 리터럴 텍스트였고, 이제 `/status`가 실제로 말한 것(도달 불가 시 "unknown" 포함)을 반영한다.
- **프론트엔드/백엔드 계약 불일치.** `fetchIdeas`/`fetchPlans`가 백엔드 UUID를 `index + 1`로 바꿔서 백로그 페이지의 상세 버튼이 항상 404였다. `IdeaCard`의 상태 맵이 데모 어휘를 써서 실제 `IdeaStatus` 8개 중 7개(`rejected`·`archived` 포함)가 회색 "Backlog" 칩으로 표시됐다. 토론 화면들은 백엔드가 낸 적 없는 `in-progress`(실제는 `active`)를 검사해 라이브 모드가 영구히 꺼져 있었고 transparency 페이지의 "진행 중" 필터는 항상 0건을 반환했다. `PlanDetail`의 `regenerate --force` 버튼은 `force_regenerate: false`를 보냈고, 폴링 실패는 스피너를 영원히 돌렸으며, `ready_with_warnings` 프로젝트는 빈 패널을 렌더했다.
- **CI가 대시보드까지 검사하고 lockfile로 설치한다.** `uv.lock`을 커밋하고 CI는 운영과 같은 lock으로 `uv sync --frozen` 한다 — 예전에는 각자 하한 위주 핀에서 그래프를 따로 해석해, 같은 커밋의 CI·신규 배포·롤백이 서로 다른 패키지로 돌 수 있었다. 새 `website` job이 lint·typecheck·test·build와 운영 의존성 audit을 돌린다(현재 트리의 생성 패키지 3개는 `npm ci`부터 실패하는데도 CI는 초록이었다). 액션은 커밋 SHA로 고정하고 워크플로에 `contents: read`를 선언했다. 제거된 의존성을 참조해 문서의 `pnpm install`이 즉시 실패하던 `pnpm-lock.yaml`은 삭제하고 README는 배포 경로의 `npm ci`를 따른다.
- **`ecosystem.config.js` 변경이 무기한 미적용으로 남을 수 있었다.** PM2 프로세스 정의를 배포기가 재등록하지 않는 것은 의도적이지만(PM2 관리 프로세스 안에서 하는 것이 2026-08-05 cron 오염 사고다), 안내가 해당 변경을 실은 배포의 로그 한 줄뿐이었다 — 그 뒤 HEAD가 지나가면 이후 모든 틱은 조용한 no-op였다. 이제 미적용 변경을 `logs/.ecosystem-pending`에 기록하고, 운영자가 적용 후 파일을 지울 때까지 매 실행마다 다시 로그에 남긴다.
- OpenGraph 메타데이터가 `public/`에도 라우트에도 없는 `/og-image.png`를 가리켜 모든 소셜 공유가 404를 받았다. 이제 `app/opengraph-image.tsx`가 생성한다.

### 수정


- **도중에 죽은 배포가 더 이상 성공으로 위장할 수 없다.** `git reset --hard`는 빌드·헬스체크가 돌기 **전에** HEAD를 전진시키므로, 그 사이에 폴러가 죽으면(PM2 `max_memory_restart`는 SIGKILL로 죽인다, OOM, 재부팅) HEAD만 새 커밋에 가 있고 실제로는 옛 빌드가 돌아가는 상태가 됐다 — 이후 모든 틱이 HEAD와 `origin/main`을 비교해 "up to date"로 읽고 실패를 영구히 은폐했다. 이제 `scripts/deploy.sh`는 자체 상태를 유지한다: 마지막으로 **성공한** 배포의 SHA를 `.git/moss-ao-deployed-sha`(`reset --hard`가 닿지 못하는 git 디렉터리 안)에 헬스체크 통과 후에만 기록하고, HEAD가 아니라 이 값을 틱의 비교 기준으로 쓴다. 상태와 HEAD가 어긋나면 미완 배포로 간주해 재시도하며, 변경 범위 diff는 `상태..대상`과 `HEAD..대상`의 합집합이라 반쯤 끝난 배포가 빚진 빌드를 전부 다시 수행한다. 롤백도 "직전 HEAD"가 아니라 마지막 **정상 확인** SHA로 돌아간다 — 크래시 후에는 HEAD 자체가 깨진 커밋일 수 있기 때문.
- **서버 로컬 커밋이 더 이상 조용히 파괴되지 않는다.** dirty-tree 가드는 커밋 안 된 수정만 잡았고, 서버에서 손으로 만든 커밋은 `reset --hard`가 말없이 날렸다. 이제 `git merge-base --is-ancestor HEAD origin/main` 검사가 HEAD가 원격보다 앞서 있거나 분기했을 때 배포를 중단하고(해당 커밋 목록 로그 + 웹훅 알림), `--force`만이 의도적 덮어쓰기 경로다.
- **실패한 배포는 5분마다 풀 사이클을 반복하는 대신 백오프한다.** 대상 SHA별 시도 횟수를 작업 시작 **전에** `.git/moss-ao-deploy-attempt`에 기록해(SIGKILL로 죽은 시도도 세도록) 같은 SHA의 재시도는 `DEPLOY_RETRY_BASE_MIN × 2^(n-1)`분(기본 5, 상한 `DEPLOY_RETRY_MAX_MIN` 기본 60)을 기다린다 — 강제 DB 스냅샷·빌드·이중 재시작·롤백·웹훅 알림을 틱마다 반복하지 않는다. 원격에 새 커밋이 오면 즉시 리셋, `--force`는 대기를 무시, 성공하면 저널이 지워진다.
- **프론트엔드 빌드가 원자적이다.** `npm run build`가 moss-ao-web이 서빙 중인 `website/.next`에 직접 써서, 실패하거나 도중에 죽은 빌드가 라이브 디렉터리를 반쯤 덮어쓴 채 남겼다. 이제 스테이징 디렉터리(`website/.next.new` — `next.config.ts`가 `NEXT_DIST_DIR`를 읽고, 그 외 환경에서는 미설정)에 빌드하고, 빌드 전체가 성공했을 때만 web 재시작 직전에 rename 두 번으로 교체한다. 옛 커밋의 `.next/types`는 빌드 전에 제거하고(타입체크 전용인데 페이지 삭제 시 스테이징 빌드의 타입체크를 깨뜨린다), 이전 빌드 캐시는 스테이징 디렉터리로 시딩해 증분 빌드를 유지한다. 실제 Next 16 빌드로 검증: rename 후에도 정상 서빙되고, 빌드가 추적 파일을 더럽히지 않는다.
- **SIGKILL로 죽은 폴러가 배포 락을 90분 고착시키지 않는다.** SIGKILL은 bash의 EXIT trap을 건너뛰어 락 디렉터리가 남았고, `DEPLOY_LOCK_STALE_MIN` 에이징까지 모든 틱이 스킵됐다. 이제 락에 소유 프로세스의 PID를 기록해, 소유자가 죽어 있으면 바로 다음 틱이 즉시 회수한다(PID를 읽을 수 없는 락만 에이징 백스톱). 예방 쪽으로는 `ecosystem.config.js`의 폴러 `max_memory_restart`를 1G→3G로 상향 — Next.js 빌드가 폴러의 메모리 예산 안에서 돌아 1G는 바로 그 SIGKILL을 부르는 수준이었다.
- **deploy.sh가 자기 자신을 안전하게 배포한다.** 스크립트 본문 전체를 `main()`으로 감싸 마지막 줄에서 호출한다. bash는 스크립트를 실행하면서 읽으므로, 이 장치가 없으면 실행 중인 파일이 제자리 갱신될 때 새 내용을 엉뚱한 바이트 오프셋부터 읽을 수 있다. (mossland-website-2026의 autodeploy.sh와 같은 이유, 같은 구조.)
- **상세 라우트 공유 메타데이터를 통합 패밀리 규칙으로 통일** (PR #2922 리뷰 P2-1). 4개 `/{ideas,plans,projects,signals}/[id]` 라우트가 여전히 #2922 이전 메타데이터(`Plan - MOSS.AO`, `siteName: 'MOSS.AO'`, `twitter:card summary`)를 반환했고, Next.js가 메타데이터를 얕게 병합(자식 `openGraph`가 루트 객체를 통째로 교체)하는 탓에 모든 딥 링크에서 공유 og:image도 사라졌다. 규칙은 이제 한 곳(`website/src/lib/metadata.ts`)에만 있고, 루트 title은 `default`/`template` 쌍이라 자식 라우트는 브랜드 없는 제목만 반환한다(`Plan` → `Plan — MOSS.AO · Mossland`). 4개 라우트 모두 `detailMetadata()`로 메타데이터를 만든다. 빌드된 앱에서 검증: 상세 페이지가 템플릿 제목, `og:site_name Mossland`, `summary_large_image`, 절대경로 og:image URL을 서빙한다. `/og-image.png` 자산 자체는 0.6.17(PR #2953)에서 별도로 추가됐으므로, 이제 모든 상세 라우트가 같은 실존 이미지를 서빙한다.
- **에코시스템 바 접근성** (PR #2922 리뷰 P3-1/P3-2). 사이트 이름과 역할 설명이 접근성 이름에서 붙어 읽혔다 — 시각적 간격이 CSS 마진뿐이라 스크린리더·음성 명령·텍스트 검색에는 "BRIDGEGovernance OS"로 보였고, 명시적 공백 텍스트 노드로 "BRIDGE Governance OS"가 된다. 외부 링크 2개(BRIDGE, Algora)는 이제 새 탭 동작을 눈에 보이는 `↗` 마커와 로컬라이즈된 스크린리더 텍스트(`ecosystem.newTab`: EN "opens in new tab" / KO "새 탭에서 열림", W3C H83 기법)로 고지한다.
- **아이디어 점수화를 4k Ollama 컨텍스트에 고정 — 공유 GPU가 16k를 못 올릴 때도 백로그 트리아지가 굶지 않는다.** v0.6.15는 트렌드 프롬프트가 4k를 넘쳐서 모든 요청에 `num_ctx`(기본 16384)를 보내게 했다. 그런데 서버 쪽에서는 `num_ctx` 값마다 별도 모델 인스턴스이고, 2026-08-05 오후 혼잡해진 공유 GPU는 16k/8k KV-캐시 로드를 **전부** ~30분씩 멈춰 세웠다 (호출당 1800초 타임아웃) — 이미 상주한 4k 인스턴스는 1초 미만으로 계속 응답하는데도. 그 결과 12:25 토론은 90분 만에 실패, 16:15 트렌드는 0건 저장, 첫 공격적 소비 틱(16:45, 25건 선택)은 30분에 1건씩 스킵됐다. 트리아지 폴백 감지기는 제 역할을 정확히 했지만 (타임아웃 → `scorer_unavailable`, 스트라이크 0건 — 17:15/17:45 라이브 검증) 소비는 사실상 0이었다. 점수화 프롬프트(~2.5k 토큰) + 출력 1,024토큰은 4,096에 여유 있게 들어가므로 `IdeaScorer`가 이제 `SCORING_NUM_CTX = 4096`을 전달한다: 큰 컨텍스트 로드가 멈춰도 트리아지는 계속 소비한다. 플러밍은 v0.6.15 스키마 교훈 그대로 — `num_ctx`가 `route()` → 세 `_call_ollama` 지점 전부(폴백 둘 포함) → 프로바이더 페이로드로 호출 단위 전달되고, 호출 값이 스로틀 기본값을 이긴다; 새 테스트 4개가 페이로드 오버라이드, None-기본값 유지, 라우터 플럼, 스코어러 상수를 고정. 큰 컨텍스트 작업(트렌드/토론)은 여전히 16k 인스턴스가 필요하고 GPU 박스 자체의 회복을 기다려야 한다 — 그건 코드가 아니라 인프라 문제다.
- **위 수정들에 대한 적대적 재검토 후속.** 1차 수정이 만들었거나 닫지 못한 결함 16건. 각 건은 독립적인 반박 시도를 거쳐 확정했다. 무거운 것들: 마크다운 sanitizer가 이미지 `alt`를 이스케이프하지 않았고(marked는 `title`은 이스케이프하지만 `alt`는 하지 않는다), 공격자가 `src`도 제어하므로 클릭 없이 실행되는 XSS였다. URL 스킴 검사도 원본 문자열만 봐서 `javascript&#58;alert(1)`처럼 리터럴 콜론이 없는 형태는 "스킴 없음"으로 통과했고 HTML 파서가 속성을 디코드하면서 되살아났다. `PRAGMA journal_mode=WAL`이 `busy_timeout`보다 먼저 실행됐는데 SQLite는 저널 모드 변경에 busy 핸들러를 돌리지 않는다 — 아직 `delete` 모드인 운영 DB의 1회성 마이그레이션이 첫 경합 연결에서 커넥션 훅 밖으로 예외를 던져 `ensure_schema()`와 모든 요청을 함께 죽였을 것이다. `uv.lock`을 커밋하면서 배포 스크립트는 여전히 non-frozen `uv sync`를 돌려, 한 번의 재해석이 추적 파일을 더럽히면 dirty-tree 가드가 사람이 개입할 때까지 5분마다 모든 틱을 중단시킨다. 같은 커밋이 `uv.lock`을 변경 분류기에서 빠뜨려, lock만 바뀐 의존성 갱신은 "문서 전용"으로 분류돼 아예 설치되지 않았다. 미적용 `ecosystem.config.js` 기록이 가드 없는 append여서 체크아웃이 옮겨진 뒤 빌드 전에 배포를 중단시킬 수 있었다. QA 게이트는 기본 설정에서 통과 불가가 된 반면 max-revisions 분기는 여전히 실패를 DONE으로 보내, 결과적으로 같은 잘못된 결론 앞에 재생성 5회를 낭비했다. `backup-db`는 손상된 DB를 "찍을 것 없음"으로 보고해, 복원 지점이 가장 필요한 상태에서 배포를 통과시켰다. 대시보드는 여전히 지어낸 `Confidence: MED (±0.8)`, 하드코딩된 `uptime: 99.9%`, 전면 장애에도 초록인 `RUNNING` 배지, 그리고 보는 사람의 시계를 읽은 `last_run`을 표시했다. 테스트 3건은 무의미했고(수정 전 코드에도 통과) 수정을 되돌리면 실패하도록 다시 썼다.
- **같은 검토에서 나왔지만 예산 상한에 걸려 검증되지 않았던 것 중 3건을 직접 확인해 수정.** DB 장애가 나면 배포기가 루프에 빠졌을 것이다 — `/ready` 실패 → 롤백 → 5분 뒤 같은 커밋 재시도로, 무관한 장애가 지속되는 내내 API를 매 틱 재시작한다. 이제 세 가지 상태(정상 / 떠 있지만 not ready / 완전 다운)를 구분해, 배포로 검증할 수도 고칠 수도 없는 가운데 상태에서는 연기한다. `_get_existing_project`가 정렬 없이 조회하는데 실패한 생성을 재시도하면 한 플랜에 행이 둘 생기므로, 오래된 `error` 행이 성공한 행을 가리고 생성을 무한 재실행시킬 수 있었다. 그리고 Ollama 동시성 상한을 실제로 적용한 것은 동작 변경이다 — 토론 라운드는 `asyncio.gather`로 에이전트를 동시에 띄우고 `max_concurrent_requests: 1`은 여태 읽히지 않았으므로, 이제야 실제로 직렬화된다. 출력은 그대로지만 소요 시간은 달라진다. config.yaml에 그 사실과, 토론이 90분 주기 예산에 근접하면 조정할 노브를 적어 두었다.
- **검토가 남긴 나머지도 손으로 확인해 처리.** `/status`가 `cache`와 `llm_router`를 아무것도 검사하지 않은 채 healthy로 보고했다 — 이제 실제로 아는 값인 `unknown`을 반환한다(라우터를 측정하는 것은 5분 주기 스케줄러 헬스체크다). 대시보드는 백엔드가 11개를 등록하는데 `total_adapters: 9`를 찍었고, 설정된 모든 LLM에 깜빡이는 초록 "online" 점을 달았다 — 운영 호스트에 설치돼 있지도 않고 호출하는 코드도 없는 `qwen3-embedding:0.6b`까지 포함해서. 백로그의 "In Development" 탭은 카운트만 있고 렌더 분기가 없어 눌러도 빈 화면이었다 — 탭을 제거하고, "In Development" 통계 타일은 늘 0이던 하드코딩 대신 생성된 프로젝트 수를 센다. `PlanDetail`의 플랜 배지는 백엔드가 낸 적 없는 `in-review`를 키로 썼다. `generating`에 멈춘 프로젝트 행은(실행 프로세스가 죽어도 아무도 이 상태를 치우지 않는다) 해당 플랜의 재생성을 영구히 막았다 — 2시간 뒤 만료되며, 패널도 무한 스피너 대신 유한 폴링으로 지켜본다. 마이그레이션 스크립트가 만드는 데모 시그널은 `source="rss"`를 달아 정작 자기 docstring이 걱정하던 소스 구성 통계에 숨어 있었고, id는 선언된 컬럼 폭을 넘겼다.
- **프로세스 안의 모든 DB Session이 커넥션 하나, 곧 트랜잭션 하나를 공유했다.** 파일 SQLite에도 `StaticPool`을 써서, 한 요청의 rollback이 다른 요청의 미커밋 쓰기를 지우고 긴 프로젝트 생성이 API 전체를 자기 트랜잭션에 묶어 둘 수 있었다. `StaticPool`은 `:memory:`(커넥션이 곧 데이터베이스)에만 남기고, 파일 DB는 일반 풀 + `journal_mode=WAL` + `busy_timeout=30s`를 쓴다. **복원 절차 변경**: 스냅샷을 덮어쓰기 전에 `data/orchestrator.db-wal`·`-shm`를 반드시 삭제할 것. 남아 있으면 SQLite가 옛 WAL을 새 파일 위에 재생한다.
- **시간 감쇠가 아무것도 가중하지 않으면서 저장된 신호 점수만 훼손했다.** `_apply_time_decay_to_signals`가 `Signal.score`를 제자리에서 곱하고 트렌드 작업이 그대로 commit해, 48시간이 지난 신호는 2시간마다 다시 깎였다(1.0 → 0.2 → 0.04 → …). API가 정렬·필터에 쓰는 값이 비가역적으로 망가진 것인데, 정작 감쇠된 값은 `FeedItem`에 score 필드가 없어 분석기에 전달되지도 않았다. 이제 가중치는 transient이며 **배치 선택 이전**에 적용돼 LLM이 볼 신호를 실제로 결정한다. freshness 히스토그램은 `s.metadata`(선언형 모델에서는 SQLAlchemy의 `MetaData`)를 읽어 항상 100% fresh로 찍혔다. 이미 깎인 운영 DB의 점수는 코드 수정으로 되돌릴 수 없고, 신호가 교체되면서 대체된다.
- **자동 배포에 fail-open 경로가 세 개 있었다.** 체크가 0건인 커밋은 "no checks reported -- proceeding"으로 검증 없이 배포됐는데, 이 상태는 대개 CI가 아직 등록되지 않은 것뿐이다. `skipped`/`stale` 결론은 실패 목록에 없다는 이유로 초록불 취급됐다. 배포 전 DB 스냅샷이 실패해도 경고만 남기고 진행해, 복원 지점 없이 변경이 적용될 수 있었다. 셋 다 이제 연기하거나 거부한다. `backup-db`는 "찍을 것 없음"에 종료 코드 2를 반환해 빈 DB는 정상으로 남고, `DEPLOY_REQUIRE_CI_JOBS`로 반드시 통과해야 할 job을 못박을 수 있다.
- **배포 후 헬스체크가 readiness가 아니라 liveness를 봤다.** `/health`는 프로세스가 살아 있으면 200이다 — 2026-07 사고 때 모든 DB 엔드포인트가 500인 동안에도 그랬다 — 그래서 DB를 망가뜨린 배포도 `DEPLOYED`로 기록됐을 것이다. 실제 테이블을 읽고 안 되면 503을 반환하는 `/ready`를 추가하고 배포기가 그것을 본다.
- **retention이 조용히 아무것도 정리하지 않았다.** 오래된 트렌드·토론 세션을 살아 있는 Idea/Plan이 참조하는데 `ON DELETE` 정책이 없어 스윕이 `FOREIGN KEY constraint failed`를 냈고, 두 스윕이 트랜잭션을 공유해 하나가 실패하면 둘 다 롤백됐다 — 4시간마다, 경고 한 줄 뒤에서. 참조된 부모는 계보(`/ideas/{id}/lineage`가 따라간다)이므로 보존하고 그 수를 로그에 남기며, 참조 없는 행만 정리한다. 스윕별로 트랜잭션을 분리했다.
- **QA가 아무것도 검사하지 않은 프로젝트를 통과시켰다.** 구현 디렉터리 없음, 테스트 파일 없음, pytest 미설치, 리뷰어 도달 불가 — 전부 pass/7.0을 반환했고 기본 요구 점수가 7.0이라 코드가 하나도 없는 프로젝트가 7.0/10으로 DONE에 갔다. 이제 게이트는 긍정적 증거로만 통과한다. 또한 모델이 쓴 테스트를 오케스트레이터 자신의 환경에서 `python -m pytest`로 실행했는데(pytest는 단언 이전, 수집 단계에서 임의 코드를 실행한다), 실행은 `MOSS_RUN_GENERATED_TESTS` 옵트인으로 바뀌고 기본 꺼짐이다. 이 단계는 수동 `ao` CLI에서만 도달 가능해 사고로 이어지지 않았다.
- **실패한 프로젝트 생성 재시도가 아무 일도 하지 않고 성공을 보고했다.** API는 `error` 프로젝트의 재시도를 허용하지만 scaffold는 기존 행이 있으면 상태와 무관하게 조기 반환했다(`success=True`, `project_path=None`). 백그라운드 작업은 그것을 "completed"로 기록했다.
- **수동 플랜 승인의 감사 기록이 유실됐다.** `extra_metadata`는 `MutableDict`가 아닌 일반 JSON 컬럼이라 제자리 변경을 SQLAlchemy가 보지 못했고, 파이프라인이 만든 모든 플랜에서 `manually_approved`·`approved_at`이 사라졌다. 백그라운드 생성 작업도 성공 경로에서만 세션을 닫아, 실패할 때마다 커넥션과 열린 트랜잭션이 남았다.
- **`?limit=-1`로 문서화된 페이지네이션 상한을 우회할 수 있었다.** 상한만 선언돼 있었고 SQLite는 `LIMIT -1`을 "제한 없음"으로 읽어, 요청 하나가 조건에 맞는 모든 행을 직렬화할 수 있었다. 이제 모든 limit에 `ge=1`을 요구한다.
- **`/adapters`가 인증 없는 제3자 팬아웃이었다.** 요청마다 어댑터 11개를 만들고 외부 헬스 probe를 순차로 await했으며 각각 약 10초 타임아웃이었다. 이제 probe당 5초 예산으로 병렬 실행하고 60초 공유 캐시 뒤에 둔다.
- **Ollama가 도달 불가일 때도 healthy를 보고했다.** `health_check`가 모든 네트워크·HTTP·JSON 오류를 빈 리스트로 삼키는 헬퍼를 부른 뒤 무조건 `"healthy"`를 반환했다. 이제 조회 실패는 `error`, 서버에 기본 모델이 없으면 `degraded`로 보고한다. 스케줄러 헬스 작업은 `health_check`가 반환한 적 없는 `models` 키를 읽어 항상 0개로 찍었다. 간격 스로틀은 대기 시간을 락 안에서 계산하고 슬롯은 sleep 뒤에 차지해, 동시 호출자가 함께 깨어나며 아무것도 조절하지 못했다 — 이제 같은 임계 구역에서 예약한다. config.yaml에 "1 = sequential only"로 적혀 있던 `max_concurrent_requests`는 읽는 코드가 없었고, 이제 실제 세마포어다.
- **자매 서비스의 잘못된 응답 하나가 모든 페이지를 비웠다.** `NpcCityStrip`이 `npc.moss.land` 응답을 그대로 `Headline[]`로 캐스팅해, *성공*했지만 형태가 다른 응답(`{"headlines": {}}`)이 fetch의 try/catch 바깥에서 `.length`/`.slice`로 throw했다. 루트 레이아웃의 서버 컴포넌트이고 위에 경계가 없다. 이제 모든 필드를 검증해 사용할 수 없는 레코드는 버리고, `global-error.tsx`가 루트 레이아웃의 최후 방어선이 된다.
- **`SignalStorage`의 읽기가 사용 불가능했다.** commit 후 닫히는 세션에서 살아 있는 ORM 행을 반환해 첫 속성 접근에서 `DetachedInstanceError`가 났다. `backup_signals(include_raw=True)`는 별개로 아무 효과가 없었다. 둘 다 수정.
- **데이터 마이그레이션 재실행이 데모 신호를 중복 삽입했다.** 중복 방지 키가 없고 `source="rss"`를 달아 소스 구성 통계에서 수집 신호와 구분되지 않았다. 이제 옵트인(`--with-sample-signals`), `demo:` id 접두사로 표시, 멱등이다.

### 테스트
- `tests/test_paid_provider_gating.py` 57개 신규: 생성 시점 킬 스위치(팩토리 3종 전부, `dry_run` 면제, 미설정·오타 값이 닫힌 쪽으로 실패, 인식되는 off 값들), 라우터와 팩토리가 하나의 플래그를 같은 방식으로 읽는다는 증명, 레거시 경로가 정확히 한 번만 계량된다는 것(`complete()`·`chat()`, dry-run과 0토큰 CLI 응답은 제외, 라우터 경로는 이중 계상되지 **않음**을 단언), 예산 상한(요청 후가 아니라 요청 전 거부, 메시지에 실제 숫자 명시, `QuotaExhaustedError` 상속, 소진된 예산은 재시도 없음), 두 가지 fail-open 경로(원장 불가용, 상태 읽기 실패), Gemini의 오버라이드된 `complete()`가 다단 폴백에서 실제로 응답한 모델을 계량하는지, 그리고 소스 불변식(모든 유료 팩토리가 게이트를 호출한다, 팩토리 밖에서 유료 프로바이더를 생성하는 곳은 스스로를 가드하는 라우터뿐이다, 보고된 3개 호출부가 여전히 팩토리를 경유한다). 머지 전 적대적 리뷰(에이전트 25개, 발견 19건, 반증 생존 8건)에서 마지막 세 그룹이 추가됐고 그것이 드러낸 문제도 함께 고쳤다: **모든 행위 테스트가 `_budget_controller`를 스텁 처리**하고 있어 가드가 실제 `BudgetController`와 만나는 유일한 접점이 한 번도 실행되지 않았다 — 기능이 완전히 무력화돼 있어도 테스트는 전부 초록이었을 것이다. Gemini 테스트는 폴백 분기만 덮고 예산 게이트를 전혀 단언하지 않았으며, `test_router_path_is_not_double_counted`는 라우터를 만들지도 않고 OpenAI만 덮었다. 이제 실제 SQLite 원장 테스트(과금된 완성이 올바른 비용으로 `api_usage`에 기록됨, 진짜로 소진된 예산이 거부함, 지연 import 접점이 해소됨, 프로바이더당 컨트롤러 1회 생성)와 유료 프로바이더 2종을 파라미터화한 실제 `HybridLLMRouter` 테스트가 있다. 뮤테이션 2회 검증: 게이트와 계량을 제거하면 10개, CLI 면제를 되돌리고 원장을 무력화하면 5개가 실패한다.
- `tests/test_deploy.py`에 실제 스크립트를 실행하는 동일한 하네스로 15개 테스트 추가: 배포 상태(성공 시에만 기록·docs-only 동기화 포함·크래시된 배포의 재시도), 로컬 커밋 가드(차단 + `--force` 오버라이드 + 커밋 생존), 실패 백오프(창 안 스킵·창 밖 재시도·2차 실패 시 저널 증가·새 커밋 즉시 리셋·`--force` 우회), 스테이징 웹 빌드(성공 시 승격·실패 시 라이브 `.next` 무접촉), 락 소유권(죽은 소유자 즉시 회수·산 소유자 존중), 스크립트 본문이 `main()`에 감싸였는지의 소스 불변식, 폴러 3G 메모리 여유를 고정하는 ecosystem 불변식. 전부 뮤테이션 검증됨: 15개 중 14개가 하드닝 이전 스크립트/설정에서 실패한다(15번째 live-lock 존중은 전후 모두 성립해야 하는 불변식).
- `tests/test_website_share_metadata.py` (17개): 공유 메타데이터 규칙과 에코시스템 바 접근성 수정에 대한 소스 레벨 고정 — test_deploy.py가 "`git clean`이 deploy.sh에 없다"를 고정하는 것과 같은 방식이다. 웹사이트에 JS 테스트 러너가 없으므로, 인라인 공유 메타데이터를 되살리거나 구분 공백·새 탭 고지를 없애는 커밋에서 (다음 육안 QA가 아니라) 즉시 실패한다. og:image 핀은 머지 전 적대적 리뷰에서 보강됐다: 이제 `detailMetadata()` 내부의 `images: [OG_IMAGE]` 사용을 단언한다 — URL 상수만 확인하던 검사는 사용부를 지우는 뮤테이션에도 초록불이었다.
## [0.6.19] - 2026-08-06


## [0.6.17] - 2026-08-05

### 변경
- **트리아지를 더 낮은 열린-이슈 평형점으로 튜닝 — 라이브 첫날이 기본값이 너무 소극적임을 증명했다.** v0.6.16은 `min_age_hours: 24`로 나갔는데, 이는 모든 아이디어를 만 하루 격리하는 설정이었다: 12:00 UTC 백로그 틱이 돌았지만 백로그의 모든 아이디어가 24시간 미만이라 소비가 **정확히 0** — 그날 생산분 전체가 D+1까지 건드릴 수 없는 상태였다. 튜닝 내역 (config + 코드 기본값 + 문서 모두 동기화): `per_run` 15 → **25** (용량 150터치/일 ≥ 75결정/일 vs 생산 ~40/일; 토론 1회의 ~20개 버스트가 두 주기 안에 소화됨), `min_age_hours` 24 → **6** (트렌드는 2시간마다 갱신되므로 6시간이면 이미 유의미하게 다른 컨텍스트; 아이디어가 당일 결정됨), 에이징 백스톱 `max_age_days` 30 → **14** (결정 기반 닫기가 정상 경로가 된 지금, 타이머는 DB 행이 없는 고아 이슈만 잡는다). 기대 평형점: 큐레이션 keep-set 62개(`curated:keep` 12, `source:trend` 43, 사람 코멘트 7) 위에 유동 [Idea] 이슈 ~15–25개 → 총 **~80–90개** (v0.6.16 기본값의 ~100–150 대비 하향). `max_strikes`는 2 유지 — gemma3:4b 점수 노이즈는 실재하고 6–7점 밴드는 두 번째 검토를 받을 자격이 있다.

### 수정
- **자동 배포가 자신의 cron을 api/web에 심지 않는다.** PM2는 관리 프로세스의 설정 키(`cron_restart`, `autorestart` 등)를 그 프로세스 환경에 일반 환경변수로 주입하는데, `pm2 restart --update-env`는 호출자 환경을 대상 앱의 저장된 정의에 병합한다 — 그래서 `moss-ao-deploy` 폴러(cron `4-59/5 * * * *`)가 배포할 때마다 그 cron이 `moss-ao-api`/`moss-ao-web`에 찍혀 둘 다 5분마다 강제 재시작됐다 (2026-08-05: 약 5시간 동안 59회; 깨끗이 재등록해도 다음 배포가 재적용해 소용없었다 — PM2는 재시작 시 `ecosystem.config.js`를 다시 읽지 않는다, 업스트림 #3742/#4504). 수정 전 스크래치 PM2 앱으로 메커니즘을 재현해 확증했다. 이제 `deploy.sh`는 시작 시 주입되는 주요 설정 키 변수(`cron_restart` 등 9종)를 제거하고 `--update-env` 없이 재시작한다 (이 플래그는 `GITHUB_TOKEN` 같은 배포 전용 env도 앱에 흘리고 있었다); 앱 env는 등록 시점의 `ecosystem.config.js`가 단일 소스다. `pm2 restart X --cron-restart 0`은 PM2 7.0.3에서 저장된 cron을 지우지 **못한다** — 삭제 후 재등록만이 확실한 정리법이며, 탐지 원라이너와 사고 전문은 `docs/deployment.md`에 있다. 스크럽 대상 9종 키를 전부 주입해 실제 배포를 실행하는 `TestPm2EnvHygiene`(배포가 `pm2 jlist`/일반 `restart`만 쓰고 `start`/`save`·어떤 동사의 `--update-env`도 쓰지 않음을 함께 고정)과 소스 불변식은 수정 전 스크립트에서 실패함을 확인했고, ecosystem 등록 불변식은 `ecosystem.config.js` 자체(api/web: `cron_restart` 없음, `autorestart: true`)를 별도로 지킨다 — 파일은 애초에 잘못된 적이 없으므로 이 불변식은 수정 전에도 통과한다. 가드들은 적대적 리뷰가 뮤테이션으로 실증한 두 구멍(비-restart 동사의 `--update-env` 미탐지, 스크럽 9종 중 2종만 감지)을 보강한 결과다.

- **소셜 공유 카드에 드디어 이미지가 생겼다 — `/og-image.png`가 404였다.** 공유 메타데이터가 처음 추가된 이래 `layout.tsx`는 `/og-image.png`(1200×630)를 OG/Twitter 이미지로 선언해 왔지만, 그 파일이 `website/public/`에 존재한 적이 없다 — https://ao.moss.land/og-image.png 는 404를 반환했고, 모든 공유 카드가 이미지 없이 렌더링됐다 (0.6.15의 `metadataBase` 수정은 URL을 올바르게 *해석*되게 만들었을 뿐, 가리키는 자산은 없었다; PR #2950은 같은 참조를 모든 상세 라우트로 확장한다). 자산을 추가함: `#0d1117` 배경의 1200×630 터미널 윈도우 카드 — 사이트의 `#39ff14`/`#00ffff`로 된 MOSS :: AO 워드마크, JetBrains Mono, "Agentic Orchestrator · Mossland" 태그라인, `signals → trends → debate → ideas → plans` 상태 라인 — 57 KB. `scripts/generate_og_image.py`가 바이트 단위로 동일하게 재생성한다 (Pillow; 사이트가 next/font로 쓰는 것과 같은 JetBrains Mono를 받아옴) — 향후 디자인 수정이 스크린샷에서 시작하지 않도록.

## [0.6.16] - 2026-08-05

### 추가
- **백로그 트리아지 — 아이디어 생산에 드디어 짝이 맞는 소비자가 생겼다.** 토론은 하루 ~40개 아이디어를 만들지만 토론 시점에 score ≥ 7로 자동 승격된 것만 백로그를 떠났다. 나머지 ~85%는 `scored`에 영원히 남았고 — 코드 어디에서도 그 상태를 다시 읽지 않았다 — GitHub 이슈는 30일 방치 타이머만 기다렸다. 소비자가 없으니 열린 이슈 수는 오르기만 했다 (2,866개 홍수가 슬로모션으로 재현되는 구조). 새 `scheduler/backlog_triage.py`가 백로그 주기(4h)에서 issue lifecycle 직전에 돈다:
  - **가장 오래된** `scored`/`pending` 아이디어(쿼터 `per_run`, 기본 15개; `min_age_hours` 미만 신선한 것은 제외)를 **오늘의** 트렌드 기준으로 재채점 — 그 아이디어를 만든 토론 시점 트렌드가 아니라.
  - 재채점 ≥ 승격 문턱 → `promoted` + **draft 플랜** (`POST /plans/{id}/approve`로 사람이 승인 — 자동 승인 없음, [Plan] 이슈도 새로 안 만듦; [Idea] 이슈는 기존 lifecycle이 `completed`로 닫음). 재채점 < 아카이브 문턱 → `archived` + 판정을 `extra_metadata.triage`에 기록. 중간 점수 → 스트라이크 1개; `max_strikes`(기본 2) 도달 시 그래도 아카이브 ("N회 재평가에도 승격 못 함").
  - 따라서 모든 아이디어는 최대 `max_strikes`번의 터치 안에 `promoted|archived`에 도달하고, 열린 백로그는 무한 성장 대신 생산율 × 결정소요일 (현재 속도 기준 ~100–150개)로 유계가 된다. 사이징 규칙을 config에 문서화: `per_run × 6회/일`이 일일 생산량을 넘어야 함 (15×6 = 90터치/일 ≥ 45결정/일 > 생산 ~40/일).
  - 트리아지는 **DB에만** 쓴다 (SQLite가 진실의 원천); 미러 이슈 닫기는 issue lifecycle의 몫. 점수기의 전송 오류 폴백(플랫 5.0 + reasoning 없음)은 감지해서 스트라이크 없이 건너뛴다 — Ollama 장애가 아이디어를 소모전으로 아카이브하면 안 된다. 이 판별이 실제로 작동하도록 `IdeaScore`가 이제 모델의 `reasoning`을 관통시킨다 (`_parse_score_response`가 버리고 있어서 reasoning 검사가 공허해지고 진짜 5/5/5/5 판정 전부가 장애로 오인될 뻔했다 — 머지 전 적대적 리뷰에서 발견, 테스트 더블이 아닌 실제 클래스를 상대로 한 테스트로 고정). 설정: `backlog.triage` (enabled/per_run/min_age_hours/max_strikes). `tests/test_backlog_triage.py`에 새 테스트 12개.
- **Issue lifecycle: 아카이브 보정 닫기.** DB에서 `archived`인데 미러 이슈가 아직 열려 있으면 이제 판정 코멘트와 함께 `not_planned`로 닫는다 ("Backlog triage re-scored this idea at 3.1/10 — archived (…)"). 사람 개입은 에이징 스위프와 동일하게 봇을 이긴다: `curated:keep`/`source:trend` 라벨이나 코멘트가 있으면 열린 채 유지. 이 구조가 트리아지를 장애 안전하게 만든다: GitHub가 죽어 있어도 결정은 DB에 남고, 다음 백로그 주기에 미러가 보정된다. `_close_issue`는 이제 **닫기 먼저, 코멘트 나중**이다: 코멘트-먼저 순서에는 오염 창이 있었다 — 코멘트는 성공했는데 닫기가 5xx/레이트리밋으로 실패하면(GitHub 호출엔 재시도가 없다) 봇 자신의 판정 코멘트가 사람 개입으로 읽혀 그 이슈의 모든 자동 닫기가 영구히 막힌다 — 머지 전 적대적 리뷰에서 발견; 부분 실패 경로는 다음 주기 복구까지 포함해 테스트됨. 새 테스트 6개. 30일 에이징 스위프는 DB 행이 없는 이슈(예: 복원 이전 시대)를 위한 백스톱으로 유지 — 정상 경로는 이제 침묵 타이머가 아니라 사유가 명시된 결정이다.

### 수정
- **`backlog.max_open_ideas`가 GitHub 미러의 시한부 킬스위치였다.** 캡이 `count_all()` — 지금까지 생성된 모든 아이디어 — 과 비교했는데 아이디어는 삭제되지 않으므로(리텐션 스위프는 트렌드·토론 세션만 정리), 하루 ~40개 속도면 2026-08-05 DB 복원 후 ~3주 만에 800을 넘겨 [Idea]/[Plan] 이슈 생성이 조용히, 영구히 멈출 운명이었다. 이제 열린(scored/pending, 즉 트리아지 결정 대기 중) 아이디어 수를 세어 이름·문서화된 의도와 일치하고, 트리아지가 백로그를 비우는 한 원래 의도대로 비상 밸브가 된다.
- 문서만 바뀐 배포는 더 이상 배포 전 DB 스냅샷을 찍지 않는다. 문서 동기화는 아무것도 재시작하지 않고 `reset --hard`는 untracked DB를 건드릴 수 없어 스냅샷이 보호할 대상이 없는데, 스냅샷마다 7슬롯 백업 창이 돌아 문서 머지가 몰리면 며칠치 복원 지점이 몇 분짜리로 갈릴 수 있었다. 코드 배포는 여전히 스냅샷을 먼저 찍는다. 게이트는 뮤테이션 검증됨.
## [0.6.15] - 2026-08-05

### 수정
- **scaffold가 운영 서버에서 origin/main으로 push하던 경로 차단.** `_git_commit_and_push`가 프로젝트 생성 때마다 무조건 실행됐다 — 스케줄러가 도는 체크아웃에서 `git add` + `commit` + `git push origin main`. /projects/가 gitignore된 뒤로는 실패(+경고 스팸)만 하고 있었지만, 그 전에는 서버 main에 쌓인 "feat: generate production-quality code…" 커밋들이 바로 이 경로였다. config.yaml에는 처음부터 `git.auto_push: false`가 있었는데 아무도 안 읽었다. 이제 scaffold가 이를 존중한다(기본 false, 설정 읽기 실패 시 fail-closed, 명시적 생성자 인자가 우선). 게이트 위치 자체를 테스트로 고정.
- **아이디어 점수화에도 structured outputs 적용.** 점수 파서는 트렌드와 같은 펜스-JSON 취약성이 있었는데 파급이 더 나빴다: except 경로가 중립 점수 5.0을 *지어내서*, 파싱 실패가 아이디어의 실제 품질과 무관하게 전부 백로그 밴드로 조용히 들어갔다. 이제 라우트에 `SCORE_RESPONSE_SCHEMA`(문법 강제, 4개 차원 필수)와 1,024토큰 출력 예산을 부착. 중립 폴백은 전송 오류 경로로만 유지.
- **SNS 공유 미리보기가 localhost를 가리키던 문제.** `metadataBase` 미설정으로 Next.js가 상대경로 `og-image.png`를 프로덕션 빌드에서 `http://localhost:3000` 기준으로 해석 — ao.moss.land의 모든 OG/트위터 카드 이미지 URL이 localhost였다 (서빙된 HTML에서 확인). `https://ao.moss.land`로 설정.
- 임베딩 모델에 대한 문서의 거짓 두 가지를 CLAUDE.md와 코드 주석에서 정정: 임베딩 API를 호출하는 코드 경로가 없고(시그널 "semantic dedup"은 제목 토큰 Jaccard — `signals/aggregator.py::_is_semantic_duplicate`), 운영 Ollama 호스트에 `qwen3-embedding:0.6b`가 설치돼 있지도 않다. hierarchy 등록은 명시적 예약 슬롯으로 표기해 유지.

### 추가
- **GitHub 이슈 라이프사이클 — 트래커가 쌓이기만 하지 않고 순환한다.** 오케스트레이터는 아이디어마다·승격된 플랜마다 이슈를 만들었지만 닫는 코드는 아무도 호출하지 않았다: 닫힘률 0.07%, 2026-06까지 2,866개 누적, 그 후 수동 대청소 두 번. `GitHubClient`에는 `update_issue`/`add_comment`가 처음부터 있었다 — 스케줄 작업이 안 불렀을 뿐. 백로그 주기(4시간)에서 도는 신규 `scheduler/issue_lifecycle.py`가 빠진 반쪽을 채운다:
  - **파이프라인 연동 닫기** (`state_reason=completed`): 아이디어가 승격되어 플랜이 생기면 [Idea] 이슈에 [Plan] 링크 코멘트를 달고 라벨을 `status:planned`+`processed:to-plan`으로 바꾼 뒤 닫는다 — 승격 시점 인라인 + GitHub가 놓친 건 보정 스윕이 재시도. 플랜에서 프로젝트가 생성되면(자동 ≥ 8.0 또는 `POST /plans/{id}/approve`) [Plan] 이슈를 프로젝트명과 함께 닫는다. 보정은 DB 진실(`ideas.github_issue_id`/`plans.github_issue_id`)을 읽으므로 수동 API 경로도 커버.
  - **에이징 스위프** (`state_reason=not_planned`): 생성 후 `backlog.issue_lifecycle.max_age_days`(기본 30일)가 지나도록 코멘트 0개인 봇 이슈를 자동으로 닫는다. 오케스트레이터는 열린 이슈에 코멘트하지 않으므로 코멘트 하나 = 사람의 관심 = 제외; `curated:keep`(신규 라벨, `Labels`/`ensure_labels_exist`에 추가)과 `source:trend`는 절대 닫지 않는다 — 2026-06 큐레이션 keep-set은 고정.
  - **아카이브 판정(score < 4.0) 아이디어는 이슈를 아예 만들지 않는다** — 태어나자마자 죽은 이슈는 순수 노이즈; DB 행이 기록이다.
  - 가드레일: 실행당 닫기 상한(`max_closes_per_run`, 기본 50), 스윕은 search가 아닌 **list API** 사용(이 저장소의 search 인덱스는 이슈를 조용히 누락한다 — 역사적으로 #36/#43/#60/#668), 모든 닫기는 best-effort(GitHub 실패는 경고 로그 후 진행, 백로그 주기를 깨지 않음), 전부 가시성 전용 — DB 행 불변, 닫힌 이슈 재오픈 가능. `backlog.issue_lifecycle.enabled: false`로 비활성화. `tests/test_issue_lifecycle.py` 신규 테스트 20개: 에이징 판정 매트릭스, 실제 인메모리 DB 대상 양방향 보정, 예산 강제, 오류 계수, `list_issues`의 PR 필터링, `state_reason` 배관.
- **트렌드 분석에 structured outputs 적용.** Ollama는 v0.5.0(2024-12)부터 `format` 필드로 JSON 스키마를 디코딩 수준에서 강제한다 — 문법에 어긋나는 토큰은 샘플링 자체가 불가능하다. 운영 서버(0.32.5)는 처음부터 이 기능이 있었는데 코드가 안 썼을 뿐이다. provider에 `format_schema` 추가, router가 `response_schema`를 모든 Ollama 호출 지점(스키마 유실이 조용히 지나갈 두 폴백 경로 포함)에 배관, 트렌드 분석 호출에 `TrendAnalyzer.TRENDS_RESPONSE_SCHEMA` 부착. 운영 서버 E2E: 첫 응답 토큰이 `{`, 스마트 쿼트는 합법인 문자열 값 *안에만* 등장, 엄격 `json.loads`가 관용 수리 없이 통과, 같은 temperature에서 품질 유지(요약 700-950자). 관용 파서는 심층 방어로 유지 — 스키마 유효 ≠ 의미 유효이고, `max_tokens` 절단은 여전히 문서를 자를 수 있다. 파서가 읽는 모든 필드가 스키마에 존재하는지 검사하는 일관성 테스트를 두어, 문법이 파이프라인이 저장하는 필드를 금지하는 일이 없게 했다. 신규 테스트 7개; 3단 배관(provider 페이로드, router 전달, analyzer 부착)을 단계별로 뮤테이션 검증.

### 수정
- **토론 아이디어 제목이 다시 생 JSON 조각으로 생성됨** (`[Idea] "Decentralized Oracle Integration (Chainlink)",` — 2026-08-05 사이클의 이슈 #2903/#2906/#2910/#2912). 아이디어 JSON 파싱이 실패하면(주로 생성 절단) 텍스트 폴백이 원시 라인에서 제목을 긁는데, #2870의 노이즈 필터는 `"key": value` 속성 라인만 걸렀지 **순수 문자열 값** — tech_stack·로드맵 같은 배열 원소 — 은 통과시켰다. 충분히 긴 첫 원소가 따옴표·후행 쉼표째로 이슈 제목이 됐다. `_is_json_noise_line`이 이제 곧은 큰따옴표로 시작하는 라인도 거부하고(곡선 따옴표 “실제” 제목은 영향 없음 — LLM은 곡선 따옴표를 장식용으로만 쓰고 JSON 구분자로는 쓰지 않는다), 채택된 폴백 제목에서 감싼 따옴표·후행 쉼표를 방어적으로 제거한다. `tests/test_title_extraction.py`에 신규 테스트 12개 — 배열 원소만 긴 라인인 절단 JSON 본문 등 실제 프로덕션 형태를 그대로 고정.
- **프롬프트 반향 중복.** 발산 프롬프트의 "Good examples" 줄에 완결된 Mossland풍 제목 두 개가 통째로 박혀 있었고, gemma3:4b는 이를 그대로 베낀다: "GPT-5 Based DeFi Position Auto-Rebalancing Agent Development"는 과거 129회 중복 생성됐고 DB(와 함께 dedup 지문 이력)가 빈 채로 재구축된 뒤 첫 사이클인 2026-08-05에 또 생성됐다(#2894/#2895); "Real-time Metaverse Asset Value Tracker"도 #2902로 재등장. 이제 프롬프트는 베낄 수 있는 제목 대신 제목 *패턴*([구체적 기술/프로토콜] + [하는 일] + [대상])을 가르치고, 토론·배경 정보·지시문에서 본 제목의 재사용을 명시적으로 금지한다. 2026-08-05 실서버에서 확인한 두 겹의 결함. 첫째: 어떤 Ollama 요청도 `num_ctx`를 보내지 않아 공유 서버가 gemma3:4b를 자체 기본값 4096으로 로드했다. 트렌드 프롬프트만 ~3,300토큰이라 생성이 정확히 `prompt_eval + eval == 4096`에서 `done_reason="length"`로 끊겼는데, provider가 그 필드를 버려서 로그 한 줄 남지 않았다. 둘째: JSON 추출기가 *닫힌* ` ```json ` 펜스를 요구했고(절단은 닫는 펜스부터 먹는다), gemma3가 문자열 구분자로 곡선 따옴표(“ ”)를 쓰는 습관 — 완결된 응답에서도 관찰됨 — 을 `json.loads`가 용납하지 않는다. 둘 중 하나만으로도 응답 전체가 버려졌고, 숫자 목록 텍스트 폴백도 매칭되지 않아 `Saved 0 trends`가 됐다.
- 수정 사항(각각 뮤테이션 검증): 모든 generate/chat/stream 호출이 `num_ctx`를 전송(기본 16384, `throttling.ollama.num_ctx`로 조정 가능); 트렌드 호출에 명시적 출력 예산 `max_tokens=4096`; `OllamaResponse`에 `done_reason`과 `truncated` 프로퍼티 추가, 절단된 생성은 토큰 수와 함께 WARNING 로그; 파싱은 계층화 — 엄격한 펜스 → 문자열 인지 중괄호 균형 슬라이스 → 스마트 쿼트 정규화 + 후행 쉼표 제거를 곁들인 완화 재파싱(수리는 엄격 파싱 실패 후에만 실행되므로 정상 콘텐츠는 절대 변형되지 않음) → `"trends"` 배열의 객체 단위 salvage(절단된 꼬리에서 완결된 선행 객체들을 회수). "```json 이후 끝까지" 층도 시도했으나 salvage가 완전히 덮는 것이 증명되어 제거.
- 머지 전 운영 서버에서 E2E 검증: 이전에 4096에서 죽던 동일한 실제 프롬프트(`eval=798`, reason=`length`, 0건)가 이제 자연 종료(`eval=1397`, reason=`stop`)하고 점수화된 트렌드로 파싱된다.
- `tests/test_trend_json_parsing.py` (24개)가 양쪽을 고정: 페이로드 옵션(`num_ctx` 상시 존재·설정 가능, `max_tokens` → `num_predict`), 절단 감지와 경고, 그리고 실제 프로덕션 실패 형태(산문 서두 + 펜스 + 스마트 쿼트 + 절단)를 포함한 파서 시험대. 6가지 뮤테이션 — `num_ctx` 제거, `done_reason` 제거, 쿼트 정규화 비활성, salvage 비활성, 경고 무음화, analyzer의 `max_tokens` 제거 — 이 각각 대응 테스트를 실패시킨다.
- `scripts/deploy.sh`가 의존성 설치 방식을 체크아웃 형태에 맞춰 고른다: `uv.lock`이 있거나 `.venv/pyvenv.cfg`에 uv가 만든 환경이라고 적혀 있으면 `uv sync`, 아니면 `pip install -e .`. 테스트가 아니라 운영 서버를 직접 확인하다가 발견했다 — 그 `.venv`는 uv가 만든 것이라 **내부에 pip이 아예 없고**, 따라서 원래의 `pip install -e .`는 이 스크립트가 존재하는 이유인 바로 그 머신에서 실패했을 것이다. 그것도 `pyproject.toml`을 건드리는 커밋에서만, 즉 롤백이 가장 반갑지 않은 시점에. 서버의 `uv.lock`은 저장소에 커밋돼 있지 않으므로 이 판별은 커밋이 아니라 머신의 속성이다. 두 분기와 `uv sync` 실패 시 롤백 경로를 모두 커버했고, 판별 로직은 양방향(강제로 uv 켜기/끄기)으로 뮤테이션 검증했다.

### 추가
- **풀(pull) 방식 자동 배포** (`scripts/deploy.sh` + 옵트인 PM2 잡 `moss-ao-deploy`): 사람이 서버에 들어가 `git pull` + `npm run build` + `pm2 restart`를 치는 대신, 운영 서버가 5분마다 스스로 `main`을 따라간다. CI에서 밀어넣는(push) 방식을 쓰지 않은 이유는 기록해 둘 가치가 있다 — 앱 서버는 공개 인바운드 경로가 없고(테일넷 안에서만 접근 가능하며 공개 도메인 `ao.moss.land`는 별도 Lightsail의 Nginx가 프록시), 이 저장소는 public이라 self-hosted 러너를 붙이면 포크 PR이 사내 머신에서 코드를 실행할 수 있으며, 운영 계정 권한은 admin이 아닌 `MAINTAIN`이라 러너·시크릿 등록이 403이다. 당겨오는 방식은 이 중 아무것도 필요 없다: public repo는 익명 fetch가 되므로 서버는 포트를 열지 않고, 배포 키도 없고, GitHub 쪽 설정이 아예 없다. Tailscale은 원래대로 사람이 서버에 들어가는 관리 경로로 남고 배포 경로에는 관여하지 않는다.
- 배포기는 diff가 요구하는 일만 한다: `pyproject.toml`이 바뀌면 `pip install -e .`, 락파일이 바뀌면 `npm ci`, `website/` 변경이면 `npm run build`(`NEXT_PUBLIC_*`가 빌드 시점에 박히므로 재시작만 하면 이전 번들이 계속 나간다), 재시작 대상은 `moss-ao-api`·`moss-ao-web`뿐. 스케줄러 잡은 **의도적으로 재시작하지 않는다** — signals/trends/debate/backlog/health는 cron 틱마다 `.venv/bin/python`을 새로 띄우므로 새 코드를 알아서 집어가고, 재시작하면 진행 중인 작업만 죽는다. 따라서 문서만 바뀐 커밋은 아무것도 재시작하지 않는다.
- 가드 — 각각은 그것이 없을 때의 구체적인 사고에 대응한다: GitHub Actions가 초록불인 커밋만 배포(진행 중이면 다음 틱으로 연기, API를 못 읽어도 눈감고 배포하지 않고 연기), 서버에서 추적 파일이 손으로 수정돼 있으면 중단(`git reset --hard`가 조용히 지운다), 토론(~30분) 실행 중에는 백엔드 배포를 연기(라이브 import 밑에서 패키지를 다시 깔면 깨질 수 있다 — 프론트엔드 전용 변경은 그대로 진행), 겹치는 틱이 섞이지 않도록 하는 stale 회수형 락, 매 배포 직전 강제 DB 스냅샷, 그리고 빌드나 배포 후 헬스체크가 실패하면 **재빌드까지 포함한** 자동 롤백(복구된 커밋이 일관되게 서비스되도록).
- `docs/deployment.md`: 설치, 설정(`MOSS_AO_AUTO_DEPLOY`, `DEPLOY_*`), 운영, 수동 롤백, 문제 해결, 그리고 즉시 배포(GitHub Actions + Tailscale)로 가려면 무엇이 선행돼야 하는지(`tag:ci`와 OAuth 클라이언트를 위한 테일넷 관리자, 시크릿을 위한 저장소 admin) — 그때도 워크플로가 이 스크립트를 그대로 호출해야 가드와 롤백이 두 벌로 갈라지지 않는다는 점을 함께 기록.

### 변경
- `ecosystem.config.js`: `pm2 deploy` 블록 제거. 애초에 실행 가능한 적이 없었다 — 존재하지 않는 호스트(`server1.moss.land`), 잘못된 저장소(`MosslandOpenDevs/`가 아닌 `mossland/`), 이 프로젝트에 없는 `requirements.txt`를 가리켰고, 테일넷 밖에서는 앱 서버로 SSH 자체가 불가능하므로 원리적으로도 동작할 수 없었다. 남겨두면 존재하지 않는 배포 경로가 있는 것처럼 읽힌다.

### 테스트
- `tests/test_deploy.py` 추가 (29개). 배포 스크립트는 `git push`와 프로덕션 사이에 서 있는 물건이라, 실제로 실행해서 검증한다: 매 테스트가 일회용 origin/체크아웃 쌍을 만들고 스텁 `pm2`·`npm`·`curl`을 `PATH` 앞에 두어, 진짜 스크립트가 가짜 인프라 위에서 진짜 코드 경로를 타게 한다. 커버 범위: 무변경 fast path(5분마다 도는 만큼 조용하고 공짜여야 한다), 변경 경로별 빌드/재시작 선택, 위의 모든 가드, 헬스체크 실패 후 롤백과 빌드 실패 후 롤백, 그리고 롤백조차 정상 복구되지 않는 `CRITICAL` 케이스.
- 가장 중요한 테스트는 배포 후에도 추적되지 않는 서버 상태가 살아남는지다: `data/orchestrator.db`, `data/backup/`, `.env`, `website/.env.local`은 모두 서버에 untracked로 존재하고, 2026-07 장애가 바로 그 DB의 유실이었다. `git reset --hard`는 이들을 건드리지 않고 `git clean`은 지우므로, 이 불변식을 두 겹으로 고정했다 — 동작으로(배포 후에도 파일이 그대로) 그리고 정적으로(스크립트 코드 어디에도 `git clean`이 없음).
- 이 로직이 회귀할 수 있는 6가지 방식을 스크립트 사본에 각각 적용해 뮤테이션 검증했다 — `git clean` 추가, 로컬 수정 가드 제거, 롤백 제거, CI 실패 무시, 토론 진행 중 가드 제거, 무변경 fast path 상실 — 모두 대응 테스트가 실패하는 것을 확인했다.
- `tests/test_version_resolution.py` 추가 (10개) — `__init__.py`의 버전 해석 *로직*을 검증. 0.6.12의 `TestVersionReporting`은 표면(`/health`, `/`, `/openapi.json`)이 `__version__`과 일치하는지만 보므로, 해석기를 소스 트리보다 **설치 메타데이터를 먼저** 읽도록 바꿔도 네 테스트가 모두 통과한다 (뮤테이션으로 확인). 이게 중요한 이유: metadata-first는 0.6.12가 고친 드리프트를 조용히 되살린다 — `importlib.metadata`는 `pip install` 시점의 스냅샷이라, editable 설치 후 체크아웃만 버전이 올라가면 계속 낡은 값을 보고하며, 재설치 없는 `git pull` + `pm2 restart`가 바로 문서화된 배포 절차다. 이제 다음이 커버된다: 소스 트리 우선 순위, wheel 설치용 메타데이터 폴백, `0.0.0+unknown` 센티널 *및* 경고 로그, 패키지가 site-packages에 있을 때 남의 `pyproject.toml`을 가져다 쓰지 못하게 막는 `[project].name` 가드, 그리고 깨진/버전 없는/존재하지 않는 `pyproject.toml`에 대한 강등 동작(import 시 예외를 던지지 않고 강등돼야 함). 이름이 일치하는 합성 트리는 실제로 채택되는지 확인하는 포지티브 컨트롤을 두어, 네거티브 케이스가 엉뚱한 이유로 통과하는 일이 없도록 했다.
- 하드코딩 리터럴 가드를 `api/main.py`뿐 아니라 `__init__.py`까지 확대 — 리터럴 재도입을 다음 버전 업이 아니라 그것을 넣는 커밋에서 잡는다.
- 10개 테스트 전부 뮤테이션 검증 완료: 이 로직이 회귀할 수 있는 9가지 방식 — `__version__` 자체를 다시 하드코딩하는, 이 수정을 되돌리는 가장 뻔한 경로 포함 — 을 소스 사본에 각각 적용해, 대응하는 테스트가 실패하는 것을 확인했다.
- 설치 형태에 무관하게 동작하는 것을 세 가지 모두에서 확인했다: 순수 `PYTHONPATH=./src` 실행, CI의 `pip install -e ".[dev]"`, 그리고 non-editable `pip install .`. 마지막 경우 import되는 패키지는 체크아웃이 아니라 site-packages 사본이므로 `parents[2]`가 venv 디렉토리가 되고, 소스 트리를 거부하는 것이 *정상*이다 — 이 체크아웃을 전제로 하는 단 하나의 단언은 그 사유와 함께 skip되며, 존재하지도 않는 드리프트 버그를 보고하지 않는다.

## [0.6.14] - 2026-08-04

### 문서
- **README 재구성 — 375줄 → 266줄, 헤딩 38개 → 16개.** v0.6.13 정확성 패스는 사실을 고쳤지만 기존 형식을 그대로 유지했고, 문서화되지 않았던 어댑터 6개를 "어댑터당 h3 하나" 스타일 그대로 추가하면서 `## 시그널 소스`가 불릿 2개짜리 하위 섹션 11개 연속이 됐다. 9.9줄마다 헤딩이 하나였다. 검증된 사실은 하나도 제거하지 않았고, 같은 내용을 표 두 개가 담는다.
  - `## 시그널 소스`: h3 11개를 표 하나로. **인증** 열이 새로 생겨 각 어댑터에 필요한 자격 증명(`TWITTER_BEARER_TOKEN`, `DISCORD_BOT_TOKEN`, `NEYNAR_API_KEY`, 또는 불필요)이 산문에 묻히지 않고 한눈에 보인다. 추적 수치는 전부 유지.
  - `## 멀티 스테이지 토론 시스템`: h3 4개를 표 하나로. **풀 정원과 라운드당 인원**을 인접한 열에 함께 표기해(풀 16/8/10, 라운드당 8/4/3 — `debate.normal.*_agents_per_round`), 독자가 서로 다른 섹션의 두 숫자를 대조할 필요가 없다.
  - `## 대시보드`, `### PM2 명령어`, `## 개발`의 h3 자식들을 제거했다. 대부분 명령어 한 줄짜리 코드 펜스였다.
- **README가 존재하지 않는 에이전트 페르소나 12개를 나열하고 있었다.** `Innovator`, `Skeptic`, `Pragmatist`, `Synthesizer`, `Evaluator`, `Prioritizer`, `Risk Assessor`, `Resource Planner`는 `personas/catalog.py`에서 일치 0건이다. 실제 구성은 프론트엔드·백엔드·블록체인 엔지니어, VC와 액셀러레이터 멘토, CPO·리드·QA·DevRel이다. v0.6.13은 단계별 *숫자*만 고치고 *이름*은 확인하지 않았다. 토론 표와 아키텍처 다이어그램 모두 실제 역할군으로 교체.
- **아키텍처 다이어그램이 낡았고 구조적으로 깨져 있었다.** 본문은 어댑터 11개라는데 5개만 그렸고, 영문 35줄 중 20줄(한글은 35줄 중 22줄)의 표시 폭이 어긋나 박스 테두리가 맞지 않았다. 두 파일 모두 27줄 전부 정확히 75칸으로 다시 그렸고, 동아시아 문자 폭을 반영해 프로그램으로 검증했으며, 이제 어댑터 11개를 모두 표기한다.
- 네 곳(주요 기능 불릿, 아키텍처 다이어그램, 시그널 소스, 프로젝트 구조 트리)에 중복되던 어댑터 목록을 정리했다. 주요 기능 불릿은 고유명사 11개를 다시 나열하는 대신 `#signal-sources`로 링크하고, 프로젝트 구조 트리는 어댑터 파일 11개를 주석 한 줄로 접었다.
- `## 관련 모스랜드 프로젝트` 불릿을 정리했다. 파일에서 압도적으로 긴 줄이었다(372자, 2위는 257자). `` (`alpha.moss.land`) `` / `` (`signalmap.moss.land`) `` 괄호는 바로 앞 링크의 href를 그대로 반복하는데 두 README 어디에도 다시 나오지 않는 구문이었고, alpha-mcp 참조는 하위 불릿으로 내렸다. 링크 4개 모두 보존.
- EN/KO 줄 패리티 유지: 두 파일 모두 267줄, 헤딩 줄 번호 동일.

## [0.6.13] - 2026-08-04

### 수정
- **이슈 본문이 JSON 중간에서 잘리지 않는다.** `_auto_score_and_save_ideas`가 GitHub 이슈 본문을 `idea_content[:500]`으로 만들었다. 토론 출력은 ```` ```json ```` 펜스 객체라 이 슬라이스가 블록을 열어둔 채 잘랐고, 그 뒤의 모든 섹션(Auto-Score Results, Decision, Context)이 닫히지 않은 코드 스팬 안에 렌더링됐다. **열린 이슈 12건**이 이 상태이며 그중 7건이 `curated:keep`이다 (#529, #570, #583, #668, #698, #730, #731, #750, #762, #1011, #1252, #2437). 표본이 아니라 열린 이슈 전체를 펜스 개수 홀짝으로 검사해 확정했다. DB의 `summary`/`summary_ko`도 같은 방식으로 잘렸으나 `description`은 항상 온전해 유실된 데이터는 없다. 이제 `_format_idea_summary()`가 JSON을 파싱해 마크다운으로 렌더하고, 실패 시 `_truncate_markdown()`이 문단/줄/문장 경계에서 자르며 열린 펜스를 반드시 닫는다. 두 경로 모두 길이 상한을 지킨다. 기존 이슈 본문은 바뀌지 않으며, 백필하려면 프로덕션 DB가 필요하다.
- **제목에 마크다운이 새지 않는다.** 제목 정리가 `title.replace("#", "")`뿐이라 강조 마커가 그대로 남았다. GitHub는 제목에 마크다운을 렌더하지 않으므로 열린 이슈 27건이 `[IDEA] **Foo**`처럼 별표를 노출하고 있었다. `_clean_issue_title()`이 `*`, `` ` ``, `_`를 제거하고 남은 공백을 정리하며, 이슈 제목을 만드는 4곳 전부에 적용된다. (기존 27건의 제목은 트래커에서 직접 수정했다.)
- **`status == "archived"` 분기가 택소노미 밖 라벨을 만들었다.** 형제 분기 둘은 `Labels` 상수를 쓰는데 이 분기만 raw 문자열 `"archived"`를 붙여, 파이프라인이 재가동되면 레지스트리 밖 라벨이 생성될 상태였다. 처음부터 문서에만 있고 정의된 적 없던 `Labels.STATUS_ARCHIVED = "status:archived"`를 `ALL_LABELS`에 추가하고 사용하도록 수정.
- **`website/src/lib/version.ts`가 0.6.10에 멈춰 있었다.** 파일 자체 주석이 동기화를 지시하고 있음에도 0.6.11과 0.6.12 모두 `pyproject.toml`만 올렸다.
- **EN/KO README 줄 패리티 복원.** 0.6.11이 설명 문단을 영문 4줄·한글 3줄로 넣으면서 1줄이 어긋났다. 한글 문단을 내용 그대로 4줄로 재배치해 두 파일 모두 375줄, 헤딩 줄 번호도 다시 일치한다.

### 문서
- **`docs/labels.md`를 실제 레지스트리 기준으로 다시 씀.** 코드 어디에도 없는 라벨 3개(`status:promoted`, `status:archived`, `source:debate`)를 문서화하고 있었고, 실제로 존재하며 사용 중인 4개(`processed:to-plan`, `curated:keep`, `rejected`, `reject:plan`)는 누락했다. "Setting Up Labels" 블록은 그 없는 3개를 만들고 실제 라벨 대부분을 빠뜨렸으므로, `Labels.ALL_LABELS`에서 생성되는 `ao backlog setup`을 안내하도록 교체.
  - `promote:to-plan`이 "Future / 미구현"으로 분류돼 있었다. 소비자(`find_ideas_to_promote` -> `BacklogOrchestrator.run_cycle`)는 완전히 구현돼 있고 2026-01-04에 마지막으로 정상 동작했다. 없는 것은 스케줄러 엔트리다 — `run_cycle`은 `ao backlog run` / `ao backlog process`에서만 도달 가능하고 어떤 PM2 잡도 호출하지 않는다 (`moss-ao-backlog`은 다른 작업이다).
  - `promote:to-plan`의 **상충하는 두 의미**를 문서화했다. 문서와 이슈 템플릿은 사람의 승인 게이트라고 설명하지만 `scheduler/tasks.py`는 score >= 7.0에 자동으로 붙인다. 이를 정리하지 않고 소비자를 스케줄에 올리면 모든 플랜이 두 번 생성되고 사람 승인 게이트가 사라진다. 임의로 바꾸지 않고 메인테이너 결정 사항으로 남겼다.
  - `promote:to-plan` 이슈 6건에 `status:` 라벨이 없는 이유를 기록했다 — `find_ideas_to_promote()`가 `[type:idea, promote:to-plan]`으로 조회하므로 `status:backlog`를 추가하면 배타적이어야 할 두 큐에 이중 계상된다. 현재 상태가 맞다.

### 정리 (GitHub 트래커, 코드 변경 없음)
- 사용되지 않던 GitHub 기본 라벨 9개 삭제 (`bug`, `documentation`, `duplicate`, `enhancement`, `good first issue`, `help wanted`, `invalid`, `question`, `wontfix`). 이슈 2,868건과 모든 PR에서 사용 0건임을 확인 후 삭제했다. 이제 라벨은 택소노미가 정의한 11개뿐이다.
- #65, #66을 중복으로 닫음: 둘 다 `type:idea` 라벨이 붙었지만 본문은 플랜 #12/#10의 기획 문서이고 제목은 아이디어 #11/#7의 중복인 백필 산출물이다. 원본과 플랜은 모두 열린 상태로 남아 있다.
- 홍보성 코멘트 3건을 스팸으로 접음 (#583, #1252, #2437). minimize는 코멘트를 삭제하지 않으므로 2026-06 keep-set의 "비봇 코멘트 보유" 보호 근거는 그대로다 — 사후 재검증했다.

## [0.6.12] - 2026-08-04

### 수정
- **라우트 등록 순서 때문에 두 개의 API 라우트가 영구히 도달 불가능했음.** Starlette/FastAPI는 라우트를 **등록된 순서대로** 매칭하므로, 같은 접두사의 파라미터 라우트보다 *뒤에* 선언된 리터럴 경로에는 절대 도달할 수 없다:
  - `GET /signals/timeline`이 `GET /signals/{signal_id}`보다 뒤에 등록되어, 모든 요청이 `signal_id="timeline"`으로 바인딩되고 `404 Signal not found`를 반환했다. 그 결과 System 페이지의 신호 타임라인 위젯(`website/src/app/system/page.tsx` → `components/visualization/SignalTimeline.tsx`, `getSignalTimeline()` 경유)은 한 번도 데이터를 렌더링한 적이 없었다.
  - `GET /plans/pending-approval`이 `GET /plans/{plan_id}`보다 뒤에 등록되어, CLAUDE.md에 문서화된 수동 플랜 승인 워크플로우가 동작하지 않았다 (`404 Plan not found: pending-approval`).

  이제 두 리터럴 라우트가 각각의 파라미터 라우트보다 앞에 온다. 핸들러 자체는 변경하지 않았고, 프론트엔드의 `SignalTimelineResponse` 타입은 이미 타임라인 핸들러의 응답 형태와 일치했다.
- **`/adapters`가 `CoingeckoAdapter`를 누락**하여, `signals/aggregator.py`가 실제로 등록하는 11개 어댑터 중 10개만 노출했다. 이제 해당 어댑터도 열거되며, `TRACKED_COINS` 속성이 다른 어댑터들과 동일한 `sources`/`source_count` 계약에 연결된다.
- **API 버전 문자열이 세 갈래로 드리프트**되어 있었다: `FastAPI(version=...)`와 `/health`는 `0.5.0`, `/`는 `0.6.0`, `cli --version`의 근거인 `__init__.py`는 `0.3.0`을 보고했으나 `pyproject.toml`은 `0.6.10`을 선언하고 있었다. 이제 `__version__`이 **소스 트리의 `pyproject.toml`을 먼저** 읽고(설치 메타데이터 → 경고 로그와 함께 `0.0.0+unknown` 순으로 폴백), 세 곳의 API 호출부가 모두 이를 참조한다.
  - 설치 메타데이터만 읽으면 안 되는 이유: `importlib.metadata`는 `pip install` 시점의 스냅샷이라 **버전을 올리는 바로 그 커밋에서 낡은 값이 된다**. 게다가 `ecosystem.config.js`의 모든 PM2 앱은 `.venv/bin/python`을 `PYTHONPATH: './src'`로 띄우므로 실제로 서빙되는 코드는 설치본이 아니라 **작업 트리**다 — 그 venv에 dist-info가 없으면 `/health`가 조용히 `0.0.0+unknown`을 노출하게 된다. 소스 트리를 먼저 읽으면 `git pull` + `pm2 restart`(CLAUDE.md의 문서화된 배포 절차)만으로 버전이 정확해진다.

### 테스트
- `tests/test_api.py::TestLiteralRouteOrdering` 추가 — `/signals/timeline`과 `/plans/pending-approval`이 (단일 리소스 핸들러가 아닌) 의도된 응답 *형태*와 *집계 수치*를 반환하는지, 파라미터 라우트가 여전히 정상 동작하고 알 수 없는 id에 404를 내는지 검증. 또한 등록된 모든 라우트를 순회해 리터럴 경로가 앞선 파라미터 라우트에 가려지면 실패하는 `test_no_literal_route_is_shadowed` 가드를 추가해 이 버그 유형의 재발을 차단. 이 가드는 **HTTP 메서드를 함께 비교**한다 — Starlette은 경로만 맞고 메서드가 다르면 계속 탐색하므로, 겹치는 동사가 없는 두 라우트는 서로를 가리지 않기 때문.
- `TestVersionReporting`(`/health`, `/`, `/openapi.json`, 패키지 버전이 모두 `pyproject.toml`과 일치)과 `TestAdaptersEndpoint`(`/adapters` 목록이 aggregator 등록 집합과 동일해야 함) 추가. `/adapters`는 어댑터 11개 전부에 `health_check()`를 호출하고 그중 다수가 실제 외부 HTTP를 발생시키므로, 두 테스트는 `health_check`를 스텁으로 대체해 테스트 스위트를 hermetic하게 유지한다.

## [0.6.11] - 2026-08-04

### 변경
- **RSS 피드 리스트를 하나로 통합.** 시그널 수집과 트렌드 분석이 서로 다른, 조용히 표류하던 두 리스트를 읽고 있었다: `config.yaml`의 `trends.feeds`(16개)는 트렌드 경로(`trends/feeds.py`)만 사용했고, 실제 시그널 수집은 `adapters/rss.py`의 `DEFAULT_FEEDS`에 하드코딩된 32개를 사용했다 (`signals/aggregator.py`가 `RSSAdapter()`를 `feeds=` 인자 없이 생성하기 때문). 이제 합집합(35개 항목)이 **`config.yaml`의 새 최상위 `feeds:` 섹션**에 있고 두 소비자가 이 하나를 읽는다. 피드 추가·수정·비활성화에 코드 변경이나 재배포가 필요 없다.
  - `RSSAdapter.DEFAULT_FEEDS`는 `RSSAdapter.load_configured_feeds()`와, 설정을 전혀 읽을 수 없을 때만 쓰는 5개짜리 `FALLBACK_FEEDS`로 대체 (사용 시 경고 로그). 구버전 `trends.feeds` 위치도 deprecation 경고와 함께 계속 읽으므로, 로컬 수정된 `config.yaml`을 쓰는 배포도 그대로 동작한다.
  - 피드 항목에 `enabled: false`를 쓸 수 있고, 두 소비자 모두 로드 시점에 걸러내므로 비활성 피드는 fetch 루프까지 가지 않는다.
  - 병합 과정에서 `config.yaml`에만 있던 살아 있는 소스 2개(arXiv AI, The Hacker News)가 추가됐고, 두 리스트가 서로 다른 URL로 담고 있던 호스트 8개를 정리했다. Hacker News는 양쪽이 서로 다른 호스트(`hnrss.org` 미러 vs 공식 `news.ycombinator.com`)로 갖고 있어 공식 쪽만 남겼다. 범위가 다른 경우 주제 특화 피드를 채택 (예: TechCrunch 전체 대신 TechCrunch AI).
- **죽은 피드 4개는 삭제 대신 비활성화**하고 관측된 실패를 주석으로 기록: Chainlink(200이지만 HTML 페이지로 리다이렉트), Polygon(404), Paradigm(525), a16z Crypto(404). 넷 다 하드코딩 리스트에 있어 30분마다 매 시그널 수집에서 실패하고 있었다. 발행처가 제공하는 대체 피드는 없음 (2026-08-04 확인).

### 수정
- **잘못된 형태의 `feeds:` 섹션이 시그널 수집 전체를 죽이지 않도록 강등 처리.** `RSSAdapter`가 `SignalAggregator._default_adapters()` 안에서 생성되기 때문에, 피드 로더에서 난 `AttributeError`가 `SignalAggregator()` 생성 자체를 실패시켰다. 즉 `feeds:`를 플랫 리스트나 스칼라로 쓰면(이제 운영자에게 편집하라고 안내하는 바로 그 파일에서 충분히 나올 수 있는 실수) RSS뿐 아니라 **11개 어댑터 전체**가 30분마다 아무 신호도 수집하지 못했다. 이제 두 소비자 모두 매핑이 아닌 `feeds:`를 경고와 함께 거부하고 fallback으로 강등한다 — 읽을 수 없거나 문법이 깨진 config에 대해 이미 지키고 있던 로더의 계약과 동일하게 맞췄다.
- **`custom_feeds`가 공유 리스트를 변경하던 문제.** `RSSAdapter.__init__`이 `self.feeds = feeds or self.DEFAULT_FEEDS`로 참조를 잡은 뒤 `custom_feeds`를 append해, 클래스 레벨 기본값(또는 호출자의 리스트)을 프로세스 수명 내내 오염시켰다. 이제 append 전에 복사한다.

### 문서
- **CLAUDE.md 정확성 점검** (#1935의 README 점검과 동일한 작업):
  - 프로젝트 구조 트리가 시그널 어댑터를 `signals/adapters/`에 두고 있었으나 실제 위치는 `src/agentic_orchestrator/adapters/`다. 실제 레이아웃으로 수정하고, 문서에 없던 `trends/` 패키지도 추가했다.
  - `rss.py`를 "RSS 피드 (28개 소스)"로 설명했으나 이 숫자는 두 리스트 어느 쪽과도 맞지 않았다.
  - **페르소나 풀 정원과 라운드당 참여 인원의 구분을 명시**했다 (CLAUDE.md·README 양쪽). `personas/catalog.py`는 16/8/10(총 34명) 풀을 정의하고, `config.yaml`의 `debate.normal`은 라운드당 8/4/3명을 돌리며, `multi_stage.py`의 `_select_agents_for_round()`가 매 라운드 성격 균형을 맞춘 부분집합을 뽑는다. 두 숫자 모두 옳지만 한쪽만 적어두어 두 문서가 서로 모순돼 보였다.
- CLAUDE.md에 `## RSS 피드 소스` 섹션 신설 — 단일 소스 계약, 피드별 키, 리스트가 갈라져 있던 배경 정리.

## [0.6.10] - 2026-07-02

### 수정
- **DB가 망가져도 `/status`가 하드 500을 내지 않음** (2026-07 장애: ao.moss.land의 모든 DB 기반 엔드포인트가 500을 반환하는 동안 `/health`만 200 — 프로덕션 SQLite 파일이 유실/비워졌고, `system_status()`가 헬스체크보다 *먼저* 통계 쿼리를 실행해 준비돼 있던 `degraded` 분기에 도달할 수 없었음). 이제 통계 쿼리 자체가 헬스 프로브 역할을 겸함: 실패 시 200과 함께 `status="degraded"`, `components.database.status="unhealthy"`, 0으로 채운 stats를 반환해 moss.land 거버넌스 위젯이 소비하는 `{ stats: { agents_active, ideas_generated, debates_today } }` 계약을 유지 (MosslandOpenDevs/pixel-agent-lab#1, 원인 2).

### 추가
- **기동 시 스키마 자기치유** (`db/connection.py` `ensure_schema()`): API(FastAPI lifespan 훅)와 `backup-db`를 제외한 모든 스케줄러 CLI 명령이 서빙/작업 전에 멱등적인 `create_tables()`(`CREATE TABLE IF NOT EXISTS`)를 실행하며, 동시에 부팅되는 PM2 프로세스들이 CREATE 레이스로 서로를 실패시키지 않도록 짧은 재시도를 포함. SQLite 파일이 유실되거나 비워져도 운영자 개입 전까지 모든 DB 엔드포인트가 "no such table" 500을 내는 대신, 비어 있지만 동작하는 DB로 강등되어 시그널/토론 파이프라인이 스스로 다시 채움. `backup-db`는 의도적으로 제외 — 백업 명령은 스냅샷 대상 DB를 절대 변경하면 안 됨.
- **롤링 로컬 DB 백업** (`db/backup.py`): 5분 주기 헬스 태스크가 약 24시간 간격으로 `data/orchestrator.db`를 `data/backup/`(gitignore 처리됨)에 스냅샷하고 최신 7개를 보관. 리뷰에서 확인된 모든 실패 모드에 대해 강화됨:
  - sqlite3 온라인 백업 API를 **증분 복사**(`pages`/`sleep`)로 사용해 대용량 복사 중에도 동시 writer가 굶지 않음(프로덕션 DB는 WAL 미사용) + 30초 busy timeout.
  - 스냅샷은 `.tmp` 이름으로 쓰고 **`PRAGMA quick_check` 통과 후에만 원자적으로 rename** — 복사 중 비정상 종료나 손상된 원본이 간격 게이트를 막거나 보관 슬롯을 차지하는 쓰레기 파일을 남길 수 없고, 실패한 시도는 하루를 조용히 건너뛰는 대신 다음 5분 틱에 재시도됨.
  - **회귀 인지 프루닝**: 히스토리 테이블(ideas/plans/debate_sessions — 파이프라인이 재생성할 수 없는 것들)이 직전 스냅샷 대비 50% 미만으로 급감하면 새 스냅샷은 기록하되 프루닝을 중단하고 큰 소리로 에러 로그. 이 가드가 없으면 30분 주기 시그널 태스크가 비워진 DB를 자동으로 다시 채워 "meaningful"하게 보이게 만들고, 일일 로테이션이 `keep`일 안에 사고 이전 백업을 전부 파괴함.
  - DB가 없거나, 비었거나, 데이터가 없거나, 무결성 검사에 실패하면 백업을 건너뜀. 수동 실행: `python -m agentic_orchestrator.scheduler backup-db`.

### 테스트
- `tests/test_db_resilience.py` 추가 (30개): /status 강등 + 위젯 계약, lifespan 자기치유(망가진 DB로 기동 포함), 스냅샷/건너뛰기/정리/간격 동작, 최초 백업 경로, 부분 복사 정리 + 다음 틱 재시도, 무결성 실패 폐기, 회귀 인지 프루닝, `ensure_schema` 재시도 시맨틱, 스케줄러 CLI 디스패치 보장(스키마 치유 순서, `backup-db` 읽기 전용 제외, 비정상 종료 코드).

### 운영자 노트
- **DB 유실 후 복원**: 쓰기 프로세스 중지(`pm2 stop moss-ao-signals moss-ao-trends moss-ao-debate moss-ao-backlog`) → 최신 `data/backup/orchestrator-*.db`를 `data/orchestrator.db`로 복사 → 재시작. 백업이 생기기 전에는 복원할 것이 없음 — 파이프라인이 빈 DB를 시간이 지나며 다시 채움.
- 배포 디렉토리를 `git clean -fdx`로 청소할 때 반드시 data 디렉토리를 제외할 것 (`git clean -fdx -e data -e .env`); 프로덕션 DB는 git에 한 번도 커밋된 적이 없음.

---

## [0.6.9] - 2026-06-27

### 추가
- **코드 생성 검증 게이트** (`project/verifier.py`, `project/repair.py`): 생성된 소스를 디스크 기록·커밋 전에 검증하고 자동 수리. 스캐폴드가 파일별 파이프라인 — 결정적 수리 → 검증 → (필요 시) 컴파일 오류를 모델에 되먹이는 LLM 재수리 1회 — 을 Solidity·Python·TypeScript/JavaScript에 대해 실행.
  - **`CodeVerifier`**: Python은 내장 `compile()`(항상 사용 가능); Solidity는 보수적 정적 검사(`pragma` 누락, 잘못된 `.length()` 호출, 중괄호/괄호 불균형으로 절단 감지) + import 없는 컨트랙트에 한해 선택적 `solc`; TS/JS는 선택적 `esbuild` 구문 검사. 툴체인이 없으면 거짓 실패가 아니라 `SKIPPED`로 graceful degrade. 작은 Solidity 토크나이저로 문자열/주석을 오판하지 않음.
  - **`CodeRepairer`**: 생성물에서 실제로 관측된 버그 클래스에 대한 결정적 수리 — SPDX/`pragma` 누락 보강, 잘못된 `.length()` → `.length` 프로퍼티, 제거된 `now` 전역 → `block.timestamp`, OpenZeppelin v5 관용구를 고정된 v4로 정규화(`utils/` → `security/` import, v5 `Ownable(...)` 베이스 호출 제거), 컨트랙트가 OZ를 import하면 `contracts/package.json`에 `@openzeppelin/contracts` 주입. 수리는 문자열 리터럴/주석 바깥에서만 수행.
- **`ready_with_warnings` 프로젝트 상태**: 완전 수리가 안 된 프로젝트는 조용히 `ready`로 두지 않고 `ready_with_warnings`로 표시하며 전달은 절대 차단하지 않음. 파일별 검증 요약은 `Project.extra_metadata["verification"]`에, 한 줄 요약은 `generation_log`와 `.moss-project.json`에 기록되고, 프로젝트 UI(배지 색상 + 상세 모달의 "Code Verification" 패널)에 노출.

### 수정
- **LLM 경로 컨트랙트에 Hardhat 툴체인 누락**: `generate_smart_contracts_full()`이 `.sol`(과 Hardhat을 전제한 deploy 스크립트·테스트)만 내보내고 `contracts/package.json`·`hardhat.config.ts`는 내보내지 않아 `hardhat compile`이 import를 해석할 수 없었음. 둘 다 내보내며 `@openzeppelin/contracts`를 고정.
- **Hardhat 템플릿** (`project/templates.py`, `project/generator.py`의 폴백 컨트랙트): 컨트랙트 `package.json` 템플릿이 `@openzeppelin/contracts@^4.9.6`을 선언하고, 폴백 `Main` 컨트랙트가 OZ v4 무인자 `Ownable` 생성자를 사용(이전엔 v4 import 경로와 v5 `Ownable(msg.sender)` 호출이 섞여 단일 OZ 버전으로 컴파일 불가).

### 테스트
- `tests/test_project_verifier.py`, `tests/test_project_repair.py`, `tests/test_project_verification_gate.py` 추가(신규 34개) — 검증기, 결정적 수리기, 의존성 주입, 스캐폴드 게이트의 결정적/LLM 재수리 경로 커버.

---

## [0.6.8] - 2026-04-30

### 보안
- **소스 파일에 남아있던 Tailscale IP 제거**: `e0a4f4e` 가 `ecosystem.config.js` 의 내부 Ollama IP 를 제거했지만, `ollama.py` 의 `OllamaConfig.base_url` 기본값, `os.getenv("OLLAMA_HOST", ...)` fallback, 코멘트, 그리고 `hierarchy.py` 의 코멘트에 동일 IP 가 남아 있었음. 4곳 모두 `localhost`/일반 표현으로 교체 → 공개 레포에서 내부 네트워크 토폴로지가 더 이상 노출되지 않음. (커밋 `8e2c9c2`)

### 수정
- **스케줄러가 다시 `OLLAMA_HOST` 를 인식**: `e0a4f4e` 보안 정리 이후 PM2 스케줄러 (debate / trends / backlog) 가 셸에서 `OLLAMA_HOST` 가 export 되어야만 정상 작동했고, 그러지 못한 경우 `localhost:11434` 로 폴백되어 모든 모델 호출이 HTTP 404 를 반환 → planning 페이즈가 17자짜리 빈 플랜을 만들어내는 증상. `ecosystem.config.js` 가 `env:` 블록 평가 전에 `.env` 를 직접 파싱해 `process.env` 에 주입하도록 인라인 파서 추가. 새 의존성 (`dotenv` 패키지) 도입하지 않음. (커밋 `48cf50f`)

### 추가
- **로컬 최상위 플래너로 `qwen2.5:14b` 추가**: 원격 Ollama 서버에 풀 후 `LLMHierarchy.LOCAL_MODELS` 에 `tier=FREE` 로 등록. `TASK_MODEL_MAP` 의 `final_plan`, `quality_check`, `technical_review`, `moderation`, `final_decision` 에 1순위로 매핑하고 `qwen3.5:9b` 를 자동 fallback 으로 둠. 발산/번역/분류 단계는 변경 없음 (해당 작업은 모델 크기보다 다양성이 중요). (커밋 `a8b3aea`)

### 운영 노트
- `.env` (gitignored) 에 `OLLAMA_HOST=http://<원격-호스트>:11434` 설정 필수. 미설정 시 모든 Ollama 호출이 `localhost` 로 빠짐.
- `qwen2.5:14b` (~9GB) 가 원격 서버에 존재해야 함. `curl -X POST $OLLAMA_HOST/api/pull -d '{"name":"qwen2.5:14b"}'` 로 풀 가능.

---

## [0.6.7] - 2026-04-13

### 보안
- **변경 엔드포인트 인증 추가**: `POST /plans/{id}/approve`와 `POST /plans/{id}/generate-project`는 이제 `MOSS_API_KEY` 환경변수와 일치하는 `X-API-Key` 헤더를 요구합니다. 키 미설정 시 fail-closed (HTTP 503).
- **CORS 강화**: `allow_origins=["*"] + allow_credentials=True` 조합을 `MOSS_CORS_ORIGINS` 환경변수 화이트리스트로 교체 (기본값: `https://ao.moss.land,http://localhost:3000,http://127.0.0.1:3000`). 메서드/헤더도 실제 사용되는 것만 허용.
- **Generate Project 버튼용 서버사이드 프록시**: `website/src/app/proxy/...` 아래에 `/proxy/plans/[id]/generate-project`, `/proxy/plans/[id]/approve` Next.js route handler 추가. 브라우저는 프록시를 호출하고, 프록시가 서버 측에서 API 키를 주입. **API 키는 브라우저에 절대 노출되지 않음.**
- **프로젝트 생성기 경로 탐색/심볼릭 링크 방어** (`project/templates.py`, `project/scaffold.py`): LLM이 출력한 파일 경로를 새 `_safe_relative_path()` 헬퍼로 검증 — `..`, 절대 경로, 제어 문자, Windows 드라이브 문자, 백슬래시 거부. resolve 후 프로젝트 루트 prefix 재검증, 부모 디렉토리/파일 경로의 symlink 검사. 프로젝트 이름 슬러그화는 `slugify_project_name()`으로 통합.
- **`.gitignore` 강화**: `data/orchestrator.db`, SQLite WAL/journal/SHM 형제 파일, `data/backup/`, `data/jobs.json`을 명시적으로 ignore 처리 (기존: 단순히 추적 안 됨에 의존).

### 변경됨
- 90일 보존 정책에 따라 `data/trends/2026/01/`의 트렌드 스냅샷 15개 제거.
- `.env.example`과 `website/.env.local`에 새 환경변수(`MOSS_API_KEY`, `MOSS_CORS_ORIGINS`, `MOSS_BACKEND_URL`) 안내.

---

## [0.6.6] - 2026-02-01

### 추가됨
- **Threads 어댑터**: Meta Threads 시그널 수집 어댑터 (`threads.py`) — 공개 프로필 페이지에서 내장 JSON을 추출하여 추적 계정(`@choi.openai`, `@unclejobs.ai`, `@feelfree_ai`)의 게시물 수집 (httpx 사용, 외부 라이브러리 불필요)
- Threads 어댑터를 aggregator, API `/adapters` 엔드포인트, 어댑터 exports에 등록

---

## [0.6.5] - 2026-02-01

### 수정됨

#### 백엔드 안정성 및 성능 (시스템 점검)
- **Ollama 쓰로틀 락 병목 (H3)**: `_wait_for_throttle`에서 `asyncio.sleep()` 중 락 해제, 다수 에이전트 동시 LLM 요청 시 직렬화 방지
- **토론 타임아웃 (H4)**: 프로덕션 모드에서 무한 실행 방지를 위한 45분 전체 타임아웃 (`DEBATE_TIMEOUT_SECONDS`) 추가
- **API 에러 응답 일관성 (H5)**: dict 기반 에러 응답(`{"error": "..."}`)을 `HTTPException(status_code=404)`로 통일 (토론 상세, 아이디어 상세, 아이디어 계보, 플랜 상세)
- **중복 프로젝트 생성 방지 (M1)**: `_create_project_record()`에 중복 체크 추가 - 동일 Plan에 "generating" 또는 "ready" 상태 프로젝트가 있으면 기존 ID 반환
- **Job 상태 영속화 (M2)**: 프로젝트 생성 작업 상태가 `data/project_jobs.json`에 저장되어 서버 재시작 시에도 유지
- **Plan 상세에 `title_ko` 누락 (M3)**: `/plans/{id}` 응답에 `title_ko`, `final_plan_ko` 필드 추가
- **Signal 페이지네이션 (M5)**: Python 슬라이싱을 SQL `LIMIT/OFFSET`으로 교체, `count_recent_filtered()` 추가
- **토론 페이지네이션**: debates 엔드포인트에서 SQL 레벨 페이지네이션 적용 (`get_all_sessions()`)
- **LLM Fallback 무한 루프 (L2)**: fallback도 실패 시 즉시 예외 발생하도록 try/except 추가
- **점수 기본값 5.0 문제 (L3)**: 점수 추출 실패 시 임의 5.0 할당 대신 경고 로깅 후 스킵

### 변경됨
- **config test_mode 통일 (H2)**: `debate.test_mode: false`로 설정하여 `throttling.test_mode: false`와 일치 (프로덕션 모드)
- **print → logger (L1)**: `ollama.py`, `router.py`, `aggregator.py`의 모든 `print()` 호출을 `logger.error()`/`logger.info()`로 교체

---

## [0.6.4] - 2026-01-25

### 추가됨

#### 외부 링크 접근을 위한 동적 상세 페이지
- **직접 URL 접근**: 외부 링크가 전용 상세 페이지로 연결
  - `/signals/{id}` - 시그널 상세 페이지
  - `/ideas/{id}` - 아이디어 상세 페이지
  - `/plans/{id}` - 플랜 상세 페이지
  - `/projects/{id}` - 프로젝트 상세 페이지
- **SEO 최적화 메타데이터**: 링크 공유를 위한 Open Graph 및 Twitter 카드 지원
- **새 백엔드 엔드포인트**: `GET /signals/{signal_id}` 단일 시그널 조회
- **공유 레이아웃 컴포넌트**: 네비게이션, 로딩/에러 상태가 포함된 `DetailPageLayout`
- **다국어 지원**: 상세 페이지에 EN/KO 로컬라이제이션 완전 지원

---

## [0.6.3] - 2026-01-25

### 추가됨

#### 프로덕션 수준 코드 생성
- **향상된 Plan 파서**: 포괄적인 추출을 위한 Deep LLM 파싱
  - 새 데이터클래스: `DataEntity`, `ExternalService`, `UIComponent`, `SmartContractSpec`
  - 상세 엔티티, 서비스, 컴포넌트 추출을 위한 `parse_deep_with_llm()`
  - 외부 서비스 탐지 (Twitter API, Coingecko, Etherscan, WebSocket 등)
- **풀 프로젝트 제너레이터**: 스캐폴드 대신 프로덕션 레디 코드
  - `generate_full_project()` - 고품질 생성을 위한 메인 진입점
  - 비즈니스 로직이 포함된 완전한 FastAPI/Express 백엔드
  - 모든 페이지와 컴포넌트가 포함된 완전한 Next.js/React 프론트엔드
  - Hardhat 테스트 프레임워크가 포함된 Solidity 스마트 컨트랙트
  - 외부 서비스 통합 레이어
  - 데이터베이스 스키마 및 마이그레이션
  - Docker 설정

#### 우선순위 기반 프로젝트 생성
- **고우선순위 Plan 자동 생성**: 점수 >= 8.0
  - Plan 자동 승인 및 프로젝트 생성 트리거
  - `config.yaml`에서 임계값 설정 가능 (`project.auto_generate.min_score`)
- **저우선순위 Plan 수동 승인**: 점수 < 8.0
  - "draft" 상태로 Plan 생성
  - 프로젝트 생성 전 수동 승인 필요

#### 수동 제어를 위한 새 API 엔드포인트
- `POST /plans/{plan_id}/approve` - Draft plan 수동 승인
  - 즉시 프로젝트 생성 트리거 옵션 (`generate_project=true`)
  - 사용자가 어떤 낮은 점수 Plan을 개발할지 제어 가능
- `GET /plans/pending-approval` - 수동 승인 대기 중인 draft plan 목록
  - 결정 컨텍스트를 위한 아이디어 점수 표시

### 변경됨
- 커밋 메시지가 "scaffold"에서 "production-quality code"로 변경
- 프로젝트 생성 파이프라인이 이제 완전한, 실행 가능한 코드 생성

---

## [0.6.2] - 2026-01-25

### 추가됨

#### 파이프라인 프로젝트 스테이지
- **파이프라인 모달 지원**: 파이프라인 상태 모달에서 Projects 스테이지 완전 지원
  - 상태 배지와 함께 프로젝트 가져오기 및 표시
  - "View All Projects" 버튼으로 `/projects` 페이지 이동
  - 도움말이 있는 빈 상태 표시
- **GitHub에서 코드 보기 버튼**: ProjectDetail 모달에 새 버튼 추가
  - 프로젝트 코드 디렉토리로 직접 링크: `github.com/.../tree/main/projects/{project-name}`
  - Issue 링크와 분리하여 명확하게 구분

#### GitHub 자동 푸시
- **자동 Git 커밋/푸시**: 생성된 프로젝트가 자동으로 커밋 및 푸시됨
  - 스캐폴드 생성 후 자동으로 `git add`, `git commit`, `git push` 실행
  - 커밋 메시지: `feat: auto-generate project scaffold for {project-name}`
  - 푸시 실패 시 프로젝트 생성은 차단되지 않음 (경고 로그만 출력)

### 수정됨
- **PipelineDetail Projects 스테이지**: Projects 클릭 시 "#" 텍스트만 표시되는 문제 수정
  - 데이터 가져오기에 `projects` stageId 처리 추가
  - 적절한 설명, 빈 상태 이모지, 네비게이션 추가

---

## [0.6.1] - 2026-01-25

### 추가됨

#### Projects UI 통합
- **프로젝트 페이지**: 상태 필터링(전체/완료/생성 중/오류)이 있는 새 `/projects` 페이지
  - 기술 스택 배지 (프론트엔드/백엔드/블록체인)
  - 디렉토리 경로 표시
  - 생성된 파일 수
  - 클릭하여 프로젝트 상세 모달 열기
- **대시보드 통합**: 최근 5개 프로젝트를 보여주는 "Recent Projects" 섹션
  - `/projects` 페이지 직접 링크
  - 상태 표시기 및 기술 스택 표시
- **아이디어 페이지 프로젝트 탭**: 빠른 접근을 위해 아이디어 페이지에 프로젝트 섹션 추가

### 수정됨
- **API 클라이언트 타임아웃**: 네트워크 지연 처리를 위해 타임아웃을 3초에서 10초로 증가
  - "Using mock stats/pipeline due to API error" 경고 해결
  - 느린 연결에서 조기 요청 중단 방지
- **Projects 테이블 생성**: `/projects` 엔드포인트 500 오류 수정
  - 데이터베이스에 누락된 `projects` 테이블 생성
  - 다른 모델과 함께 테이블 자동 생성

### 기술 사항
- 재사용 가능한 프로젝트 목록 표시를 위한 `ProjectsSection` 컴포넌트 추가
- `ApiClient`에 10초 타임아웃 업데이트 (AbortController)
- 데이터베이스 마이그레이션으로 `projects` 테이블 존재 보장

---

## [0.6.0] "Project Generator" - 2026-01-25

### 추가됨

#### Plan → Project 자동 생성
- **프로젝트 스캐폴드 모듈**: 승인된 Plan에서 자동 프로젝트 생성을 위한 새 `project/` 패키지
  - `parser.py` - Plan 마크다운을 구조화된 데이터로 파싱 (TechStack, APIEndpoint, ProjectTask)
  - `templates.py` - 기술 스택 템플릿 (Next.js, React, Vue, FastAPI, Express, Hardhat, Anchor)
  - `generator.py` - 작업별 모델 라우팅이 있는 LLM 기반 코드 생성
  - `scaffold.py` - 전체 프로젝트 생성 파이프라인 오케스트레이션
- **작업별 LLM 모델**: 다른 작업에 다른 모델 사용
  - `glm-4.7-flash` - 빠른 Plan 파싱 및 구조 추출
  - `qwen2.5:32b` - 메인 코드 생성 (컴포넌트, API, 모델)
  - `llama3.3:70b` - 복잡한 아키텍처 설계
  - `phi4:14b` - 간단한 작업 및 폴백
- **하이브리드 트리거 시스템**:
  - **자동 생성**: 점수 ≥ 8.0인 Plan은 자동으로 프로젝트 생성
  - **수동 버튼**: 낮은 점수의 Plan은 UI에서 생성 트리거 가능
- **데이터베이스 스키마**: `projects` 테이블 추가
  - `plan_id`, `name`, `directory_path`, `tech_stack` (JSON), `status`, `files_generated`
- **프로젝트 리포지토리**: 프로젝트를 위한 전체 CRUD 작업

#### 새 API 엔드포인트
- `POST /plans/{plan_id}/generate-project` - 비동기 프로젝트 생성 트리거
- `GET /plans/{plan_id}/project` - 특정 Plan의 프로젝트 조회
- `GET /projects` - 생성된 모든 프로젝트 목록
- `GET /projects/{project_id}` - 프로젝트 상세
- `GET /jobs/{job_id}` - 비동기 작업 상태 확인

#### 프론트엔드 업데이트
- **Generate Project 버튼**: 승인된 Plan을 위해 `PlanDetail.tsx`에 추가
- **프로젝트 상태 표시**: 생성 중 스피너, 준비 완료 상태의 기술 스택 배지, 오류 상태의 재시도 버튼
- **작업 폴링**: 생성 중 자동 상태 폴링
- **API 클라이언트 메서드**: `generateProject()`, `getProjects()`, `getProjectDetail()`, `getJobStatus()`, `getPlanProject()`

### 변경됨
- 스케줄러가 토론 완료 후 프로젝트 자동 생성 통합
- Plan 생성 시 `final_plan` 및 `final_plan_ko` 콘텐츠를 올바르게 저장
- 파이프라인 흐름 확장: Ideas → Plans → Projects (점수 ≥ 8.0인 경우)

### 설정
`config.yaml`에 새 `project` 섹션:
```yaml
project:
  auto_generate:
    enabled: true
    min_score: 8.0
    max_concurrent: 1
  llm:
    parsing: "glm-4.7-flash"
    code_generation: "qwen2.5:32b"
    architecture: "llama3.3:70b"
    fallback: "phi4:14b"
  output_dir: "projects"
```

### 기술 사항
- `ProjectScaffold`, `ProjectCodeGenerator`, `PlanParser`, `TemplateManager` 클래스 추가
- 데이터베이스 레이어에 `Project` 모델 및 `ProjectRepository` 추가
- 스케줄러에 `_auto_generate_project()` 및 `_load_project_config()` 추가
- `_auto_score_and_save_ideas()`가 프로젝트 생성을 위해 `final_plan_content` 전달하도록 수정
- `ApiProject`, `GenerateProjectResponse`, `ProjectJobStatus` TypeScript 타입 추가

---

## [0.5.1] "Bilingual" - 2026-01-24

### 추가됨

#### 이중 언어 콘텐츠 지원 (EN/KO)
- **양방향 번역**: ContentTranslator가 소스 언어를 감지하고 자동 번역
  - 한글 콘텐츠 → 영어 (메인 필드) + 한글 (`*_ko` 필드)
  - 영어 콘텐츠 → 영어 (메인 필드) + 한글 번역 (`*_ko` 필드)
- **데이터베이스 스키마**: Ideas와 Plans에 한글 필드 추가
  - `Idea`: `title_ko`, `summary_ko`, `description_ko`
  - `Plan`: `title_ko`, `final_plan_ko`
- **프론트엔드 로컬라이제이션**: UI가 EN/KO 토글에 따라 모든 콘텐츠 표시
  - 아이디어 목록, 상세 모달
  - 플랜 목록, 상세 모달
  - 트렌드 목록, 상세 모달
- **마이그레이션 스크립트**: 기존 데이터를 번역으로 채우는 `migrate_bilingual.py`
- **IdeaContent 컴포넌트**: 구조화된 JSON 아이디어 표시:
  - 색상 테두리가 있는 핵심 분석
  - 시각적 인디케이터가 있는 기회/리스크 그리드
  - 기능 목록과 기술 스택 배지가 있는 제안
  - 로드맵 타임라인
  - 목표 지표가 있는 KPI

### 수정됨
- **TrendHeatmap 크기**: 셀 높이를 `aspect-square`에서 `h-6`으로 축소
- **AdapterDetailModal**: 첫 오픈 시 빈 모달 수정 - 첫 번째 어댑터 자동 선택
- **트렌드 분석**: LLM 프롬프트를 영어 전용으로 변경 (한글은 번역으로 제공)
- **파이프라인 모달**: signals 및 trends 스테이지의 VIEW ALL 버튼 수정
- **날짜 로케일 표시**: EN 로케일에서 한국어 날짜 표시 문제 수정
  - `date.ts`에 `toBrowserLocale()` 헬퍼 추가 (en→en-US, ko→ko-KR)
  - 기본 로케일을 'ko-KR'에서 'en'으로 변경
  - 모든 날짜 포맷 함수가 사용자 로케일 준수
- **토론 JSON 콘텐츠**: 토론 모달에서 원시 JSON 표시 문제 수정
  - JSON 파싱 및 읽기 쉬운 필드 추출을 위한 `extractReadableContent()` 헬퍼 추가
  - LiveDebateViewer, DebateConversation, DebateTimeline 컴포넌트에 적용
- **마크다운 렌더링**: 토론 메시지에 마크다운 지원 추가
  - `marked` 라이브러리를 사용한 `MarkdownContent` 컴포넌트 생성
  - `**bold**`는 시안 색상, `*italic*`은 보라 색상으로 렌더링
  - 리스트, 코드 블록, 헤더, 인용문 스타일 적용

### 기술 사항
- `ContentTranslator` 클래스 추가: `ensure_bilingual()`, `translate_to_english()`, `translate_to_korean()` 메서드
- 한글/영어 감지를 위한 `_detect_language()` 헬퍼 추가
- `_auto_score_and_save_ideas()`를 양방향 번역 사용하도록 업데이트
- 프론트엔드 컴포넌트에 `getLocalizedText()` 헬퍼 추가
- 구조화된 JSON 파싱 및 표시를 위한 `IdeaContent.tsx` 컴포넌트 추가
- 성능을 위해 시그널 번역 비활성화 (시그널은 영어 전용)

---

## [0.5.0] - 2026-01-24

### 추가됨

#### 창의성 프레임워크 강화 (Phase 1)
- **SCAMPER 창의성 프롬프트**: 발산 단계에서 구조화된 SCAMPER 기법 사용
  - 라운드 1: 대체 & 결합 (구성요소 교체, 개념 병합)
  - 라운드 2: 적용 & 수정 (타 산업 영감, 규모 변경)
  - 라운드 3: 전용, 제거 & 역발상 (역설적 사고)
- **측면사고 프롬프트**: 라운드별 교차 적용되는 창의성 기법
  - Blue Sky Thinking (제약 없는 상상)
  - Paradox Approach (역문제 해결)
  - Cross-Domain Innovation (타 산업 패턴 차용)
- **온도 상향**: 발산 단계 온도를 0.95로 상향 (기존 0.9)하여 더 창의적인 출력 유도

#### Coingecko 시장 어댑터
- **트렌딩 코인**: 실시간 검색 트렌드 감지
- **상위 변동종목**: 상위 5개 상승/하락 종목 (24시간, >10% 변동 임계값)
- **거래량 급등**: 비정상 거래 활동 감지 (거래량 > 시가총액의 50%)
- **글로벌 시장 통계**: 전체 시가총액 변동, BTC 도미넌스 알림
- **추적 코인**: MOC (Mossland) 포함 16개 특정 코인

#### 시그널 시간 감쇠
- **신선도 가중치**: 시그널 점수가 경과 시간에 따라 감쇠
  - 0-1시간: 100% 가중치
  - 1-6시간: 90% 가중치
  - 6-12시간: 80% 가중치
  - 12-24시간: 60% 가중치
  - 24-48시간: 40% 가중치
  - 48시간+: 20% 가중치
- **감쇠 로깅**: 분석 주기별 감쇠 분포 디버그 정보 표시

#### 대시보드 UX 개선
- **스켈레톤 로더**: 트렌드 페이지와 아이디어 페이지에 적절한 로딩 스켈레톤 적용
  - 점수, 제목, 키워드 플레이스홀더가 있는 트렌드 카드
  - 스테이지 인디케이터가 있는 파이프라인 뷰
  - 배지와 콘텐츠 플레이스홀더가 있는 리스트 아이템

### 변경됨
- 시그널 애그리게이터에 Coingecko 어댑터 기본 포함
- 트렌드 분석 시 시그널 처리 전 시간 감쇠 적용

### 기술 사항
- `DebateProtocol`에 `SCAMPER_TECHNIQUES`, `LATERAL_THINKING` 딕셔너리 추가
- `DebateProtocol`에 `get_creativity_technique()` 메서드 추가
- `CoingeckoAdapter` 클래스 추가 (trending, movers, global stats, tracked coins 메서드)
- 스케줄러에 `_calculate_time_decay()`, `_apply_time_decay_to_signals()` 함수 추가
- `TrendSkeleton`, `PipelineSkeleton`, `ListItemSkeleton`, `ListSkeleton` React 컴포넌트 추가

---

## [0.4.2] - 2026-01-24

### 추가됨

#### 아이디어 창의성 및 다양성 향상
- **다양성 인식 에이전트 선택**: 성격 축 기반 균형 선택으로 각 토론 라운드에서 다양한 에이전트 타입 보장
- **도전자 역할 보장**: 집단사고 방지를 위해 각 라운드에 최소 1명의 도전자 성격 에이전트 포함
- **아이디어 유사도 피드백**: 아이디어 생성 시 Jaccard 유사도 점수와 차별화 힌트 제공
- **참신성 가중치 강화**: 수렴 단계에서 참신성 가중치를 30%로 상향 (기존 20%, 가장 중요한 기준)

#### 시그널 품질 향상
- **콘텐츠 검증 레이어**: 최소 길이, 언어 (한국어/영어), 스팸 패턴으로 시그널 필터링
- **의미론적 중복 제거**: Jaccard 유사도 기반 중복 제거로 다른 소스의 유사 콘텐츠 필터링
- **참여도 임계값**: 소셜 어댑터에서 저참여 게시물 필터링 (Reddit: 10+ 점수, 3+ 댓글; Farcaster: 3+ 좋아요 또는 1+ 리캐스트)
- **감성 분석**: 키워드 기반 감성 감지 (긍정/부정/중립)를 시그널 점수에 통합

### 변경됨
- 시그널 중복 제거가 3단계 접근 방식 사용: 해시 중복 제거 → 콘텐츠 검증 → 의미론적 중복 제거
- 수렴 평가 기준이 명시적 가중치 점수 공식으로 재구성됨
- Twitter API 검색이 참여도 메트릭으로 트윗 필터링

### 기술 사항
- `MultiStageDebate`에 `_select_agents_with_diversity()`, `_ensure_challenger_presence()` 메서드 추가
- 차별화 힌트를 위한 `_calculate_idea_similarity()`, `_get_similarity_feedback()` 메서드 추가
- `SignalAggregator`에 `_validate_signal_content()`, `_is_semantic_duplicate()` 메서드 추가
- `SignalScorer`에 `_analyze_sentiment()`, `_score_sentiment()` 메서드 추가
- 소셜 어댑터들에 `_meets_engagement_threshold()` 메서드 추가

---

## [0.4.1] - 2026-01-24

### 추가됨

#### 시그널 어댑터 확장 (총 9개 어댑터)
- **Twitter/X 어댑터**: 10개 Nitter 인스턴스 풀, 20개 이상 추적 계정
- **Discord 어댑터**: Bot API 및 웹훅 지원, 7개 추적 서버
- **Lens Protocol 어댑터**: GraphQL API, 10개 추적 프로필
- **Farcaster 어댑터**: Neynar API, 10개 추적 사용자 및 채널
- **온체인 확장**: DEX 거래량, 고래 알림, 스테이블코인 흐름 (DefiLlama)

#### 아이디어 품질 향상
- **JSON 출력 포맷**: 더 나은 파싱을 위한 구조화된 LLM 응답
- **콘텐츠 검증**: 최소 글자 수 요구 필수 섹션
- **제목 품질 점수**: 길이, 기술 키워드, Mossland 관련성 기반 0-10 점수

#### 대시보드 UX 개선
- **어댑터 상세 모달**: signals.conf 클릭 시 건강 상태 포함 상세 어댑터 정보 표시
- **스켈레톤 로딩**: 활동 피드 로딩 중 스켈레톤 애니메이션 표시
- **실제 활동 데이터**: `/activity` API가 목업 대신 실제 DB 데이터 반환

#### 새 API 엔드포인트
- `GET /adapters` - 상태, 소스, 건강 정보가 포함된 모든 시그널 어댑터 목록

### 변경됨
- 활동 피드가 더 이상 목업 데이터를 사용하지 않음; 실제 타임스탬프 (HH:MM:SS 형식) 표시
- 대시보드가 스켈레톤 로딩 상태와 함께 활동 데이터 로드

### 기술 사항
- `AdapterInfo` 타입 및 `fetchAdapters()` API 클라이언트 메서드 추가
- `ActivityFeed` 컴포넌트에 `isLoading` prop 추가

---

## [0.4.0] "Signal Storm" - 2026-01-22

### 추가됨

#### 멀티 스테이지 토론 시스템 (34 에이전트)
- **3단계 토론**: 발산 (12 에이전트) → 수렴 (12 에이전트) → 기획 (10 에이전트)
- **4축 성격 시스템**: 창의성, 분석력, 리스크 허용도, 협업 (0-10 척도)
- **토론 프로토콜**: `debate/protocol.py` - 단계, 메시지 타입, 설정
- **멀티 스테이지 오케스트레이션**: `debate/multi_stage.py` - 완전한 토론 흐름 관리

#### 다양한 시그널 소스 (5개 어댑터)
- **RSS 어댑터**: AI, Crypto, Finance, Security, Dev 5개 카테고리의 17개 피드
- **GitHub Events 어댑터**: 저장소 활동, 트렌딩 프로젝트, 이슈/PR 분석
- **온체인 어댑터**: MOC 토큰 트랜잭션, 스마트 컨트랙트 이벤트, DeFi 메트릭
- **소셜 미디어 어댑터**: X (트위터) 멘션, 커뮤니티 감성 분석
- **News API 어댑터**: 실시간 뉴스 집계, 키워드 기반 필터링

#### 하이브리드 LLM 라우터
- **로컬 모델**: Ollama 통합 (Qwen 32B, Llama 3, Mistral)
- **클라우드 API**: Claude, GPT-4, Gemini 폴백
- **지능형 라우팅**: 로컬과 클라우드 간 자동 폴백
- **예산 관리**: 비용 추적 및 제한

#### PM2 프로세스 관리
- **6개 서비스**: signals (30분), debate (6시간), backlog (매일), web, api, health (5분)
- **스케줄러 모듈**: `scheduler/tasks.py` - 비동기 태스크 구현
- **CLI 진입점**: `scheduler/__main__.py` - 커맨드 라인 인터페이스
- **생태계 설정**: `ecosystem.config.js` - PM2 설정

#### FastAPI 백엔드
- **REST API**: `/health`, `/status`, `/signals`, `/debates`, `/agents`, `/docs`
- **API 모듈**: `api/main.py` - FastAPI 애플리케이션
- **포트 3001**: 웹 대시보드와 분리

#### CLI 스타일 웹 인터페이스
- **레트로 터미널 테마**: JetBrains Mono 폰트, 스캔라인, 글로우 효과
- **터미널 컴포넌트**: `TerminalWindow.tsx`, 상태 표시기
- **에이전트 페이지**: `/agents` - 34개 에이전트 페르소나 표시
- **모바일 반응형**: 모든 화면 크기에 적응

### 변경됨

- CLI/터미널 미학으로 대시보드 재설계
- `$` 프롬프트 스타일로 네비게이션 업데이트
- 버전 "Signal Storm"으로 푸터 업데이트
- GitHub Actions 스케줄링을 PM2로 대체

### 제거됨

- `.github/workflows/backlog.yml` - PM2 moss-ao-backlog으로 대체
- `.github/workflows/orchestrator.yml` - PM2 moss-ao-debate으로 대체

### 기술 세부사항

- API 서버에 Python 3.12 필요
- 가상환경 설정: `.venv/`
- 충돌 방지를 위해 서비스 이름에 `moss-ao-` 접두사 사용

## [0.4.0] - 2026-01-04

### 추가됨

#### PLAN 생성을 위한 멀티 에이전트 토론 시스템
- **4개 토론 역할**: 창업자, VC (a16z/Sequoia 수준), Accelerator (YC/Techstars 수준), 창업가 친구
- **3개 AI 프로바이더**: Claude, ChatGPT, Gemini가 매 라운드 역할을 순환하며 다양한 관점 제공
- **역할 순환**: 각 라운드마다 다른 AI가 다른 역할 담당
- **조기 종료**: 창업자가 "충분히 개선됨" 판단 시 또는 최대 5라운드에서 토론 종료
- **토론 기록**: 전체 토론 히스토리가 접기/펼치기 가능한 GitHub 댓글로 저장

#### 토론 모듈 (`src/agentic_orchestrator/debate/`)
- `roles.py` - 이중 언어 프롬프트 (영어 + 한국어)가 포함된 역할 정의
- `moderator.py` - 라운드 순환 매트릭스 및 종료 로직
- `debate_session.py` - 전체 토론 세션 오케스트레이션
- `discussion_record.py` - GitHub 댓글 포맷팅

#### Plan 거부 워크플로우
- **`reject:plan` 라벨**: PLAN을 거부하고 원본 아이디어에서 재생성
- **`ao backlog reject <plan_number>`**: 계획 거부를 위한 CLI 명령어
- **자동 리셋**: 거부된 plan이 닫히고, 원본 아이디어에 `promote:to-plan` 복원

#### 이중 언어 지원
- 모든 토론 프롬프트가 영어로 작성되고 한국어 번역 요청 포함
- 토론 기록은 "English / 한국어" 형식으로 표시
- 기획서 추출에 `[PLAN_START]`/`[PLAN_END]` 마커 사용으로 신뢰성 향상

### 변경됨

- PlanGenerator가 3개 프로바이더 모두 사용 가능 시 멀티 에이전트 토론 사용
- 프로바이더 불가 시 단일 에이전트 생성으로 폴백
- `run_cycle()`에서 거부 처리가 프로모션 처리 전에 실행
- `_find_existing_plan_for_idea()`가 열린 이슈만 검색 (닫힌/거부된 이슈 무시)

### 설정

`config.yaml`에 새 `debate` 섹션:
```yaml
debate:
  enabled: true
  max_rounds: 5
  min_rounds: 1
  require_all_approval: false
```

## [0.3.0] - 2026-01-04

### 추가됨

#### 트렌드 기반 아이디어 생성
- **RSS 피드 통합**: AI, Crypto, Finance, Security, Dev 5개 카테고리의 17개 RSS 피드에서 기사 수집
- **트렌드 분석**: Claude를 사용하여 뉴스 기사에서 트렌딩 토픽 식별
- **다중 기간 분석**: 24시간, 1주, 1개월 기간에 걸쳐 트렌드 분석
- **트렌드 기반 아이디어**: 현재 트렌드를 기반으로 Web3 마이크로 서비스 아이디어 생성
- **트렌드 저장소**: YAML frontmatter가 포함된 Markdown 파일로 트렌드 분석 결과 저장

#### 새 트렌드 모듈
- `FeedFetcher` - feedparser를 사용한 RSS/Atom 피드 파싱
- `TrendAnalyzer` - Claude를 사용한 LLM 기반 트렌드 추출
- `TrendStorage` - `data/trends/YYYY/MM/`에 Markdown 파일 저장
- `TrendBasedIdeaGenerator` - 트렌딩 토픽에서 아이디어 생성

#### 새 라벨
- `source:trend` - 트렌드 분석에서 생성된 아이디어 표시

#### 새 CLI 명령어
- `ao backlog analyze-trends` - RSS 피드 수집 및 분석
- `ao backlog generate-trends` - 트렌드 기반 아이디어 생성
- `ao backlog trends-status` - 트렌드 분석 이력 표시

#### CLI 업데이트
- `ao backlog run`에 `--trend-ideas` 및 `--analyze-trends` 옵션 추가
- `ao backlog status`에서 트렌드 기반 아이디어 수 표시

#### GitHub Actions
- 스케줄을 매일 오전 8시 KST (23:00 UTC)로 변경
- 새 `run-with-trends` 명령 (기본 일일 실행)
- `generate-trends`, `analyze-trends`, `trends-status` 명령 추가

### 변경됨

- 기본 일일 실행: 전통적 아이디어 1개 + 트렌드 기반 아이디어 2개와 트렌드 분석
- 트렌드 데이터는 `data/trends/` 디렉토리에 저장 (90일 보존)

### 설정

`config.yaml`에 새 `trends` 섹션:
```yaml
trends:
  ideas:
    traditional_count: 1
    trend_based_count: 2
  periods: [24h, 1w, 1m]
  storage:
    directory: data/trends
    retention_days: 90
  feeds:
    ai: [OpenAI News, Google Blog, arXiv AI, TechCrunch, Hacker News]
    crypto: [CoinDesk, Cointelegraph, Decrypt, The Defiant, CryptoSlate]
    finance: [CNBC Finance]
    security: [The Hacker News, Krebs on Security]
    dev: [The Verge, Ars Technica, Stack Overflow Blog]
```

### 의존성

- RSS/Atom 파싱을 위한 `feedparser>=6.0.0` 추가

## [0.2.1] - 2025-01-04

### 추가됨

#### 안정성 개선
- **멱등성 보호**: 라벨 및 기존 아티팩트 확인을 통해 중복 plan/dev 생성 방지
- **Lock 타임아웃 메커니즘**: 크래시된 프로세스의 stale lock 감지 및 제거
- **환경 변수 검증**: 필수 환경 변수의 조기 검증 및 도움말 오류 메시지 제공
- **부분 실패 롤백**: 후속 작업 실패 시 plan 이슈 자동 닫기

#### 새 테스트
- v0.2.1 기능(멱등성, lock 타임아웃, 환경 검증, 롤백)을 위한 22개의 새 테스트
- 총 테스트 수 83개에서 105개로 증가

### 변경됨

- Lock 파일에 stale lock 감지를 위한 PID 및 타임스탬프 포함
- Config.get()이 기본값과 함께 중첩 키 조회를 올바르게 지원
- CLI 명령이 실행 전에 환경 검증 수행

### 기술 세부사항

- Lock 타임아웃 기본값 300초 (config.yaml로 설정 가능)
- signal 0을 사용한 프로세스 생존 확인
- 롤백 시 닫힌 이슈에 `rollback:failed` 라벨 추가

## [0.2.0] - 2025-01-03

### 추가됨

#### 백로그 기반 워크플로우
- **GitHub Issues를 UI/DB로 사용**: 아이디어와 계획을 GitHub Issues로 저장
- **휴먼 인 더 루프**: 스테이지 전환을 위한 라벨 기반 프로모션 시스템
- **GitHubClient**: Issues 및 Labels를 위한 완전한 GitHub API 통합
- **BacklogOrchestrator**: 백로그 기반 워크플로우를 위한 새 오케스트레이터

#### 프로모션 시스템
- 아이디어를 계획 스테이지로 프로모션하는 `promote:to-plan` 라벨
- 계획을 개발 스테이지로 프로모션하는 `promote:to-dev` 라벨
- 추적을 위한 `processed:to-plan` 및 `processed:to-dev` 라벨
- 처리 후 자동 라벨 관리

#### 새 CLI 명령어
- `ao backlog run`: 전체 오케스트레이션 사이클 실행
- `ao backlog generate`: 새 아이디어 이슈 생성
- `ao backlog process`: 대기 중인 프로모션 처리
- `ao backlog status`: 백로그 상태 표시
- `ao backlog setup`: 저장소에 필요한 라벨 설정

#### GitHub 통합
- 아이디어(`idea.yml`) 및 계획(`plan.yml`)용 이슈 템플릿
- 자동 실행을 위한 스케줄 워크플로우(`backlog.yml`)
- 라벨 문서(`docs/labels.md`)

#### 동시성 제어
- 동시 실행 방지를 위한 파일 기반 잠금
- 처리된 라벨을 통한 중복 방지
- cron/스케줄 실행에 안전

### 변경됨

- 자동 진행에서 사람 가이드 방식으로 워크플로우 모델 변경
- 백로그 기반 워크플로우를 위해 README.md 재작성
- GitHub 설정 변수로 `.env.example` 업데이트

### 기술 세부사항

- 비동기 가능 HTTP 클라이언트로 `httpx` 사용
- 83개 단위 테스트 통과
- 테스트를 위한 완전한 드라이런 지원

## [0.1.0] - 2025-01-03

### 추가됨

#### 코어 오케스트레이터
- 스테이지가 있는 상태 머신: IDEATION → PLANNING_DRAFT → PLANNING_REVIEW → DEV → QA → DONE
- YAML 기반 상태 영속화 (`.agent/state.yaml`)
- 계획 및 개발 사이클에 대한 설정 가능한 제한이 있는 반복 추적
- 품질 메트릭 추적 (리뷰 점수, 테스트 결과)

#### LLM 프로바이더 어댑터
- **Claude Provider**: CLI 모드(Claude Code) 및 API 모드 모두 지원
- **OpenAI Provider**: 독립적인 리뷰를 위한 GPT 모델 (기본: gpt-5.2-chat-latest)
- **Gemini Provider**: 빠른 에이전틱 태스크 (기본: gemini-3-flash-preview)
- Rate limit에 대한 지수 백오프로 자동 재시도
- 모든 프로바이더에 대한 폴백 모델 지원
- 적절한 오류 처리와 함께 할당량 소진 감지

#### 스테이지 핸들러
- **Ideation**: 모스랜드 생태계를 위한 Web3 서비스 아이디어 생성
- **Planning Draft**: PRD, 아키텍처, 태스크, 수용 기준 생성
- **Planning Review**: OpenAI/Gemini를 사용한 외부 리뷰
- **Development**: Claude Code를 사용한 기능 구현
- **Quality Assurance**: 테스트, 코드 리뷰, 보안 검사 실행
- **Done**: 완료 보고서 생성

#### CLI 명령어
- `ao init`: 새 프로젝트 초기화
- `ao step`: 단일 파이프라인 스텝 실행
- `ao loop`: 가드레일과 함께 연속 모드로 실행
- `ao status`: 현재 상태 표시 (--json 지원)
- `ao resume`: 일시 중지된 상태에서 재개
- `ao reset`: 오케스트레이터 상태 초기화
- `ao push`: 리모트에 변경사항 푸시

#### 오류 처리
- 자동 대기 및 재시도로 Rate limit 감지
- 할당량 소진 알림 (`alerts/quota.md`)
- 로그 및 커밋에서 민감한 데이터 마스킹
- 무한 루프 방지를 위한 최대 재시도 제한

#### 인프라
- 모든 스테이지에 대한 프롬프트 템플릿
- GitHub Actions CI 워크플로우 (테스트, 린트)
- GitHub Actions 오케스트레이터 워크플로우 (스케줄/수동)
- 포괄적인 단위 테스트

### 설정
- `.env`를 통한 환경 변수
- YAML 설정 (`config.yaml`)
- 테스트를 위한 드라이런 모드
- 재현성을 위한 고정 모델 버전

## [미출시]

### 계획됨
- 향상된 스마트 컨트랙트 개발 지원
- 멀티 프로젝트 오케스트레이션
- 모니터링용 웹 대시보드
- Slack/Discord 알림
- 비용 추적 및 예산 제한

---

작성 방식: **AI 보조 · 사람 검토** (2026년 12월 유료 생성 중단 기록) · [AI 생성 콘텐츠 표시 정책 v1.0](https://github.com/mossland/Disclosure-and-Materials/blob/main/disclosures/2026/2026-09-16_ai-content-labelling-policy.md)
