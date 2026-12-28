# TASKS

이 문서는 Today in Tech의 현재 작업 상태를 추적한다.
기능 구현, 문서 구조, collector strategy, 배포 흐름이 변경되면 이 문서를 지속적으로 업데이트한다.

## 상태 기준

- `[x]`: 완료
- `[ ]`: 미완료
- `진행 중`: 현재 작업 중이며 아직 완료로 표시하지 않는다.
- `대기`: 이후 단계에서 진행한다.

## 현재 단계

현재 프로젝트는 `Project Init`, `Collector`, `Preprocessor` 단계를 완료했고, `Writer` 기본 구조를 구성 중이다. 제품 방향은 날짜별 일간 브리핑에서 글 단위 누적 큐레이션 아카이브로 전환했다.

## 작업 체크리스트

- [x] Project Init - 완료
  - Python 3.14 기반 프로젝트 설정
  - Docusaurus 정적 문서 사이트 기본 구조 구성
  - GitHub Actions / GitHub Pages 배포 흐름 초안 구성
  - README, AGENTS, 하네스 문서 기본 구조 작성
  - 한국어 루트 문서와 영어 `notes/en/` 문서 구조 구성

- [x] Collector - 완료
  - [x] source 메타데이터 구현체 분리
  - [x] `sources`와 `collection` 상위 패키지 경계 분리
  - [x] `NewsSourceFactory` 기반 source 생성 구조 구성
  - [x] `CollectorStrategyFactory` 기반 collector strategy 생성 구조 구성
  - [x] RSS collector 구현
  - [x] Sitemap collector 구현
  - [x] 서비스별 raw JSON 저장 구조 구성
  - [x] collector 단독 실행 CLI 구성
  - [x] Makefile 기반 collector 실행 명령 구성
  - [x] Makefile 기반 lint, format, build, verify 명령 구성
  - [x] Makefile 기반 GitHub Actions 수동 배포 트리거 구성
  - [x] 최소 테스트 플로우와 운영 트레이싱 산출물 구성
  - [x] `tracing-history` 브랜치 기반 운영 trace 누적 흐름 구성
  - [x] 원격 trace history 기반 Operations 대시보드 데이터/화면 구성
  - [x] 서비스별 수집 조건 문서화
  - [x] collector 기본 contract 테스트 구현
  - [x] daily snapshot 수집 정책 문서화
  - [x] RSS collector의 `collection_limit` / `lookback_days` source 설정 지원
  - [x] Hacker News points/comments/rank metadata 추출
  - [x] Sitemap collector의 redirect 처리와 개별 page metadata 실패 partial trace 처리

- [x] Preprocessor - 완료
  - [x] URL canonicalization
  - [x] 필수 필드 validation
  - [x] 현재 실행 내 URL/title fingerprint deduplication
  - [x] `briefed_articles` 기반 이미 발행된 글 제외
  - [x] 후보 랭킹과 Agent 입력 개수 제한
  - [x] Writer 입력용 `candidate_id`, `url_hash`, `suggested_doc_key`, `suggested_article_path` 생성
  - [x] preprocessing trace 생성
  - [x] Preprocessor 단독 실행 CLI 구성
  - [x] Makefile 기반 preprocessor 실행 명령 구성
  - [x] `src.main` 파이프라인에 Collector 이후 Preprocessor 단계 연결
  - [x] Writer draft 생성 상태 기준으로 `briefed_articles` 상태 갱신 연동
  - [x] Collector 구조와 맞춘 contracts/steps/scoring/state 기반 전처리 패키지 재구성
  - [x] 전처리 pipeline factory, scorer ABC, 제외 사유 enum, ranking signal 모델, step metrics, context helper, legacy helper 제거 적용
  - [x] 서비스별 전처리 정책, 후보 품질 게이트, 점수 산정 설명 추가
  - [x] 후보 점수 산정 기준일을 실행 시각이 아닌 `generated_for` 기준으로 고정

- [ ] Enrichment - 진행 중
  - [x] enrichment 상태와 Agent 입력 전략 모델 정의
  - [x] 원문 요청·추출·구조·토큰·실패 원인 trace contract 정의
  - [x] 전체·서비스별 enrichment 집계와 JSON/Markdown trace writer 구현
  - [x] HTTP fetcher와 Trafilatura HTML extractor 구현
  - [x] 구조 보존 chunker와 적응형 token budget policy 구현
  - [x] enrichment pipeline factory, JSON cache, storage, 독립 CLI 구성
  - [x] 구조 기반 chunk/evidence selector 구현
  - [x] Writer 입력과 전체 파이프라인 연결

