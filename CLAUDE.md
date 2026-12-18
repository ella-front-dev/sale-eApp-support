# sale-eApp-support

## 프로젝트
- 한 줄 설명: 영업지원 백오피스에서 마주친 UI 문제를 먼저 만들어 검증하는 개인 실험 저장소. React/Next 실습 랩으로 재구성 예정 (`progress.md` 참고)
- 스택: Next.js 15 (App Router, Turbopack) + React 19 + TypeScript, MUI 7·Emotion, React Hook Form, TanStack Query, axios, MSW, Sass
- 패키지 매니저: pnpm — 다른 매니저(npm, yarn)로 설치하지 말 것

## 명령어
- 개발 서버: `pnpm dev`
- 빌드: `pnpm build` (테스트 스크립트는 아직 없음)
- 린트/타입체크: `pnpm lint:ts` / `pnpm check-types`

## 구조
- `src/app/`: 라우트. 껍데기만 두고 실제 화면은 `page-components/`에서 가져온다. 라우트 그룹은 `(backoffice)`(`backoffice/`, `dsp/`)와 `(app-channel)`
- `src/page-components/`: 특정 화면 전용 컴포넌트 (라우트와 1:1)
- `src/components/`: 여러 화면에서 쓰는 컴포넌트 (`ui`, `layout`, `demo`, `dev`, `context`)
- `src/api/`: 기능별 API 레이어 (dto, service, use-query, mock)
- `src/lib/`: 화면과 무관한 재사용 로직 (axios, 엑셀 변환, 공통코드)
- 네이밍: 디렉토리 `kebab-case`, 컴포넌트 파일 `PascalCase`, 그 외 `camelCase` (예외는 README 참고)

## 하지 말 것
- 요청받지 않은 파일·의존성 추가 금지
- 테스트를 지우거나 skip 처리해서 통과시키지 말 것
- `.env`, 키, 토큰을 읽거나 출력하지 말 것
- 저장소 이름은 바꾸지 말 것 (앱 안 제목과 README만 바꾼다). 실무 비공개 정보를 코드·문서에 넣지 말 것
- 소스 파일은 CRLF 줄바꿈이다. 편집 시 줄바꿈을 바꾸지 말 것

## 작업 방식
- 큰 작업은 먼저 계획을 보여주고 승인받은 뒤 구현한다
- 여러 세션에 걸친 작업은 `progress.md`를 먼저 읽고, 끝날 때 갱신한다
- 구현 후에는 `reviewer` 서브에이전트로 검토받는다

## 이 규칙들이 지켜지는 방식
위 규칙 중 **강제**는 훅·설정이 막아 주고, **지침**은 에이전트가 따르기만 하는 것이라 어길 수 있다.
지침을 반드시 지켜야 한다면 훅으로 올리고, 강제할 수 없고 지켜지지도 않는 규칙은 지운다.

| 규칙 | 수단 | 구분 |
|---|---|---|
| `.env`·키 읽기와 출력 금지 | `settings.json` deny, `block-dangerous` 훅 | 강제 |
| 대량 삭제·강제 푸시·`reset --hard` | `block-dangerous` 훅 (승인 창) | 강제 (사람 승인) |
| 커밋 작성자 설정, 키·`.env`·금지어 커밋 방지 | `check-commit` 훅 | 강제 |
| 커밋·PR에 AI 표기 금지 | `settings.json`의 `attribution` | 강제 (동작 미확인) |
| 편집 후 린트 통과 | `check-after-edit` 훅 | 강제 |
| `progress.md` 갱신, `reviewer` 호출, 계획 승인 | 이 문서 | 지침 |

프로젝트가 정할 것: 커밋에 들어가면 안 되는 단어 목록은 `.claude/forbidden-terms.local.txt`에 직접 적는다
(형식은 `.claude/forbidden-terms.example.txt`, 이 파일은 git에서 제외된다).
