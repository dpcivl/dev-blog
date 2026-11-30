# Park Hyoin — 개발 학습 & 프로젝트 로그

> **https://parkhyo.in**

임베디드 SW · AI Agent · Vibe coding 관련 학습과 사이드 프로젝트를 매일 기록하는 개인 기술 블로그의 소스 저장소.

## 스택

- **[Astro 5](https://astro.build/)** + **[Tailwind CSS 4](https://tailwindcss.com/)** — [AstroPaper](https://github.com/satnaing/astro-paper) 에서 출발
- **[AWS Lightsail](https://aws.amazon.com/lightsail/)** 자체 운영 (nginx + GitHub Actions 배포) — _2026-09-06 Vercel 에서 이전_
- **[Claude Sonnet 5.5](https://claude.com/product/claude-code)** KR → EN 번역 파이프라인 (Anthropic API + 프롬프트 캐싱) — _2026-08-25 ~ 11-14 중단했다가 재개_

### 어디까지가 AstroPaper 인가

템플릿에서 출발했지만 **보이는 것은 대부분 다시 만들었다.** 2026-09-06 에 잰 값으로, 최초 커밋 대비
코드 기준 56개 파일 · `+4,883 / -438` 줄이 바뀌었고 `src` 파일 수는 94 → 265 개가 됐다.
(2026-11-30 기준 `src` 파일은 375개다.)

|                             |                                                                                                                                                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **물려받아 그대로 쓰는 것** | 콘텐츠 컬렉션 · 정렬 · 태그 집계 · OG 이미지 생성 등 **데이터 계층 유틸**, 포스트 상세의 기본 구조 (`ShareLinks` · `EditPost` · `getSortedPosts` · `getUniqueTags` 등)                                                  |
| **직접 만든 것**            | 디자인 시스템 전체 (`global.css` 70 → 364줄, 지운 건 12줄), 홈 (`+234 / -93` — 사이드바를 걷고 한 줄 인덱스 · 잔디 · 지표 격자로 재구성), 컴포넌트 · 페이지 23개, 빌드 · 발행 스크립트 10개, i18n 계층, 배포 파이프라인 |

즉 **AstroPaper 는 데이터 계층으로 남았고 표현 계층은 교체됐다.**
결정 과정은 [블로그 글](https://parkhyo.in/posts/blog-beyond-astropaper-what-i-added/) 과 `docs/design-log.md` 에 있다.

## 이 블로그의 커스텀 기능

AstroPaper 기본에서 매일 발행하면서 부딪힌 지점들을 도구로 만들었다. 자세한 이유와 결정 로그는 [블로그 글 — AstroPaper 기본에서 더 얹은 것들](https://parkhyo.in/posts/blog-beyond-astropaper-what-i-added/) 에 정리.

**개요:**

| 영역                | 기능                                                                                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **콘텐츠 탐색**     | 시리즈 페이지 (접기/펼치기), 플레이그라운드 (인터랙티브 용어 시뮬레이션), 포트폴리오 (unlisted), Pagefind 검색 (`/search/`). 의미 검색은 준비 중 — 코드는 있고 서버 배포 전          |
| **i18n**            | KR + EN 이중 언어, hreflang, 헤더 KO/EN 스위처 (포스트 상세는 짝 페이지로 직결), 한국어로만 두는 글은 `koOnly` 로 표시하고 EN 주소를 KO 로 리다이렉트                                |
| **자동화**          | KR → EN 번역 파이프라인 (검증기 7종 + anchor 재작성), 로컬 mermaid 사전 렌더 (원본은 `src/data/mermaid/*.mmd` 에 보존), 링크 체커 (내부/외부), Markdown 사후 검증기, PNG → WebP 변환 |
| **발행 게이트**     | `check:md` 가 시크릿 · 공인 IP · 미렌더 mermaid · KO/EN 짝 깨짐을 막는다. git 훅 (pre-commit 스테이지 시크릿 검사, pre-push `check:md`) + CI 에서 같은 검사를 다시 돌린다            |
| **워크플로우**      | Inbox / Scratch 발행 시스템, 메모 웹 에디터 (`scratch.parkhyo.in` — 저장하면 scratch 저장소에 커밋), Claude 세션 훅 (비밀 파일 접근 차단), 종료 프로젝트 소프트 숨김 (`_prefix`)     |
| **홈 · 포트폴리오** | 사이드바 없는 단일 컬럼 에디토리얼, 발행 잔디 (방문 시점 기준 최근 90일 롤링), 지표 격자, 성과 우선 포트폴리오 카드                                                                  |
| **운영**            | 자체 서버 배포 (원자적 릴리스 교체 · 롤백), 비콘 기반 방문 통계 대시보드 (`/stats`, basic auth — 글 페이지를 띄운 것만 센다), 사이트맵 `<lastmod>` (글 페이지만)                     |
| **디자인**          | Pretendard 폰트, `word-break: keep-all` 한국어 줄바꿈, `<details>` 접기/펼치기, `docs/design-log.md` 결정 로그                                                                       |

## 로컬 개발

```bash
pnpm install          # 의존성 + git 훅 설치 (prepare 가 core.hooksPath 를 .githooks/ 로 건다)
pnpm dev              # dev 서버 (localhost:4321)
pnpm build            # 프로덕션 빌드
```

- `pnpm test:py` 는 [uv](https://docs.astral.sh/uv/) 로 pytest 를 띄운다 — macOS `brew install uv`, Windows `winget install astral-sh.uv`
- 번역처럼 API 키가 필요한 명령은 `.env` 를 두지 않고 외장 SSD 금고의 값을 넣어 실행한다 (`envvault.py run -- pnpm translate …`). 키 이름은 `.env.example` 에 있다

## 유용한 스크립트

````bash
# 검사
pnpm check:md         # 발행 게이트 — 시크릿 · 공인 IP · 미렌더 mermaid · KO/EN 짝 · tilde 오파싱
pnpm check:staged     # 스테이지된 내용만 시크릿 검사 (pre-commit 훅이 부른다)
pnpm links            # 내부 링크 검증 (post/anchor/asset/tag/route)
pnpm links:external   # 외부 링크 HTTP 프로브 (retry + bot-blocked 화이트리스트)
pnpm lint             # eslint
pnpm format           # prettier (format:check 는 검사만)

# 테스트
pnpm test             # vitest — tests/*.test.mjs
pnpm test:py          # pytest — tests/server/ (uv 필요)
pnpm test:all         # 둘 다

# 발행
pnpm mermaid:render   # ```mermaid``` 블록 → static SVG 로 사전 렌더 (mermaid:dry 는 미리보기)
pnpm mermaid:gc       # 참조 없는 hash SVG 정리
pnpm images:webp      # PNG/JPG → WebP 변환 + MD 참조 갱신 (images:webp:dry 는 미리보기)

# 번역 (API 키 필요 — 위 "로컬 개발" 참고)
pnpm translate one <slug>       # 단일 포스트 KR → EN 번역
pnpm translate batch            # EN 파일 없는 모든 KR 포스트 일괄 번역
pnpm translate:validate [slug]  # 번역 없이 KO/EN 페어 검증만 (API 안 부름)

# 서버
pnpm scratch:build    # 메모 웹 에디터 화면 묶기 (server/scratch-ui/src → app.js)
````

## 프로젝트 구조

```
src/
├── data/
│   ├── blog/
│   │   ├── ko/         # 한국어 포스트 (주 콘텐츠)
│   │   └── en/         # 영어 포스트 (번역 파이프라인 산출물)
│   ├── mermaid/        # 렌더한 mermaid 원본 (.mmd) — 다시 렌더할 재료
│   └── portfolio/      # 포트폴리오 (unlisted 컬렉션)
├── pages/
│   ├── posts/          # /posts, /posts/[slug]
│   ├── en/             # /en/posts, /en/tags, /en/about
│   ├── series/         # 시리즈 페이지
│   ├── playground/     # 인터랙티브 실험
│   ├── tags/ · archives/
│   ├── search.astro    # Pagefind 검색
│   ├── stats.astro     # 방문 통계 대시보드 (basic auth)
│   └── portfolio.astro # 포트폴리오 (성과 우선 케이스 블록)
├── layouts/
├── components/
└── config.ts
scripts/
├── translate/          # KR → EN 번역 파이프라인 (Sonnet 5.5) · 페어 검증기
├── embed/              # 의미 검색 인덱스 (준비 중)
├── hooks/              # Claude 세션 훅 (비밀 파일 차단 · 쓴 파일 검사)
├── check-markdown.mjs  # 발행 게이트 (check:md)
├── check-staged.mjs    # 스테이지 시크릿 검사
├── secret-patterns.mjs # 시크릿 패턴 정의 (한곳)
├── check-links.mjs     # 내부 링크 검증
├── check-links-external.mjs # 외부 링크 프로브
├── render-mermaid.mjs  # 로컬 mermaid 사전 렌더
└── convert-images-to-webp.mjs
server/
├── scratch-ui/         # 메모 웹 에디터 화면 (scratch.parkhyo.in)
├── scratch_service.py  # 메모 웹 에디터 API
├── stats_password_service.py # /stats 비밀번호 서비스
└── search-service.mjs  # 의미 검색 API (준비 중 — 서버에 Node 가 없어 미배포)
deploy/                 # 서버 설정 (nginx · systemd · fail2ban · 배포 게이트) — 절차는 deploy/README.md
.githooks/              # pre-commit · pre-push (pnpm install 이 건다)
.github/workflows/      # 빌드 · 배포 (deploy.yml), 발행 게이트 재검사 (ci.yml)
tests/                  # vitest (*.test.mjs) · pytest (server/)
docs/
├── design-log.md       # 디자인 결정 로그
├── harness-plan.md     # 지침을 코드로 옮긴 발행 게이트 계획 · 기록
├── search-backlog.md   # 의미 검색 남은 일
├── blog-redesign-plan.md
├── llm-serving-architecture.md
├── portfolio-intake.md # 새 프로젝트 정보 수집 템플릿 (프로젝트 세션에 붙여넣기용)
└── analytics-log.md    # 방문 지표 관측 로그
```

## 라이선스 · 크레딧

이 저장소는 **두 개의 라이선스**로 나뉜다. 코드는 자유롭게 가져다 쓸 수 있지만, 글은 조건이 붙는다.

| 대상                                                                                        | 라이선스     | 파일                               |
| ------------------------------------------------------------------------------------------- | ------------ | ---------------------------------- |
| 소스 코드 (컴포넌트 · 스크립트 · 배포 설정 등)                                              | MIT          | [LICENSE](LICENSE)                 |
| 글 · 이미지 (`src/data/blog/`, `src/data/portfolio/`, `public/assets/posts/`, about 페이지) | CC BY-NC 4.0 | [LICENSE-CONTENT](LICENSE-CONTENT) |

- **테마**: [AstroPaper](https://github.com/satnaing/astro-paper) by Sat Naing (MIT) 에서 출발
- **글**: 출처를 밝히면 공유 · 변형해도 좋지만 **상업적 이용은 불가**. 상업적 이용 문의는 아래 이메일로.

## 컨택

- 이메일: dpcivl713@gmail.com
- GitHub: [@dpcivl](https://github.com/dpcivl)
- 블로그: https://parkhyo.in