- [ ] Writer - 진행 중
  - [x] Writer 패키지 구조 추가
  - [x] Draft Agent contract/schema 구현
  - [x] `docs/services/{service_key}/{slug}.md` draft 문서 생성
  - [x] 개별 article 문서의 자연스러운 브리핑형 템플릿 구성
  - [x] `docs/services/{service_key}.md` 서비스별 색인 생성
  - [x] `docs/index.md` 메인 페이지 생성
  - [x] 생성 성공 후 `briefed_articles` draft 상태 갱신
  - [x] Writer 단독 실행 CLI와 Makefile 명령 구성
  - [x] OpenAI 기반 News Editor Agent 구현
  - [x] Writer Agent 선택 설정 추가
  - [x] Writer 기본 모델을 `gpt-6.1-terra`로 변경하고 Daily Briefing에 GitHub Actions 변수 `OPENAI_MODEL` 연결
  - [x] 실패한 예약 실행의 날짜별 근거로 Writer 재실행 및 기존 발행 글 제외
  - [x] 서비스별 공식 브랜드 아이콘과 서비스 색인 표시 구성
  - [x] Today in Tech 전용 SVG 브랜드 아이콘과 테마별 UI 적용
  - [x] README와 조직 아이콘용 브랜드 자산 적용
  - [x] 조직 아이콘 업로드용 PNG 브랜드 자산 생성
  - [x] OpenAI Agent decision schema에 선정 이유, 근거 범위, 확신도 추가
  - [x] 공개 article 문서를 자연스러운 한국어 장문 요약 중심으로 단순화
  - [x] Enrichment 입력 전략별 OpenAI Agent 요약 분량 가이드 적용
  - [x] 메인/서비스 페이지 카드형 브리핑 탐색 UI 구성
  - [x] 브리핑/트레이스 필터 버튼과 드롭다운의 반응형 레이아웃 및 텍스트 처리 개선
  - [x] Docusaurus 영어 locale용 메인/서비스/운영 문서 생성 구조 적용
  - [ ] 게시 상태 전환 정책 구현

- [x] Build / Deploy - 완료
  - Docusaurus 빌드 검증
  - GitHub Actions 실제 배포 검증
  - GitHub Pages 운영 설정 검증
  - Agent 실행 없이 커밋된 정적 문서와 원격 trace 기반 운영 데이터를 배포하는 Static Pages Deploy workflow 구성

## 다음 작업 후보

- Agent 기반 chunk/evidence selector 고도화
- enrichment cache 영속화와 GitHub Actions 비용 최적화
- Agent claim-evidence 검증 추가

- [x] B4React 참고 UI 개선: 미니멀 네브바, 중립색 카드, 원래 색상의 프레임 없는 SVG, 짧은 트레이스 문구, 접근 가능한 지표 툴팁과 반응형 화면 적용

- [x] 네브바·사이드바 경계선 제거, 200px 간결한 사이드바, 중앙 콘텐츠 정렬, 카드·필터·드롭다운 크기 통일

- [x] 콘텐츠에 따른 사이드바 축소 방지, 빈 상태 최소 영역 확보, 다크 테마·선택 페이지 스타일 우선순위 수정, 필터/페이지를 보존하는 글의 목록 복귀 링크 추가

- [x] 커스텀 트레이스 드롭다운, 반전 테마 툴팁, 배경·테두리 없는 네브바 텍스트 선택 상태, 공통 DateCard, 오른쪽 하단 날짜만 남긴 브리핑 카드와 소개 문구 제거 적용

- [x] 전체 서비스 아이콘 제거 및 운영 테이블의 텍스트/수치 정렬, 행 간격, 구분선 통일

- [x] 글의 중복 목록 링크 제거, 날짜 표시 단순화, 테이블 상태 캡슐을 텍스트 강조로 변경

- [x] 메인 브리핑 리스트 필터를 추천/새로운 글과 분리하고 결과 높이를 유지해 필터·페이지 변경 시 스크롤 이동 방지

- [x] 메인 제목·업데이트 날짜와 서비스 헤더, 내부 글 제목·메타데이터 중앙 정렬; 메인 섹션 제목은 왼쪽 정렬 유지

- [x] 페이지네이션 버튼 그룹을 목록 영역 중앙에 배치

- [x] 브리핑 카드 높이를 고정하고 제목 2줄·요약 3줄 공간과 말줄임 적용

- [x] 페이지네이션에 첫/마지막 페이지와 현재 페이지 양옆 번호 표시

- [x] 브리핑 로딩 문구를 테마 대응 소형 스피너로 교체하고 접근성 상태 안내와 모션 감소 설정 지원

- [x] 공통 LoadingSpinner로 브리핑 및 모든 트레이스 화면의 로딩 표시 통일

- [x] Docusaurus 카테고리·선택 상태의 스타일 충돌을 수정해 사이드바 호버와 키보드 포커스 표시 통일

- [x] 목록용 짧은 요약과 동적 상세 Markdown 아티클 분리, 근거에 따른 분량·깊이 조정, Docusaurus 안전 렌더링과 기존 문서 호환 적용

- [x] 상세 글의 제목·소제목을 왼쪽 정렬하고 데스크톱 우측에 기본 스크롤 연동 목차 표시

- [x] 아티클 핵심 변경·주요 수치·중요 제약을 짧은 구절 단위로 선택적 볼드 강조하도록 생성 규칙 추가

- [x] 메인·서비스 색인·트레이스의 문서 페이지네이션 제거, 같은 서비스 상세 글만 브리핑 목록과 동일한 순서로 연결

## 원문 근거 복구 개선

- [x] 공식 경로 재확인, HTML 보완 추출, GitHub PDF 원본 및 PDF 텍스트 처리
- [x] 원문 재확인 대기열과 미발행 복구 글의 Writer 연결, 기존 발행 글 중복 생성 방지
- [x] 실패 유형·추출 방법 지표 및 실제 문제 글 4건 재확인 ([처리 흐름](EVIDENCE_RECOVERY.md))
